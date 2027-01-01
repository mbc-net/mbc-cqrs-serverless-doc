---
description: CQRS のクエリを選んで MCP クライアントに公開する NestJS モジュールの設計案です。
---

# アプリへの MCP サーバー組み込み（設計案）

:::info 設計状況
実験的なパッケージ `@mbc-cqrs-serverless/mcp` で、この提案の最初の部分を実装しました。`local` 公開、読み取りツール、PAT 用にアプリが実装する `AccessTokenPrincipalProvider` インターフェースです。`cloudfront` と `private-rest-api` の公開方式、CORS の処理など、この提案のそれ以外の部分はまだ実装しておらず、API は変わる可能性があります。不正なツールがあると起動を拒否せず 503 を返すなど、この提案と異なる点はパッケージの [README](https://github.com/mbc-net/mbc-cqrs-serverless/tree/develop/packages/mcp) に記載しています。最初の用途は、サポート担当者が対象プロジェクトの公開済み手順を検索し、出典を示して回答することです。
:::

本提案は、稼働中のアプリのデータを MCP クライアントに公開するものです。開発者の端末で動作し、フレームワーク文書の参照・コード生成・プロジェクト解析を提供する[開発者向け MCP サーバー](/docs/mcp-server)（`@mbc-cqrs-serverless/mcp-server`）とは目的が異なります。

[組み込み例](#first-integration)では、ナレッジベースを持つアプリケーションでの利用方法を示します。

## 一般ユーザー向け・管理者向けのエンドポイント {#audience-endpoints}

一般ユーザー向け API と管理者向け API が分かれている場合は、MCP が必要なアプリにそれぞれ共通モジュールを追加し、後述のとおり各 MCP エンドポイントを専用の API Gateway の API で公開します。各エンドポイントには、その API の既存の認証方式とネットワーク制限を適用します。クライアントには用途に応じた接続先 URL と認証情報を設定します。

HTTP API には非公開のエンドポイントタイプがないため、常にインターネットから到達できます。管理者向けエンドポイントを非公開にするには、API Gateway の非公開（private）REST API で公開します。そのリソースポリシーでは `execute-api` 用のインターフェース VPC エンドポイントだけを許可し、`exposure` にはそのエンドポイントの ID を指定した `private-rest-api` を設定します。モジュールは HTTP API（ペイロード形式 2.0）と REST API のプロキシ統合の両方のイベントを受け付け、`allowedApiIds` には非公開 API の ID を指定します。ラッパーは各リクエストが許可した VPC エンドポイントを経由したことを確認するため、同じ設定を公開の HTTP API の背後に置くと、すべてのリクエストが拒否されます。そのエンドポイントでプライベート DNS を有効にすると、VPC 内からは既定の `execute-api` の URL がすべてそのエンドポイントに解決されるため、VPC 内のクライアントは公開 API を既定の URL で呼び出せなくなります。そのようなクライアントがある場合は、プライベート DNS を無効にし、プライベートのカスタムドメイン名で非公開 API にアクセスします。CORS のプリフライトには `x-apigw-api-id` ヘッダーの値を含められないため、ブラウザーはカスタムドメイン名を使う必要があります。ブラウザー以外のクライアントは、代わりにエンドポイント固有の DNS 名とそのヘッダーを使うこともできます。プライベートのカスタムドメイン名には、ドメインとインターフェース VPC エンドポイントのドメイン名アクセス関連付け、そのエンドポイントを許可するドメイン側のリソースポリシー、非公開 API へのベースパスマッピング、VPC に関連付けたプライベートホストゾーンでドメインをエンドポイントに解決する DNS レコードが必要です。これらはすべてインフラのコードで定義します。

非公開の REST API でも、公開の MCP の API と同じく、[CORS](#cors) に記載のとおりラッパーが CORS のプリフライトに応答します。ステージ単位のスロットリングを設定します。統合タイムアウトは既定で 29 秒であることに注意してください。REST API のプロキシ統合では、API Gateway はそれ以外の応答に CORS ヘッダーを付けません。そのためどの公開経路でも、リクエストの Origin が `allowedOrigins` に含まれる場合、モジュールがエラーを含むすべての応答に、その Origin を値とする `Access-Control-Allow-Origin` と `Vary: Origin` を付けます。ステージのスロットリングによる 429 など、API Gateway 自身が生成する応答はモジュールに届きません。MCP の各 REST API では、`allowedOrigins` が1つの場合、`DEFAULT_4XX` と `DEFAULT_5XX` のゲートウェイレスポンスにも、そのオリジンを `Access-Control-Allow-Origin` として設定します。複数の場合、ゲートウェイレスポンスはその中から選べないため、ブラウザーはこうしたエラーをネットワークエラーとして報告します。プリフライトも関数まで届き、同じステージのスロットリングを受けます。ブラウザーは成功しなかったプリフライトを CORS の失敗として扱い、POST を送らずにネットワークエラーを報告するため、429 を読めるのはプリフライトが成功した POST だけです。ブラウザーが送るプリフライトを減らすため、[CORS](#cors) に記載のとおり、プリフライトの応答には `Access-Control-Max-Age` を付けます。試験導入のクライアントは、ネットワークエラーと、予約済み同時実行で Lambda が呼び出しをスロットリングした場合の `DEFAULT_5XX` のゲートウェイレスポンスなど、本文にモジュールの JSON-RPC エラーがない 500・502・503・504 を、指数バックオフで最大2回再試行し、その後エラーとして報告します。モジュールの `-31003` や `-31004` が付いた応答は再試行しません。こうしたエラーは、[運用](#operations)に記載した API Gateway のメトリクスで把握します。core の bootstrap はグローバルな `cors: true` ですべてのオリジンに CORS を許可するため、NestJS はすべての応答に `Access-Control-Allow-Origin: *` を付けます。そのためモジュールは、どの公開経路でも、このオプションが MCP の応答に付けた `Access-Control-` で始まるヘッダーをすべて取り除きます。そのうえで、どの公開経路でも、Origin が `allowedOrigins` に含まれる場合に、前述のとおり自身のヘッダーを付けます。そのため、許可したオリジンから CloudFront 経由で送った POST には、成功・エラーのどちらの応答にも `Access-Control-Allow-Origin` と `Vary: Origin` が付きます。これにより、許可外の Origin への 403 には `Access-Control-Allow-Origin` が付きません。ラッパーは、自身が返す 503 と 504 にも同じ規則を適用するため、ブラウザーはその JSON-RPC エラーを読めます。入口で返す 404 には CORS ヘッダーを付けません。ラッパーは、ヘッダー名の大文字小文字を含め、REST API のプロキシ統合のイベントを正規化してから確認を行います。

![一般ユーザーは CloudFront・AWS WAF・API Gateway 経由で、管理者はアクセス制限付きの管理用入口から、それぞれの MCP に接続します。両方の MCP が各利用者のアクセス権を確認します。](/img/embedded-mcp-architecture-ja.png)

<details>
<summary>クエリサービスまでの処理を詳細図で見る</summary>

```mermaid
flowchart TB
    user["一般ユーザーの MCP クライアント"]
    admin["管理者の MCP クライアント"]
    subgraph userAPI["一般ユーザー向け API"]
        edge["CloudFront + AWS WAF"] --> api["API Gateway の MCP 専用のリージョン REST API<br/>ステージのウェブ ACL 付き"]
        api --> userMcp["一般ユーザー向け MCP<br/>認証・ツール認可"] --> published["クエリサービス<br/>閲覧可能な公開済み記事"]
    end
    subgraph adminAPI["管理者向け API"]
        ingress["アクセス制限付きの管理用入口<br/>API Gateway の非公開 REST API"] --> adminMcp["管理者向け MCP<br/>認証・ツール認可"]
        adminMcp --> drafts["クエリサービス<br/>公開済み記事と閲覧可能な下書き"]
    end
    user --> edge
    admin --> ingress
```

</details>

この構成例では、一般ユーザー向けには公開済み記事の参照を、管理者向けには下書きの閲覧も提供します。両者が同じアプリコードを使う場合も、ルート・登録ツール・アクセスの確認はデプロイ先ごとに設定します。公開ゲートウェイから管理者向け MCP への転送は、包括ルートを含めて禁止します。

MCP エンドポイントは、同じアプリコードに転送する場合も、既存 REST とは別の API Gateway の API で公開します。MCP 用の API には独自の CORS 設定・スロットリング・AWS WAF ルール・カスタムドメイン・宛先を設定でき、既存 REST のルートや利用中のクライアントは変わりません。

両方の API が同じアプリを呼び出す場合、API を分けるだけではエンドポイントを分離できません。既存 REST の API は包括ルート（`ANY /{proxy+}`）ですべてのパスを転送するため、MCP 用 API の CORS・スロットリング・AWS WAF ルールを通らずに MCP のパスにも届いてしまいます。そのためモジュールは、API Gateway のイベントの `requestContext.apiId` が `allowedApiIds` に含まれるリクエストだけを受け付けます。`requestContext.apiId` がないリクエストを含め、それ以外の MCP のパスへのリクエストには HTTP 404 を返します。モジュールは、NestJS がリクエストを受け取る前に API Gateway のイベントそのものでこの確認を行う Lambda ハンドラーのラッパーを提供します。そのため、すべてのルートに適用した PAT の検証処理など、アプリが登録したグローバルなミドルウェアは拒否したリクエストでは実行されず、トークンの照会も発生しません。ラッパーは[リクエストの処理](#request-handling)に記載した公開経路の確認も行うため、CloudFront のオリジン用ヘッダーがないリクエストでもトークンの照会は発生しません。このラッパーは必須です。ラッパーは確認したイベントに、クライアントが偽造できるヘッダーではなく、呼び出しごとに開始する AsyncLocalStorage のストアの中で印を付けます（[core のブートストラップへの変更](#core-bootstrap-changes)を参照）。印は呼び出しの終了とともに消えるため、別の呼び出しに引き継がれることはありません。印のない MCP へのリクエストには、モジュールが HTTP 500 を返してエラーをログに記録します。`allowedApiIds` がない場合、モジュールは起動しません。ラッパーは NestJS の起動前に `path`・`allowedApiIds`・`allowedOrigins`・`exposure`・`toolTimeoutMs` を使うため、アプリは[登録例](#registration)のようにモジュールのオプションを1か所で定義し、同じオブジェクトをラッパーと `McpModule.register` に渡します。アプリは `defineMcpOptions` でオプションを作ります。これは関数を受け取り、ラッパーかモジュールが最初にオプションを必要としたときに一度だけ実行して、結果または例外を保持します。そのため、環境変数がないなど、この関数の例外は Lambda の初期化エラーではなく設定の誤りになります。ラッパーは作成時にそのオブジェクトをプロセスのメモリに登録します。モジュールはブートストラップ中に自身のオプションのオブジェクトを参照で照合し、ラッパーがないか、別のオブジェクトを持つ場合は起動に失敗します。例では `createHandler` と同じ同期的なモジュールの評価の中でラッパーを作成するため、登録は必ずこの照合より先に行われます。そのため、ルートモジュールが `McpModule` を読み込む関数はすべて、`createMcpHandler` でラップしたハンドラーをエクスポートする必要があります。[デプロイ](#deployment)で必須とした MCP 用の別の関数では、MCP の関数のルートモジュールだけが `McpModule` を読み込み、REST の関数は `McpModule` を含まないルートモジュールを使い、その `createHandler` の `rejectPaths` オプションに MCP のルートを指定します。ローカル開発では、ローカルのエミュレーターが返す API ID を指定します。

ラッパーは、パスをモジュールのルートと照合します。ラッパーは、Lambda のアダプターが NestJS 向けのリクエスト URL を組み立てるのと同じ関数でパスを求めるため、HTTP API のイベントでも REST API のプロキシ統合のイベントでも、両者は同じパスを見ます。ラッパーは2つの規則を使います。`allowedApiIds` に含まれる API からのリクエストは、NestJS がそのパスをそのままモジュールに振り分ける場合にだけ先に進めます。デコードしていないパスを、NestJS の Express アダプターと同じルート照合の仕組みと設定（大文字小文字を区別せず、末尾のスラッシュ1つを許す）で照合し、それ以外の正規化は行いません。`McpCognitoPrincipalProvider` を使う場合は、[MCP 用の Cognito のリソースのバインド](#cognito-mcp-audience)に記載のとおり、定義どおりのパスだけを受け付けます。さらに公開経路の確認を通過した場合だけ NestJS に渡します。その API でのほかのパスは、[MCP 用の Cognito のリソースのバインド](#cognito-mcp-audience)で説明する保護リソースメタデータのパスを除き、スラッシュを重ねたパスやパーセントエンコードした文字を含むパスのように、正規化した後でだけルートに一致するものも含めて 404 を返すため、専用の API に包括ルートがあっても、アプリのほかのルートには届きません。それ以外の API からのリクエストには、早期に拒否するための広い照合を使います。パスをセグメントに分け、連続するスラッシュや末尾のスラッシュで生じる空のセグメントを除き、エンコードされたスラッシュがセグメントの中にとどまるよう各セグメントを個別にパーセントデコードし、大文字小文字を区別せずに比較します。これにより、NestJS がモジュールに振り分けるパスの表記ゆれを少なくともすべて照合します。こうしたリクエストは、パスが一致しない場合に限って渡します。専用の API には MCP のルートと、Cognito のプロバイダーを使う場合はそのメタデータのパスだけを `ANY` メソッドで定義し、POST 以外のメソッドには API Gateway ではなくモジュールが 405 を返すようにします。定義したどのリソースにも一致しないパスは、関数を呼び出す前に API Gateway 自身が拒否します（REST API では 403）。ラッパーの 404 は、設定を誤った API の包括リソースのパスなど、関数に届いたパスに適用します。プリフライトの `Access-Control-Allow-Methods` ヘッダーには引き続き `POST` だけを指定します。ラッパーが拒否したリクエストの監査ログは、ラッパーが記録します。ラッパーは、API Gateway の REST API のプロキシ統合のイベント（`requestContext.httpMethod`）、ペイロード形式 2.0 のイベント（`requestContext.http` を持つ `version: '2.0'`。Lambda の関数 URL も含む）、Application Load Balancer のイベント（`requestContext.elb`）を HTTP のイベントとして扱います。`requestContext.apiId` がないか `allowedApiIds` に含まれない HTTP のイベントは、関数 URL やロードバランサーのイベントも含めてほかの API からのものとして扱うため、パスが一致すれば 404 になります。SQS・SNS・DynamoDB Streams のイベントなど、HTTP 以外のイベントだけを、印も期限もなしにそのまま内側のハンドラーに渡します。HTTP のイベントでは、API ID とパスの確認（404）、オリジン用の秘密の値の待機を含む公開経路の確認（404 または 503）、アプリのブートストラップ中の期限（504）の順に確認し、最初に失敗した結果を返します。期限は MCP のルートに一致したリクエストにだけ適用します。ただし、Express は一致するルートのうち最初に登録されたものを選ぶため、パスが一致しても、どの NestJS のハンドラーが動くかは決まりません。アプリのワイルドカードのルートが先に MCP のパスに一致することもあります。そのためラッパーは、リクエストが `allowedApiIds` に含まれる API から来たことを呼び出しごとのストアに記録します。モジュールはグローバルなガードを登録し、こうしたリクエストが MCP のハンドラー以外に届いた場合は 404 を返します。これにより、そのリクエストがほかのルートで実行されることも、MCP の認証と認可が飛ばされることもありません。MCP のパスに一致するルートを持つアプリは、そのルートを変更する必要があります。そうしないと、そのリクエストは 404 になります。このガードからは見えないため、専用の API を扱う関数では、NestJS の外で Express に直接ルートを登録してはいけません。core はこのガードを、[core のブートストラップへの変更](#core-bootstrap-changes)に記載のガードの連鎖の最初に、共有の認証ガードとほかのすべてのグローバルなガードより先に実行するため、こうしたリクエストは 401 ではなく 404 になります。ミドルウェアはどのガードよりも先に動くため、そのリクエストでは PAT の照会がすでに行われていることがあります。

ツールが別 API のデータを必要とする場合、呼び出し先 API は自 API 向けに発行された認証情報を検証し、元の利用者が対象テナント・プロジェクト・レコードにアクセスできることを確認します。委任する権限は必要な操作に限定します。委任できない場合はデータを管理する API だけでツールを公開します。共通の管理者資格情報で代理実行すると、利用者にサービスアカウントの権限が及んでしまいます。

委任する認証情報には、トークンの[データ範囲](#token-restrictions)も含めます。呼び出し先の API は、利用者の現在の権限とそのデータ範囲の両方を満たすレコードだけを返します。呼び出し先の API がデータ範囲のキーを適用できない場合、ツールはそのキーを `dataScopeKeys` に宣言してはいけません。これにより、そのキーを持つトークンではモジュールがツールを拒否します。そうしないと、カテゴリー X に限定したトークンでも、利用者がカテゴリー Y を閲覧できる場合は、別 API 経由で Y を読めてしまいます。共有の認証ガードは REST ルートで範囲を絞ったトークンをすべて拒否するため、委任では受け取り側の API の REST ルートに PAT を送りません。受け取り側の API の別の委任用の資格情報とルートを使います。API Gateway では、このルートを独自のリソースとメソッドとして定義し、CLI のインフラテンプレートの `/{proxy+}` にある `HttpUserPoolAuthorizer` のような包括ルートの Cognito オーソライザーを付けません。そのオーソライザーは、アプリに届く前に委任の資格情報を拒否するためです。受け取り側の API は資格情報の宛先・操作・元の利用者・データ範囲を検証して、返すレコードにデータ範囲を適用します。カテゴリー X に限った資格情報での委任の読み取りが、X では成功し、Y では拒否されることを確認します。モジュールは呼び出しごとに委任用の資格情報を作ります。これは MCP の関数だけが使える AWS KMS の非対称鍵で署名したトークンで、有効期間は最長60秒とし、受け取り側の API を宛先として、操作、元の利用者、テナント、プロジェクト、データ範囲、一意の ID を持ちます。受け取り側の API は公開鍵で署名を検証し、期限切れの資格情報、別の宛先や操作、有効期間内にすでに受け付けた ID を拒否し、委任のルートでは PAT を受け付けません。署名とクレームを検証した後、レコードを読む前に、再利用を防ぐ保存先への1回の条件付き書き込みで ID を確保し、資格情報の期限まで保持します。条件を満たさない場合は再利用として 401 を返すため、同じ資格情報を持つ2つのリクエストが同時に届いても、両方がレコードを読むことはありません。偽造・期限切れ・再利用・別の操作の資格情報と PAT が、それぞれ委任のルートで拒否されることを確認します。同じ資格情報で複数のリクエストを同時に送り、レコードを読むのがちょうど1件であることを確認します。受け取り側の API の実際の API Gateway のステージ経由で、ほかのルートに Cognito オーソライザーを付けたまま、正しい委任の呼び出しが成功し、委任のルートでは PAT と Cognito のトークンが拒否されることを確認します。受け取り側の API は安全側に失敗します。KMS や公開鍵の取得元を使えないなどの理由で署名を検証できない場合や、再利用を防ぐ保存先に資格情報の ID を記録できない場合は、リクエストを 503 で拒否し、段階を含むエラーをログに記録して障害数のメトリクスを増やします。KMS の `Sign` のエラーなど資格情報の作成の失敗と、受け取り側の API の 503 は依存先の障害なので、モジュールは `-31003` 付きの HTTP 503 を返し、段階を `delegation` として障害を数えます。受け取り側の API からのそれ以外の想定外の応答では、`-32603` 付きの HTTP 500 を返します。

## MCP と REST で共有するアクセストークンの検証結果 {#access-token-contract}

第1段階では、保護対象のエンドポイントごとに、既存の認証方式に対応するプロバイダーと、受け付けるトークンの宛先（audience）を登録します。プロバイダーは検証済みの利用者情報を MCP と REST に共通の型に変換します。認可ポリシーはエンドポイントごとに設定します。

```typescript
import type { Request } from 'express'

export interface AccessTokenPrincipal {
  readonly id: string
  readonly audiences: readonly string[]
  readonly scopes: readonly string[]
  readonly tenantCode: string | null
  readonly projectCode: string | null
  readonly allowedTools: readonly string[] | null // Tools this credential may call (このトークンで呼び出せるツール)
  readonly dataScope: Readonly<Record<string, readonly string[]>> | null // Application-defined data filters (アプリが定義するデータの絞り込み条件)
}

export interface AccessTokenPrincipalProvider {
  getPrincipal(request: Request): Promise<AccessTokenPrincipal | null>
}
```

プロバイダーは、そのリクエストで設定済みの検証器が確認した結果だけを読み取ります。JWT アクセストークンの場合は署名・信頼する発行者・有効期間・トークンの種別を検証し、ランダムな文字列として発行した個人アクセストークン（PAT）の場合は、発行元のトークンレコードを確認します。検証済みの主体をアプリ内の利用者 ID に対応付け、発行時に許可された宛先・スコープ・テナントやプロジェクトの制限を引き継ぎます。制限値の null は、その項目を限定しないことが明示されている場合に使います。検証結果が不完全または曖昧な場合は受け付けません。

既存 REST を含め、この PAT を受け付けるすべてのルートで宛先を照合します。ミドルウェアは資格情報を検証し、その結果を内部に保持できます。NestJS がルートを確定した後、共通の認証ガードがサーバー側の宛先と旧 PAT の許可設定を読み、下表の判定を行います。MCP のハンドラーでは、[core のブートストラップへの変更](#core-bootstrap-changes)に記載のとおり、連鎖はこのガードもその利用者情報を参照するガードも実行せず、代わりにモジュールが[リクエストの処理](#request-handling)の手順 5 で同じ判定を行います。通過した場合に限り、後続ガード向けの認証済み利用者情報や互換用クレームを設定します。ほかのすべてのルートでは、core は、[core のブートストラップへの変更](#core-bootstrap-changes)に記載のガードの連鎖の中で、この認証ガードを利用者情報を参照するガードより前に実行します。拒否時は HTTP 401、検証先の障害時は HTTP 503 で終了します。

| 検証済みの PAT レコード | ルート認可の前に行う判定 |
| --- | --- |
| 宛先付きの発行レコード | ルートに宛先が設定され、その値が発行時の許可リストに完全一致する場合だけ認可に進みます。既存 REST でも、宛先未設定または不一致は 401 です。 |
| 移行前に発行したことを確認できる、宛先のないレコード | サーバー設定に `allowLegacyPat` を明示した既存 REST ルートに限り、従来のメソッド・スコープ・所属の判定に進みます。すべての MCP エンドポイントで 401 とします。 |
| 形式が不正または不明なレコード | 新形式のレコードで宛先が欠落または空の場合や、形式バージョンで必須の制限項目が欠落または空の場合も含め、401 とします。判定に失敗した場合は認証を終了し、旧 PAT や JWT の経路で再判定しません。 |

組み込みアプリは、トークンの利用範囲と利用者の現在の権限の両方で許可される操作だけを認めます。たとえば A・B 両方のプロジェクトに所属する利用者でも、A 限定の PAT で B を参照することはできません。トークンにテナントやプロジェクトの制限がない場合も、アプリが所属を確認します。個々のレコードの閲覧権限はクエリサービスで適用します。

### 利用者の権限よりトークンの範囲を狭める {#token-restrictions}

利用者は自分でトークンを発行し、トークンごとに自分の権限より狭い範囲を指定できます。トークンによって権限が広がることはありません。各リクエストは、トークンの許可範囲、利用者の現在のロールとデータの閲覧権限、ツールの要件のすべてを満たす範囲でだけ許可されます。利用者が権限を失うと、その利用者が発行したトークンも再発行なしに次のリクエストからその権限を失います。

| 制限 | 許可情報の項目 | 適用する箇所 |
| --- | --- | --- |
| テナントとプロジェクト | `tenantCode`, `projectCode` | モジュールが、許可情報と URL のテナント・プロジェクトを照合します。 |
| スコープ | `scopes` | モジュールが、ツールの `requiredScopes` のスコープをすべて要求します。 |
| ツール | `allowedTools` | モジュールが、それ以外のツールを `tools/list` に表示せず、`tools/call` でも拒否します。 |
| データ | `dataScope` | モジュールがキーをツールの `dataScopeKeys` と照合し、クエリサービスがレコードを取得するクエリに条件を追加します。 |

データ範囲のキーと値はアプリが定義します。たとえば `{ categoryIds: ['faq', 'billing'] }` とすると、トークンを2つの記事カテゴリーに限定できます。各ツールは、適用するキーを `dataScopeKeys` で宣言します。トークンのデータ範囲にツールが宣言していないキーが含まれる場合、モジュールはそのツールを `tools/list` に表示せず、呼び出しも HTTP 403 で拒否します。これにより、制限を無視するツールが実行されることはありません。モジュールはデータ範囲をリクエストコンテキストに含めてハンドラーに渡し、クエリサービスはテナント・プロジェクト・公開状態の条件とあわせて DB の条件として適用します。データ範囲外のレコードには、存在しないレコードと同じツールエラーを返します。

その項目でトークンの範囲を狭めないことを表すのは、明示的な null だけです。この場合も利用者の現在の権限は適用されます。現在の形式バージョンで保存された許可情報で、`allowedTools` や `dataScope` が欠落している場合、空の一覧や空のオブジェクトの場合、データ範囲のキーの値が空の一覧の場合、検証器は不正なレコードとして 401 を返します。これらを「制限なし」と扱うと、たとえばクエリビルダーが空の `IN ()` 条件を取り除いたときに、制限が外れてしまいます。発行時にも同じ値は HTTP 400 で拒否します。

項目が欠落している場合の解釈は、許可情報の形式バージョンで決まります。宛先を持つレコードには、既知の形式バージョンを必ず保存します。宛先があり、形式バージョンが欠落しているか未知のレコードは不正として 401 を返し、制限なしとして扱うことはありません。これらの項目ができる前に書かれたレコードは範囲を絞れないため、検証器は両方の項目を null として扱います。確認済みの移行前のレコードと、既知の以前のバージョンの許可情報がこれに当たります。項目の欠落を不正とするのは、`allowedTools` と `dataScope` を定義した形式バージョンの許可情報だけです。そのため既存の REST 用トークンは従来のルートで引き続き使え、範囲の絞り込みの規則は新しい形式で発行したトークンにだけ適用されます。

不正なレコードは、認証情報の誤りではなくサーバー側の不具合です。検証器は 401 を返したうえで、トークンの値ではなくトークン ID と理由を error レベルでログに記録し、アラームを設定した不正な許可情報のメトリクスを増やします。

`allowedTools` のツール名は、トークンの宛先のエンドポイントに登録されたツールを指します。`allowedTools` と複数の宛先を同時に指定した発行要求は HTTP 400 で拒否します。

範囲の絞り込みは MCP エンドポイントにだけ適用されます。REST のガードは `allowedTools` や `dataScope` を読まないため、共通の認証ガードは、どちらかが null でないトークンを REST ルートで 401 とします。REST 用の宛先を含む発行要求で範囲を絞り込もうとした場合は、HTTP 400 で拒否します。

### トークンの発行と OAuth 対応 {#token-issuance}

試験導入では、組み込みアプリの既存の PAT 発行 API と保存先に、[宛先の保存・検証](#pat)と[利用者による発行](#self-service-issuance)のすべての規則を追加します。これらはすべて第1段階の要件で、受け入れ条件 6 で確認します。将来の任意モジュールでは、PAT の発行・有効期限の管理・ローテーション・失効・操作の監査記録を扱います。発行者が付与できる宛先・スコープ・利用範囲は、組み込みアプリが決めます。

#### 利用者自身による発行 {#self-service-issuance}

利用者は自分の MCP 用トークンを発行・一覧表示・失効できます。この自己発行の規則は MCP 用トークンにだけ適用され、REST 用の発行は既存のテナント・プロジェクトの規則のままです。利用者が発行するトークンでは、テナントとプロジェクトを1つずつ必ず指定するため、`tenantCode` と `projectCode` が null になることはありません。発行時には、要求された各値を、その時点で利用者がそのプロジェクトでアクセスできる範囲と照合します。`system_admin` のようなテナントをまたぐロールを持つ場合も、利用者はそのテナントとプロジェクトに所属している必要があります。ツールは利用者が現在使えるもの、データ範囲の値は利用者が現在閲覧できる範囲内のものに限ります。発行 API が黙って範囲を狭めることはしません。発行のルートは、セルフサービス用も管理者用も、`issuanceAppClientIds` に含まれるアプリクライアント（通常はアプリの Web 用のアプリクライアント）での呼び出し元本人のサインインのセッションだけを受け付け、PAT や MCP 用に発行された Cognito のトークンは受け付けません。これにより、範囲を絞ったトークンでより広いトークンを発行することはできません。ほかの REST のルートと同じく、これらのルートは Cognito のトークンをローカルで検証し、Cognito を呼び出さないため、グローバルサインアウトやトークンの取り消しの後も、トークンは期限まではこれらのルートで使えます。そのため、`issuanceAppClientIds` に含まれるアプリクライアントは、ID トークンとアクセストークンの有効期間を Cognito の既定の 1 時間以下に保ち、`IdTokenValidity` か `AccessTokenValidity` がそれより長いクライアントがあればデプロイ時の確認が失敗します。サインアウトしたトークンで期限までなおできることは、後述の障害対応の手順に挙げます。これらのルートは PAT の宛先を宣言せず、`allowLegacyPat` も付けないため、[アクセストークンの共通仕様](#access-token-contract)に従い、共有の認証ガードが発行処理の前に PAT を 401 で拒否します。発行は、要求された宛先についてアプリが登録したツールのクラス・`roleResolver`・`accessPolicy`・`requiredEndpointRoles` に照らして要求を検証します。アプリはこれらを宛先ごとに環境変数を読まない静的な一覧としてエクスポートし、`defineMcpOptions` と発行の関数の両方がその一覧を読み込むため、発行とエンドポイントは同じものを参照します。発行は、その宛先のリゾルバーとポリシーで利用者の現在のロールを評価します。これらの確認は不正な要求が保存されるのを防ぐためのもので、リクエスト時の確認が最終的な判定です。要求する各スコープは、アプリがその宛先について発行者に付与を認めたものでなければなりません。

利用者が現在閲覧できるデータ（閲覧できるカテゴリーなど）は、発行時も各リクエストでも同じ権限情報から取得します。クエリサービスはトークンとは別に、リクエストのたびにその権限を確認します。トークンはその範囲をさらに狭めることしかできません。

| 発行要求 | 応答 |
| --- | --- |
| サインインのセッションではなく PAT や MCP 用のアクセストークンで認証した、または有効な資格情報のないリクエスト | 401 |
| テナントやプロジェクトの指定がない、セルフサービスの発行での null のテナントやプロジェクト、値が不正または空、空の `scopes`、未知のツール名・スコープ・宛先・データ範囲のキー、複数の宛先と `allowedTools` の同時指定、REST 用の宛先での絞り込み、上限を超える有効期限 | 400 |
| 発行の評価中に、ロールのリゾルバーまたは権限の取得元で障害が起きた | 503 |
| 利用者の現在の権限を超えるテナント・プロジェクト・ツール・データ範囲の値、その宛先で発行者が付与できないスコープ、利用者自身では発行できない宛先、または管理者の発行でシステム管理者以外の発行者が要求した null のテナントやプロジェクト | 403 |
| 利用者の有効なトークン数がすでに上限に達している | 409 |
| 利用者が上限に達している状態で、期限切れトークンの後処理に失敗した | 503 |
| トークンの保存先で障害が起きた、または発行のトランザクションが再試行後も取り消された | 503 |

発行は表の行の順に確認を行い、最初に失敗した確認のステータスを返します。たとえば、PAT で認証し、本文が検証に失敗するリクエストには 401 を返します。JSON として不正な本文は認証より前に core の本文パーサーが 400 で拒否するため、この順序は解析できる本文にだけ適用されます。409 と後処理の 503 は一緒に判定します。カウンターが上限に達している場合、発行はまず後処理を行い、後処理に失敗した場合は 409 ではなく 503 を返します。

- アプリは、利用者が発行するトークンに制限を設定します。たとえば、有効期限の上限、1人あたりの有効なトークン数の上限、利用者が要求できる宛先です。管理者向けエンドポイントの宛先は利用者自身では発行できません。管理者が自身のサインインのセッションで既存の発行 API から発行し、アプリはその管理者がその宛先・テナント・プロジェクトを付与できるかを確認します。付与できない場合は 403 を返します。このルートで `tenantCode` や `projectCode` に null を要求できるのはシステム管理者だけで、ほかの発行者には 403 を返します。値の指定がない場合は常に 400 とし、セルフサービスの発行では、システム管理者を含むすべての呼び出し元の null を 400 で拒否します。管理者が発行したトークンは常に管理者自身の利用者 ID に紐づき、ほかの利用者には紐づきません。管理者は、指定するテナントとプロジェクトに所属している必要があります。管理者が発行したトークンにも自己発行のトークンと同じ最大の有効期間を適用し、管理者ごとの有効なトークン数の上限を適用します。管理者が発行したトークンは管理者自身のカウンターに対して `counted` を設定し、失効と後処理は、自己発行のトークンと同じく、1つのトランザクションでそれを解除してそのカウンターを減らします。そのため、管理者のセッションが漏えいしても、期間の長いトークンを無制限に作ることはできません。
- 同時に要求されても上限を超えないよう、有効なトークン数の確認と新しいトークンの保存は1回の条件付き書き込みで行います。たとえば DynamoDB の `TransactWriteItems` で、トークンのレコードを書き込むと同時に、利用者ごとのカウンターの項目がまだないか、その値が上限未満であることを条件にカウンターを増やします。条件はたとえば `attribute_not_exists(#count) OR #count < :limit` とし、最初の発行ではカウンターを 0 から始めます。各トークンのレコードには `counted` フラグを持たせます。失効時と、期限切れのトークンの定期的な後処理では、このフラグがまだ立っていることを条件にフラグを外すのと同じトランザクションでだけカウンターを減らすため、同じトークンを二重に差し引くことはありません。後処理が実行されるまでは、期限切れのトークンも上限の計算に含まれます。カウンターが上限に達している場合、発行 API はまずその利用者の期限切れのトークンに同じ後処理を適用し、1回だけ再試行します。これにより、すでに期限が切れたトークンのせいで発行を断られることはありません。有効期限が発行 API の現在時刻より前のトークンを期限切れとみなします。定期処理が先にトークンのフラグを解除していると、条件が成り立たずにトランザクションが取り消されます。その場合、発行 API はそのトークンを強整合読み込みで読み直し、フラグがすでに解除されていれば後処理は済んだものとして扱います。取り消されたトランザクションの再試行は2回までとします。再試行後もカウンターの条件以外の理由で取り消された場合や、スロットリングなどでトークンの保存先が失敗した場合、発行は 503 を返し、利用者 ID と取り消しの理由を error レベルでログに記録し（トークンの値は記録しません）、発行の失敗のメトリクスを増やします。409 を返すのは、後処理の後もカウンターの条件が成り立たない場合だけです。各発行の試行では、トークン ID と値を一度だけ生成し、トランザクションのすべての試行をトークン ID から作った同じ `ClientRequestToken` で送るため、時間切れや応答の消失の後に再試行しても、2つ目のトークンが書き込まれることはありません。再試行後も結果が分からない場合、発行 API はトークンのレコードを強整合読み込みで読み、レコードがあればトークンを返し、なければ 503 を返します。応答が利用者に届く前に失われたトークンは利用者のトークン一覧に表示されるため、利用者はそれを失効して枠を空けられます。この後処理に失敗した場合、発行は 409 ではなく HTTP 503 を返し、失敗を error レベルでログに記録して後処理の失敗のメトリクスを増やします。後処理は処理したトークン数と失敗をメトリクスとして出力し、失敗した場合や24時間成功していない場合にアラームを上げます。このアラームはデータの欠損を閾値超過として扱うため、ルールの無効化や呼び出しの拒否などで後処理がまったく動かない場合にも上がります。ルールのターゲットには、EventBridge が配信できないイベント用のデッドレターキューを設定します。関数の中での失敗はこのキューに届かないため、後処理の関数の非同期呼び出しの設定にも失敗時の送信先を設定し、いずれかにメッセージが入った場合と、関数の Lambda の `Errors` のメトリクスでアラームを上げます。
- トークンの値は発行時に一度だけ表示します。トークン一覧にはトークン ID・名前・宛先・制限・作成日時・有効期限・最終利用日時を表示し、トークンの値は表示しません。
- 利用者が一覧表示・失効できるのは自分のトークンだけです。ほかの利用者のトークンを指定した要求には 404 を返します。グローバルサインアウトでは PAT は失効せず、期限前の Cognito のトークンもこれらのルートでは止まりません。アカウントが侵害された場合の障害対応の手順では、`AdminDisableUser` で利用者を無効にし、`AdminUserGlobalSignOut` でサインアウトさせて、マネージドログインのセッションの Cookie からのものを含め、新しいサインインが成功しないようにします。続いて、MCP のエンドポイントがリクエストごとに確認するアプリの権限ストアから利用者の所属を外し、すべてのテナントのトークンと `tenantCode` が null のトークンを一覧・失効できるシステム管理者が、管理者用の一覧のルートで利用者のトークンを一覧して、それぞれを失効します。利用者の REST 用の PAT は失効されるまで自身のルートで使えるため、一覧と失効はサインアウトの直後に行います。この手順でアカウントを完全に封じ込めることはできません。サインアウトした利用者の Cognito のトークンは、期限までは、利用者自身のトークンの一覧と失効（秘密の値は表示されません）をなお行えるほか、利用者に残っているロールで認められるトークン（REST 用のトークンや、システム管理者であれば `tenantCode` が null のトークンなど）をなお発行できます。そのためシステム管理者は、発行用のアプリクライアントに設定したトークンの有効期間がサインアウトから過ぎた後に、利用者のトークンをもう一度一覧し、そのとき現れたトークンを失効します。有効期間を短くする前に発行されたトークンにも備えるため、Cognito が認める ID トークンとアクセストークンの最長の有効期間である1日がサインアウトから過ぎた後にも、もう一度一覧して失効します。また、Cognito のトークンの期限が切れる前に認証を通過し、最後の一覧より後に確定した発行は、この手順では捕まえられません。サインアウトしたトークンでの発行を止める方法と、侵害されたのが管理者のアカウントだった場合の復旧方法は、実装の設計で詰める未解決事項です。候補には、利用者ごとの失効時刻を持ち、発行時にトークンの署名済みの `iat` と比べる方法や、システム管理者向けの緊急用の手順があります。
- 管理者は、自分が管理するテナント向けに発行されたトークンを一覧表示・失効できます。`tenantCode` が null のトークン（テナントを限定しない管理用や REST 用のトークンなど）を一覧表示・失効できるのはシステム管理者だけです。管理者用の一覧のルートは、利用者 ID と、省略できる作成日時の下限を受け取り、利用者自身の一覧と同じ項目を返し、秘密の値は返しません。呼び出し元が管理するその利用者のトークンがない場合は、継続カーソルのない空の一覧を返します。このルートは、呼び出し元が管理する利用者のトークンだけをページに分け、継続カーソルもその結果だけから作ります。そのため、続きのカーソルがあるのにページが空になることはなく、ほかのテナントのトークンだけを持つ利用者への応答は、トークンを持たない利用者への応答と同じになります。ルートが読み取るのは、確定した発行と失効をすべて反映しているデータで、結果整合性のインデックスは使いません。そのため、障害対応の手順での一覧が、直前に発行されたトークンを見落とすことはありません。このデータは、`tenantCode` が null のトークンや、この設計より前に発行された REST 用の PAT を含め、期限切れのトークンの後処理がまだ消していない利用者のトークンをすべて含みます。失効したトークンや期限切れのトークンは、失効が確定した時点や期限が過ぎた時点から、その状態を付けて示します。トークンのストアがこのデータをどう用意するかは、実装の設計で決めます。一覧はカーソルのない応答で終わり、障害対応の手順はその最後のページまでカーソルをたどります。管理者用の一覧のルートは、発行・一覧・失効のルートと同じ種類に属し、`issuanceAppClientIds` に含まれるアプリクライアントでの呼び出し元本人のサインインのセッションだけを受け付け、PAT は 401 で拒否します。侵害された管理者のサインアウトしたトークンは、期限までは、その管理者が管理するテナントのトークンの一覧と失効をなお行えますが、監査ログがそれぞれの操作を記録します。利用者自身が発行した MCP 用トークンは利用者のカウンターに、管理者が発行したトークンは管理者のカウンターに数えるため、管理者が発行したトークンを失効すると管理者のカウンターだけが減り、利用者のセルフサービスのカウンターは変わりません。利用者がテナントやプロジェクトから外れた場合は、トークンが失効される前でも、次のリクエストから権限の確認で拒否されます。
- 発行、失効、利用者または管理者による一覧は、ルートが拒否した試行を含め、操作した利用者の ID、トークンの持ち主の ID、トークン ID（ある場合）、許可範囲、有効期限、結果とともに監査ログに記録します。トークンの値は記録しません。ルートが動く前に共有の認証ガードが拒否した試行には認証済みの利用者がいないため、API Gateway のアクセスログと認証失敗の件数にだけ残ります。

将来 OAuth に対応する場合は、既存の認可サーバーがアクセストークンを発行します。MCP エンドポイントはリソースサーバーとして保護リソースのメタデータを公開し、自身を宛先として発行されたアクセストークンを受け付けます。社内向けの PAT による試験導入は、このフローに先行できます。 [MCP の認可仕様](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)

#### Cognito で MCP をアクセストークンの宛先に指定する {#cognito-mcp-audience}

Cognito 連携では、MCP クライアントが OAuth の認可要求とトークン要求の両方で、同じ正規リソース URI を `resource` に指定します。MCP の保護リソースメタデータとトークンの宛先にも、同じ URI を使います。RFC 9728 では、メタデータの `resource` はクライアントが接続する URL と一致しなければならないため、リソース URI は接続先の URL そのものとします。エンドポイントのスキームとホストを持つ `audience` オプションの後に、テナントとプロジェクトのコードを含むリクエストの正規の MCP のパスを続けたもので、たとえば `https://mcp.example.com/api/T1/projects/P1/mcp` です。そのため Cognito のアクセストークンは、1つのテナントとプロジェクトに紐づきます。統合先に渡すパスにカスタムドメインの API マッピングのベースパスが残るかどうかは、API の種類や、ルートが `{proxy+}` のリソースを使うかどうかなどのリソースの定義によって変わるため、`McpCognitoPrincipalProvider` を使う場合、カスタムドメインは MCP の API を空のベースパスでマッピングし、ベースパス付きのマッピングではデプロイ時の確認が失敗します。`McpCognitoPrincipalProvider` を使う場合、ラッパーはルートの定義どおりのパス（固定のセグメントは定義どおりの大文字小文字、末尾のスラッシュなし）だけを受け付け、NestJS がルーティングするそれ以外の表記は 404 にするため、クライアントが接続する URL は常にリソース URI と一致します。この設計では、エンドポイントごとに Cognito のリソースサーバーを1つ置き、その識別子を `audience` オプションとします。そのためスコープの接頭辞はこの識別子で、`aud` はリソース URI です。プロジェクトの数に応じて増えるため、プロジェクトごとのリソースサーバーは作りません。リソースサーバーの識別子にパスを続けた `resource` を Cognito が受け付け、それを `aud` に入れるかどうかは、後述の受け入れテストで確認します。受け付けない場合、第1段階では標準の MCP クライアントへの Cognito の直接対応は提供せず、そうしたクライアントは PAT を使います。`McpCognitoPrincipalProvider` を使う場合、MCP の API は、MCP のルートの保護リソースメタデータのパス（`/.well-known/oauth-protected-resource` の後に MCP のパスを続けたもの）への `GET` も同じ関数に転送します。ラッパーは入口とオリジン用ヘッダーの確認の後、認証なしで、メタデータのパスが示す MCP のパスのリソース URI と、認可サーバーとしての Cognito の発行者を返します。モジュールが返す 401 には、すべて `WWW-Authenticate: Bearer resource_metadata="<metadata URL>"`（`<metadata URL>` はメタデータの URL）を付けます。`allowedOrigins` に含まれる Origin に対しては、メタデータの応答と 401 に `Access-Control-Allow-Origin` を付け、401 には `Access-Control-Expose-Headers: WWW-Authenticate` も付けるため、ブラウザーのクライアントもそれらを読めます。PAT のプロバイダーだけの場合、このパスは 404 を返し、401 に `resource_metadata` は付けません。REST API は、Lambda の統合が返す `WWW-Authenticate` ヘッダーの名前を `X-Amzn-Remapped-WWW-Authenticate` に付け替えます。また、CloudFront Functions は、ステータスが 400 以上のビューワーレスポンスでは動きません。そのため `cloudfront` の公開経路では、MCP のパスとそのメタデータのパスのキャッシュビヘイビアに Lambda@Edge のオリジンレスポンスの関数を置き、CloudFront が応答を返す前に、そのヘッダーの名前を `WWW-Authenticate` に戻します。この関数はほかのヘッダーを変えず、関数の失敗は 502 になるため、ディストリビューションの `5xxErrorRate` のメトリクスにアラームを設定します。非公開の REST API にはこの段階がないため、モジュールは `McpCognitoPrincipalProvider` と `private-rest-api` の公開経路の組み合わせでは起動せず、管理用のエンドポイントは PAT を使います。メタデータの `scopes_supported` には、そのエンドポイントのツールが使うスコープをリソースサーバーの接頭辞付きで載せ、Cognito のプロバイダーが返す 401 には、`https://mcp.example.com/read` のような基本操作に必要なスコープを `scope` パラメーターとしても付けるため、標準のクライアントはそれだけを要求します。要求にスコープがない場合、Cognito はアプリクライアントに許可したすべてのスコープを付けるため、MCP の各アプリクライアントにはそのエンドポイントのスコープだけを許可します。呼び出し元がツールのメンバーシップ・ロール・認可ポリシーの確認を通過し、トークンにツールの `requiredScopes` のスコープがないことだけで拒否される場合、Cognito のプロバイダーでの `tools/call` は、同じ `-32602` 付きの 403 に加えて `WWW-Authenticate: Bearer error="insufficient_scope", scope="<required scopes>", resource_metadata="<metadata URL>"` を返し、`Access-Control-Expose-Headers` でブラウザーにも公開するため、クライアントは不足しているスコープを要求できます。呼び出し元はスコープ以外ではそのツールを使えるため、権限のない呼び出し元に何かを明かすことはありません。たとえば、`audience` には、一般用には `https://mcp.example.com`、管理用には `https://admin-mcp.example.com` を設定します。各エンドポイントで署名・発行者・有効期限・`token_use=access` を検証し、署名済みの `aud` がリクエストのリソース URI と完全一致し、`client_id` が `cognito.allowedAppClientIds` に含まれることを確認します。これらの確認は、モジュールの `McpCognitoPrincipalProvider` が `cognito` オプションの発行者とアプリクライアント ID を使って行います。`cognito` オプションなしでこのプロバイダーを指定した場合や、`cognito` オプションの発行者が空白の場合、`allowedAppClientIds` が空、または空の値や文字列以外の値を含む場合は起動に失敗するため、クライアントの確認が省略されることはありません。宛先が一致した後も、モジュールが利用者の現在の権限を確認します。REST ルートでは、共有の認証ガードは、ガード自身の `restAppClientIds` 設定に含まれるアプリクライアントに発行された Cognito トークン（アクセストークンは `client_id`、ID トークンは `aud` で判定）だけを受け付けます。発行・一覧・失効のルートでは、[個人アクセストークンによる認証](#pat)で説明するとおり、`issuanceAppClientIds` に含まれるアプリクライアントの Cognito のトークンだけを受け付けます。この一覧は通常 Web 用のアプリクライアントだけで、空でない `restAppClientIds` の部分集合でなければなりません。`aud` を持つアクセストークン（別のリソースに紐づいたものなど）は、`aud` がガードの `restAudiences`（既定は空）に含まれる場合だけ受け付けます。この確認を除けば判定はこれらの許可リストだけで行い、それ以外の Cognito トークンはすべて 401 で拒否するため、MCP 用のトークンで REST ルートを呼び出すことも、PAT を発行することもできません。どちらかの一覧がない、または空の場合はガードが起動しないため、MCP モジュールを読み込まないアプリでもこの規則が成り立ちます。MCP 用のアプリクライアントは、アプリの Web 用のアプリクライアントとは別に設定します。`restAppClientIds` が同じアプリの MCP モジュールの `cognito.allowedAppClientIds` と ID を共有する場合もガードは起動せず、別にデプロイした MCP の関数についてはインフラのコードで同じことを確認します。 [Cognito の resource パラメーター](https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html)

Cognito のアクセストークンは、カスタムスコープを `<resource server identifier>/<scope>`（リソースサーバーの識別子とスコープ）の形式（例: `https://mcp.example.com/read`）で持ちます。プロバイダーは、識別子がリソース URI ではなく `audience` オプションと一致するスコープだけを残し、識別子とスラッシュを除いた残り（`read` など）を `scopes` に渡します。ほかのリソースサーバーのスコープや `openid` などの OpenID のスコープは除外します。Cognito のアクセストークンには範囲の絞り込みがないため、プロバイダーは `allowedTools` と `dataScope` を null にします。 [Cognito のリソースサーバーとスコープ](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-define-resource-servers.html)

MCP の API はどちらも REST API で、MCP のルートには API Gateway のオーソライザーを設定しないため、`aud` を確認するのはモジュールの検証器だけです。検証器は `aud` の欠落・不一致を 401 とします。有効なアプリクライアント ID や ID トークンだけでは MCP の認証を通過できません。

AWS は認可エンドポイントでのリソース指定を文書化しています。トークンエンドポイントの要求パラメーター一覧に `resource` の記載はありません。標準 MCP クライアントとの直接接続は、後述の受け入れ試験で確認します。 [Cognito のトークンエンドポイント](https://docs.aws.amazon.com/cognito/latest/developerguide/token-endpoint.html)

## モジュールの登録 {#registration}

提案する `@mbc-cqrs-serverless/mcp` は、稼働中の NestJS アプリに Streamable HTTP エンドポイントを追加します。アプリは動的モジュールをインポートし、公開するツールを明示して有効化します。

この例では、ナレッジベースを持つアプリケーションが MCP のオプションを1か所で定義し、そのオプションでルートモジュールに MCP モジュールを登録し、同じオブジェクトで Lambda のハンドラーをラップします。NestJS は `KnowledgeModule` がエクスポートするサービスを使ってツールの依存関係を解決します。

```typescript
// mcp-options.ts
import { defineMcpOptions, type McpModuleOptions } from '@mbc-cqrs-serverless/mcp'
import { isLocal, requiredEnv } from './config' // requiredEnv returns the variable or throws if it is unset or empty (requiredEnv は環境変数の値を返す。未設定または空なら例外を送出)
import { KnowledgeModule } from './knowledge/knowledge.module'
import { knowledgeUserAudience } from './knowledge/mcp-audience' // Static list of tools, resolver and endpoint roles, also used by issuance (ツール・リゾルバー・エンドポイントのロールの静的な一覧。発行でも使う)
import { KnowledgePatPrincipalProvider } from './knowledge/mcp-auth'

export const mcpOptions = defineMcpOptions((): McpModuleOptions => ({
  path: 'api/:tenantCode/projects/:projectCode/mcp',
  allowedOrigins: ['https://support.example.com'],
  imports: [KnowledgeModule],
  ...knowledgeUserAudience, // tools, roleResolver and requiredEndpointRoles: null (tools・roleResolver・requiredEndpointRoles: null)
  audience: 'https://mcp.example.com',
  allowedApiIds: [requiredEnv('MCP_API_ID')], // The dedicated MCP API only. An unset value is a configuration error. (MCP 専用 API のみ。未設定なら設定の誤りとして扱う)
  exposure: isLocal() // No CloudFront in local development (ローカル開発では CloudFront を使わない)
    ? { type: 'local' }
    : {
        type: 'cloudfront',
        originHeader: {
          name: 'X-Origin-Verify',
          secretArn: requiredEnv('MCP_ORIGIN_SECRET_ARN'),
          versionIds: requiredEnv('MCP_ORIGIN_SECRET_VERSIONS').split(','), // Fixed at deployment (デプロイ時に固定)
        },
      },
  principalProvider: KnowledgePatPrincipalProvider,
}))

// app.module.ts
import { Module } from '@nestjs/common'
import { McpModule } from '@mbc-cqrs-serverless/mcp'
import { mcpOptions } from './mcp-options'

@Module({ imports: [McpModule.register(mcpOptions)] })
export class AppModule {}

// main.ts
import { createHandler } from '@mbc-cqrs-serverless/core'
import { createMcpHandler } from '@mbc-cqrs-serverless/mcp'
import { AppModule } from './app.module'
import { mcpOptions } from './mcp-options'

// The wrapper and the module receive the same options object (ラッパーとモジュールは同じオプションのオブジェクトを受け取る)
export const handler = createMcpHandler(
  mcpOptions,
  createHandler({ rootModule: AppModule }),
)
```

### インターフェース（仮） {#interfaces}

ツール、ロールのリゾルバー、任意の認可ポリシーは次のインターフェースを実装します。名前と項目は仮のものです。

```typescript
import type { ModuleMetadata, Type } from '@nestjs/common'
import type { AccessTokenPrincipal, AccessTokenPrincipalProvider } from './access-token' // Declared in the access-token contract above (前述のアクセストークンの共通仕様で定義し、@mbc-cqrs-serverless/mcp からエクスポート)

export type JsonSchema = Readonly<Record<string, unknown>> // A JSON Schema object (JSON Schema のオブジェクト)

export interface McpModuleOptions {
  path: string
  allowedOrigins: readonly string[]
  allowedApiIds: readonly string[] // API Gateway API IDs allowed to reach the endpoint (エンドポイントへの到達を許可する API Gateway の API ID)
  exposure: McpExposure // How requests reach the endpoint. Checked by the wrapper. (リクエストがエンドポイントに届く経路。ラッパーが確認する)
  toolTimeoutMs?: number // Default 20000. An integer from 1000 to 22000. Deadline for the whole request, measured from its arrival. (既定値 20000。1000〜22000 の整数。API Gateway がリクエストを受け取った時点から数えた、リクエスト全体の期限)
  imports?: ModuleMetadata['imports']
  tools: readonly Type<McpToolDefinition>[] // Tool classes, resolved as providers (プロバイダーとして解決されるツールのクラス)
  audience: string
  principalProvider: Type<AccessTokenPrincipalProvider>
  cognito?: { issuer: string; allowedAppClientIds: readonly string[] } // Required with McpCognitoPrincipalProvider (McpCognitoPrincipalProvider を使う場合は必須)
  roleResolver: Type<McpRoleResolver> // Always used for membership and roles (所属とロールの確認に常に使用)
  accessPolicy?: Type<McpAccessPolicy> // Optional extra checks that can only deny (拒否だけができる任意の追加確認)
  requiredEndpointRoles: readonly string[] | null // Required. Roles needed to use the endpoint, or null for any project member. Direct system_admin also satisfies it. (必須。エンドポイントを使うのに必要なロール。null ならプロジェクトの全メンバー。直接付与された system_admin も満たす)
}

export type McpExposure =
  | {
      type: 'cloudfront' // Public Regional REST API behind CloudFront and AWS WAF (CloudFront と AWS WAF の背後にある公開のリージョン REST API)
      originHeader: { name: string; secretArn: string; versionIds: readonly string[] } // One or two version IDs. Startup checks their count and format. (1つまたは2つのバージョン ID。起動時に件数と形式を確認)
    }
  | { type: 'private-rest-api'; allowedVpceIds: readonly string[] } // Private REST API reached through a VPC endpoint (VPC エンドポイント経由で到達する非公開の REST API)
  | { type: 'local' } // Local development only (ローカル開発専用)

// Built by the module. Handlers and policies receive it read-only. (モジュールが作成し、ハンドラーとポリシーには読み取り専用で渡す)
export interface McpRequestContext {
  readonly requestId: string
  readonly tenantCode: string // Taken from the URL (URL から取得)
  readonly projectCode: string // Taken from the URL (URL から取得)
  readonly principal: AccessTokenPrincipal // Verified caller, including dataScope (dataScope を含む検証済みの利用者)
  readonly roles: readonly string[] // Current roles resolved for this request, direct and from groups (このリクエストで取得した現在のロール。直接付与とグループ由来の両方)
  readonly directRoles: readonly string[] // Roles granted to the user directly, without groups (グループを経由せず、利用者に直接付与されたロール)
  readonly signal: AbortSignal // Aborted when the request deadline passes (リクエストの期限を過ぎると中断される)
}

export interface McpAccessPolicy {
  // Runs after the module’s checks pass. Return false to deny with 403. (モジュールの確認を通過した後に実行。false を返すと 403 で拒否)
  canAccess(method: string, context: McpRequestContext): Promise<boolean>
  canUseTool(tool: McpToolDescriptor, context: McpRequestContext): Promise<boolean>
}

export type McpMembership =
  | { member: false }
  | { member: true; directRoles: readonly string[]; groupRoles: readonly string[] }

export interface McpRoleResolver {
  // Return the caller’s current membership and roles. Throw on a backend failure. (利用者の現在の所属とロールを返す。取得先の障害時は例外を送出)
  resolveMembership(
    principal: AccessTokenPrincipal,
    tenantCode: string,
    projectCode: string,
  ): Promise<McpMembership>
}

export interface McpToolDefinition<I = unknown, O = unknown> {
  name: string // Unique within the endpoint (エンドポイント内で一意)
  description: string
  inputSchema: JsonSchema
  outputSchema: JsonSchema
  operation: 'read' // Only read tools are accepted in the first phase (第1段階では読み取りツールのみ)
  requiredScopes: readonly string[] // The credential must grant every scope (トークンがすべてのスコープを持つこと)
  requiredRoles: readonly string[] // The caller must currently hold one of these roles. Empty means any member. (利用者が現在いずれかのロールを持つこと。空の場合は所属メンバー全員)
  dataScopeKeys: readonly string[] // Data scope keys the tool applies. Empty means it accepts no data scope. (ツールが適用するデータ範囲のキー。空の場合はデータ範囲を受け付けない)
  handle(input: I, context: McpRequestContext): Promise<McpToolResult<O>>
}

export type McpToolResult<O> =
  | { ok: true; value: O }
  | { ok: false; error: 'not_found' } // Missing or out of scope. The module returns one fixed message. (存在しない、または範囲外。モジュールは決まった1つのメッセージを返す)
  | { ok: false; error: 'invalid_input'; message: string } // The handler’s own text, never record data (ハンドラー自身の文言。レコードのデータは含めない)

type DeepReadonly<T> = T extends readonly (infer U)[]
  ? readonly DeepReadonly<U>[]
  : T extends object
    ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
    : T

// Deep-frozen copy of a tool's metadata, made at startup (起動時に作る、ツールのメタデータの深く凍結したコピー)
export type McpToolDescriptor = DeepReadonly<Omit<McpToolDefinition, 'handle'>>
```

モジュールは起動時に次の設定を拒否します。呼び出せるのは登録済みのハンドラーだけです。

- ツール名の重複、`read` 以外の操作区分、空の `requiredScopes`。
- `roleResolver` の未指定、空または空白だけの `audience`。
- `:tenantCode` と `:projectCode` の両方を含まない `path`。リクエストコンテキストはこれらを URL から取得するためです。
- 空、または空文字や文字列以外の値を含む `allowedApiIds`。
- `requiredEndpointRoles` の未指定、または空、空文字や文字列以外の値を含む一覧。プロジェクトの全メンバーに許可するのは、明示した null だけです。
- `*` やワイルドカードを含む、または `https` ではない `allowedOrigins` の値。`http` のオリジンは `local` の公開経路でだけ受け付けます。空の一覧は許可され、CLI など Origin のないリクエストだけを受け付けます。
- `exposure` の未指定または未知の種類、オリジン用ヘッダーがない、ヘッダー名が空、`secretArn` が Secrets Manager の ARN ではない、または空でない `versionIds` が1つか2つではない `cloudfront`、`allowedVpceIds` が空、または空文字や文字列以外の値を含む `private-rest-api`、`AWS_LAMBDA_RUNTIME_API` 環境変数が設定されている場合の `local`。この環境変数は、デプロイされたすべての関数で Lambda のランタイムが設定します。
- 1000〜22000 の整数ではない `toolTimeoutMs`。NaN・0・負の値も含みます。
- いずれかのプロパティに `x-mcp-header` を宣言した `inputSchema` を持つツール。そのプロパティがあるとクライアントは `Mcp-Param-*` ヘッダーを送りますが、固定の CORS のヘッダー一覧はこれを許可せず、モジュールも検証しないため、第1段階の対象外とします。
- `cognito` オプションのない `McpCognitoPrincipalProvider`、または `issuer` が空白か、`allowedAppClientIds` が空、または空の値や文字列以外の値を含む `cognito` オプション。

`cloudfront` の公開経路では、秘密の値のバージョンを読み込めない場合や、値が空または32文字未満の場合、そのバージョンは受け付けず、指定したバージョンを1つも利用できない場合は [AWS WAF](#aws-waf) に記載のとおり MCP エンドポイントは利用できなくなりますが、アプリ自体は停止しません。

モジュールは起動時に、各ツールの名前・説明・スキーマ・操作区分・`requiredScopes`・`requiredRoles`・`dataScopeKeys` を、深く凍結した `McpToolDescriptor` にコピーします。アクセスの確認とポリシーはこの記述子だけを使うため、ポリシーやほかのコードが後から変更することはできません。注入したサービスを持つツールのインスタンス自体は凍結せず、`handle` の呼び出しにだけ使います。

### アクセスの確認 {#default-access-policy}

必須の確認はすべてモジュール自身が行います。任意の認可ポリシーは確認を追加できますが、外したり緩めたりすることはできません。

1. モジュールはトークンのテナント・プロジェクトの制限を URL と照合し、一致しない場合は 403 を返します。
2. モジュールは `McpRoleResolver` から、そのテナント・プロジェクトでの利用者の所属と現在のロールを取得します。所属していない利用者には 403 を返します。障害と権限不足を区別できるよう、取得に失敗した場合は 403 ではなく 503 を返します。`requiredEndpointRoles` が null でない場合、利用者がそのいずれかのロール、または直接付与された `system_admin` を現在持っていなければ、エンドポイント自体を利用できず、`tools/list` も `tools/call` も `-31001` 付きの 403 になります。すべてのエンドポイントでこれを必ず指定するため、管理者向けエンドポイントで指定し忘れることはありません。null を指定するのは、プロジェクトの全メンバー向けのエンドポイントだけです。
3. モジュールは、次の条件をすべて満たすツールだけを許可します。トークンの `allowedTools` が null またはそのツール名を含むこと、トークンが `requiredScopes` のスコープをすべて持つこと、トークンのデータ範囲のキーがすべてツールの `dataScopeKeys` に含まれること、`requiredRoles` が空であるか、利用者がそのいずれかのロールを持つことです。後述のとおり、直接付与されたロールに `system_admin` を含む利用者は `requiredRoles` を満たします。
4. `accessPolicy` を設定した場合、モジュールはその後、リクエストについて `canAccess` を、手順 3 を通過した各ツールについて `canUseTool` を呼び出します。`canAccess` が false を返した場合は、リクエストを 403 と JSON-RPC エラー `-31001` で拒否します。`canUseTool` が false を返した場合は、`tools/list` からそのツールを除き、そのツールへの `tools/call` を、利用できないほかのツールと同じく 403 と `-32602` で拒否します。モジュールがすでに拒否したリクエストやツールについてはポリシーを呼び出さないため、ポリシーで許可を広げることはできません。ポリシーが例外を送出した場合は障害として扱い、HTTP 500 を返してエラーをログに記録します。ツールを黙って一覧から除くことはしません。Cognito のプロバイダーでは、`tools/call` に限り、手順 3 が `requiredScopes` のスコープの不足だけを理由に拒否したツールについても、モジュールは `canUseTool` を呼び出します。ポリシーがそのツールを許可する場合、403 には [MCP 用の Cognito のリソースのバインド](#cognito-mcp-audience)に記載の `insufficient_scope` のチャレンジを付け、許可しない場合は付けません。どちらの場合も呼び出しは拒否されるため、ポリシーで許可を広げることはできません。

モジュールは URL・検証済みの利用者情報・リゾルバーの結果から `McpRequestContext` を作成し、ポリシーとハンドラーに渡します。コンテキストのオブジェクトと、その中のすべてのデータ項目のコピーは深く凍結（deep freeze）します。唯一の例外は `signal` で、これはモジュールが外部に公開しないコントローラーの、実際に動作する `AbortSignal` です。凍結すると `abort()` が例外を送出するため凍結しませんが、凍結したコンテキストによって差し替えは防がれます。型は読み取り専用で、凍結したオブジェクトは実行時の変更も拒否します。ハンドラーとクエリサービスが使うテナント・プロジェクト・利用者情報・ロール・データ範囲を、ポリシーが変更することはできません。

リゾルバーは、リクエストのたびにアプリの権限情報から利用者 ID で所属とロールを取得します。Cognito のアクセストークンの `custom:roles`・`custom:groups`・`cognito:groups` のクレームなど、トークンに含まれるロールやグループは使いません。これらはトークンの有効期限まで発行時の値のままだからです。PAT にはそもそもこうしたクレームがありません。リゾルバーは、利用者に直接付与されたロールとグループ由来のロールを分けて返します。利用者のグループ ID も同じ権限情報から取得し、そのグループ ID と空のクレームを渡して同じ[グループロールのリゾルバー](/docs/authentication#group-based-roles)でロールに対応付けるため、そのリゾルバーはトークンのクレームに依存してはいけません。ロール名は REST ルートの `@Roles` と同じものを使います。これにより、外したロールは PAT でも Cognito のトークンでも次のリクエストから反映されます。

MCP エンドポイントでは、`CROSS_TENANT_ROLES` によるテナントをまたぐアクセスを認めません。`system_admin` を持つ利用者も、URL のテナントとプロジェクトに所属している必要があります。MCP エンドポイントでは、[`system_admin` のバイパス](/docs/authentication#system-admin-bypass)は、リゾルバーが返した直接付与のロールに含まれる `system_admin` にだけ適用されます。REST ルートの `RolesGuard` が直接付与のロールにだけ適用するのと同じです。`custom:roles` のクレームや、グループ由来の `system_admin` には適用せず、グループ由来の `system_admin` は `requiredRoles` に `system_admin` を挙げたツールの条件を満たすだけです。`system_admin` を含め、`requiredEndpointRoles` に明示したロールは、ほかの列挙したロールと同じく直接付与でもグループ由来でも満たされます。そのため、グループ経由でだけ `system_admin` を持つメンバーは、それを列挙したエンドポイントを通過し、`requiredRoles` が空のツールは使えますが、ほかのロールを列挙したツールは使えません。バイパスは `requiredRoles` と `requiredEndpointRoles` の判定にだけ適用され、所属の確認や、トークンの宛先・スコープ・ツールの一覧・データ範囲の制限を回避することはできません。

## リクエストの処理 {#request-handling}

モジュールは MCP エンドポイントへの各リクエストを次の順に処理します。段階 1 は、NestJS より前にラッパーが行います。段階 1〜6 で拒否または障害が起きた場合は、ツールを実行する前にリクエストを終了します。拒否した場合のステータスは各段階に記載します。段階 1〜6 を含め、どの段階の障害も一覧の後に記載する規則に従います。途中の段階で終了したリクエストを含め、すべてのリクエストについて、ラッパーまたはモジュールが[監査ログ](#operations)を記録します。

アプリが[例](#first-integration)のようにグローバルなミドルウェアで PAT を検証する場合、その検証は NestJS の中で段階 2〜4 より前に行われます。ミドルウェアは自身ではリクエストを終了しません。検証の結果か照会の失敗をリクエストに保存し、モジュールが段階 5 でそれを読むため、検証器の障害はほかの障害と同じく、`-31003` 付きの 503、例外のメッセージを含まないエラーログ、障害数のメトリクスの増加になります。そのため、core の bootstrap がグローバルに登録し、受け取った例外をログに記録する `DynamoDBExceptionFilter` に、MCP へのリクエストのトークン照会のエラーが届くことはありません。REST ルートでは、共有の認証ガードが同じように保存された失敗を読みます。ミドルウェアは、ラッパーが呼び出しごとのストアに置いた期限のシグナルを使って照会を行うため、遅い照会は期限で中断され、リクエストは 504 になります。ラッパーも期限に内側のハンドラーを待つのをやめて自ら 504 を返すため、シグナルを無視する段階があっても、API Gateway のタイムアウトまで応答が止まることはありません。ミドルウェアはステップ2〜4より前に動くため、モジュールがそれらのステップで拒否したリクエストや、グローバルなガードが 404 で拒否したリクエストでは、トークンの照会がすでに行われています。照会が行われないのは、ラッパーが拒否したリクエストだけです。ステップの順序が定めるのは、リクエストが受け取るステータスであり、副作用の順序ではありません。

1. **入口**: この段階はラッパーがイベントそのものに対して行います。`requestContext.apiId` があり、かつ `allowedApiIds` に含まれる場合を除き、HTTP 404 を返します。これにより、既存 REST の API から包括ルート経由でエンドポイントに届くことを防ぎます。次に公開経路を確認します。`cloudfront` では、利用できるオリジン用の秘密の値のバージョンがない間は、[AWS WAF](#aws-waf) に記載のとおり、値の待機がリクエストの期限に達した場合も含めて 503 を返します。それ以外の場合は、オリジン用ヘッダーがそれらの値のいずれかで付いていないリクエストに 404 を返します。比較は一定時間で行います。`private-rest-api` では、REST API のプロキシ統合のイベントで、かつ API Gateway が非公開 API に設定する `requestContext.identity.vpceId` が `allowedVpceIds` に含まれる場合を除き、404 を返します。ラッパーは VPC エンドポイントの ID をリクエストのヘッダーから読みません。`local` では API ID の確認だけを行います。NestJS の中では、モジュールがラッパーの印を確認します。これらのイベントの項目を信頼できるのは、[AWS へのデプロイ](#deployment)に記載のとおり、呼び出しをそれらの API に限っているからです。`local` の公開には、`requestContext.apiId` 付きの API Gateway のイベントを渡す serverless-offline などの Lambda のエミュレーターが必要です。core が `app.listen` でアプリを提供する場合は、イベントがラッパーに届かないため動作しません。
2. **メソッド**: POST のみ受け付けます。旧版のプロトコルでストリームやセッションに使われていた GET と DELETE を含め、それ以外のメソッドには HTTP 405 を返します。
3. **Origin**: アプリは許可するブラウザーのオリジンを `allowedOrigins` に指定します。Origin ヘッダーがある場合はスキーム・ホスト・ポートの一致を必須とし、不正値や許可外の値には HTTP 403 を返します。Origin を送らない CLI にも同じ認証・認可を適用します。
4. **プロトコルヘッダー**: [プロトコルへの準拠](#protocol-compliance)に記載のヘッダーをリクエストボディと照合します。以降の段階では検証済みの値だけを使います。
5. **認証**: [アクセストークンの共通仕様](#access-token-contract)に従い、リクエストごとに利用者を特定してエンドポイントの宛先を照合します。認証情報がない、無効、または宛先が違う場合は HTTP 401 を返します。検証器の障害（503）は障害として扱います。
6. **認可**: ツール一覧の取得と呼び出しを含め、すべてのメソッドで[アクセスの確認](#default-access-policy)を行います。拒否した場合は HTTP 403 を返します。リゾルバーの障害（503）と、例外を送出した認可ポリシー（500）は障害として扱います。
7. **実行**: モジュールは入力をツールのスキーマで検証し、読み取り専用のコンテキストをクライアント引数とは別にハンドラーへ渡します。ハンドラーは `context.principal.dataScope` を含むコンテキストをクエリサービスに渡し、クエリサービスはレコード取得時にその条件を適用します。
8. **結果**: 成功した結果では、モジュールはその `value` をツールの出力スキーマで検証して返します。想定内のツールエラーでは、`isError: true` のツール結果を返します。モジュールは、すべてのツールの結果を、エンドポイントが対応する MCP の版（2026-07-28）が `tools/call` に求める形式で組み立てます。成功した結果は、検証した値を `structuredContent` に入れ、同じ値の JSON テキストを `content` の1つの `text` 項目に入れます。想定内のツールのエラーは、`isError: true` を持ち、固定のメッセージまたはハンドラーのメッセージを `content` の1つの `text` 項目に入れます。モジュールはその版が求めるほかの項目も加えるため、ハンドラーが送信する形式を自ら組み立てることはありません。

モジュールは、想定内のツールエラーと障害を区別します。入力エラーや、存在しない・範囲外のレコードは想定内のツールエラーとし、`isError: true` のツール結果を HTTP 200 で返します。ハンドラーは `McpToolResult` の定義どおり `{ ok: false }` を返してこれを伝えます。モジュールはすべての `not_found` に同じ決まったメッセージを返すため、存在しないレコードとデータ範囲外のレコードは区別できません。ハンドラーが送出した例外は常に障害です。それ以外のエラーは、どの段階で起きても障害とします。検証器やロールのリゾルバーの障害は、JSON-RPC エラー `-31003`（サービス利用不可）付きの HTTP 503 を返します。例外を送出した認可ポリシー、ハンドラーの例外、DB のエラー、出力のスキーマ検証の失敗は、JSON-RPC エラー `-32603`（内部エラー）付きの HTTP 500 を返します。どの段階でも `toolTimeoutMs` を超えたリクエストは、JSON-RPC エラー `-31004`（期限超過）付きの HTTP 504 を返します。ただし、利用できるオリジン用の秘密の値のバージョンがない間の入口では `-31003` 付きの 503 を返します。どちらのコードもアプリケーション定義のコードで、JSON-RPC 2.0 と MCP が予約する範囲の外にあるため、要求のタイムアウトを表す `-32001` など SDK が割り当てるコードと衝突しません。また、試験導入のクライアントはどちらの応答も再試行せずにエラーとして報告します。モジュールは、非同期の各段階から戻った直後とハンドラーを呼び出す直前に期限を確認し、期限を過ぎていれば次の段階を始めません。期限に達すると、モジュールは `context.signal` を中断します。ハンドラーはこれを DB や HTTP の呼び出しに渡します。モジュールは、PAT の検証器・ロールのリゾルバー・アクセスポリシー・ツールのハンドラーを含め、待機するすべての段階の未完了の結果に処理を登録するため、遅れて発生した reject が未処理の reject になることはありません。実行環境が動いている間にその段階の処理が終わった場合は、遅延完了のメトリクスに数えます。遅れて成功した場合はリクエスト ID とともに warning レベルでログに記録します。遅れて失敗した場合は、タイムアウトの原因が残るように、段階・例外の種類・`code`・スタックのフレームを含め、ほかの障害と同じ項目で error レベルでログに記録します。Lambda は応答の後に実行環境を凍結することがあるため、遅れた結果は後の呼び出しで記録されるか、記録されないこともあります。そのため遅延完了のメトリクスは下限値でアラームは設定せず、すべての 504 はタイムアウトのメトリクスとそのアラームで数えます。応答には内部の詳細を含めません。障害ごとに、ラッパーまたはモジュールが、リクエスト ID・段階・分かる場合はツール名を、例外がある場合は例外の種類・`code` プロパティ（`ECONNRESET` や `ETIMEDOUT` など、モジュールが固定で持つ Node.js のシステムエラーとデータベースのドライバーの既知のコードの一覧にある場合はその値、それ以外は `other`）・スタックのフレームを、error レベルでログに記録します。例外のない期限切れでは、代わりにその時点で実行していた段階を記録します。各フレームは、テキストの解析ではなく V8 のスタックトレース API の構造化されたコールサイトから取得した関数名・ファイル・行だけを記録します。ほかのライブラリーが先にスタックを整形したなどの理由でコールサイトを取得できない場合は、代わりに `stack unavailable` と記録します。生のスタックの文字列は記録しません。生の文字列には、複数行にわたるものも含めて例外のメッセージ全体が入っているためです。例外のメッセージを記録するのは、モジュール自身が送出したエラーだけです。DB ドライバーやスキーマ検証の例外メッセージには検索語や記事本文が含まれ得るため、ツールの引数・出力・DB のパラメーターは記録しません。AWS SDK のエラーでは、メッセージを使わずに失敗した呼び出しを特定できるよう、エラーの `name`、サービスと操作、`$metadata.requestId` と `$metadata.httpStatusCode` も記録します。出力がスキーマの検証に失敗した場合は、ツールのスキーマから得られる各検証エラーのキーワードとスキーマのパスを記録し、インスタンスのパスは記録しません。記事のタイトルなど動的なキーを持つ出力では、インスタンスのパスにデータが入るためです。DB のドライバーのエラーでは、ドライバーのエラー名と、ドライバーが提供する場合は SQLSTATE の分類（SQLSTATE の先頭2文字）を記録します。エラーログと監査ログは同じリクエスト ID を持つため、障害のテナント・プロジェクト・呼び出し元はこの ID でたどれます。障害ごとに段階を次元とした障害数のメトリクスを増やすため、5xx のアラームとログで原因を特定できます。

`tools/list` では、このエンドポイントの登録ツールごとにツールの確認を行い、許可された定義だけを返します。`tools/call` では同じ登録先からツール名を解決し、一覧を経由しない呼び出しでも、実行直前に同じ確認で利用者の現在の権限を照合します。未登録のツール名には、利用者が使えないツールと同じ応答として、MCP の仕様が未知のツールに使う JSON-RPC エラー `-32602` 付きの HTTP 403 を返します。どのツールが存在するかを応答から推測できません。許可外の Origin、テナントやプロジェクトの不一致、非所属、ポリシーによるリクエストの拒否など、ほかの 403 には、代わりに JSON-RPC エラー `-31001`（アクセス拒否。アプリケーション定義のコード）を付けます。クライアントの SDK は 403 を JSON-RPC のエラーではなく HTTP のエラーとして報告する場合があるため、試験導入のクライアントは本文を読み、`-32602` 付きの 403 だけを利用できないツールとして扱います。それ以外の 403 はアクセス拒否として報告します。明示的な許可がない操作は拒否します。対象レコードの閲覧権限はクエリサービスでも確認します。権限によって変わる一覧は共有キャッシュに保存しません。`server/discover` と `tools/list` の結果は、呼び出し元の資格情報と現在の権限によって変わります。版 2026-07-28 がこれらの結果に `ttlMs` や `cacheScope` などのキャッシュの指定を定めている場合は、TTL を 0、範囲を private とし、権限が変わった後にクライアントや共有キャッシュが結果を再利用しないようにします。 [MCP のツール一覧と権限](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#capabilities)

次の表は、前述の拒否と障害をまとめたものです。より詳しい規定は、前述の手順と規則に従います。

| 手順 | 条件 | HTTP | JSON-RPC エラー |
| --- | --- | --- | --- |
| 1 | API ID・公開経路・オリジン用ヘッダーの不一致 | 404 | — |
| 1 | 利用できるオリジン用の秘密の値のバージョンがない | 503 | `-31003` |
| 2 | POST 以外のメソッド | 405 | — |
| 3 | 不正または許可外の Origin | 403 | `-31001` |
| 3 | 不正な JSON の本文、またはサイズ上限を超える本文 | 400, 413 | `-32700`, — |
| 4 | 本文が JSON-RPC 2.0 のリクエストオブジェクトとして正しくない、`id` が文字列でも整数でもない、またはバッチである | 400 | `-32600` |
| 4 | プロトコルヘッダーの欠落または不一致 | 400 | `-32020` |
| 4 | 対応外のメソッド | 404 | `-32601` |
| 4 | `id` なしで送られた、対応するリクエストのメソッド | 400 | `-32600` |
| 4 | このトランスポートでこの版がクライアント向けに定める通知（受け付けて無視する） | 202 | — |
| 4 | メソッドのスキーマを満たさない `params` | 400 | `-32602` |
| 5 | 資格情報の欠落・無効・宛先の不一致 | 401 | — |
| 6 | リクエストの拒否 | 403 | `-31001` |
| 6 | ツールの拒否または未登録 | 403 | `-32602` |
| 5–6 | 検証器またはロールの解決の障害 | 503 | `-31003` |
| 6–8 | ポリシー・ハンドラー・DB・出力スキーマの失敗 | 500 | `-32603` |
| すべて | 期限超過 | 504 | `-31004` |
| すべて | 起動に失敗する設定 | 503 | `-31003` |

入口の 404 を除くすべての応答には、リクエストの Origin が `allowedOrigins` に含まれる場合、モジュールの CORS ヘッダーが付きます。

### プロトコルへの準拠 {#protocol-compliance}

第1段階では MCP 仕様 2026-07-28 版のみに対応します。この版にはプロトコルレベルのセッションと GET ストリームがないため、すべてのリクエストは独立した POST です。

- `MCP-Protocol-Version` と `Mcp-Method` はすべてのリクエストで必須とし、`Mcp-Name` は `tools/call` で必須とします。ヘッダーの確認の後、モジュールはメソッドを解決し、対応外のメソッドにはスキーマの検証より前に `-32601` 付きの 404 を返します。その後、対応するメソッドの各リクエストの本文を版 2026-07-28 の JSON スキーマで検証します。クライアントの機能など、この版が `params._meta` に必須とするフィールドも検証の対象とし、満たさないリクエストは HTTP 400 で拒否します。`jsonrpc` の値が誤っているなど、JSON-RPC 2.0 のメッセージとして正しくないリクエストオブジェクトと、`id` が文字列でも整数でもない（基本の JSON-RPC 2.0 では許されてもこの版では禁止されている `null` など）リクエストオブジェクトには JSON-RPC エラー `-32600`（invalid request）を、メソッドのスキーマを満たさない `params` には `-32602`（invalid params）を返します。JSON-RPC がバッチに使う JSON の配列には `-32600` を返します。モジュールはリクエストオブジェクト、プロトコルのヘッダー、メソッド、`params` の順に確認し、最初に失敗した確認のエラーを返します。`id` のないメッセージは通知です。メソッドの確認で、モジュールは、この版が Streamable HTTP のトランスポートでクライアント向けに定める通知のメソッドには本文なしの HTTP 202 を返してそれ以外は何もせず、`id` なしで送られた対応するリクエストのメソッドには `-32600` 付きの 400 を、そのトランスポートでこの版が定めない通知のメソッドを含むそれ以外のメソッドには `-32601` 付きの 404 を返します。応答はクライアントが閉じられるストリームのない1つの JSON の本文なので、クライアントが放棄したツールの呼び出しは、完了するか `toolTimeoutMs` に達するまで動きます。ヘッダーとの比較には、存在し形式の正しいボディの項目だけを使うため、`params._meta` の必須の項目がない、または形式が正しくない場合は、`-32020` ではなく `params` の確認で `-32602` になります。第1段階のツールは、クライアントの機能を使いません。
- Base64 でエンコードされたヘッダー値はデコードしてから、各ヘッダーをボディの対応する項目と比較します。ヘッダーの欠落や不一致は、HTTP 400 と JSON-RPC エラー `-32020`（`HeaderMismatch`）で拒否します。
- 未対応のプロトコル版は、対応版の一覧を含む `UnsupportedProtocolVersionError` と HTTP 400 で拒否します。
- `Mcp-Session-Id` ヘッダーは無視し、セッション ID は発行しません。
- 2026-07-28 版で必須の `server/discover` を実装します。この版に対応したクライアント SDK は、版の交渉を有効にすると最初にこれを送ります。既定の設定のままの SDK は最初に `initialize` を送ることがあり、このモジュールはそれを拒否するため、試験導入のクライアントは、使用する SDK のリリースと、`server/discover` から始めるための交渉の設定を明記します。`tools/list` と同じ入口・Origin・認証・エンドポイントの認可の確認を行うため、有効な認証情報のない呼び出し元は 401 を受け取り、サーバーについて何も知ることはできません。応答の結果には、`supportedVersions` に対応版の 2026-07-28 だけを、`capabilities` に `tools` の機能を、`_meta["io.modelcontextprotocol/serverInfo"]` にサーバーの名前とバージョンを含め、ツールは列挙しません。`initialize` など、それ以外のメソッドは JSON-RPC エラー `-32601`（メソッドが見つからない）付きの HTTP 404 を返します。ヘッダーの確認が先に行われるため、`MCP-Protocol-Version` のない旧来の `initialize` のリクエストは 400 になります。

2025-11-25 版以前にしか対応しないクライアントを受け入れるには、セッションと追加の CORS ヘッダーが必要です。第1段階では対象外とします。

第1段階に向けた SDK の評価: `@modelcontextprotocol/server` 2.6.0 をこれらの規則に照らして試しました。その HTTP ハンドラーである `createMcpHandler` は、上記のステータスを返しません。未登録のツールの呼び出しには HTTP 200 と `-32602` を、版 2026-07-28 のヘッダーを付けた `initialize` には 400 と `-32020` を、`id` なしで送られたリクエストのメソッドには 202 を返し、認証も行いません。そのため、モジュールは HTTP のパイプラインを自分で実装します。JSON-RPC の形、プロトコルの世代、`params._meta` のエンベロープの確認には SDK がエクスポートする `classifyInboundRequest` を、`params` の検証には SDK のリクエストのスキーマを使います。バッチと応答オブジェクトの拒否、プロトコルのヘッダー（`Mcp-Name` を含む）と、本文にあって形式の正しい項目との比較、メソッドの解決はモジュールが自分で行い、`classifyInboundRequest` の各結果は対応する確認で適用します。そのため、確認の順序とエラーは上記のとおりです。ヘッダーの値は、`=?base64?…?=` の形でなければ送られたとおりに比較し、その形の値は先にデコードしてから比較します。上記のすべての規則と[リクエストの処理](#request-handling)の表のすべての行を契約テストで確かめるため、結果が変わる SDK の更新ではビルドが失敗します。

## AWS へのデプロイ {#deployment}

### CORS {#cors}

公開の MCP の API は、[AWS WAF による公開エンドポイントの保護](#aws-waf)で説明するとおり、リージョン REST API です。REST API には、オリジンの一覧に対してプリフライトに応答する CORS の設定がありません。HTTP API に CORS を設定すると、OPTIONS には API Gateway 自身が応答し、統合先が返す CORS ヘッダーは無視されます。CLI のインフラテンプレートの HTTP API はすべてのオリジンを許可しています。そのため、MCP のパスへのプリフライトには、入口とオリジン用ヘッダーの確認の後にラッパー自身が以下のヘッダーで応答し、MCP の API には独自の CORS の設定を置きません。どの公開経路でも、ラッパーは `allowedOrigins` に含まれる Origin へのほかのすべての応答にも、エラーを含めて `Access-Control-Allow-Origin` と `Vary: Origin` を付けるため（[一般ユーザー向け・管理者向けのエンドポイント](#audience-endpoints)を参照）、ブラウザーの JavaScript は結果を読めます。NestJS アプリで実装した CORS の方針は、MCP のパスには使いません。

Lambda 構成では、MCP 専用の API の転送先を、`OPTIONS` のリクエストも含めて、その利用者区分を担当する Lambda 関数に設定します。ラッパーは `allowedOrigins` をもとに、以下のヘッダーでプリフライトに応答します。MCP の API には、同じアプリのコードからビルドした別の Lambda 関数をデプロイし、専用の予約済み同時実行数を設定します。この構成は必須で、ルートモジュールが `McpModule` を読み込む関数が、イベントソース、REST のルート、MCP の API 以外の API との統合のいずれかを持つ場合、デプロイ時の確認が失敗します。予約済み同時実行数はアカウントの予約されていない共有枠から差し引かれるため、予約後に残る共有枠が、ほかの関数の直近14日間の `ConcurrentExecutions` のピークの合計を20%以上上回らない場合も、デプロイ時の確認が失敗します。その場合は、先に予約数を下げるか、クォータの引き上げを申請します。`McpModule` を読み込むのはその関数のルートモジュールだけで、その関数は REST ルートもイベントソースも扱わないため、`MCP_API_ID` の未設定などの MCP の設定の誤りで REST の API やイベントの処理が止まることはありません。これにより、拒否されるものを含む MCP の API へのリクエストが、既存の REST ルートの同時実行枠を使い切ることはありません。設定を誤った REST の API がその関数を呼び出す可能性があるため、入口の確認は引き続きその関数にも適用します。イングレスの確認が読むイベントの項目を信頼できるのは、API Gateway 以外の呼び出し元が関数に HTTP のイベントを届けられないからです。期限切れのトークンの後処理は専用の後処理の関数で動かし、この関数は HTTP のイベントを扱わず、受け取ったイベントの内容も使いません。そのため MCP と発行の関数は、API Gateway からのイベントだけを受け付けます。後処理のルールのターゲットや入力を変更できるロールでも、偽の HTTP のイベントを発行用の関数に届けることはできません。EventBridge のルールが MCP または発行用の関数をターゲットにしている場合、デプロイ時の確認は失敗します。MCP、トークンの発行、後処理のいずれかを担う関数はすべて、リソースベースのポリシーで、API Gateway には意図どおりの API だけを、ほかの AWS のサービスには後処理の SNS トピックや、後処理の関数を起動するスケジュール式付きの EventBridge のルールなど関数に必要なイベントソースだけを、それぞれ `SourceArn` で指定して許可します。後処理には `events.amazonaws.com` のサービスプリンシパルが配信する EventBridge のルールを使い、後述のサービスコントロールポリシーが拒否する実行ロールでターゲットを呼び出す EventBridge Scheduler は使いません。SQS や DynamoDB Streams などのイベントソースマッピングは関数の実行ロールでポーリングするため、項目は不要です。`AdministratorAccess` など同じアカウントの ID ベースのポリシーはリソースポリシーなしで `lambda:InvokeFunction` を許可できるため、サービスコントロールポリシーで、すべての IAM ユーザーとロールに対してこれらの関数の `lambda:InvokeFunction` と、非推奨の `lambda:InvokeAsync` を拒否します。この節で `lambda:InvokeFunction` を挙げる確認は、どれも両方のアクションを対象にします。サービスにリンクされたロールはサービスコントロールポリシーの対象外のため、デプロイ時の確認ではアカウント内のサービスにリンクされたロールも列挙し、いずれかのポリシーがこれらの関数の `lambda:InvokeFunction` を許可していれば失敗します。サービスコントロールポリシーは AWS Organizations の管理アカウントには適用されないため、関数はメンバーアカウントで実行します。サービスコントロールポリシーは必須です。アクセス許可の境界はロールとユーザーごとに設定する必要があり、ルートユーザーにも適用されないため、代わりにはなりません。一方、メンバーアカウントのサービスコントロールポリシーは、そのアカウントのルートユーザーも制限します。サービスコントロールポリシーを適用できないアカウントは第1段階の対象外とし、関数が管理アカウントにある場合や、ポリシーがアカウントに適用されていない場合は、デプロイ時の確認が失敗します。確認では、関数の ARN と、すべてのエイリアスとバージョンの ARN について実効権限を評価します。サービスプリンシパルはこの拒否の対象になりません。Step Functions はこれに当たりません。ステートマシンは実行ロールで Lambda 関数を呼び出し、そのロールはこのポリシーで拒否されます。そのため、MCP またはトークンの発行を担う関数を Step Functions のタスクの呼び出し先にはしません。CLI のテンプレートでは Step Functions のタスクが REST の関数 `lambdaApi` を呼び出すため、トークンの発行は同じ REST API の背後の別の発行用の関数で動かし、そのイベントソースは API Gateway だけとし、後処理は別の後処理の関数で動かし、`lambdaApi` はこのポリシーの対象外とします。ステートマシンの定義が保護対象の関数を呼び出し先にしている場合は、デプロイ時の確認が失敗します。関数を直接呼び出せる呼び出し元は、偽の API ID や VPC エンドポイント ID を持つイベントを送れてしまうためです。インフラのコードでこれらの権限を定義し、リソースポリシーがほかのプリンシパルやソースを許可している場合や、拒否が欠けている場合はデプロイ時の確認で失敗させます。

| プリフライトの応答ヘッダー | 値 |
| --- | --- |
| `Access-Control-Allow-Origin` | リクエストの Origin（`allowedOrigins` に含まれる場合だけ） |
| `Access-Control-Allow-Methods` | `POST` |
| `Access-Control-Allow-Headers` | `Authorization`, `Content-Type`, `Accept`, `MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name`, `Mcp-Session-Id` |
| `Access-Control-Allow-Credentials` | 付けない |
| `Access-Control-Max-Age` | `600` |
| `Vary` | `Origin` |

プリフライトは認証なしで応答します。許可外の Origin からの POST にはアプリが 403 を返すため、プリフライトの設定を誤ってもデータは漏れません。

ローカル開発でも、MCP のパスへのプリフライトにはラッパーが同じように応答し、core の bootstrap にあるグローバルな `cors: true` はほかのルートに引き続き適用されます。POST にはモジュールの Origin 検証が引き続き適用されます。

### AWS WAF による公開エンドポイントの保護 {#aws-waf}

図の構成で公開 MCP の通信を検査する場合は、MCP の API の手前にある CloudFront ディストリビューションに AWS WAF のウェブ ACL を関連付けます。マネージドルールは条件に合うリクエストを遮断し、レートベースのルールは MCP ルートへの過剰なアクセスを制限できます。API Gateway でウェブ ACL を直接関連付けられるのは REST API のステージです。HTTP API にはウェブ ACL を関連付けられず、関数を呼び出す前に動く仕組みもないため、カスタムドメインに直接送られたリクエストが MCP の関数を呼び出し、その予約済み同時実行数やステージのスロットリングの枠を使い切るおそれがあります。そのため公開の MCP の API はリージョン REST API とし、そのステージに関連付けたリージョンのウェブ ACL で、オリジン用ヘッダーが受け付ける値のいずれかを持つリクエストだけを許可し、それ以外はすべて 403 で遮断します。これにより、ディストリビューションを経由しないリクエストが関数を呼び出すことはなく、ラッパーによるオリジン用ヘッダーの確認は二段目の防御として残ります。 [AWS WAF が保護できるリソース](https://docs.aws.amazon.com/waf/latest/developerguide/how-aws-waf-works-resources.html) · [API Gateway のセキュリティ機能](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)

オリジンにはカスタムドメインを使い、既定の `execute-api` エンドポイントを無効化します。各 MCP POST が指定のディストリビューションを経由したことも検証します。CloudFront がオリジン用の秘密ヘッダーを付けるように設定し、その値を AWS Secrets Manager に保存して `cloudfront` の公開経路を設定します。これにより、ヘッダーのないリクエストはまずステージのウェブ ACL で遮断され、その後ろのラッパーでも拒否されます。

ラッパーは、`versionIds` に指定したバージョンの秘密の値を初期化時に読み込みます。受け付けるバージョンはデプロイごとに固定され、ラッパーは正しく読み込めた値を更新しません。読み直すのは、後述のとおり、まだ読み込めていないか不正なバージョンだけです。初期化は読み込みの完了を待たずに開始するため、読み込みが初期化を遅らせることはありません。各読み込みには2秒のタイムアウトを設け、SDK の再試行は行いません。読み込み中に届いた MCP へのリクエストは、そのタイムアウトとリクエストの期限のどちらか早いほうまで読み込みを待ちます。値を得られずに待機が終わった場合は、リクエストの期限に達したときでも、504 ではなく 503 を返します。

バージョンは、読み込みが済み、32文字以上の値を持つ場合に利用できます。ラッパーはオリジン用ヘッダーを利用できるバージョンとだけ照合するため、読み込めていないか不正なバージョンに一致することはありません。利用できるバージョンが1つでもある間は、利用できる値に一致するリクエストは待たずに処理を続けるため、ローテーション中に新しいバージョンを読み込めなくても、古い値を持つリクエストは止まりません。利用できる値に一致しないリクエストは、指定したほかのバージョンの読み込みが進行中であれば、読み込みのタイムアウトとリクエストの期限のどちらか早いほうまでその読み込みを待ってから再び照合するため、古いバージョンだけを読み込んだ実行環境が、新しい値を持つリクエストを拒否することはありません。それでも利用できる値に一致しない場合に限り、404 を返します。ラッパーは利用できないバージョンごとに error レベルでログに記録し、利用できないバージョンのメトリクスを増やし、そのアラームを上げます。利用できるバージョンが1つもない間に限り、`allowedApiIds` に含まれる API からのすべての MCP へのリクエストに、オリジン用ヘッダーを確認する前の入口で HTTP 503 を返します。指定したすべてのバージョンを利用できるようになった後は、二度と読み直さず、リクエストが Secrets Manager に依存することもありません。それまでの間は、MCP へのリクエストを受けたときに、まだ読み込めていない、または不正なバージョンを、実行環境ごとに30秒に1回まで読み直します。そのため、ローテーション中の一部の失敗を含め、読み込みの失敗からはデプロイなしで回復します。既存のバージョンの値は変更できないため、不正な値は、新しい正しいバージョンの ID でデプロイすることでしか直せません。REST の API とイベントの処理は、[デプロイ](#deployment)で定めたとおり別の関数で動くため、影響を受けません。これは MCP だけを拒否側に倒す動作で、5xx のアラームで検知します。

秘密の値は2回のデプロイでローテーションします。まず新しい値を新しいバージョンとして追加し、新旧両方のバージョン ID でアプリをデプロイします。各デプロイは、指定したバージョンの値だけを受け付けるようにステージのウェブ ACL を設定するため、ウェブ ACL とラッパーは常に同じ値を受け付けます。ウェブ ACL のルールは値を持つため、読み取りと変更はデプロイ用のロールだけに許可します。CloudFront も、`GetDistribution` と `GetDistributionConfig`、および `ListDistributions` や `ListDistributionsByWebACLId` などディストリビューションの概要を返すすべての操作で、オリジンのカスタムヘッダーの値を平文で返します。そのため、ディストリビューションを持つアカウントのサービスコントロールポリシーで、デプロイ用のロール以外のすべてのプリンシパルに対してこれらを2つのステートメントで拒否します。1つはこれらのリソースに対する `GetDistribution`・`GetDistributionConfig` と AWS WAF の読み取りの操作を拒否し、もう1つはディストリビューションの概要を返す一覧の操作を `Resource: "*"` で拒否します。一覧の操作はリソース単位の権限に対応していないためです。運用担当者はこれらを呼び出せないロールを使います。値はデプロイの成果物にも含めません。インフラのコードは CloudFormation の動的参照で Secrets Manager のバージョンを参照し、CloudFormation はデプロイ時に値を解決して、テンプレートには保存しません。次に、ウェブ ACL の変更が反映されたことを確かめます。版 2026-07-28 の正しい本文と MCP ヘッダーを持ち、認証情報がなく新しい値を持つ `tools/list` の POST を、API のカスタムドメインに直接、10秒ごとに少なくとも5分間送り、すべての応答がウェブ ACL の 403 やラッパーの 404 ではなく 401 になることを確認します。CloudFront はまだ古い値を送っているため、古い値で同じリクエストを送り、引き続き 401 になることも確認します。新しいバージョンを利用できない場合、新しい値のリクエストは 404 になり、CloudFront を変更する前のこの段階でローテーションは止まります。その後に CloudFront のオリジンのカスタムヘッダーを新しい値に更新し、ディストリビューションのデプロイが完了するまで待ちます。続いて、新しいバージョン ID だけでアプリをデプロイします。このデプロイが完了し、実行中だった呼び出しが終わると（最長で Lambda のタイムアウトまで）、ラッパーは古い値を拒否します。ウェブ ACL の変更も反映に時間がかかるため、ステージに直接送った古い値のリクエストが、少なくとも5分間のポーリングでウェブ ACL から 403 を返し続け、CloudFront 経由の新しい値のリクエストが成功したことを確認して初めて、ローテーションは完了です。それまでは、ラッパーの 404 が古い値を拒否します。古い値が漏えいした可能性がある場合は、同じ手順を待たずに実施します。利用者の `Authorization`、`Origin`、MCP ヘッダー、CORS プリフライト用ヘッダーを転送します。CloudFront では POST と OPTIONS だけを許可する設定はできないため、すべてのメソッドを許可し、それ以外のメソッドはモジュールの 405 に任せます。MCP ルートではキャッシュを無効にします。API が `allowedOrigins` を適用するため、[CDK のインフラ構成例](/docs/architecture/cdk-infrastructure)にある `CORS_ALLOW_ALL_ORIGINS` のような、CORS ヘッダーを付ける CloudFront のレスポンスヘッダーポリシーは設定しません。通過した POST にも利用者認証とツール認可を適用します。 [CloudFront のオリジン用ヘッダー](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/add-origin-custom-headers.html)

### 応答形式とタイムアウト {#responses-and-timeouts}

Lambda のアダプターは応答全体をバッファするため、Server-Sent Events を使っても逐次には届きません。すべてのリクエストに `Content-Type: application/json` で応答します。`toolTimeoutMs` はリクエスト全体の期限です。ラッパーは、API Gateway がイベントに記録したリクエストの時刻（HTTP API は `requestContext.timeEpoch`、REST API は `requestContext.requestTimeEpoch`）から期限を数えます。ラッパーがイベントを受け取った時刻のほうが早い場合や、イベントにリクエストの時刻がない場合は、受け取った時刻から数えます。そのため期限には、コールドスタート時の Lambda の初期化、ラッパーがイベントを受け取るまでの時間、`createHandler` が待つアプリの非同期のブートストラップ、認証・ロールのリゾルバー・認可ポリシー・ツールの実行がすべて含まれます。ラッパーはブートストラップを待つ前に期限の計測を始め、先に期限を過ぎた場合は、[core のブートストラップへの変更](#core-bootstrap-changes)に記載のとおり、NestJS にリクエストを渡さずに 504 を返します。MCP の API はどちらも REST API で、統合タイムアウトは既定で 29 秒なので、上限の 22000 は、応答が API Gateway を通って返るまでに少なくとも7秒を残すための値です。コールドスタートが期限の大半を使わないよう初期化は5秒未満に抑え、Lambda のレポートログの `Init Duration` をメトリクスとして出力し、5秒を超えたらアラームを上げます。失敗した呼び出しの後の再初期化は `Init Duration` に現れないことがあるため、モジュールも各実行環境の最初のリクエストについて、初期化を待った時間を記録します。モジュールの読み込み開始と API Gateway のリクエストの時刻のうち遅いほうから、`ready` が解決するまでの時間です。これを独自の初期化時間のメトリクスとして出力し、同じようにアラームを上げます。事前に初期化された実行環境が最初のリクエストを待っていた時間は含まれません。Lambda のタイムアウトは `toolTimeoutMs` より5秒以上長く設定します。モジュールは、Lambda の実行が終わる5秒前にもリクエストを停止します。どちらの場合も API Gateway や Lambda ではなくモジュールがリクエストを終了するため、監査ログとエラーログは記録されます。これが成り立つのは、リクエストの処理がイベントループに制御を返す間だけです。起動時のフックやハンドラーの CPU を占有するループなど、イベントループを止める同期処理は、終わるまで期限のタイマーと中断を遅らせます。それが Lambda のタイムアウトを超えると、Lambda はモジュールの 504 も監査ログもないまま呼び出しを終了し、API Gateway が独自の 5xx を返します。そのため、ツールと起動時のフックでは長い同期処理を行わず、制御を返せない処理は、期限にモジュールが終了させるワーカースレッドで実行します。それでも Lambda のタイムアウトに達した呼び出しは、MCP の関数のログにある Lambda のタイムアウトの記録に設定したアラームで検知します。そのメトリクスフィルターは関数のログの形式に合わせ、テキスト形式では `Task timed out` の行と `Status: timeout` の REPORT の行に、JSON 形式では状態が `timeout` の `platform.report` の記録に一致させます。どの段階でも期限を超えた場合は[リクエストの処理](#request-handling)に記載のとおり HTTP 504 を返します。ただし、入口でのオリジン用の秘密の値の待機では 503 を返します。モジュールが返す 504 には JSON-RPC エラー `-31004` が付くため、試験導入のクライアントは API Gateway が生成した 504 と区別できます。これはハンドラーが呼び出された後の場合です。トップレベルのモジュールの読み込み中など、ハンドラーが動く前に関数の初期化が失敗したり Lambda の初期化のタイムアウトを超えたりした場合は、ラッパーのコードが動かないため、API Gateway が独自の 5xx を返し、監査ログも `-31004` の応答もありません。そのため、この設計では静的な初期化をモジュールの読み込みに限定し、MCP の API の 5xx メトリクスと、状態が error または timeout の `INIT_REPORT` のログ行に設定したアラームでこの場合を検知します。

### core のブートストラップへの変更 {#core-bootstrap-changes}

ラッパーには、core のブートストラップに対する次の変更が必要です。現在の `createHandler` は、アプリのブートストラップを内部で待つ中身の見えない関数を返し、`LOG_LEVEL` を Lambda のアダプターにそのまま渡します。`diagnosticLogPrivacy` を有効にしていなければ、ブートストラップの失敗を捕捉しません。有効にしている場合は失敗を捕捉し、失敗を観測した呼び出しが新たな試行を1回始めてその結果を待ちます。試行は1つの実行環境で3回までです。モジュールは、これらのフレームワークの変更と同時に提供します。

- **アダプターのロガー**: REST ルートのイベントや応答にも資格情報と発行時に一度だけ表示する PAT が含まれるため、`createHandler` は既定で、どの関数でも、どのログレベルでもイベントと応答を記録しないロガーを Lambda のアダプターに渡します。生のイベントを記録するには明示的なオプション `logRawEvents: true` が必要で、`createHandler` はこのオプションの有無をプロセスのメモリに記録します。MCP のラッパーと共有の認証ガードは起動時にこれを確認し、設定されていれば起動しないため、MCP の関数でもトークンの発行を担う関数でも、生のイベントが記録されることはありません。ラッパーは、`createHandler` を使わずに作ったものなど、ログの設定が記録されていないハンドラーも、設定の誤りとして拒否します。
- **起動完了**: 返すハンドラーは、現在のブートストラップの試行の Promise を返す `ready` を公開します。ラッパーはリクエストごとにこれを読むため、常に現在の試行を待ちます。MCP へのリクエストでは、ラッパーは期限までに限って `ready` を待ち、`ready` が解決した後にだけ内側のハンドラーを呼び出します。そのため、ブートストラップ中に期限を過ぎたリクエストが NestJS に届くことはありません。
- **起動の失敗**: `createHandler` は `abortOnError: false` でアプリを作成してブートストラップの失敗を捕捉するため、失敗してもプロセスは終了せず、現在の試行が reject します。`McpModule.register` は `Promise<DynamicModule>` を返し、NestJS はブートストラップ中にそれを解決します。Promise は作成された時点で処理を始め、`@Module` のデコレーターはモジュールのファイルの読み込み時、つまり `createHandler` がブートストラップを始める前に `register` を呼ぶため、NestJS はプロバイダーを呼び出す前に動的モジュールの imports とプロバイダーを走査するため、非同期のプロバイダーではそれらを追加できません。そのため `register` が返す Promise は、まず `createHandler` がエラー処理の中で `NestFactory.create()` を呼ぶ直前に送る合図を待ち、それまでは何もしません。NestJS はモジュールの走査中にその Promise を待ち、`register` は Promise を処理済みにするだけのハンドラーを付けるため、reject が未処理の reject になることはありません。合図の後に初めて、`defineMcpOptions` の関数を評価し、そのオプションを登録済みのラッパーと照合し、オプションを検証し、その結果から、ツールと `imports` のモジュールを含むモジュールの imports とプロバイダーを、NestJS がモジュールを走査する前に組み立てます。そのため、この関数の例外は Lambda の初期化の失敗ではなく、ブートストラップの reject になります。[起動時の規則](#interfaces)で拒否されるオプション、`defineMcpOptions` の関数の例外、別のオプションのオブジェクトを持つラッパー、共有の認証ガードが拒否する設定といった設定の誤りは恒久的なものとして扱い、新たなブートストラップを開始せず、MCP へのリクエストにはすべて `-31003` 付きの 503 を返します。この文書で設定が起動に失敗するとは、この状態を指します。依存先が一時的に使えないなど、それ以外の失敗は一時的なものとして扱います。その後、後述のとおり実行環境を入れ替え、新しい実行環境で新たにブートストラップを開始するため、関数は同じ実行環境でブートストラップを再試行しません。MCP のラッパーをエクスポートする関数では、`diagnosticLogPrivacy` を有効にしているかどうかにかかわらず、これを適用します。MCP のラッパーを持たない関数では、これは現在の動作のままです。現在 NestJS がプロセスを終了するのと同じく、ブートストラップに失敗した呼び出しの中でプロセスを終了するため、後のイベントは影響を受けません。`diagnosticLogPrivacy` を有効にした、MCP のラッパーを持たない関数は、代わりに同じ実行環境での3回までの現在の再試行をそのまま維持し、失敗した試行がその実行環境に接続を残し得ることを許容します。この項目の残り、試行の時間の上限、実行環境の入れ替えは適用しません。MCP のラッパーをエクスポートする関数では、これは動作の変更です。失敗したリクエストはまずクライアントが読める 503 を受け取り、プロセスは次の呼び出しで終了するため、その呼び出しも失敗します。これら2つの場合のどちらでも、ラッパーは失敗を error レベルでログに記録して MCP へのリクエストに `-31003` 付きの 503 を返し、core のハンドラーはその呼び出しのほかのイベントをエラーで失敗させるため、SQS などのイベントソースは再試行します。[デプロイ](#deployment)で定めた MCP 専用の関数にはイベントソースがないため、そこでは 503 だけが該当します。ほかのイベントを失敗させる動作は、同じように起動に失敗し得る、MCP のラッパーを持たない関数に該当します。

  **ログとオプションの検証**: ブートストラップ中、`createHandler` は NestJS に、ブートストラップの例外を、モジュールの障害のログと同じく例外の種類と構造化したスタックのフレームで記録するロガーを渡します。メッセージを記録するのは、解決できない NestJS のプロバイダー、満たされない起動時の規則、変数名だけをメッセージに持つ `requiredEnv` の `MissingEnvError` など、フレームワーク・モジュール・アプリが記録してよいと示したエラーだけで、それ以外の例外のメッセージは記録しません。`diagnosticLogPrivacy` を有効にしている場合は、MCP のラッパーの有無にかかわらず、ここまでの規則も、この設計のほかの箇所で診断用のログのエントリー、メトリクスの次元、Lambda のランタイムに返すエラーに例外の種類、メッセージ、利用者 ID、トークン ID を加える規定も適用しません。トークンの監査ログは診断用のログではないため、調査で誰がトークンを発行・失効したかを確かめられるよう、トークンの規則が挙げる項目を残し、秘密の値は残しません。MCP のエンドポイントのリクエストごとの監査ログは、この設定では診断用のログとして扱い、リクエスト ID、テナント、プロジェクト、メソッド、ツール名、結果、HTTP ステータス、終了した段階、処理時間を残し、利用者とエラーの種類は残しません。起動時のロガー、モジュールの障害のログ、ブートストラップの失敗のメトリクス、ラッパーが終了前に出力するログとメトリクス、core のハンドラーがほかのイベントを失敗させるエラーは、現在のメタデータだけの規則を維持し、コンポーネント、操作、結果、エラーの区分だけを持つため、実行環境を入れ替えてもこの設定で記録される内容は変わりません。このうちリクエストに属するログには、利用者を特定しないリクエスト ID も残すため、エラーの記録を同じリクエストの監査ログと突き合わせられます。メトリクスにはリクエスト ID を含めません。ラッパーは、自身が使う `path`・`allowedApiIds`・`exposure` と既定値を適用した後の `toolTimeoutMs` のオプションを、評価するときに、入口の確認より前に起動時の規則で検証します。`defineMcpOptions` の関数が例外を送出した場合や、空の `allowedApiIds` のようにこれらのオプションが起動時の規則に反する場合、ラッパーは MCP のリクエストを確実には識別できないため、その規則を error レベルでログに記録し、すべての HTTP のイベントに `-31003` 付きの 503 を返し、core のハンドラーはほかのイベントをすべて失敗させます。そのため、誤った値が入口の 404 になることはありません。

  **試行の上限**: MCP のラッパーをエクスポートする関数では、各試行は、30秒と関数のタイムアウトの5秒前のうち短いほうを上限とします。そうした関数のタイムアウトは `toolTimeoutMs` より5秒以上長いため、上限は常に正の値です。それ以外の関数では、`createHandler` は現在と同じく上限を設けないため、タイムアウトの短い既存の関数は影響を受けず、確定しない試行は Lambda のタイムアウトで終わって実行環境がリセットされます。それまでに確定しない試行は失敗した試行として扱い、後で確定してもその結果は無視します。MCP のラッパーをエクスポートする関数では、試行の上限は `toolTimeoutMs` 以上なので、試行の途中でリクエストの期限を過ぎた場合、そのリクエストは 503 ではなく `-31004` 付きの 504 になります。期限が打ち切るのは、そのリクエストの `ready` の待機だけです。試行は続き、その実行環境の次のリクエストは同じ試行を待つため、`toolTimeoutMs` より時間がかかっても試行の上限内に成功するブートストラップは、その実行環境の以降のリクエストを処理します。Lambda は呼び出しの合間に実行環境を凍結するため、試行の上限には、その実行環境で呼び出しが動いている時間だけを数えます。試行が失敗になるのはブートストラップの失敗か試行の上限を超えた場合だけで、そのときに限り次の呼び出しがプロセスを終了します。

  **実行環境の入れ替え**: 失敗した試行は、解放する手段のない接続やタイマーを残すことがあります。たとえば、`NestFactory.create()` が失敗する前にプロバイダーが開いた接続は、閉じる対象のアプリがまだないため解放できません。そのため、一時的な失敗の後に同じ実行環境で2回目の試行を始めることはありません。MCP のラッパーをエクスポートする関数では、ラッパーは試行が失敗した MCP へのリクエストに `-31003` 付きの 503 を返し、その実行環境での次の呼び出しでは、イベントを処理する前にプロセスを終了します。Lambda は試行が開いたものごと実行環境を破棄し、以降の呼び出しは新しい実行環境で動きます。終了の前に、ラッパーは処理しないリクエストのエラーログと監査ログ、および埋め込みメトリクス形式の行としてブートストラップの失敗のメトリクスを、標準出力に同期的に書き出すため、プロセスとともに失われることはありません。そのリクエストは API Gateway の 5xx を受け取り、5xx のアラームで数えられます。許可するオリジンが複数の場合、この応答には CORS ヘッダーがないため、ブラウザーにはネットワークエラーに見えます。1つの場合は、`DEFAULT_5XX` のゲートウェイレスポンスにより、モジュールの JSON-RPC エラーのない 5xx として読めます。試験導入のクライアントは、[一般ユーザー向け・管理者向けのエンドポイント](#audience-endpoints)に記載のとおり、どちらも再試行します。この2件目の失敗は想定どおりのものです。`diagnosticLogPrivacy` を有効にしていない、MCP のラッパーを持たない関数では、代わりに core のハンドラーが、試行が失敗した呼び出しの中でエラーログとブートストラップの失敗のメトリクスを同期的に書き出してからプロセスを終了するため、現在と同じくその呼び出しのイベントは失敗してイベントソースが再試行し、次の呼び出しは新しい実行環境で動きます。一時的な失敗が繰り返される場合も、MCP はアラームを伴って安全側に失敗し、実行環境に接続が積み上がることはありません。core のハンドラーがほかのイベントを失敗させるエラーは、ブートストラップの例外の種類と、記録してよいと示したエラーではそのメッセージだけを持つ新しいエラーなので、Lambda のランタイムがそれ以外のメッセージを記録することはありません。失敗した試行はすべて、どのイベントで起きたかにかかわらず、エラーの種類付きでブートストラップの失敗のメトリクスを増やします。`createHandler` で作った関数のイベントソースにはデッドレターキューまたは失敗時の送信先を設定し、起動の失敗が続く間に失敗したイベントを再処理できるようにします。
- **リクエストの本文**: グローバルな JSON と URL エンコードの本文パーサーは MCP のルートを対象外にします。NestJS 10 は、アプリが `bodyParser: false` で作成されておらず、関数名が `jsonParser` と `urlencodedParser` のパーサーも登録されていない場合、パスの条件のない既定のパーサーを追加するため、包んだパーサーでは既定のパーサーが MCP の本文を先に解析してしまいます。そのため `createHandler` は `bodyParser: false` でアプリを作成し、ほかのルート用の JSON と URL エンコードのパーサーを、現在と同じサイズ上限で自ら登録します。モジュールは Origin の確認の後に同じサイズ上限で本文を自ら解析するため、不正な本文には JSON-RPC エラー `-32700`（解析エラー）付きの 400、サイズ超過には 413 を返し、どちらにもモジュールの CORS の規則と監査ログを適用します。これは関数に届いた本文の場合です。Lambda の同期呼び出しのペイロード上限である 6 MB を超えるリクエストは関数に届かないため、API Gateway が監査ログなしで独自のエラーを返し、API Gateway のメトリクスで数えます。
- **グローバルなガード**: core は共有の認証ガードを `@mbc-cqrs-serverless/core` で提供します。現在の core はグローバルなガードを登録していません。`createHandler` は core のガードの連鎖という1つのグローバルなガードを登録し、連鎖は登録されたガードを決まった順序で実行します。`McpModule` が登録した場合の MCP のルートのガード、共有の認証ガード、アプリ自身のグローバルなガードの順です。アプリは自身のグローバルなガードを `APP_GUARD` や `useGlobalGuards` で登録せず、この連鎖に追加します。連鎖とこの確認は、`McpModule` を読み込む関数か、`createHandler` で共有の認証ガードを有効にした関数にだけ適用します。そうした関数では、ほかのグローバルなガードが登録されている場合はブートストラップが失敗するため、順序がモジュールの読み込み順に左右されることはありません。それ以外の関数では `createHandler` は連鎖を登録せず、アプリが登録したグローバルなガードは現在と同じく動くため、MCP も新しいトークンの仕様も採用しない既存のアプリは、core の更新の影響を受けません。`@Auth()` が適用するようなルートのガードは、現在と同じく連鎖の後に実行されます。MCP のハンドラーでは、連鎖は共有の認証ガードもアプリ自身のグローバルなガードも実行しないため、モジュールが認証する前にリクエストを見るガードはありません。連鎖は、`McpModule` がエクスポートしないシンボルをキーとするルートのメタデータでそのハンドラーを識別し、ほかのハンドラーがこのメタデータを持つ場合はブートストラップが失敗します。モジュール自身が[リクエストの処理](#request-handling)の手順 5 で、メソッド・Origin・プロトコルのヘッダーの確認の後に、エンドポイントの利用者情報のプロバイダーと、同じ宛先と旧 PAT の規則でリクエストを認証し、手順 6 でテナントとプロジェクトの制約を適用します。そのため、資格情報のない GET は 405 に、`MCP-Protocol-Version` のない POST は 400 になります。ディスパッチは手順 5 がリクエストに保存した利用者情報を読み、それがない場合は error ログを記録して 500 を返すため、認証されずにツールが動くことはありません。そのため、アカウントの停止、IP の許可リスト、メンテナンスモードなど、ほかの規則を適用するアプリのグローバルなガードも MCP のハンドラーでは動きません。アプリは、アカウントの停止など利用者に基づく規則を、ロールの解決か、手順 6 のモジュールの確認の後に認証済みの利用者情報を受け取る `accessPolicy.canAccess` で適用します。リクエストのコンテキストには信頼できるクライアントのアドレスがありません。core が読む `x-source-ip` ヘッダーはクライアントが設定でき、CloudFront の背後では接続元のアドレスは CloudFront のものだからです。そのため、IP の許可リストなどネットワークに依存する規則は、クライアントのアドレスが見える場所に置きます。`cloudfront` の公開経路では、ステージのウェブ ACL とリソースポリシーには CloudFront のアドレスしか見えないため CloudFront のウェブ ACL に、`private-rest-api` の公開経路では、リソースポリシーに `aws:VpcSourceIp` の条件キーで置きます。プライベート API へのリクエストはインターフェイス VPC エンドポイントを通り、`aws:SourceIp` が照合する送信元のアドレスが置き換わるためです。メンテナンスモードでは、同じ場所の遮断の規則で MCP のエンドポイントを閉じます。テナントごとの許可リストなど、利用者とネットワークのアドレスを組み合わせた規則は、ウェブ ACL が利用者を知らず、モジュールには信頼できるアドレスがないため、MCP のエンドポイントには置く場所がありません。そうした規則を持つアプリは、対象のツールを MCP で公開しません。アプリは、モジュールを導入する前に、自身のグローバルなガードごとに、MCP のエンドポイントでその規則を適用する場所を文書にします。共有のガードとアプリのグローバルなガードはそれ以外のすべてのルートで引き続き動き、専用の API からのリクエストがほかのハンドラーに届いた場合は、MCP のルートのガードがすでに 404 を返しています。
- **予約したパス**: `createHandler` は `rejectPaths` としてルートのパターンを受け取り、一致する HTTP のイベントには、ほかの API からのリクエストに対するラッパーの広い照合を使って、NestJS より前に 404 を返します。そのため、リクエストはミドルウェアに届かず、トークンの照会も発生しません。REST の関数がここに MCP のルートを指定します。
- **呼び出しの情報**: ラッパー、またはラッパーのない関数では `createHandler` が、呼び出しごとに AsyncLocalStorage のストアを開始します。core の `extractInvokeContext()` と `RequestLogger` は、core が扱うすべてのイベントについて、アダプターがプロセス全体で1つだけ持つ現在の呼び出しではなく、このストアから呼び出しの情報を読みます。そのため、504 の後も続く処理が別のリクエストのテナントやクレームを読むことはなく、そのログにはその処理自身のリクエストの ID が付きます。

## 組み込み例 {#first-integration}

| ツール | 入力 | 結果 |
| --- | --- | --- |
| `search_knowledge` | `query`, `limit?` | 対象プロジェクトの公開済み記事の ID、タイトル、抜粋、更新日時、参照先。該当記事がない場合は空の一覧を返します。 |
| `get_knowledge` | `id` | 同じプロジェクトに属する公開済み記事のタイトル、本文、更新日時、参照先。 |
| `get_knowledge_draft` | `id` | 同じプロジェクトの下書きまたは公開済み記事のタイトル・本文・状態・更新日時・参照元リンク。管理エンドポイントにだけ登録します。 |

`search_knowledge` と `get_knowledge` は `requiredScopes: ['read']` を宣言してプロジェクトの所属メンバー全員に利用を許可し、一般ユーザー向けのエンドポイントにはこの 2 つのツールだけを登録します。管理エンドポイントには `get_knowledge_draft` を登録し、`requiredScopes: ['read']`、`requiredRoles: ['knowledge_draft_reader']`、`dataScopeKeys: ['categoryIds']` を宣言します。そのエンドポイントは `requiredEndpointRoles: ['knowledge_admin']` を設定します。そのため下書きには管理エンドポイントからしか到達できず、`knowledge_draft_reader` を外すと、エンドポイントは使えたままそのツールだけが見えなくなります。アプリに記事カテゴリーがある場合、3 つのツールはすべて `dataScopeKeys: ['categoryIds']` を宣言し、記事のクエリにカテゴリーの条件を追加します。一部のカテゴリーに限定したトークンでは、ほかのカテゴリーの記事を検索・閲覧できません。

### 検索 {#search}

`query` は文字列を必須とし、検索には `query.trim()` を使います。前後の空白を除くと空文字になる場合は、ナレッジ検索サービスを呼び出す前に入力エラーを返します。有効な検索語で該当記事がなければ、正常応答として空の一覧を返します。

公開済み・未削除・テナント・プロジェクトの既存条件を、件数を制限したクエリで再利用します。件数は 1〜20 の整数、既定値は 10 件です。検証済みの件数を、並び順を指定したクエリの取得行数の上限として渡します。MCP の応答は取得分で完結するため、総件数の集計は省略できます。総件数を使う既存の呼び出し元には従来の形式で返します。

### 詳細取得 {#detail-lookup}

プロジェクトコードを必須引数とするクエリメソッドを追加し、MCP のツールからはそれだけを使います。プロジェクトコードが省略可能だと、引数を1つ渡し忘れただけで検索範囲がテナント全体に広がるためです。DB でテナントコード、プロジェクトコード、記事 ID、公開状態、削除状態を照合し、範囲外の記事と存在しない ID は同じツールエラーに変換します。

### 結果のサイズと日時 {#result-size}

抜粋は 300 Unicode コードポイントを上限とします。詳細本文の上限はツールのオプションとし、暫定の既定値を 102,400 コードポイントとして、試験導入のクライアントでのトークン使用量を測ってから確定します。各結果に、抜粋または本文を切り詰めたかを示す真偽値 `truncated` と、記事全文への参照先を含めます。

両ツールの必須項目 `updatedAt` には `updatedAt ?? createdAt` を設定します。一度も編集されていない公開記事では作成日時を返します。

### 個人アクセストークンによる認証 {#pat}

社内試行では `read` スコープの個人アクセストークン（PAT）を Bearer として使います。OAuth に基づく MCP の認可フローへの対応は後の段階で扱います。

- アプリは MCP の各リクエストで、ほかの認証処理より前に PAT を検証します。失効状態を保存するリージョンの DynamoDB テーブルを主キーで照会し、GetItem に `ConsistentRead: true` を指定して、ハッシュ・有効期限・失効状態を確認します。
- 失効 API は書き込み完了後にだけ成功を返すため、失効したトークンによる次のリクエストは失敗します。
- 既存のスコープ判定のガードはアプリのグローバルなガードの1つなので、ガードの連鎖は MCP のハンドラーではこれを実行しません。連鎖はリクエストのパスではなく、サーバーが付与したルートメタデータで MCP のハンドラーを識別します。テナントの制約と PAT のプロジェクト制約は、代わりにモジュールが手順 6 で適用します。ツールを使えるかどうかは、このガードではなく、モジュールの[アクセスの確認](#default-access-policy)で決まります。
- モジュールのアクセスの確認では、検証済みの PAT の利用者情報と現在のプロジェクト権限を使い、検証済みの PAT 情報がないリクエストは拒否します。ツール呼び出しでは登録済みの読み取りツールであることも確認します。REST には既存のメソッド判定を適用します。

新形式の発行を有効にする前に、同じ PAT を受け付ける全 API の全稼働バージョンに、新形式の読み取りと宛先照合を配備し、旧 PAT を許可する既存 REST ルートを明示します。旧レコードの識別には、切り替え前の発行日時など信頼できる発行情報を使います。MCP を利用する場合は宛先を明示したトークンを新規発行します。発行開始後は、トークンが有効な間この照合を維持します。

試験導入では、組み込みアプリの既存 PAT 発行 API を拡張します。要求された宛先・スコープ・テナントやプロジェクトの範囲が、発行者に付与を認めた範囲内かを照合します。発行者の認証には、[利用者自身による発行](#self-service-issuance)に記載のとおり、サインインのセッションだけを使います。一般用 MCP の場合は、形式バージョンと `audiences: ['https://mcp.example.com']` を、トークンのハッシュ・有効期限・利用制限と同じレコードに一度の書き込みで保存し、成功後に資格情報を返します。 切り替え後に発行するすべての許可情報は現在の形式バージョンを使い、`allowedTools` と `dataScope` を保存します（範囲を絞らない場合は null）。切り替え後、従来の REST 用発行要求で宛先が省略された場合は、サーバー側で設定した REST 専用の宛先を持ち、両方の項目が null の新形式の PAT を発行します。切り替え前にこれらの PAT を受け付けていた REST ルートに同じ宛先を設定し、移行中は旧 PAT の許可設定も維持します。宛先に空値を明示した発行要求は HTTP 400 で拒否します。

PAT のハッシュ・有効期限・失効を検証する際に、同じ読み取りで発行時の許可情報を取得します。検証した宛先と利用制限を、サーバーが管理するリクエストコンテキストに格納します。REST のルートでは、例の `readVerifiedPat` は、共有の認証ガードが通過させたリクエストからその結果を読み取ります。MCP のハンドラーでは先に通過を判定するガードがないため、プロバイダーが手順 5 で `readVerifiedPat` を呼び、ミドルウェアが保存した非公開の結果を読み取ります。モジュールは、宛先を照合した後にだけ認証済みの利用者情報を設定します。

```typescript
import { Injectable } from '@nestjs/common'
import type { Request } from 'express'
import type { AccessTokenPrincipal, AccessTokenPrincipalProvider } from '@mbc-cqrs-serverless/mcp'
import { readVerifiedPat } from './pat-auth' // Reads the result stored by the authentication middleware (認証のミドルウェアが保存した結果を読む)

@Injectable()
export class KnowledgePatPrincipalProvider implements AccessTokenPrincipalProvider {
  async getPrincipal(request: Request): Promise<AccessTokenPrincipal | null> {
    const pat = readVerifiedPat(request)
    if (!pat?.audiences?.length) return null

    return {
      id: pat.userId,
      audiences: pat.audiences,
      scopes: pat.scopes,
      tenantCode: pat.tenantCode,
      projectCode: pat.projectCode,
      allowedTools: pat.allowedTools, // The verifier has rejected missing or empty values (欠落や空の値は検証器が拒否済み)
      dataScope: pat.dataScope,
    }
  }
}
```

ヘルパーは発行時に制限がないと確認できた項目を明示的に null で返し、検証先の障害はエラーとして伝えます。アダプターはトークンを再取得せずに検証結果を変換します。REST では共通の宛先照合の後に、従来のメソッド・権限の判定を行います。

## 運用 {#operations}

| 項目 | 要件 |
| --- | --- |
| 監査ログ | 拒否したリクエストを含め、リクエストごとに、リクエスト ID、利用者（特定できた場合）、テナント、プロジェクト、メソッド、ツール名、結果、HTTP ステータス、リクエストを終了した段階、処理時間を構造化ログで1件記録します。障害の場合はエラーの種類も記録します。トークン、検索語、記事本文は記録しません。検索語の代わりに、検索語の長さと結果件数を記録します。`diagnosticLogPrivacy` を有効にしている場合は、「ログとオプションの検証」で説明するとおり、利用者とエラーの種類を記録しません。 |
| アダプターのログ | 現在の core の `createHandler` は `LOG_LEVEL` を Lambda のアダプターにそのまま渡し、debug レベルではアダプターが生のイベントと応答を記録します。これには `Authorization` ヘッダー、CloudFront のオリジン用ヘッダー、検索語、記事本文が含まれます。発行の応答には一度だけ表示するトークンの値が含まれるため、MCP のエンドポイントでもトークンの発行 API でも、どのログレベルでもこれらを記録してはいけません。そのため、[core のブートストラップへの変更](#core-bootstrap-changes)に記載のとおり、core の `createHandler` は既定でイベントも応答も記録しないロガーを使い、MCP のラッパーと共有の認証ガードは生のイベントの記録が有効なら起動しません。API Gateway の実行ログには要求と応答の本文が含まれるため、MCP またはトークンの発行を担う API Gateway のステージでは data tracing を無効にし、アクセスログはリクエスト ID・ステータス・エラーの種類などの項目に限ります。AWS WAF のログとサンプリングしたリクエストにはリクエストのヘッダーが表示されるため、CloudFront とステージの両方のウェブ ACL で AWS WAF のデータ保護を設定して `Authorization` ヘッダーとオリジン用ヘッダーの値を置き換え、WAF のログ設定にも両ヘッダーを伏せるフィールドとして追加します。SQL インジェクションとクロスサイトスクリプティングの規則は、一致したリクエストの部分を `ruleMatchDetails` に記録し、本文の場合は検索語の一部になり得ます。ログの伏せ字は本文を対象にできないため、両方のウェブ ACL のデータ保護で `BODY` のフィールドも置き換えの対象とし、規則の一致の詳細を除外しません。 |
| ログの保存 | アプリの CloudWatch Logs のロググループを使い、保持期間はインフラのコードで設定します。 |
| メトリクスとアラーム | ツールごとのリクエスト数、想定内のツールエラー数、タイムアウト数、処理時間と、段階ごとの障害数、入口での 404 と Origin による 403 の拒否件数、Lambda の初期化時間、遅延完了の件数、不正な許可情報の件数、期限切れトークンの後処理の失敗、発行の失敗、オリジン用の秘密の値を利用できるかどうかを出力します。API Gateway が生成するエラーはモジュールには届かないため、専用の API ごとに、API Gateway 自身の 4XX・5XX の件数も出力します。API Gateway の標準メトリクスにはスロットリングの件数がないため、`$context.status` と `$context.error.responseType` を含むステージのアクセスログを出力し、応答の種類が `THROTTLED` のエントリーをメトリクスフィルターで数えてスロットリングの件数として出力します。API Gateway の 4XX・5XX・スロットリングの件数、5xx 応答・障害・タイムアウト・認証失敗・入口での拒否の増加、5秒を超える初期化時間、不正な許可情報、後処理の失敗または24時間成功していない状態、発行の失敗、利用できないままのオリジン用の秘密の値、ブートストラップの失敗でアラームを上げます。遅延完了の件数は下限値のため、アラームは設定しません。CloudFront のウェブ ACL が遮断したリクエストは API Gateway に届かないため、両方のウェブ ACL について、AWS WAF の `BlockedRequests` のメトリクスを規則ごとに出力し、増加でアラームを上げます。 |
| レート制限 | MCP 専用のリージョン REST API または非公開の REST API にステージ単位のスロットリングを設定します。トークン単位の制限は第1段階では対象外です。API Gateway のアカウント単位のレートとバーストの上限は、既存の REST API を含むリージョン内のすべての API で共有されるため、MCP のステージの上限は、既存の API の測定したピークと合わせてもその上限を下回る値にし、値と測定したピークをインフラのコードに記録します。負荷試験では、MCP の API と既存の REST API に同時に負荷をかけ、既存の API が 429 を返さないことを確認します。 |
| トークンの運用 | 利用者が発行するトークンの上限、利用者による更新と失効の手順、漏えいしたトークンを管理者が失効する手順を文書化します。 |

## 導入順序と受け入れ条件 {#acceptance}

1. まずモジュールと `search_knowledge` を実装し、試験導入のクライアントから 2026-07-28 版のプロトコルと PAT を使って、ツール一覧の取得と検索が成功することを確認します。期限切れのトークンと所属解除後の利用者は次の呼び出しで拒否します。 有効な PAT で `tools/list` と `tools/call` の成功を確認し、失効 API が成功を返した直後に同じ PAT で両方を再実行します。テストに待機やリトライを入れず、どちらもツール実行前に認証が拒否されることを確認します。 HTTP 結合テストでは、各リクエストで PAT 検証が1回だけ行われ、ロールのリゾルバーとハンドラーのコンテキストに検証済みの PAT の利用者情報が渡ることも確認します。試験導入のクライアントが明記した SDK のリリースと交渉の設定で公式の MCP クライアント SDK を接続し、最初のリクエストが `server/discover` であり、 2026-07-28 版と `tools` の機能を受け取り、`initialize` に切り替えずに `tools/list` と `tools/call` まで完了することを確認します。有効な認証情報のない `server/discover` が 401 を返し、2026-07-28 版のヘッダー付きの `initialize` が `-32601` 付きの HTTP 404 を、`MCP-Protocol-Version` のない `initialize` が 400 を返すことを確認します。
2. プロトコルの処理を検証します。`Mcp-Method` または `Mcp-Name` がボディと異なるリクエストは `HeaderMismatch` 付きの 400、`MCP-Protocol-Version` がない、または未対応の版のリクエストは 400、CloudFront 経由の GET・DELETE・PUT・PATCH には、モジュールが 405 を返すことを確認します。ヘッダーと `params` が正しく、`id` が `null` または `1.5` の `tools/list` のリクエストは、`-32600` 付きの 400 になることを確認します。`Mcp-Session-Id` ヘッダー付きのリクエストは、許可したオリジンからブラウザーがプリフライトの後に送った場合も含めて、通常どおり処理され、応答にセッション ID が含まれないことを確認します。オリジン用ヘッダーのないオリジンへの直接のリクエストは、OPTIONS を含むどのメソッドでも、ステージのウェブ ACL によって 403 で遮断されることを確認します。ウェブ ACL のないテスト用のステージでは、メソッドの確認とプリフライトの処理より前に入口で 404 になることを確認します。CloudFront 経由では、許可したオリジンからの OPTIONS に、ラッパーが [CORS](#cors) のプリフライトのヘッダーで応答することを確認します。`params._meta` がこの版のスキーマを満たさないリクエストは `-32602` 付きの 400 に、`jsonrpc` の値が誤ったリクエストオブジェクトは `-32600` 付きの 400 になることを確認します。ヘッダーは正しく、ボディから `params._meta["io.modelcontextprotocol/protocolVersion"]` だけを省いたリクエストが `-32602` 付きの 400 に、`id` のない `tools/list` が `-32600` 付きの 400 に、この版が Streamable HTTP のトランスポートで定めない通知のメソッドが `-32601` 付きの 404 になることを確認します。実際の `createHandler` を通して、資格情報のない GET が 405、`MCP-Protocol-Version` も資格情報もない POST が 400、形式の正しい資格情報のない POST が 401 になることを確認します。スタブのプロバイダーで手順 5 を失敗させ、ツールのハンドラーが1つも動かないことを確認します。利用者情報のないリクエストを拒否するアプリのグローバルなガードを登録し、それが REST のルートでは動き、MCP のハンドラーでは動かないため、上の GET と POST が引き続き 405 と 400 になることを確認します。ほかのハンドラーがモジュールのルートのメタデータを持つ場合に、ブートストラップが失敗することを確認します。REST ではグローバルなガードで、MCP では `accessPolicy.canAccess` の同じ規則で利用者を停止し、その利用者が REST のルートで拒否され、MCP のエンドポイントで 403 になることを確認します。CloudFront のウェブ ACL に IP の許可リストの規則を置き、同じ有効な PAT で公開 URL を通して、許可リストにあるアドレスからのリクエストが成功し、許可リストにないアドレスからのリクエストが関数に届く前に遮断されることを確認します。`private-rest-api` の公開経路では、リソースポリシーに `aws:VpcSourceIp` の規則を置き、VPC 内の許可リストにあるアドレスとないアドレスから同じことを確認します。許可したオリジンから不正な JSON とサイズ上限を超える本文を送り、それぞれ `-32700` 付きの 400 と 413 になり、どちらにもモジュールの CORS ヘッダーと監査ログが付くことを確認します。6 MB を超える本文を送り、関数が呼び出されず、API Gateway のメトリクスがそのエラーを数えることを確認します。実際の `createHandler` を通して、`imports` のモジュールがエクスポートするサービスを注入したツールが動くこと、`MCP_API_ID` を未設定にしてもエントリーポイントの読み込みは完了し、その後ブートストラップが reject すること、MCP のルートの不正な JSON が監査ログ付きで `-32700` になること、既存の REST ルートが引き続き同じサイズ上限で JSON と URL エンコードの本文を解析することを確認します。許可外のオリジンからの、本文が 6 MB 未満の同じリクエストは、`-31001` 付きの 403 になることを確認します。
3. 次に `get_knowledge` を追加し、別テナント、同一テナントの別プロジェクト、下書き記事を使って検証します。両プロジェクトに所属する利用者でも、検索と ID による詳細取得の両方で、接続先 URL のプロジェクトの記事だけを取得できることを確認します。 未編集の公開記事について、検索・詳細の両方で出力スキーマ検証に成功し、`updatedAt` が作成日時と一致することを確認します。編集後は両方が記録された更新日時を返すことも確認します。
4. 許可元の認証済みクライアントと Origin のない認証済み CLI は利用できます。許可外・不正な Origin はツール実行前に 403 と JSON-RPC エラー `-31001` とし、Origin を省略しても無効なトークンの認証が失敗することを確認します。 クライアントが使う URL（`cloudfront` の公開経路では CloudFront のディストリビューション）に対し、API と異なる許可済みオリジンのブラウザーから MCP ヘッダー付きで検索します。ラッパーが OPTIONS に応答し、認証付き POST が続き、ブラウザーの JavaScript で検索結果を読めること、POST の応答にそのオリジンを値とする `Access-Control-Allow-Origin` と `Vary: Origin` が付くこと、認証情報のない 401 などのエラーの応答もブラウザーの JavaScript で読めることを確認します。許可外のオリジンからのプリフライトには `Access-Control-Allow-Origin` ヘッダーが返らないことも確認します。CloudFront 経由でも、許可外のオリジンからのプリフライトと POST に `Access-Control-Allow-Origin` ヘッダーが返らないことを確認します。管理者向けエンドポイントが非公開の REST API の場合は、インターフェース VPC エンドポイント経由で同じプリフライトの確認を行い、成功した POST とエラーの応答のどちらもブラウザーの JavaScript で読めること、応答に `Vary: Origin` が付くことを確認します。許可するオリジンが1つの場合は、プリフライトが成功した POST にステージのスロットリングで 429 を返させ、ページから読めることを確認します。代わりにプリフライトをスロットリングさせ、POST が送られず、試験導入のクライアントがネットワークエラーを報告することを確認します。非公開の REST API では `Origin` と MCP ヘッダーの、CloudFront 経由ではオリジン用ヘッダーの大文字小文字を変えて送り、同じ結果になることを確認します。許可するオリジンが2つの場合は、ステージのスロットリングで 429 を返させ、試験導入のクライアントが2回再試行してからエラーを報告すること、API Gateway のスロットリングのアラームが上がることを確認します。MCP の関数をリクエストの処理前に終了させ、許可するオリジンが1つの場合はブラウザーが JSON-RPC エラーのない 5xx を読めること、2つの場合はネットワークエラーになること、どちらの場合も試験導入のクライアントが再試行し、`-31003` 付きの 503 は再試行しないことを確認します。認証エラーではスロットリングの件数が増えないことを確認します。非公開の REST API で許可外のオリジンから POST を送り、core の bootstrap がすべてのオリジンに CORS を許可していても、403 に `Access-Control-Allow-Origin` ヘッダーが付かないことを確認します。非公開の REST API でコールドスタートが `toolTimeoutMs` を超えるようにし、ラッパーが返す 504 の `-31004` の本文をブラウザーの JavaScript で読めること、試験導入のクライアントが再試行しないことを確認します。非公開の REST API で `ready` を reject させ、ラッパーが返す 503 の `-31003` の本文をブラウザーの JavaScript で読めることを確認します。ローカル開発では、`local` の公開経路でコールドスタート時の 504 の確認を繰り返します。
5. A・B 両プロジェクトのメンバーに、A 限定の MCP 用読み取り PAT を発行します。A では一覧と検索が成功し、B では一覧を経由しない直接呼び出しを含めて 403 と `-31001` になることを確認します。未登録のツール名には、利用者が使えないツールと同じ、JSON-RPC エラー `-32602` 付きの 403 が返り、試験導入のクライアントが利用できないツールとして報告することを確認します。非所属の利用者の `tools/call` の 403 には `-31001` が付き、アクセス拒否として報告されることを確認します。ツールの `requiredScopes` のスコープを持たないトークンでは、そのツールが一覧に表示されず、直接呼び出すと 403 と `-32602` になることを確認します。宛先が一致する REST ルートで、REST 用の読み取り PAT では書き込みができないことを確認します。
6. 利用者自身に MCP 用トークンを発行させます。`search_knowledge` に限定したトークンでは一覧にそのツールだけが表示され、`get_knowledge` を直接呼び出すと 403 と `-32602` になることを確認します。カテゴリー X に限定したトークンでは、検索結果にカテゴリー Y の記事が含まれず、カテゴリー Y の記事 ID を指定すると存在しない場合と同じツールエラーになることを確認します。利用者がカテゴリー X の閲覧権限を失った後は、再発行しなくても同じトークンで X の記事を取得できなくなることも確認します。空の `scopes` または未知のスコープを含む要求は 400、利用者が付与できないスコープを含む要求は 403 になることを確認します。発行中にロールのリゾルバーを失敗させ、403 ではなく 503 になり、トークンの保存先の障害と同じく、利用者 ID を含むエラーログと障害数のメトリクスの増加になることを確認します。 発行要求の表の各応答を確認します。利用者の現在の権限外のプロジェクト・ツール・カテゴリーと管理者向けの宛先は 403、空のツール一覧やデータ範囲、未定義のデータ範囲のキー、2つの宛先と `allowedTools` の同時指定、REST 用の宛先での絞り込み、上限を超える有効期限は 400、有効なトークン数の上限を超える要求は 409 になることを確認します。残り1件の状態で2件の発行要求を同時に送り、1件だけが成功することを確認します。カウンターの項目がまだなく上限が1の利用者でも同じことを確認します。未知のツール名や宛先は 400 になることを確認します。利用者のサインインのセッションではなく、範囲を絞った MCP や REST の PAT で認証した発行要求は、共有の認証ガードで 401 になり、トークンが発行されないことを確認します。同じ要求の本文が解析できても検証に失敗する場合は 400 ではなく 401 になり、不正な JSON の場合は本文パーサーで 400 になり、どちらでもトークンが発行されないことを確認します。期限切れのトークンを失効させてから後処理を実行し、カウンターが1回だけ減ることを確認します。カウンターが上限に達し期限切れのトークンがある状態で、定期処理と発行を同時に実行し、発行が成功し、そのトークンについてカウンターが1回だけ減ることを確認します。宛先を指定しない REST 用の発行を含め、発行したすべての許可情報が現在の形式バージョンで、範囲を絞らない項目に明示的な null を保存していることを確認します。テナントとプロジェクトを指定しない利用者自身の発行要求は 400 で拒否し、要求したプロジェクトに所属していない `system_admin` には 403 を返すことを確認します。セルフサービスの発行に null のテナントを送ったシステム管理者には 400 を返すことを確認します。期限切れトークンの後処理を失敗させ、失敗のメトリクスとアラームが上がることを確認します。そのルールを無効にし、24時間のアラームが上がることを確認します。後処理の関数をメトリクスの出力前に例外で失敗させ、`Errors` のアラームが上がり、イベントが失敗時の送信先に届くことを確認します。SQL インジェクションの規則に一致する検索語を送り、WAF のログの `ruleMatchDetails` に置き換えた値が表示されることを確認します。カウンターが上限に達し、利用者のトークンの1つが期限切れで後処理前の状態でも、発行が成功することを確認します。その後処理を失敗させ、HTTP 503、エラーログの記録、後処理の失敗のメトリクスの増加を確認します。Web アプリの実際のサインインで得たトークンで、発行・一覧・失効が成功することを確認します。障害対応の手順に従います。`AdminDisableUser` の後に利用者がサインインし直せないこと、利用者の既存の PAT が所属を外した後は MCP のエンドポイントで 403 に、失効後は 401 になること、2つのテナントのトークンと `tenantCode` が null のトークンを持つ利用者でも、システム管理者の一覧と失効の後に利用者の有効なトークンが残らないことを確認します。サインアウトした Cognito のトークンで REST 用のトークンを発行し、設定した有効期間の経過後の一覧がそれを見つけて失効することを確認します。有効期間を短くする前の Cognito のトークンでも REST 用のトークンを発行し、サインアウトの1日後の一覧がそれを見つけて失効することを確認します。PAT と `issuanceAppClientIds` に含まれないアプリクライアントのトークンが管理者用の一覧のルートで 401 になることを確認します。テナントの管理者による利用者の一覧にはそのテナントのトークンだけが、システム管理者の一覧には `tenantCode` が null のトークンも表示されること、ほかのテナントの管理者には空の一覧が返ること、作成日時の下限で一覧が絞られること、ほかのテナントのトークンだけを数ページ分持つ利用者に対しても、トークンを持たない利用者に対しても、テナントの管理者に同じ応答（カーソルのない空の一覧）が返ること、1ページに収まらない一覧でカーソルをたどると最後のページに届くこと、発行が成功を返した直後に送った一覧にそのトークンが含まれること、失効したトークンや期限切れのトークンが次の一覧でそのように示されること、`tenantCode` が null のトークンとこの設計より前に発行された REST 用の PAT がシステム管理者の一覧に現れること、どの一覧にも秘密の値が含まれないこと、同じ名前の2つのトークンをそれぞれ一覧のトークン ID で失効できることを確認します。`issuanceAppClientIds` に含まれるアプリクライアントの `AccessTokenValidity` を 2 時間にしてデプロイ時の確認が失敗することを確認し、`IdTokenValidity` でも同じことを確認します。利用者自身の一覧、管理者の一覧、404 で拒否された失効、403 で拒否された発行について、操作した利用者とトークンの持ち主付きの監査ログを確認します。トークン一覧にトークンの値が含まれないことを確認します。利用者が自分のトークンを失効でき、ほかの利用者のトークンの一覧表示や失効の要求は 404 になることを確認します。利用者本人またはそのテナントの管理者が失効した直後のリクエストは 401 になり、別のテナントの管理者は失効できないことも確認します。トークンの保存先で発行をスロットリングさせた場合と、競合する書き込みでトランザクションが取り消され続けるようにした場合のそれぞれで、503、取り消しの理由を含むエラーログ、発行の失敗のメトリクスの増加を確認します。409 はカウンターが上限に達している場合にだけ返ることを確認します。MCP の関数とは別の、既定の `createHandler` を使い、`lambdaApi` とも別の発行用の関数で `LOG_LEVEL` を `debug` にしてトークンを発行し、その関数のログにも API Gateway のログにもトークンの値が現れないことを確認します。その関数に `logRawEvents: true` を設定し、共有の認証ガードが起動しないことを確認します。テナントを null にしたトークンを要求したテナントの管理者には 403 が返ることを確認します。発行のトランザクションがコミット後に時間切れになるようにし、再試行でトークンが1つだけ保存されて返ることを確認します。テナントのないトークンはシステム管理者なら失効でき、テナントの管理者は失効できないことを確認します。管理者が発行したトークンを失効しても、利用者のカウンターが変わらないことを確認します。システム管理者が管理者のルートでテナントを null にした管理用のトークンを発行できること、`tenantCode` のない要求がどちらのルートでも 400 になること、管理者がトークンをほかの利用者に紐づけられないこと、最大の有効期間を超える管理者の発行が 400 になり、管理者の上限を超える発行が 409 になることを確認します。その管理者のトークンを失効した後、または期限切れになって後処理が動いた後に、管理者が再び発行できることを確認します。
7. 起動時の規則に挙げた各設定で起動に失敗することを確認します。対象は、`x-mcp-header` を宣言した `inputSchema` を持つツール、ツール名の重複、`read` 以外の操作区分、空の `requiredScopes`、`roleResolver` なし、空の `audience`、`:tenantCode` か `:projectCode` を含まない `path`、`allowedApiIds` なし、`allowedApiIds: [undefined]` や `['']`、空白だけの `audience`、`allowedOrigins` の `*`・ワイルドカードを含む値・ローカル開発以外での `http` のオリジン、`exposure` の未指定、オリジン用ヘッダーがない、ヘッダー名が空、`secretArn` が不正、または `versionIds` が0個か3個の `cloudfront`、VPC エンドポイントの ID がない、または空の ID を含む `private-rest-api`、デプロイした Lambda 関数での `local`、NaN・0・-1・1500.5・22001 の `toolTimeoutMs`、`cognito` のない `McpCognitoPrincipalProvider`、`issuer` が空白か、`allowedAppClientIds` が `[]` や `['']` の `cognito`、`[]` の `requiredEndpointRoles`、`requiredEndpointRoles` の未指定です。0 と NaN の `toolTimeoutMs` では、MCP へのリクエストが 504 ではなく `-31003` 付きの 503 になることも確認します。`requiredRoles` が空のツールは、プロジェクトの所属メンバー全員が使えることを確認します。1つのツールに限定した `system_admin` のトークンでは、ほかのツールを呼び出せないことを確認します。`requiredEndpointRoles: ['system_admin']` のエンドポイントで、グループ由来の `system_admin` を持つメンバーが、`requiredRoles` が空のツールは使え、`knowledge_admin` を必要とするツールでは 403 になることを確認します。グループ経由でだけ `system_admin` を持つメンバーは `tools/list` でも `tools/call` でも `requiredRoles` を回避できず、直接 `system_admin` を持つメンバーは回避できることを確認します。ツールが宣言していないキーをデータ範囲に持つトークンでは、そのツールが一覧に表示されず、直接呼び出すと 403 と `-32602` になることを確認します。プロジェクトに所属していない `system_admin` と、範囲を絞っていない有効なトークンを持つ非所属の利用者は、どちらも `tools/list` で 403 になることを確認します。ロールの取得に失敗した場合は `-31003` 付きの 503 になり、ハンドラーが実行されず、段階とスタックのフレームを含む error レベルのログが記録され、障害数のメトリクスが増えることを確認します。 常に true を返す認可ポリシーを登録しても、非所属の利用者、必要なロールを持たないメンバー、`allowedTools` やスコープの範囲外のトークンは、一覧と呼び出しの両方で拒否されることを確認します。`canAccess` が false を返す認可ポリシーでは 403 と `-31001`、`canUseTool` が false を返すポリシーでは直接呼び出しが 403 と `-32602` になることを確認します。ポリシーが `context.principal.dataScope` を null にしたり、ツールの記述子の `requiredRoles` を変更したりしようとすると、オブジェクトが凍結されているため例外が送出されることを確認します。そのリクエストは 500 になり、次のリクエストでは元の値が使われることを確認します。ツールに注入したサービスは引き続き動作することも確認します。`canUseTool` が1つのツールに false を返すポリシーでは、そのツールだけが `tools/list` から除かれ、一覧の取得自体は成功することを確認します。例外を送出するポリシーでは、一覧と呼び出しのどちらも HTTP 500 になり、エラーがログに記録されることを確認します。
8. 現在の形式バージョンで、`allowedTools` や `dataScope` が欠落した許可情報、空の一覧や空のオブジェクトを設定した許可情報、`{ categoryIds: [] }` を設定した許可情報を保存し、いずれも `tools/list` と `tools/call` で検証器が 401 を返すことを確認します。範囲を絞った MCP 用トークンが REST ルートで 401 になることを確認します。既存 REST の API 経由で MCP のパスに有効な MCP の POST を送り、PAT を照会せずに認証の前で HTTP 404 になることを確認します。`requestContext.apiId` がないリクエストも 404 になることを確認します。アプリの PAT 検証のミドルウェアをすべてのルートに登録した状態でも同じことを行い、トークンの照会が発生しないことを確認します。これらのリクエストは、既存 REST の API のオーソライザーが受け付ける認証情報で送り、Lambda 関数まで届くようにします。大文字小文字を変えたパス、末尾にスラッシュを付けたパス、スラッシュを重ねたパス、パラメーター内のエンコードされたスラッシュを含むパーセントエンコードしたパスと、`pathParameters.proxy` からパスを得る REST API のプロキシ統合のイベントでも同じことを行い、いずれも 404 になりトークンの照会が発生しないことを確認します。ラッパーを通らずに MCP のパスに届いたリクエストは 500 になり、エラーがログに記録されることを確認します。宛先があり、形式バージョンがないか未知の許可情報は 401 になることを確認します。不正な許可情報ごとに、トークン ID と理由を含む error レベルのログと、不正な許可情報のメトリクスの増加を確認します。専用の MCP API 経由でアプリのほかのルートにリクエストを送り、関数を呼び出さずに API Gateway が拒否することを確認します。関数と統合した包括リソースを持つテスト用のステージでは、NestJS より前にラッパーが 404 を返すことを確認します。アプリに包括ルートを登録した状態で、スラッシュを重ねたパス、先頭のスラッシュを重ねたパス、パーセントエンコードした文字を含むパスで MCP のパスを専用の MCP API 経由で送り、NestJS より前に 404 になり、ほかのハンドラーが実行されないことを確認します。同じ関数に SQS のイベントを送り、ラッパーがそのまま内側のハンドラーに渡すことを確認します。確認済みの MCP へのリクエストの後と、SQS のイベントの後に、それぞれラッパーを通らない MCP へのリクエストを送り、どちらでもそのリクエストが 500 になることを確認します。モジュールに渡したものとは別のオプションのオブジェクトでラッパーを作成し、モジュールが起動に失敗し、MCP へのリクエストが 503 になることを確認します。MCP のパスへの Lambda の関数 URL のイベントと Application Load Balancer のイベント、`requestContext.apiId` のないプロキシ統合のイベントを送り、いずれも 404 になることを確認します。ルートモジュールが `McpModule` を読み込まない REST の関数はラッパーなしで起動し、`McpModule` を読み込むルートモジュールをラッパーなしで使う関数は起動に失敗することを確認します。MCP のパスに一致し、MCP のルートより先に登録されるワイルドカードのルートを持つコントローラーをアプリに登録し、専用の API 経由で正しい MCP の POST を送り、404 になり、そのワイルドカードのハンドラーが実行されないことを確認します。IAM ロールで、許可された API ID と VPC エンドポイント ID を名乗るイベントを使って MCP の関数を直接呼び出し、Lambda が呼び出しを拒否することを確認します。`AdministratorAccess` を持つロールでも呼び出しが拒否されること、リソースポリシーがほかのプリンシパルを許可している場合や拒否が欠けている場合にデプロイ時の確認が失敗すること、定期的な後処理と設定したイベントソースが引き続きそれぞれの関数に届くことを確認します。CSV の取り込みなど既存の Step Functions のワークフローを実行し、そのタスクが引き続き `lambdaApi` を呼び出せることを確認します。ステートマシンが MCP または発行用の関数を呼び出し先にしている場合に、デプロイ時の確認が失敗することを確認します。MCP の関数と共有の認証ガードを有効にした関数で、アプリのガードを `APP_GUARD` で登録するとブートストラップが失敗し、core のガードの連鎖に追加すると共有の認証ガードの後に実行されることを確認します。MCP も共有の認証ガードも採用しないアプリでは、core の更新後も `APP_GUARD` で登録したガードが実行されることを確認します。グローバルなガードが拒否したリクエストでは認証のガードが実行されず、共有の認証ガードなら 401 で拒否する MCP の PAT でも 404 になることを確認します。`lambda:InvokeFunction` を持つ IAM ユーザー、エイリアスの ARN、`lambda:InvokeAsync` を持つロールによる `InvokeAsync` で同じ呼び出しを行い、すべて拒否されることを確認します。関数を管理アカウントにデプロイした場合や、サービスコントロールポリシーがアカウントに適用されていない場合に、デプロイ時の確認が失敗することを確認します。 `allowedTools` と `dataScope` を持たない、確認済みの移行前のレコードと以前の新形式の REST 用許可情報が、従来の REST ルートで引き続き成功することを確認します。
9. 21 件以上が一致するデータで、件数省略時の DB 取得は最大 10 行、1 件指定なら最大 1 行になることを確認します。0、21、小数は DB 照会前に拒否します。補助平面の文字を含む抜粋・本文で、上限ちょうどと超過時の長さ、切り詰めフラグ、全文への参照先を確認します。

   空文字と空白だけの検索語は入力エラーとなり、ナレッジ DB への照会が0回であることを確認します。前後に空白がある語は空白を除いた語と同じ結果になり、有効な語で一致がなければ空の一覧になることも検証します。

   ナレッジ DB を障害状態にした場合、ハンドラーがスキーマ検証に失敗する出力を返した場合、ハンドラーがツールのタイムアウトを超えた場合に、それぞれ JSON-RPC エラー `-32603`・`-32603`・`-31004` 付きの HTTP 500・500・504 になることを確認します。あわせて、リクエスト ID・段階・ツール名に加え、500 では例外の種類・`code`・スタックのフレーム、504 では期限の時点で実行していた段階を含む error レベルのログ、障害数とタイムアウト数のメトリクスの増加、監査ログの記録を確認します。Lambda のタイムアウトをツールのタイムアウトに近づけても、モジュールが 504 を返し、ログと監査ログが記録されることを確認します。試験導入のクライアントが 500 と 504 の応答をエラーとして扱うことを確認します。DB のエラーメッセージの2行目と、スタックのフレームに見える行に検索語を含めても、スタックのフレームを含め、エラーログに検索語が含まれないことを確認します。スキーマの検証による 500 では、失敗したキーワードとスキーマのパスが値を含まずにログに記録されること、秘密の文字列を持つ動的なキーの出力でそのキーがログに入らないこと、DB の障害ではドライバーのエラー名が記録されることを確認します。ハンドラーに Lambda のタイムアウトを超える同期のループを実行させ、`Task timed out` のアラームが上がることを確認します。ハンドラーに期限を超えるブロッキング処理をワーカースレッドで実行させ、モジュールがそのスレッドを終了させて `-31004` 付きの 504 を返すことを確認します。`context.signal` を無視して 504 を返した後に reject するハンドラーで、未処理の reject が発生しないことを確認します。動き続けるウォームな実行環境では、例外の種類とスタックのフレームを含む error レベルのログと、遅延完了のメトリクスの増加を確認します。期限後に成功したハンドラーでは、代わりに warning レベルのログになります。ロールの解決が期限後に成功するようにし、504 が返り、ハンドラーの呼び出しとナレッジ DB への照会がどちらも起きないことを確認します。PAT の検証器・ロールのリゾルバー・アクセスポリシーをそれぞれ期限後に reject させ、未処理の reject が発生せず、ウォームな実行環境では段階と例外の種類を含む error レベルのログが記録されることを確認します。`INTERNAL_ONLY` のような英大文字の語を含め、検索語を含む `code` を持つ例外を発生させ、ログに検索語ではなく `other` が記録されることを確認します。API Gateway が生成した 504 を受けた試験導入のクライアントが、モジュールの 504 と区別して報告することを確認します。シグナルを DB の呼び出しに渡すハンドラーでは、期限にその呼び出しが止まり、`context.signal` に登録した abort のリスナーが実行されることを確認します。モジュールがログを記録する前にライブラリーにスタックを整形させ、ログに `stack unavailable` が記録され、メッセージの文字列が含まれないことを確認します。ロールのリゾルバーを遅らせて `toolTimeoutMs` の大半を使わせても、API Gateway のタイムアウトより前に 504 で終わることを確認します。存在しない記事では、引き続き想定内のツールエラーが HTTP 200 で返ることを確認します。トークンのデータ範囲外の記事でもまったく同じツール結果が返り、代わりに例外を送出したハンドラーでは 500 になることを確認します。拒否したリクエストを含む監査ログに、終了した段階とステータスが記録され、トークン・検索語・記事本文が含まれないことも確認します。コールドスタート時にアプリのブートストラップが `toolTimeoutMs` より長くかかるようにし、ラッパーが NestJS にリクエストを渡さず、API Gateway のタイムアウトより前にログと監査ログを記録して 504 を返すことを確認します。`LOG_LEVEL` を `debug` にして検索を送り、ログにトークン・オリジン用ヘッダーの値・検索語・検索結果が含まれないことを確認します。`logRawEvents: true` で作成したハンドラーをラップすると、起動に失敗することを確認します。解決できないプロバイダーを登録し、プロセスが終了せず、MCP へのリクエストが `-31003` 付きの 503 と error レベルのログになること、MCP のラッパーを持たない関数で同じように起動に失敗させると REST へのリクエストと SQS のイベントがエラーで失敗することを確認します。MCP の関数のトップレベルのモジュールが初期化中に例外を送出するようにし、リクエストが API Gateway の 5xx で失敗し、`INIT_REPORT` のエラーに設定したアラームが発報することを確認します。`diagnosticLogPrivacy` を有効にしていない、MCP のラッパーを持たない関数で、依存先が一時的に使えないためにブートストラップが一度だけ失敗するようにし、その呼び出しの中でプロセスが終了し、その SQS のイベントが失敗して再試行されること、次の呼び出しがほかに失敗を出さずに新しい実行環境で成功することを確認します。不正なオプションでは新たなブートストラップが始まらず、MCP へのリクエストがすべて 503 になることを確認します。次のリクエストの処理中に、504 を返した後のハンドラーにログを記録させ、そのログに最初のリクエストの ID が付くことを確認します。そのハンドラーが呼ぶ `extractInvokeContext()` が最初のリクエストの情報を返すことを確認します。グローバルなミドルウェアの PAT の照会を期限より遅らせ、シグナルに従う照会と無視する照会のそれぞれで、API Gateway のタイムアウトより前に 504 になることを確認します。プロバイダーのコンストラクターにメッセージに秘密の値を含む例外を送出させ、ブートストラップのログにそれが含まれないことを確認します。その失敗中の SQS のイベントに対する Lambda のエラーにも、メッセージが含まれないことを確認します。環境変数が未設定で `defineMcpOptions` の関数が例外を送出するようにし、Lambda の初期化は成功し、HTTP のリクエストがすべて 503 になり、新たなブートストラップが始まらないことを確認します。MCP のラッパーを持たない関数でブートストラップの試行が確定しないようにし、その呼び出しが Lambda のタイムアウトで終わることを確認します。`diagnosticLogPrivacy` を有効にした、MCP のラッパーを持たない関数でブートストラップを一度だけ失敗させ、現在と同じくプロセスが終了せず、同じ呼び出しがブートストラップを再試行してそのイベントを処理することを確認します。MCP のラッパーをエクスポートし `diagnosticLogPrivacy` を有効にした関数でブートストラップを一度だけ失敗させ、有効にしていない場合と同じく実行環境が入れ替わること、ログ、メトリクスの次元、ランタイムに返すエラーのいずれにもエラーのメッセージ、スタックのフレーム、例外の種類が現れないことを確認します。発行の関数でこの設定を有効にしてトークンを発行・失効し、監査ログに操作した利用者の ID、トークンの持ち主の ID、トークン ID が残り、秘密の値が残らないことを、管理者によるほかの利用者のトークンの失効についても確認します。トークン ID が作られる前に拒否された発行では、記録に操作した利用者の ID、トークンの持ち主の ID、結果が残ることを確認します。MCP の関数でこの設定を有効にし、リクエストごとの監査ログに利用者もエラーの種類も残らないことを確認します。`createHandler` を使わずに作ったハンドラーと、共有の認証ガードが拒否する設定が、いずれも新たなブートストラップなしに起動に失敗することを確認します。MCP の関数で、あるプロバイダーに DB の接続を開かせ、別のプロバイダーを `NestFactory.create()` の中で失敗させます。そのリクエストが `-31003` 付きの 503 になること、次の呼び出しが監査ログ・エラーログ・ブートストラップの失敗のメトリクスを書き出してからプロセスを終了すること、その実行環境で2回目の試行が始まらないこと、その次の呼び出しが前の接続のない新しい実行環境で動くことを確認します。起動時のフックが止まって試行の上限を超える場合も、先に期限を過ぎたリクエストが 503 ではなく `-31004` 付きの 504 になることを除き、同じことを確認します。ブートストラップに `toolTimeoutMs` より長くかかるが試行の上限内に成功するようにし、最初のリクエストが 504 になること、プロセスが終了しないこと、同じ実行環境の後のリクエストが成功することを確認します。
10. 一般ユーザー用と管理者用の認証情報で各エンドポイントを検証します。一般側は一般用ツールだけを一覧に表示し、管理ツールを直接指定しても実行を拒否します。管理側は一般ユーザーの一覧取得・呼び出しをともに拒否します。管理側では、`requiredEndpointRoles` のロールを持たないメンバーが `tools/list` でも `tools/call` でも `-31001` 付きの 403 になることを確認します。直接 `system_admin` を持つメンバーはこの確認を通過し、グループ経由でだけ持つメンバーは通過しないことを確認します。権限のある管理者が `get_knowledge_draft` で担当範囲の下書きを閲覧できることを確認した後、その管理者から `knowledge_draft_reader` だけを外します。次の一覧からツールが消え、直接呼び出してもハンドラーの実行前に拒否されることを確認します。ツールのエラーと `server/discover` の結果のサーバー情報も含め、`server/discover`・`tools/list`・`tools/call` のすべての応答を、対応する版の MCP のスキーマで検証します。 管理者向けエンドポイントが非公開の REST API の場合は、まずインターフェース VPC エンドポイント経由の実際のイベントを取得し、`requestContext.identity.vpceId` にそのエンドポイントの ID が入っていることを確認します。偽造した `x-amzn-vpce-id` ヘッダーで結果が変わらないことを確認します。そのうえで、有効な管理者の認証情報を使っても VPC の外からは到達できず、インターフェース VPC エンドポイント経由のリクエストは成功することを確認します。同じ設定を公開の HTTP API の背後にデプロイし、イベントに許可した VPC エンドポイントの ID がないため、すべてのリクエストが 404 になることを確認します。そのクライアント向けに[一般ユーザー向け・管理者向けのエンドポイント](#audience-endpoints)に記載のとおりプライベート DNS を設定したうえで、同じ VPC から、既存の公開 API にそのクライアントが使う URL で引き続き到達できることを確認します。ブラウザーから、プライベートのカスタムドメイン名で非公開 API が動作することを確認します。ドメイン名アクセス関連付け、ドメイン側のリソースポリシー、ベースパスマッピング、プライベートの DNS レコードがインフラのコードで定義されていることを確認します。
11. 別 API を呼ぶ構成では、呼び出し先が元の利用者の権限外のレコードへのアクセスを拒否することを確認します。X と Y を閲覧できる利用者のカテゴリー X 限定トークンでは、別 API からカテゴリー Y のレコードが返らないことを確認します。呼び出し先がデータ範囲を適用できないツールは、そのトークンでは 403 になることを確認します。AWS WAF が必須の `cloudfront` の公開経路では、許可された MCP 呼び出しが CloudFront 経由で成功すること、テスト用の遮断ルールに一致するリクエストがエッジで止まり、WAF の遮断のアラームが上がること、有効な利用者資格情報を使ってもオリジンへの直アクセスではツールを実行できないことを確認します。オリジン用のヘッダーがない、または値が誤っているリクエストを API に直接送ると、ステージのウェブ ACL で 403 として遮断され、関数の呼び出し回数が増えないことを確認します。ウェブ ACL のないテスト用のステージでは、同じリクエストが、アプリの PAT 検証のミドルウェアをすべてのルートに登録した状態でも、トークンを照会せずにラッパーで 404 になることを確認します。直接のリクエストで負荷をかけている間も、CloudFront 経由のリクエストが成功することを確認します。実際のディストリビューションでローテーションの手順を実施し、手順のどの段階でもリクエストが成功することを確認します。最初のデプロイを、読み込めない新しいバージョンと、31文字の値を持つ新しいバージョンでそれぞれ行い、古い値のリクエストが引き続き成功すること、利用できないバージョンのアラームが上がること、手順が新しい値の確認で止まることを確認します。コールドスタートで新しいバージョンの読み込みだけを遅らせ、新しい値のリクエストがその読み込みを待って成功することを確認します。最後のデプロイと Lambda のタイムアウトの経過後は、反映の確認が通った時点で古い値のリクエストがウェブ ACL によって 403 になり、それまではラッパーの 404 かウェブ ACL の 403 になることを確認します。運用のロールでは、`ListDistributions` と `ListDistributionsByWebACLId` を含む CloudFront、AWS WAF、CloudFormation、Secrets Manager のどれからもオリジン用の値を読めないこと、生成したテンプレートに値が含まれないことを確認します。MCP の関数を予約済み同時実行数の上限まで使わせ、既存の REST ルートへのリクエストが引き続き成功すること、スロットリングされた呼び出しが返すゲートウェイの 5xx は試験導入のクライアントが再試行し、モジュールの `-32603` 付きの 500 は再試行しないことを確認します。指定した秘密の値のバージョンを読み込めない状態にした場合と、31文字の値にした場合のそれぞれで、MCP へのリクエストが 503 になり、既存 REST の API 経由のほかのルートへのリクエストは成功し、エラーがログに記録されアラームが上がることを確認します。読み込みの権限を戻し、30秒以上後に送った MCP へのリクエストがデプロイなしで成功することを確認します。31文字の値の場合は、新しい正しいバージョンを指定してデプロイするまで MCP が 503 のままであることを確認します。Secrets Manager を読めないだけでなく到達できない状態にし、初期化の時間が読み込みのない場合と変わらないこと、ほかのルートが成功すること、MCP が約2秒以内に 503 を返すことを確認します。`toolTimeoutMs` を 1000 にして繰り返し、504 ではなく 503 になることを確認します。呼び出しを失敗させて実行環境を再初期化させ、モジュールの初期化時間のメトリクスにその初期化が記録されることを確認します。プロビジョニングされた同時実行などで最初のリクエストより前に実行環境を初期化させて1分待ち、モジュールのメトリクスにその待ち時間が含まれないことを確認します。2つのバージョンを指定したローテーション中に、最初は新しいバージョンだけを読み込めない状態にし、同じように回復することを確認します。入口での拒否で、そのメトリクスとアラームが上がることも確認します。初期化を5秒より遅くし、そのアラームが上がることを確認します。受け取り側の API の再利用を防ぐ保存先と公開鍵の取得元を順に障害状態にし、レコードを返さずにエラーログ付きの 503 になること、ツールのリクエストが `-31003` 付きの 503 になることを確認します。KMS の `Sign` を失敗させ、ツールのリクエストが `-31003` 付きの 503 になり、受け取り側の API に呼び出しが届かないことを確認します。
12. 既存の発行 API から一般用 MCP の PAT を発行します。発行者に管理用の宛先を付与する権限がなければ、その宛先での発行を拒否します。自身のセッションでサインインした管理者は、管理するテナントの管理用 MCP の PAT を発行でき、PAT で認証した発行要求はどれも 401 になることを確認します。発行した一般用 PAT で `tools/list` が成功し、管理用 MCP、REST 用の宛先を持つルート、宛先未設定の旧 REST ルートではすべて 401 になることを確認します。宛先による拒否を検証できるよう、各ルートで読み取り権限を持つ同一利用者で試験します。 宛先で拒否した場合は、認証済み利用者情報や互換用クレームが設定されず、後続の認可ガードも実行されないことを確認します。
13. 新規発行した REST 用 PAT は、宛先が一致する REST ルートで読み取りが成功し、MCP では 401 になることを確認します。同じ利用者に同等の権限で発行した MCP 用 PAT と、変換後の利用者 ID・スコープ・テナントやプロジェクトの制限を比較します。 切り替え後、宛先を指定しない従来の発行要求でも同じ確認を行います。発行が成功し、保存された宛先は設定済みの REST 専用宛先だけで、既存 REST の読み取りは成功し、MCP は 401 を返すことを確認します。空の宛先を明示した発行要求は 400 になることを確認します。
14. 有効な移行前の PAT で、旧 PAT の許可を明示した REST ルートでは従来の読み取りが成功し、MCP と許可設定のない REST では 401 になることを確認します。新形式で保存済みの宛先が欠落または空の場合は、旧 PAT を許可する REST でも 401 とします。認証情報の代わりに利用者情報を送った場合は 401、検証先の障害は、PAT 検証のミドルウェアをすべてのルートに登録した状態でも `-31003` 付きの 503 とし、認証の段階の error レベルのログと障害数のメトリクスの増加を確認し、ログにトークンの保存先の例外メッセージが含まれないことを確認します。宛先が一致しても権限不足なら 403 とします。
15. Cognito 連携では、宛先を指定して発行したアクセストークンが対象の MCP で成功することを確認します。同じ権限のある利用者でも、別の宛先に提示した場合、有効な `client_id` だけで `aud` がない場合、`aud` は正しいが `allowedAppClientIds` にないアプリクライアントのアクセストークンの場合、ID トークンを提示した場合は 401 とします。 標準 MCP クライアントで両方の要求に同じリソース URI を指定し、認可コード交換後に取得したトークンで、`https://mcp.example.com/read` として発行された `read` スコープを使い、`tools/list` と `search_knowledge` が成功することを確認します。 この交換が成功し、署名済みアクセストークンの `aud` が期待する値と一致した時点で、Cognito との直接接続を対応済みとします。そのアクセストークンを REST ルートと発行 API に送り、401 になり、トークンが発行されないことを確認します。`restAppClientIds` を空にして共有の認証ガードを起動し、アプリが起動に失敗することを確認します。MCP モジュールを読み込まないアプリでも、MCP 用のアクセストークンが REST ルートと発行 API で 401 になることを確認します。`restAppClientIds` には含まれるが `issuanceAppClientIds` には含まれないアプリクライアントのトークンが、REST の読み取りでは成功し、発行 API では 401 になることを確認します。`issuanceAppClientIds` が空の場合や `restAppClientIds` の部分集合でない場合、`restAppClientIds` が MCP モジュールの `cognito.allowedAppClientIds` と ID を共有する場合に、ガードが起動しないことを確認します。`restAppClientIds` に含まれるクライアントのアクセストークンでも、`aud` が別のリソースに紐づいていれば、REST ルートでも発行 API でも 401 になることを確認します。認証情報なしでそのクライアントを起動し、最初の 401 に `resource_metadata` を含む `WWW-Authenticate` が付くこと、メタデータの URL が、クライアントが接続した URL と一致する `resource` と Cognito の発行者を返すこと、プロジェクト P1 向けに発行したトークンが同じテナントのプロジェクト P2 では 401 になること、末尾にスラッシュを付けた MCP のパスや固定のセグメントの大文字小文字を変えたパスが 404 になること、許可されたオリジンのブラウザーからその両方を読めること、クライアントがそこから認可サーバーを見つけることを確認します。スコープを事前に設定していない標準のクライアントを起動し、`scope` パラメーターのスコープだけを要求し、トークンにもそれだけが入ることを確認します。ツールに2つ目のスコープを設定し、`read` だけを持つトークンで呼び出し、そのスコープを示す `insufficient_scope` のチャレンジが返ること、ブラウザーから読めること、クライアントがそのスコープを取得して呼び出しが成功することを確認します。ツールのロールを持たないメンバーには、チャレンジなしの 403 が返ることを確認します。認可ポリシーがツールを拒否するメンバーにも、チャレンジなしで返ることを確認します。CloudFront の URL 経由で、401 と 403 に `WWW-Authenticate` が付き、`X-Amzn-Remapped-WWW-Authenticate` が付かないことを確認します。`McpCognitoPrincipalProvider` と `private-rest-api` の公開経路の組み合わせでは起動に失敗することを確認します。公開 URL からメタデータを取得し、その `resource` と発行されたトークンの `aud` が接続 URL と一致すること、ベースパス付きの API マッピングではデプロイ時の確認が失敗することを確認します。PAT のプロバイダーだけの場合は、メタデータのパスが 404 を返すことを確認します。 `https://other.example.com/read` と `openid` も含むトークンでスコープの対応付けを確認します。`scopes` には `read` だけが渡り、`allowedTools` と `dataScope` は null になることを確認します。`https://other.example.com/read` と `openid` だけを含むトークンでは `scopes` が空になり、`read` を必要とするツールが拒否されることを確認します。トークンの有効期限内に利用者から `knowledge_draft_reader` を外し、次の `tools/list` に `get_knowledge_draft` が表示されず、直接呼び出しも拒否されることを確認します。
16. 実アプリで検証した後、新規アプリ向けの CLI テンプレートに登録例を追加します。更新系のコマンドを公開する段階で、操作の認可、利用者の承認、冪等性を別途設計します。

## 関連ドキュメント {#related-documentation}

- [開発者向け MCP サーバー](/docs/mcp-server)
- [CQRS の処理フロー](/docs/architecture/cqrs-flow)
