---
description: CQRS のクエリを選んで MCP クライアントに公開する NestJS モジュールの設計案です。最初の導入例として AI サポートエージェントを扱います。
---

# MBC アプリへの MCP サーバー組み込み（設計案）

:::info 設計状況
パッケージ名と API は仮称です。最初の用途は、サポート担当者が対象プロジェクトの公開済み手順を検索し、出典を示して回答することです。
:::

本提案は、稼働中のアプリのデータを MCP クライアントに公開するものです。開発者の端末で動作し、フレームワーク文書の参照・コード生成・プロジェクト解析を提供する[開発者向け MCP サーバー](/docs/mcp-server)（`@mbc-cqrs-serverless/mcp-server`）とは目的が異なります。

前半ではフレームワークのモジュールが提供する機能を、[最初の導入例](#first-integration)では AI サポートエージェントのアプリ側で実装する内容を説明します。

## モジュールの登録 {#registration}

提案する `@mbc-cqrs-serverless/mcp` は、稼働中の NestJS アプリに Streamable HTTP エンドポイントを追加します。アプリは動的モジュールをインポートし、公開するツールを明示して有効化します。

AI サポートエージェントでは、次のモジュールをルートモジュールに登録します。各ツールは `KnowledgeModule` がエクスポートするサービスを NestJS の依存性注入で利用します。

```typescript
McpModule.register({
  path: 'api/:tenantCode/projects/:projectCode/mcp',
  allowedOrigins: ['https://support.example.com'],
  imports: [KnowledgeModule],
  tools: [SearchKnowledgeTool, GetKnowledgeTool],
  accessPolicy: SupportAgentMcpAccessPolicy,
})
```

### インターフェース（仮） {#interfaces}

ツールと認可ポリシーは次のインターフェースを実装します。名前と項目は仮のものです。

```typescript
export interface McpRequestContext {
  requestId: string
  tenantCode: string // Taken from the URL after authorization (認可後に URL から取得)
  projectCode: string // Taken from the URL after authorization (認可後に URL から取得)
  principal: { id: string; scopes: string[] } // Verified caller (検証済みの利用者)
}

export interface McpAccessRequest {
  request: Request // Authenticated HTTP request (認証済みの HTTP リクエスト)
  tenantCode: string
  projectCode: string
  method: string // Validated JSON-RPC method, for example tools/call (検証済みの JSON-RPC メソッド。例: tools/call)
  tool?: McpToolDefinition // Registered tool, for tools/call only (登録済みツール。tools/call のみ)
}

export interface McpAccessPolicy {
  // Return the context, or throw UnauthorizedException or ForbiddenException (コンテキストを返すか、UnauthorizedException / ForbiddenException を送出)
  authorize(access: McpAccessRequest): Promise<McpRequestContext>
}

export interface McpToolDefinition<I = unknown, O = unknown> {
  name: string // Unique within the endpoint (エンドポイント内で一意)
  description: string
  inputSchema: JsonSchema
  outputSchema: JsonSchema
  operation: 'read' // Only read tools are accepted in the first phase (第1段階では読み取りツールのみ)
  handle(input: I, context: McpRequestContext): Promise<O>
}
```

モジュールは、ツール名の重複と `read` 以外の操作区分を起動時に拒否します。呼び出せるのは登録済みのハンドラーだけです。

## リクエストの処理 {#request-handling}

モジュールは MCP エンドポイントへの各リクエストを次の順に処理します。いずれかの段階で失敗した場合、ツールを実行する前にリクエストを終了します。

1. **メソッド**: POST のみ受け付けます。旧版のプロトコルでストリームやセッションに使われていた GET と DELETE には HTTP 405 を返します。
2. **Origin**: アプリは許可するブラウザーのオリジンを `allowedOrigins` に指定します。Origin ヘッダーがある場合はスキーム・ホスト・ポートの一致を必須とし、不正値や許可外の値には HTTP 403 を返します。Origin を送らない CLI にも同じ認証・認可を適用します。
3. **プロトコルヘッダー**: [プロトコルへの準拠](#protocol-compliance)に記載のヘッダーをリクエストボディと照合します。以降の段階では検証済みの値だけを使います。
4. **認証**: アプリの認証ミドルウェアがリクエストごとに利用者を検証します。認証情報がない、または無効な場合は HTTP 401 を返します。
5. **認可**: 認可ポリシーが、検証済みの利用者、トークンのスコープ、現在の権限、URL のテナントとプロジェクトを照合します。拒否した場合は HTTP 403 を返します。ツール一覧の取得と呼び出しを含め、すべてのメソッドで実行します。
6. **実行**: モジュールは入力をツールのスキーマで検証し、認可済みコンテキストをクライアント引数とは別にハンドラーへ渡します。ハンドラーはコンテキストをクエリサービスに渡し、クエリサービスはレコード取得時にその条件を適用します。
7. **結果**: モジュールは出力をツールのスキーマで検証し、ハンドラーのエラーをツールエラーに変換し、[監査ログ](#operations)を記録します。

### プロトコルへの準拠 {#protocol-compliance}

第1段階では MCP 仕様 2026-07-28 版のみに対応します。この版にはプロトコルレベルのセッションと GET ストリームがないため、すべてのリクエストは独立した POST です。

- `MCP-Protocol-Version` と `Mcp-Method` はすべてのリクエストで必須とし、`Mcp-Name` は `tools/call` で必須とします。
- Base64 でエンコードされたヘッダー値はデコードしてから、各ヘッダーをボディの対応する項目と比較します。ヘッダーの欠落や不一致は、HTTP 400 と JSON-RPC エラー `-32020`（`HeaderMismatch`）で拒否します。
- 未対応のプロトコル版は、対応版の一覧を含む `UnsupportedProtocolVersionError` と HTTP 400 で拒否します。
- `Mcp-Session-Id` ヘッダーは無視し、セッション ID は発行しません。

2025-11-25 版以前にしか対応しないクライアントを受け入れるには、セッションと追加の CORS ヘッダーが必要です。第1段階では対象外とします。

## AWS へのデプロイ {#deployment}

### CORS {#cors}

API Gateway の HTTP API に CORS を設定すると、OPTIONS には API Gateway 自身が応答し、統合先が返す CORS ヘッダーは無視されます。CLI のインフラテンプレートの HTTP API はすべてのオリジンを許可しているため、NestJS アプリで CORS を制御してもブラウザーには届きません。

MCP エンドポイントは、同じ Lambda 関数に統合した MCP 専用の HTTP API から提供し、その CORS を `allowedOrigins` に合わせて設定します。

| 設定項目 | 値 |
| --- | --- |
| `allowOrigins` | `allowedOrigins` と同じ一覧 |
| `allowMethods` | `POST` |
| `allowHeaders` | `Authorization`, `Content-Type`, `Accept`, `MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name` |
| `allowCredentials` | `false` |

プリフライトは認証なしで応答します。許可外の Origin からの POST にはアプリが 403 を返すため、プリフライトの設定を誤ってもデータは漏れません。

ローカル開発では、core の bootstrap にあるグローバルな `cors: true` がすべてのオリジンのプリフライトに応答します。POST にはモジュールの Origin 検証が引き続き適用されます。

### 応答形式とタイムアウト {#responses-and-timeouts}

Lambda のアダプターは応答全体をバッファするため、Server-Sent Events を使っても逐次には届きません。すべてのリクエストに `Content-Type: application/json` で応答します。ツールのタイムアウトは API Gateway の統合タイムアウト（30 秒）より短く設定し、超過時はツールエラーを返します。

## 最初の導入例 {#first-integration}

| ツール | 入力 | 結果 |
| --- | --- | --- |
| `search_knowledge` | `query`, `limit?` | 対象プロジェクトの公開済み記事の ID、タイトル、抜粋、更新日時、参照先。該当記事がない場合は空の一覧を返します。 |
| `get_knowledge` | `id` | 同じプロジェクトに属する公開済み記事のタイトル、本文、更新日時、参照先。 |

### 検索 {#search}

`query` は文字列を必須とし、検索には `query.trim()` を使います。前後の空白を除くと空文字になる場合は、ナレッジ検索サービスを呼び出す前に入力エラーを返します。有効な検索語で該当記事がなければ、正常応答として空の一覧を返します。

公開済み・未削除・テナント・プロジェクトの既存条件を、件数を制限したクエリで再利用します。件数は 1〜20 の整数、既定値は 10 件です。検証済みの件数を、並び順を指定したクエリの取得行数の上限として渡します。MCP の応答は取得分で完結するため、総件数の集計は省略できます。総件数を使う既存の呼び出し元には従来の形式で返します。

### 詳細取得 {#detail-lookup}

プロジェクトコードを必須引数とするクエリメソッドを追加し、MCP のツールからはそれだけを使います。プロジェクトコードが省略可能だと、引数を1つ渡し忘れただけで検索範囲がテナント全体に広がるためです。DB でテナントコード、プロジェクトコード、記事 ID、公開状態、削除状態を照合し、範囲外の記事と存在しない ID は同じツールエラーに変換します。

### 結果のサイズと日時 {#result-size}

抜粋は 300 Unicode コードポイントを上限とします。詳細本文の上限はツールのオプションとし、暫定の既定値を 102,400 コードポイントとして、試行クライアントでのトークン使用量を測ってから確定します。各結果に、抜粋または本文を切り詰めたかを示す真偽値 `truncated` と、記事全文への参照先を含めます。

両ツールの必須項目 `updatedAt` には `updatedAt ?? createdAt` を設定します。一度も編集されていない公開記事では作成日時を返します。

### 個人アクセストークンによる認証 {#pat}

社内試行では `read` スコープの個人アクセストークン（PAT）を Bearer として使います。OAuth に基づく MCP の認可フローへの対応は後の段階で扱います。

- アプリは MCP の各リクエストで、ほかの認証処理より前に PAT を検証します。失効状態を保存するリージョンの DynamoDB テーブルを主キーで照会し、GetItem に `ConsistentRead: true` を指定して、ハッシュ・有効期限・失効状態を確認します。
- 失効 API は書き込み完了後にだけ成功を返すため、失効したトークンによる次のリクエストは失敗します。
- スコープ判定のガードは、リクエストのパスではなくサーバーが付与したルートメタデータで MCP エンドポイントを識別します。途中で許可を返さず、テナントの制約と PAT のプロジェクト制約を引き続き適用します。
- 認可ポリシーは検証済みの PAT の利用者情報と現在のプロジェクト権限を使い、検証済みの PAT 情報がないリクエストは拒否します。ツール呼び出しでは登録済みの読み取りツールであることも確認します。REST には既存のメソッド判定を適用します。

## 運用 {#operations}

| 項目 | 要件 |
| --- | --- |
| 監査ログ | リクエストごとに、リクエスト ID、利用者、テナント、プロジェクト、メソッド、ツール名、結果、処理時間を構造化ログで1件記録します。トークン、検索語、記事本文は記録しません。検索語の代わりに、検索語の長さと結果件数を記録します。 |
| ログの保存 | アプリの CloudWatch Logs のロググループを使い、保持期間はインフラのコードで設定します。 |
| メトリクスとアラーム | ツールごとのリクエスト数、エラー数、処理時間を出力し、5xx 応答と認証失敗の増加でアラームを上げます。 |
| レート制限 | MCP 専用の HTTP API にステージ単位のスロットリングを設定します。トークン単位の制限は第1段階では対象外です。 |
| トークンの運用 | サポート担当者による PAT の申請・更新・失効の手順と、承認者を文書化します。 |

## 導入順序と受け入れ条件 {#acceptance}

1. まずモジュールと `search_knowledge` を実装し、試行クライアントから 2026-07-28 版のプロトコルと PAT を使って、ツール一覧の取得と検索が成功することを確認します。期限切れのトークンと所属解除後の利用者は次の呼び出しで拒否します。 有効な PAT で `tools/list` と `tools/call` の成功を確認し、失効 API が成功を返した直後に同じ PAT で両方を再実行します。テストに待機やリトライを入れず、どちらもツール実行前に認証が拒否されることを確認します。 HTTP 結合テストでは、各リクエストで PAT 検証が1回だけ行われ、認可ポリシーに検証済みの PAT の利用者情報が渡ることも確認します。
2. プロトコルの処理を検証します。`Mcp-Method` または `Mcp-Name` がボディと異なるリクエストは `HeaderMismatch` 付きの 400、`MCP-Protocol-Version` がない、または未対応の版のリクエストは 400、GET と DELETE は 405 になることを確認します。
3. 次に `get_knowledge` を追加し、別テナント、同一テナントの別プロジェクト、下書き記事を使って検証します。両プロジェクトに所属する利用者でも、検索と ID による詳細取得の両方で、接続先 URL のプロジェクトの記事だけを取得できることを確認します。 未編集の公開記事について、検索・詳細の両方で出力スキーマ検証に成功し、`updatedAt` が作成日時と一致することを確認します。編集後は両方が記録された更新日時を返すことも確認します。
4. 許可元の認証済みクライアントと Origin のない認証済み CLI は利用できます。許可外・不正な Origin はツール実行前に 403 とし、Origin を省略しても無効なトークンの認証が失敗することを確認します。 デプロイ済みの MCP 専用 HTTP API に対し、API と異なる許可済みオリジンのブラウザーから MCP ヘッダー付きで検索します。OPTIONS が成功し、認証付き POST が続き、ブラウザーの JavaScript で検索結果を読めることを確認します。許可外のオリジンからのプリフライトには `Access-Control-Allow-Origin` ヘッダーが返らないことも確認します。
5. A・B 両方のメンバーに A 限定の読み取り PAT を発行します。A の一覧取得・検索は成功し、B では一覧取得も、一覧を経由しない検索の直接呼び出しも HTTP 403 になることを確認します。読み取り PAT による REST 更新と未登録ツールの実行も拒否されることを確認します。
6. 21 件以上が一致するデータで、件数省略時の DB 取得は最大 10 行、1 件指定なら最大 1 行になることを確認します。0、21、小数は DB 照会前に拒否します。補助平面の文字を含む抜粋・本文で、上限ちょうどと超過時の長さ、切り詰めフラグ、全文への参照先を確認します。 空文字と空白だけの検索語は入力エラーとなり、ナレッジ DB への照会が0回であることを確認します。前後に空白がある語は空白を除いた語と同じ結果になり、有効な語で一致がなければ空の一覧になることも検証します。
7. 実アプリで検証した後、新規アプリ向けの CLI テンプレートに登録例を追加します。更新系のコマンドを公開する段階で、操作の認可、利用者の承認、冪等性を別途設計します。

## 関連ドキュメント {#related-documentation}

- [開発者向け MCP サーバー](/docs/mcp-server)
- [CQRS の処理フロー](/docs/architecture/cqrs-flow)
