---
sidebar_position: 100
sidebar_label: "Backend (Framework)"
description: MBC CQRS Serverlessのリリースにおけるすべての注目すべき変更、新機能、バグ修正を追跡します。
---

# 変更履歴

MBC CQRS Serverlessのすべての注目すべき変更がここに記録されています。このプロジェクトは[セマンティックバージョニング](https://semver.org/)と[Conventional Commits](https://conventionalcommits.org/)に従っています。

## バージョン体系 {#version-scheme}

- `x.y.z` - 本番リリース
- `x.y.z-beta.n` - テスト用ベータリリース
- `x.y.z-alpha.n` - 早期アクセス用アルファリリース

---

## 安定版リリース (1.x) {#stable-releases}

## [1.9.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.9.0) (2026-12-23) {#v190}

### 破壊的変更

- **core:** NestJS 11（`@nestjs/common`、`@nestjs/core`、`@nestjs/platform-express` の `^11.2.14`）、Express 5、`@nestjs/swagger` 11 に移行しました。NestJS が 1 つだけインストールされるよう、アプリケーション側の NestJS パッケージも v11 に上げる必要があります。core は extended クエリパーサーを維持しているため、ネストや配列のクエリパラメータは従来どおり解析されます。 ([詳細を見る](/docs/migration/v1.9.0#breaking-changes-summary)) ([PR #546](https://github.com/mbc-net/mbc-cqrs-serverless/pull/546))

### 新機能

- **core:** opt-in の `diagnosticLogPrivacy: 'metadata-only-v1'` を追加しました。フレームワークとアプリケーションのログ出力を固定のメタデータレコードに置き換え、DynamoDB のエラーには汎用のボディを返します。 ([詳細を見る](/docs/migration/v1.9.0#diagnostic-log-privacy)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **core/task:** core コマンドとタスクの SNS アラーム向けに、opt-in の `alarmMessagePrivacy: 'metadata-only-v1'` を追加しました。診断ログのプライバシー設定と、別の `SNS_ALARM_TOPIC_ARN` が必要です。インポートのアラームはまだ対象外です。 ([詳細を見る](/docs/migration/v1.9.0#alarm-message-privacy)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **core:** `CommandModule` に opt-in の `strictPublication` オプションと `strict-inline-v1` safety プロファイルを追加しました。DynamoDB の台帳の所有権を調整するドメイン向けに、発行専用の `StrictPublicationPort` を公開します。 ([詳細を見る](/docs/migration/v1.9.0#strict-publication)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **master:** `validateDataWriteKey()` フックとモジュールオプション `masterDataService` を追加しました。`MasterDataService` のサブクラスで、組み込みルート・一括 upsert・コピータスクの書き込みキーを検証できます。`prepareBulkKeys()` も公開されました。 ([詳細を見る](/docs/migration/v1.9.0#master-validation-hook)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **cli:** 生成プロジェクトの NestJS・Swagger・テスト・Express 型定義のバージョンを、選択した core リリースに合わせるようにしました。 ([詳細を見る](/docs/migration/v1.9.0#new-projects)) ([PR #546](https://github.com/mbc-net/mbc-cqrs-serverless/pull/546))

### バグ修正

- **core:** `CommandService.updateTtl()` は前のコマンドバージョンの `ttl` 属性だけを更新し、その間に削除された行を再作成しなくなりました。 ([詳細を見る](/docs/migration/v1.9.0#update-ttl)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **core:** `@codegenie/serverless-express` を 4.17.0 に固定して Express 5 での JSON リクエスト解析を維持し、ワークスペース外で core が必要とする実行時依存（AWS SDK クライアント、Smithy ユーティリティ、RxJS、Express）を宣言しました。 ([PR #546](https://github.com/mbc-net/mbc-cqrs-serverless/pull/546))
- **master:** `MasterSettingService.checkExistCode()` は設定のソートキーで照合し、`#` や `@` を含むコードを拒否し、個人設定やグループ設定に一致しなくなりました。RDS 同期ハンドラーのテンプレートは `masterCode` にコード全体を保存するようになりました。 ([詳細を見る](/docs/migration/v1.9.0#check-exist-code)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))

### セキュリティ

- NestJS 11 の最低バージョンには [CVE-2026-35515](https://github.com/advisories/GHSA-36xv-jgw5-4q75) の修正が含まれています。 ([PR #546](https://github.com/mbc-net/mbc-cqrs-serverless/pull/546))
- ワークスペースと、ローカルの AppSync・Cognito シミュレーターで、監査で指摘された依存パッケージを更新しました。 ([PR #545](https://github.com/mbc-net/mbc-cqrs-serverless/pull/545))
- ワークスペースと CLI テンプレートの `simple-git` を 4.3.0 に更新し、Serverless Dashboard プラグイン向けの互換アダプターを追加しました。 ([PR #547](https://github.com/mbc-net/mbc-cqrs-serverless/pull/547))
- **mcp-server:** ワークスペースの `@hono/node-server` を 2.1.13 に更新しました。既存のアプリケーションは、自身のロックファイルでも更新してください。 ([PR #549](https://github.com/mbc-net/mbc-cqrs-serverless/pull/549))
- **cli:** 脆弱性のある `glob` と `minimatch` を取り込んでいた `rimraf` への依存を削除しました（[GHSA-3g3m-2fjr-6pw4](https://github.com/advisories/GHSA-3g3m-2fjr-6pw4)、[GHSA-c859-jr93-m5j4](https://github.com/advisories/GHSA-c859-jr93-m5j4)、[GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249)）。`mbc ui-common` は Node の `fs.promises.rm` でファイルを削除するようになりました。 ([PR #569](https://github.com/mbc-net/mbc-cqrs-serverless/pull/569))
- **cli:** CLI テンプレートのロックファイルで `http-cache-semantics`、`nodemailer`、`aws-ses-v2-local` を更新しました。この変更は新しく生成するプロジェクトにだけ反映されます。 ([PR #562](https://github.com/mbc-net/mbc-cqrs-serverless/pull/562), [PR #565](https://github.com/mbc-net/mbc-cqrs-serverless/pull/565))

### アップグレード時の注意

- すべての `@mbc-cqrs-serverless/*` パッケージとすべての `@nestjs/*` パッケージを同時に更新し、`npm ls @nestjs/core` で 11.x が 1 つだけインストールされていることを確認してください。Express 5 のワイルドカードルートに名前を付け（`*splat`）、`@types/express` を v5 に更新してください。[マイグレーションガイド v1.9.0](/docs/migration/v1.9.0) を参照してください。

## [1.8.5](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.5) (2026-12-16) {#v185}

### セキュリティ

- **directory:** `GET /api/directory/summary` の対象を呼び出し元のテナントに限定しました。1.8.4 以前では、認証済みのすべてのユーザーが全テナントのテナントコード・ファイル数・合計ファイルサイズを取得できました。`system_admin` は引き続き全テナントの集計を取得できます。 ([詳細を見る](/docs/directory#authorization)) ([GHSA-gh25-vx8x-29r8](https://github.com/mbc-net/mbc-cqrs-serverless/security/advisories/GHSA-gh25-vx8x-29r8))

### アップグレード時の注意

- `@mbc-cqrs-serverless/directory` を 1.8.5 に更新してください。`GET /api/directory/summary` は、管理者以外の呼び出し元には自分のテナントの集計だけを返し、テナントが決まらない呼び出し元には 403 を返します。`DirectoryService.getTenantFileSizeSummary()` を直接呼び出しているコードは `{ invokeContext }` を渡す必要があります。 ([詳細を見る](/docs/directory#authorization))

## [1.8.4](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.4) (2026-12-16) {#v184}

### セキュリティ

- **directory:** ディレクトリのすべての操作で、テナント分離と呼び出し元の識別を徹底しました。1.8.3 以前では、認証済みのユーザーが、閲覧を許可されたメールアドレスを指定するだけで他テナントのファイル情報を読めました。また、プライベートバケット内の任意のファイルをダウンロードする署名付き S3 URL や、他テナントの領域にアップロードする署名付き URL も取得できました。すべての操作でテナントとメールアドレスを JWT から取るようにし、他テナントのアイテムを拒否し、呼び出し元がアクセスできるキーにだけ署名するようにしました。 ([詳細を見る](/docs/directory#authorization)) ([GHSA-cqmq-8pr7-47f5](https://github.com/mbc-net/mbc-cqrs-serverless/security/advisories/GHSA-cqmq-8pr7-47f5)) ([PR #537](https://github.com/mbc-net/mbc-cqrs-serverless/pull/537)) 報告: [@kta1kri](https://github.com/kta1kri) / 修正: [@tudang-z](https://github.com/tudang-z)

### アップグレード時の注意

- ディレクトリのコントローラーを組み込んでいるすべてのアプリケーションは、`@mbc-cqrs-serverless/directory` を 1.8.4 に更新し、クライアントを修正してください。`POST /api/directory/file/view` には S3 の `key` ではなく、ディレクトリアイテムの `id` が必須になりました。リクエストの `email` と `tenant` は無視されます。`RESTRICTED` 権限と `DOMAIN` 権限を判定するには、呼び出し元の JWT に `email` クレームが必要です。v1.8.1 より前に作成したプロジェクトは、[v1.8.1 の Cognito アプリクライアント修正](/docs/migration/v1.8.1)も適用してください。 ([詳細を見る](/docs/directory#authorization))

## [1.8.3](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.3) (2026-12-06) {#v183}

### バグ修正

- **core:** バージョンなしのソートキーを指定した `CommandService.getItem` と `getLatestItem` で、`consistentRead` が初回のデータテーブル読み込みとすべてのコマンドバージョン検索に引き継がれるように修正しました。`DataService.getItem` も同じ読み込みオプションを受け付けるようになりました。オプションを指定しない呼び出しは従来どおり結果整合性のある読み込みです。 ([詳細を見る](/docs/command-service#read-consistency)) ([PR #531](https://github.com/mbc-net/mbc-cqrs-serverless/pull/531))

### 依存関係

- `cross-spawn` を 7.1.2 および 6.0.10 に更新 ([PR #532](https://github.com/mbc-net/mbc-cqrs-serverless/pull/532))

## [1.8.2](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.2) (2026-11-25) {#v182}

### 新機能

- **core:** `EXPLICIT_TENANT_SELECTION_CODES` によるオプトインの明示的テナント選択を追加しました。`getUserContext()` と `RolesGuard` は、許可されたヘッダーのテナントを JWT のホームテナントより優先し、選択先の直接ロールとグループを分離して使用し、`system_admin` 権限を維持します。既定値は空（無効）です。 ([詳細を見る](/docs/authentication#explicit-tenant-selection)) ([PR #522](https://github.com/mbc-net/mbc-cqrs-serverless/pull/522))

### バグ修正

- **core:** オプトインが有効な場合、未許可のワイルドカード選択、リテラルのワイルドカードヘッダー、ホームテナントがない空または空白のヘッダーを拒否し、意図しないテナントへの解決を防ぎます。`COMMON_TENANT_CODES` と `CROSS_TENANT_ROLES` の既定値は変わりません。 ([詳細を見る](/docs/authentication#explicit-tenant-selection))
- **cli/build:** CLI の生成ランナーの完了を待つようにし、子プロセスのテストを分離しました。JSONStream の型エイリアスと picomatch のロックエントリを修正し、スキーマティックの実装カバレッジを維持しながら EJS 素材をカバレッジ対象外にしました。 ([PR #522](https://github.com/mbc-net/mbc-cqrs-serverless/pull/522))

### アップグレード時の注意

- サーバー設定を有効にする前に、テナント未選択時は `x-tenant-code` を送信しないクライアントを先にデプロイしてください。名前指定の選択には `common`、common の名前指定と他のテナントの許可付き選択には `common,*` を使用します。[マイグレーションガイド v1.8.2](/docs/migration/v1.8.2)を参照してください。

## [1.8.1](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.1) (2026-11-25) {#v181}

### セキュリティ

- 生成する Cognito アプリクライアントの書き込み可能属性を `name` のみに制限しました。以前はログイン済みユーザーが自身のアクセストークンで `custom:roles`、`custom:tenant`、`custom:groups` を書き換えられました。サーバー側のユーザー管理のため、ECS タスクロールに Lambda と同じ Cognito 管理アクションも付与します。 ([詳細を見る](/docs/authentication#app-client-write-attributes)) ([PR #523](https://github.com/mbc-net/mbc-cqrs-serverless/pull/523))

### アップグレード時の注意

- 既存のすべての生成済みプロジェクトで、自身のインフラを変更してデプロイする必要があります。パッケージ更新だけではデプロイ済みプールは修正されません。フロントエンドの属性更新を見直し、全ユーザーを監査してください。スタック変更、一時的な CLI 対処、ECS 権限、監査手順は[マイグレーションガイド v1.8.1](/docs/migration/v1.8.1)を参照してください。

## [1.8.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.0) (2026-11-15) {#v180}

### 破壊的変更

- **master:** すべてのアプリケーションでキーのセグメントを検証するようになりました。設定コード、マスターデータの `settingCode` と `code`、グループ設定・ユーザー設定の `userId` と `groupId` は空であってはならず、`#` や `@` を含んではなりません。また設定コードは `MASTER_SETTING` であってはなりません。違反する場合、すべての作成・upsert・一括リクエスト、`getSetting`（`GET /api/master-setting/:code`）、`MasterDataService.list`（`GET /api/master-data`）は 400 を返します。キー指定の更新・削除（`PATCH`/`DELETE /api/master-setting/:pk/:sk`、`PUT`/`DELETE /api/master-data/:pk/:sk`）も、`@` を含むソートキーを拒否します。そのため、キーに `@` を含んで保存済みの行は API から到達できなくなり、有効なキーで作り直す必要があります ([詳細を見る](/docs/master#key-rules)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
  - 1.7.0 では、core がソートキーを最後の `@`（バージョン区切り文字）で切り捨てていました。`userId` やコードとして使われたメールアドレスのように `@` を 1 つ含む値は、切り詰められた別のキーに黙って保存され、`@` を 2 つ以上含むコード（例: `X@Y@Z`）では、キーに `@` が残った行（`MASTER_SETTING#X@Y`）が保存されることがありました。キーに `@` を含む行は、API から読み取り・更新・削除できなくなります。該当する行（DynamoDB のデータテーブルまたは RDS のマスターテーブルで、ソートキーに `@` を含むもの）を探し、有効なキーで作り直してください
  - コードに含まれる `#` は、ユーザーの個人設定など別の行のキーを組み立てていました。`code` に `#` を含んだまま保存済みのマスターデータ行は引き続き読み取りでき、キー指定で更新・削除もできますが、そのようなコードを送る作成・upsert は拒否されます。アップグレード前に、`#` や `@` を含むコード・ユーザー ID・グループ ID を生成する連携処理を確認してください
- **master:** 設定行とデータ行は、それぞれ専用のルートからのみ変更できるようになりました。`PUT`/`DELETE /api/master-data/:pk/:sk`（`MasterDataService.update`/`delete`）は `MASTER_SETTING#...` のキーを拒否し、`PATCH`/`DELETE /api/master-setting/:pk/:sk`（`MasterSettingService.updateSetting`/`deleteSetting`）は `MASTER_SETTING#` にコードが続く形式ではないキーを拒否します。`MASTER_SETTING#USER#u1#S1` のようなグループ・ユーザーのキーは引き続き受け付けます ([詳細を見る](/docs/master#key-rules)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** マスターコピーはシステム管理者に限定されました。`controllerAuth` を設定している場合、`POST /api/master-setting/copy` には `custom:roles` クレームの `system_admin` ロールが必要で、`controllerAuth.write` のロールやグループ由来のロールでは実行できません。アクセスリゾルバーを登録している場合、`MasterSettingService.copy` にはさらに `systemId` と `settingCode` がどちらも `*` の書き込みグラントが必要です ([詳細を見る](/docs/master#master-copy-access)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** `POST /api/master-bulk` は、設定とデータを同時に処理するのではなく、設定を先に、データ行を後に upsert するようになりました。これにより、同じリクエストで作成した設定をデータ行が利用できます。全項目のキーは最初の書き込み前に検証されますが、リクエストは設定とデータをまたいでアトミックではありません。アクセスリゾルバーを登録している場合、データ項目のアクセスチェックは設定の書き込み後に実行されるため、権限のないデータ項目があるとリクエストは失敗し、設定は書き込まれたまま残ります ([詳細を見る](/docs/master#unified-bulk-upsert)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** `GET /api/tasks/sfn-task-parent` は、フレームワークの他の部分と同じ方法でテナントを解決するようになりました。`custom:tenant` クレームが `x-tenant-code` ヘッダーより優先されます。以前は誰も設定しない `custom:tenant_code` クレームを読んでいたため、常にヘッダーからテナントを取得していました ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))

### 新機能

- **master:** 組み込みマスタールートを保護するオプトインのモジュールオプション `controllerAuth` を追加。読み取りには `read` のロール（デフォルト: ログイン済みの任意のユーザー）、書き込みには `write` のロール（デフォルト: `system_admin`）が必要で、要求されたテナントは呼び出し元のテナントでなければなりません（共通テナントの読み取りのみの場合、または呼び出し元がクロステナントロールを持つ場合を除く）。設定しない場合、ルートは保護されないままで、モジュールは起動時に警告をログ出力します ([詳細を見る](/docs/master#controller-auth)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** マスターデータをシステムごとにスコープできるようになりました。マスター設定は `systemId` を持つことができ（小文字で保存。`shared` はすべてのシステムが受け取るデータ用に予約）、そのデータ行はこれを継承します。`@MasterAccessResolver()` を付けたクラスを 1 つ登録すると、システムごと・設定ごとに読み取り・書き込みを許可できます。サービスはすべてのメソッドでグラントをチェックし、一覧エンドポイントは SQL クエリ内でフィルタするため、ページネーションと総件数は正しく保たれます ([詳細を見る](/docs/master#access-control)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** UI 向けに、アクセス制御が有効かどうかと呼び出し元のグラントを返す `GET /api/master-access` と、設定コードの未タグ付けの既存行に `systemId` を付与する `MasterSettingService.assignSystem` を追加 ([詳細を見る](/docs/master#master-access-endpoint)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** マスター設定とマスターデータの一覧検索に `includeCommon` を追加。呼び出し元のテナントが持っていないコードの共通テナントの行を追加します ([詳細を見る](/docs/master#include-common)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** モジュールオプション `commonTenantCode`（共通マスターデータを保持するテナント。デフォルト `common`）と `enableCopyTask`（マスターコピーのハンドラーを登録。デフォルトは `enableController` の値）を追加 ([詳細を見る](/docs/master#module-options)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** プロジェクトテンプレートの RDS マスターテーブルに NULL 許容の `system_id` カラムを追加（テンプレートの RDS ハンドラーが書き込み）。API レスポンスのトップレベルで `systemId` を返します ([詳細を見る](/docs/master#rds-system-id)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master, survey-template:** モジュールオプション `databaseProvider`（`postgresql` または `mysql`）を追加。デフォルトでは Prisma クライアントから検出します ([詳細を見る](/docs/master#database-provider)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))

### バグ修正

- **master:** マスターコピーがソース設定のテナントからデータを読むようになりました。以前はハードコードされた `meltec` テナントから読んでいました ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** マスターコピーがシーケンスをコピーするようになりました。以前は両方のキーがコピー先テナントから組み立てられていたため、何もコピーされませんでした。ソースより遅れているコピー先のシーケンスはソースの値まで進みます。書き込みは条件付きのため、その間に採番したコピー先が巻き戻されることはありません ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master, survey-template:** MySQL（`mbc new` のデフォルトデータベース）で、名前・コード・キーワード検索が失敗していました。PostgreSQL 専用の `mode: 'insensitive'` を常に送っていたためです。設定の description 検索はどちらのデータベースにも合わない JSON パスを使っていましたが、PostgreSQL では `['description']`、MySQL では `'$.description'` を使うようになりました ([詳細を見る](/docs/master#database-provider)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** `settingValue` を省略した設定の更新で設定の attributes がクリアされなくなり、`name` を省略した場合は名前を保持し、`seq` を省略したマスターデータの更新は `seq` を保持します ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))

### アップグレード時の注意

- `controllerAuth` もリゾルバーも設定しないアプリケーションへのその他の変更: クライアントが `attributes` で送った `__systemId` キーは常に削除されます。レスポンスは `toPublicRow` を通るため、クライアントが `__systemId` を埋め込んで以前に保存した行は、その値をトップレベルの `systemId` として返します。コントローラーが有効な場合 `GET /api/master-access` が追加されます。DTO は `systemId` と `includeCommon` を受け付けますが、リゾルバーがない場合は無視されます
- 新規プロジェクトでは `src/master/master.module.ts` に空の `controllerAuth` オブジェクトが設定されるため、ロールを設定するまでマスターの書き込みには `system_admin` が必要です。既存プロジェクトは変更されません
- リゾルバーを登録している場合、`invokeContext` なしで呼ばれた読み取りメソッドは拒否されます。サーバー側のコードは `invokeContext` を渡すか、信頼できる内部処理では `skipAccessCheck: true` を指定してください
- 以前に生成したアプリケーションは、リゾルバーを登録する前に、NULL 許容の `system_id` カラムを追加し、独自の RDS ハンドラーで `systemId: getSystemId(cmd)` を書き込む必要があります。`update-scheme.ts` は既存のスキーマやハンドラーを変更しないためです。リゾルバーを登録している場合、Prisma の `Master` モデルに `systemId` フィールドがないとアプリケーションは起動しません
- リゾルバーを登録している場合、`systemId` を持たない共通設定に対してテナントレベルの上書きを作成すると、その設定は `shared` として扱われます。`shared` 以外の `systemId` を指定すると 400 で拒否され、`shared` への書き込み権限が必要で、上書きには `systemId` が保存されません
- `includeCommon` には上限があります。`includeCommon` 付きのマスターデータ一覧は、呼び出し元が共通テナントでない限り `settingCode` が必須で、一致する行を 10,000 件より多く持つテナントにはデータベースエラーではなく 400 が返ります。結果が切り捨てられることはありません。`includeCommon` 付きの設定一覧は、共通テナントのグループ設定・ユーザー設定の行をマージしません
- `registerAsync` では、静的に指定した `commonTenantCode`、`databaseProvider`、`controllerAuth` オプションが、静的な値が undefined の場合でもファクトリーの返す値を上書きします。これらは静的に渡してください
- 一覧検索が MySQL で動作するようになったため、dist ファイルから `mode: 'insensitive'` を取り除くパッチ（例: `patch-package`）を当てていたアプリケーションは、そのパッチを削除できます。データベースを検出できなかったという起動時の警告が出る場合は `databaseProvider` を設定してください
- `controllerAuth` を使用している場合、トークンに `custom:tenant` クレームがなく `x-tenant-code` で共通テナントを指定する呼び出し元は、`commonTenantCode` が環境変数 `COMMON_TENANT_CODES` に含まれていないと 403 になる可能性があります。ベースガードのテナント上書きチェックがこの環境変数を参照するためです。両者を一致させてください
- アップグレード手順は[マイグレーションガイド v1.8.0](/docs/migration/v1.8.0) を参照してください。

### ドキュメント

- **master:** フレームワークのガイド [Master data access control and per-system sync](https://github.com/mbc-net/mbc-cqrs-serverless/blob/main/docs/development/master-access-and-sync.md) を追加。リゾルバー、ハブでの導入順序、システムごとの SNS への変更通知を解説しています ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))

## [1.7.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.7.0) (2026-11-09) {#v170}

### 新機能

- **core:** atomic なコマンド受付（command admission）のための protected フック `CommandService.getCommandAdmissionConditions` を追加。`CommandService` のサブクラスが DynamoDB の `ConditionCheck` エントリを返すと、初回のコマンド書き込みと同じ 1 回の `TransactWriteItems` リクエストでコミットされます。これにより、たとえばメンテナンスゲートがリクエストの観測した世代のまま開いている場合にのみコマンドが受け付けられ、事前のゲート確認とその間にゲートが閉じる競合が解消されます。デフォルトはチェックを返さず従来の `PutItem` 経路のままなので、既存アプリの動作は変わりません ([詳細を見る](/docs/command-service#command-admission)) ([PR #515](https://github.com/mbc-net/mbc-cqrs-serverless/pull/515))
  - フックは `publishSync`、`publishAsync`、部分更新メソッド、`duplicate` で、初回コマンドの書き込み直前に実行されます。何も変更しない更新は、これまでどおりフックを呼ばずに返ります
- **core:** 失敗したアドミッションチェックに対する `CommandAdmissionRejectedException`（HTTP 409）と、`TransactionConflict` でキャンセルされたトランザクションに対する `CommandAdmissionContentionException`（HTTP 503）を追加。コマンド書き込み自体のバージョン競合は引き続き `ConditionalCheckFailedException`（409）として報告され、その他のキャンセルは元の `TransactionCanceledException`（500）として再スローされます。core はリトライしません ([詳細を見る](/docs/error-catalog#command-admission-rejected)) ([PR #515](https://github.com/mbc-net/mbc-cqrs-serverless/pull/515))
- **cli:** インフラテンプレートが、スタックのプレフィックスを持つ DynamoDB テーブルに対して `dynamodb:ConditionCheckItem` を付与するようになりました。アドミッションのトランザクションは witness テーブルに対してこの権限を必要とします ([詳細を見る](/docs/architecture/cdk-infrastructure#iam-permissions)) ([PR #515](https://github.com/mbc-net/mbc-cqrs-serverless/pull/515))

### アップグレード時の注意

- 新しいフックをオーバーライドしない限りコード変更は不要です。`putItem` だけを定義した手書きの `DynamoDbService` モックで実際の `CommandService` を動かすユニットテストは、`putItemWithConditions` もモックする必要があります。`CommandService` はすべての初回コマンドをこのメソッド経由で書き込むようになったためです ([詳細を見る](/docs/unit-test#mocking-dynamodbservice))
  - `@golevelup/ts-jest` の `createMock` による自動モックでは、テストは例外を出しませんが、`putItemWithConditions` が自動モックされるため `putItem` に到達せず、`putItem` に対するアサーションが原因の分かりにくい形で失敗します。代わりに `putItemWithConditions` をアサートするか、`putItem` を呼ぶようにスタブしてください。実際の `DynamoDbService` の `putItem` に対するスパイは引き続き動作します。条件が空の場合、`putItemWithConditions` は `putItem` に委譲するためです ([PR #516](https://github.com/mbc-net/mbc-cqrs-serverless/pull/516))
- フックを使用するには、すべての witness テーブルに `dynamodb:ConditionCheckItem` が必要です。以前の CLI テンプレートから生成したプロジェクトは手動で追加してください
- トランザクション内のすべての項目は、トランザクションがキャンセルされた場合でも 2 倍の書き込みキャパシティを消費します。同じ witness 項目をチェックする同時実行コマンドは、`TransactionConflict` で互いにキャンセルし合う可能性があります。この競合は DynamoDB サービス上で未計測であり、DynamoDB Local では再現しないため、想定される同時実行数で実環境の負荷テストを行ってください
- アップグレード手順は[マイグレーションガイド v1.7.0](/docs/migration/v1.7.0) を参照してください。

## [1.6.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.6.0) (2026-11-03) {#v160}

### 破壊的変更

- **all packages:** Node.js 22 以降が必須になりました（`engines.node` は `>=22`）。Node.js 18 と 20 はサポート終了（EOL）のため、Node.js に同梱されている Brotli デコーダーのリモートコード実行脆弱性 CVE-2026-111497（Node2Shell）の修正が提供されません。修正は Node.js 22.23.4、24.22.1、26.12.1 で提供されています。また `@mbc-cqrs-serverless/core` は nodemailer 10 に依存するようになり、nodemailer 10 自体も Node.js 20 以降を必要とします。CI は Node.js 22 と 24 でテストします ([詳細を見る](/docs/migration/v1.6.0#nodejs-22)) ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))
  - 移行方法: アプリケーション、Lambda 関数、Docker イメージを Node.js 22.23.4 以降で実行してください。Node.js 18 または 20 では `npm install` が `EBADENGINE` を報告し、`engine-strict` が有効な場合は失敗します
- **core:** nodemailer 10 は独自の型定義を同梱し、デフォルトエクスポートは名前空間ではなくなりました。`nodemailer.SendMailOptions`、`nodemailer.Transporter`、`nodemailer.SentMessageInfo` を使用しているコードは、これらの型を `nodemailer` から名前付きでインポートするように変更し、`@types/nodemailer` を削除してください。`EmailService` のみを使用しているアプリはコード変更不要です ([詳細を見る](/docs/migration/v1.6.0#nodemailer-10-types)) ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))
- **cli:** 新規プロジェクトは Node.js 22 を使用します。Lambda 関数とレイヤーは `NODEJS_22_X`、Docker イメージは `node:22-bookworm-slim` ベースで `openssl` をインストール（Prisma のクエリエンジンは libssl を必要としますが、bookworm-slim には含まれていません）、`infra-local` のイメージは `node:22-alpine`、`serverless.yml` は `nodejs22.x` と serverless-offline `^13.9.0` を使用します。CDK パイプラインの CodeBuild は Node.js 22 に固定され、`@types/node` も 22 系になります ([詳細を見る](/docs/migration/v1.6.0#cli-templates)) ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))
  - 既存プロジェクトは変更されません。追従する場合は同じ箇所を手動で更新してください。Dockerfile を bookworm-slim に移行し、Prisma を使用している場合は、イメージに `openssl` もインストールしてください

### セキュリティ

- 本番依存関係の High / Critical 脆弱性を解消: proxy-addr 2.0.8、body-parser 1.20.9 / 2.4.0、multer 2.5.0、nodemailer 10.3.1、@modelcontextprotocol/sdk 1.32.2、zod 4.6.7 ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))
- CLI プロジェクトテンプレートの依存関係 overrides で proxy-addr 2.0.8、body-parser 1.20.9 / 2.4.0、multer 2.5.0 も固定するようにしたため、新規作成したプロジェクトにこれらの脆弱性が含まれなくなりました。`qs` の override（フレームワークとテンプレート）も、修正版の body-parser と express 5 が要求する最小版 `^6.16.1` に引き上げました ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))

### ドキュメント

- **mcp-server:** `mbc-migrate` スキルに v1.5.0 → v1.6.0 のマイグレーションガイド（Node.js 22、nodemailer 10 の型）を追加し、互換性マトリックスに Node.js 22 を追加 ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))

## [1.5.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.5.0) (2026-09-24) {#v150}

### 破壊的変更

- **cli:** スキャフォールドされるローカル開発スタックの S3 エミュレーターを LocalStack から Floci（`floci/floci:1.6.0`）に置き換え。LocalStack Community Edition は 2026 年 3 月にサポートが終了しました。Floci は同じポート（`4566`）・パス形式のアドレッシングで S3 を提供するため、アプリケーションコードと `.env` の値は変更不要で、デプロイ済みの環境にも影響はありません ([詳細を見る](/docs/installation#local-s3-floci)) ([PR #503](https://github.com/mbc-net/mbc-cqrs-serverless/pull/503))
  - 既存プロジェクト: `infra-local/docker-compose.yml` の `localstack` サービスを置き換え、`serverless-localstack` を削除し、署名付きアップロード/表示 URL がブラウザで引き続き動作するようバケットに CORS ルールを追加してください

### 新機能

- **directory:** `DirectoryService` のメソッドが `ICommandOptions` を受け付けるように変更（これまでは `invokeContext` しか指定できない型でした）。呼び出し側から `source` と `requestId` をコマンドまで渡せるようになり、トレースに利用できます。必須項目は引き続き `invokeContext` だけなので、後方互換があります ([PR #505](https://github.com/mbc-net/mbc-cqrs-serverless/pull/505))

### バグ修正

- **cli:** `mbc new` が依存関係のインストール時に `EOVERRIDE: Override for js-yaml@^4.1.0 conflicts with direct dependency` で失敗する問題を修正（v1.3.5 以降）。テンプレートの `js-yaml` の override が直接依存の指定を参照するようにし、直接依存を `^4.3.2` に更新。これにより `js-yaml` の high の脆弱性も解消 ([PR #508](https://github.com/mbc-net/mbc-cqrs-serverless/pull/508))
- **cli:** 新規に作成したプロジェクトで `npm run migrate` が失敗する問題を修正。Prisma は `DATABASE_URL` 内の `LOCAL_RDS_PORT` に使われていた `:-`（既定値）の書き方を展開できず（`P1013`）、`prisma/ddb.ts` はエンドポイントの変数をまったく展開していませんでした（`Invalid URL`）。既存プロジェクトも同じ修正を適用できます: `DATABASE_URL` では `LOCAL_RDS_PORT` を `:-` なしで参照し、`prisma/ddb.ts` では `dotenv-expand` の `expand(dotenv.config())` で `.env` を読み込んでください ([PR #508](https://github.com/mbc-net/mbc-cqrs-serverless/pull/508))
- **mcp-server:** 公開 npm パッケージに Claude Code スキルを同梱。これまでパッケージに含まれていなかったため、`mbc install-skills` や手動の `cp -r node_modules/@mbc-cqrs-serverless/mcp-server/skills/*` でスキルが見つかりませんでした ([詳細を見る](/docs/mcp-server#installing-skills)) ([PR #506](https://github.com/mbc-net/mbc-cqrs-serverless/pull/506))

### ドキュメント

- **mcp-server:** `mbc-migrate` スキルに v1.4.0 → v1.5.0 のマイグレーションガイド（LocalStack → Floci、バケット CORS）を追加し、`mbc-debug` スキルの Floci コマンドを更新 ([PR #506](https://github.com/mbc-net/mbc-cqrs-serverless/pull/506))

## [1.4.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.4.0) (2026-08-02) {#v140}

### 新機能

- **core, master, directory, survey-template, ui-setting:** ドメインモジュールの DynamoDB テーブル名を後方互換オプション `tableName?` で設定可能にし、4モジュールすべてに `registerAsync` を追加。既定値は現行のまま（`master` / `directory` / `survey` / `master`）なので、既存アプリはコード変更なしにアップグレードできる ([詳細を見る](/docs/directory#configurable-table-name)) ([PR #493](https://github.com/mbc-net/mbc-cqrs-serverless/pull/493))
  - `DirectoryStorageModule` はさらに `pkPrefix?`（既定 `DIRECTORY`）と `prismaModelName?`（既定 `directory`）を受け付ける
  - `directory` → `document` の改名（[PR #469](https://github.com/mbc-net/mbc-cqrs-serverless/pull/469)）は、強制的な既定値ではなく opt-in の設定（`tableName: 'document'`、`pkPrefix: 'DOCUMENT'`、`prismaModelName: 'document'`）として表現されるようになった

### 変更点

- **master, directory, survey-template:** `prismaService` は登録時に常に必須になった（従来は `enableController: true` のときのみ検証）。未指定の場合、分かりにくい依存解決エラーではなく起動時に明確なメッセージで即座に失敗する。`enableController: false` で登録しグローバル提供トークンに依存していた場合は `prismaService` を明示的に渡すこと
- **master, ui-setting:** `MasterModule` と `SettingModule` が既定の `master` テーブルを共有する場合、両者が `master_CommandEventHandler` alias を所有すると起動時に警告が出る（データ同期の所有権が import 順に依存する）。`SettingModule` に `registerEventHandlerAlias: false` を設定して `MasterModule` に alias を所有させること
- **master:** `MasterModule` は `tableName` を上書きすると警告を出す。`master` テーブルは `TtlService` や sequence パッケージが固定名 `master-data` で読む framework 横断の設定ストアであり、改名は完全にはサポートされない

## [1.3.5](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.3.5) (2026-08-01) {#v135}

### バグ修正

- **core:** コマンドハンドラーの再開（resume）を read-after-write の競合に対して強化 — `waitConfirmToken` は先行コマンドが既に完了している場合に自己再開するようになり、`STARTED|FINISHED` のステータス確認で残存する TOCTOU ウィンドウを塞ぎ、先行コマンドの `getItem` を指数バックオフでリトライし、`checkNextToken` の再開失敗を分類して、再開が滞留した場合はサイレントに失敗せずアラームを発報します ([PR #465](https://github.com/mbc-net/mbc-cqrs-serverless/pull/465))
- **core:** `DynamoDbService.getItem` に `ConsistentRead` サポートを追加し、`CommandService.getItem` / `getNextCommand` を通して伝播 — 再開の判定が、古いレプリカではなく最新のコミット済み状態を読むようになります ([PR #465](https://github.com/mbc-net/mbc-cqrs-serverless/pull/465))
- **cli:** `mbc new` で scaffold した infra テンプレートが `cdk synth`/`deploy` に失敗する問題を修正 — import-CSV の Step Functions 定義が未定義の `aws_stepfunctions` 識別子（`cdk.aws_stepfunctions` に修正）を参照しており、v1.3.4 で `mbc new` から作成した全プロジェクトが壊れていた。v1.3.5 にアップグレードすればデプロイ可能に戻る ([PR #465](https://github.com/mbc-net/mbc-cqrs-serverless/pull/465))

### 新機能

- **infra:** コマンドハンドラーの Step Functions ステートマシンに CloudWatch アラーム（`ExecutionsFailed` と自己再開の劣化経路）を追加し、`wait_prev_command` に 24時間のタイムアウトと catch を追加し、`SendTaskSuccess` の IAM 権限をコマンド用ステートマシンの ARN に限定します ([PR #465](https://github.com/mbc-net/mbc-cqrs-serverless/pull/465))
- **cli:** `mbc new` プロジェクト向けのローカル開発ツール — ローカルインフラのポートを `LOCAL_*_PORT` 環境変数で可変化（デフォルトは不変）、cognito-local の JWT issuer を `LOCAL_COGNITO_PORT` に追従、Step Functions Local の事前登録を堅牢化（起動待ち・実エラー時の fail-fast・登録済みステートマシンの許容）。デプロイ済みアプリの実行時挙動には影響なし ([PR #337](https://github.com/mbc-net/mbc-cqrs-serverless/pull/337))

### セキュリティ

- 一時的に無効化されていたブロッキング CI ゲート `npm audit --omit=dev --audit-level=high` を復活させ、`brace-expansion` を修正（トップレベル `brace-expansion@2` → `5.0.8`）。本番ルート監査: critical/high 0件 ([PR #482](https://github.com/mbc-net/mbc-cqrs-serverless/pull/482))
  - スコープ注記: 「0 critical/high」は root workspace のみに適用される。scaffold される infra テンプレート（`packages/cli/templates/infra`）は npm workspace メンバーではなく、`@aws/pdk`（ビルド時の cdk-graph ツール）を同梱しており、その推移的依存には high 脆弱性が残る。現在は CI で非ブロッキング監査され、[issue #486](https://github.com/mbc-net/mbc-cqrs-serverless/issues/486) で別途追跡している

---

## [1.3.4](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.3.4) (2026-07-17) {#v134}

### バグ修正

- **core, cli:** CDKインフラのテンプレートおよび環境変数の例における `ATTRIBUTE_LIMIT_SIZE` のデフォルト値を `389120`（380 KB）から `102400`（100 KB）に引き下げ — 従来のデフォルト値はDynamoDBの400 KBアイテム上限を基準にしていましたが、Step Functionsは各ステートあたり256 KBのペイロード上限を課しており、かつコマンド用ステートマシンはDynamoDB Streamイベントを2重（`input.$` と `context.$`）に渡すため、~110 KBを超えるインライン属性は `States.DataLimitExceeded` を引き起こす可能性がありました ([詳細を見る](/docs/environment-variables#dynamodb-configuration)) ([PR #466](https://github.com/mbc-net/mbc-cqrs-serverless/pull/466))
- **mcp-server:** 新しい `ATTRIBUTE_LIMIT_SIZE` のデフォルト値に関するガイダンスをスキルに追加 ([PR #470](https://github.com/mbc-net/mbc-cqrs-serverless/pull/470))

---

## [1.3.2](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.3.2) (2026-06-27) {#v132}

### 新機能

- **mcp-server:** AP028、AP029、AP030 のアンチパターン検出器を追加 ([詳細を見る](/docs/mcp-server#anti-pattern-detection)) ([PR #460](https://github.com/mbc-net/mbc-cqrs-serverless/pull/460), [PR #461](https://github.com/mbc-net/mbc-cqrs-serverless/pull/461))
  - AP028: NestJS モジュール間での `DataSyncHandler` 重複登録 — 検出して重複排除し、警告ログを出力
  - AP029: `@DataSyncHandler` の予約済み `'dynamodb'` タイプを使用するとハンドラーがディスパッチから静かに除外される
  - AP030: `@DataSyncHandler` で完全修飾テーブル名（`'-command'` で終わる）を使用するとハンドラーが静かにスキップされる

### バグ修正

- **core:** `DataSyncHandler` の重複登録を修正 — `ExplorerService` が `Set` でハンドラーを重複排除し、`CommandService` が `Map<constructor.name, instance>` で重複排除して削除された重複ごとに `warn` ログを出力するように ([PR #459](https://github.com/mbc-net/mbc-cqrs-serverless/pull/459))
- **core:** `publishSync` を修正 — ハンドラーディスパッチ前にバージョン付き `sk` が `command.sk` に代入されるようになり `IDataSyncHandler.up()` が正しいキーを受け取る。`updateStatus` エラーがサイレントにマスクされなくなった。デバッグを容易にするため `checkNextToken` の警告ログに `pk`/`sk` を追加。 ([詳細を見る](/docs/command-service#publishsync-audit-trail)) ([PR #460](https://github.com/mbc-net/mbc-cqrs-serverless/pull/460))

### セキュリティ

- npm 依存関係を強化 — `overrides`（`lodash`、`tmp`、`multer`、`ajv`、`picomatch`、`fast-xml-parser`）と個別アップグレード（`@nestjs/config` ^4.0.4、`@typescript-eslint` v8）で high/moderate 脆弱性を解消。本番ルート監査: critical/high 0件 ([PR #445](https://github.com/mbc-net/mbc-cqrs-serverless/pull/445)–[#453](https://github.com/mbc-net/mbc-cqrs-serverless/pull/453))
- **cli:** スキャフォールドテンプレートの `multer` を v2.2.0 にアップグレードして CVE-2026-5079（深いネストのマルチパートフィールド名による DoS）を修正 ([PR #463](https://github.com/mbc-net/mbc-cqrs-serverless/pull/463))
- ブロッキング CI ゲートを追加: `npm audit --omit=dev --audit-level=high` と ESLint 起動チェックがすべての PR で実行され、本番脆弱性があるとビルドが失敗する ([PR #448](https://github.com/mbc-net/mbc-cqrs-serverless/pull/448))

---

## [1.3.1](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.3.1) (2026-06-02) {#v131}

### 新機能

- **core:** グループベースのロール認可を追加 — `RolesGuard` はまず `custom:roles` の直接ロールを確認し、次に新しい `custom:groups` クレームに含まれるユーザーのグループから導出されたロールを確認します ([詳細を見る](/docs/authentication#group-based-roles)) ([PR #440](https://github.com/mbc-net/mbc-cqrs-serverless/pull/440))
  - 新しい `@GroupRoleResolver()` デコレータと `IGroupRoleResolver` インターフェース — アプリごとに 1 つだけリゾルバを実装し、グループ ID をロールにマッピングします（DynamoDB/RDS/設定から読み込み）。マッピングは JWT には保存されません
  - `UserContext` に `tenantRoles`（直接ロールの配列）と `tenantGroupIds`（アクティブテナントのグループ ID）が追加されました。`tenantRole`（単数）は後方互換性のため維持されます
  - オプトイン: 既存の `@Roles()` チェックはコード変更なしで動作し続けます
  - リゾルバの失敗は（暗黙の 403 ではなく）5xx として伝播するため、バックエンド障害を本来のアクセス拒否と区別できます
- **mcp-server:** v1.3.1 向けにスキルとアナライザを更新
  - AP027 アンチパターン検出を追加: `@GroupRoleResolver()` クラスに `@Injectable()` を併用してはいけません
  - `mbc-migrate` スキル: v1.3.1 のマイグレーションガイドを追加
  - `mbc-generate` スキル: グループロールリゾルバのコード生成テンプレートを追加
  - `mbc-review` スキル: AP022（グループロールリゾルバ）をチェックリストに追加

### バグ修正

- **core:** 不正な `custom:groups` クレームを例外ではなく許容（グループロールなしにフェイルクローズ）するようにし、不正なトークンでもリクエストをクラッシュさせず直接ロールのみのチェックに縮退します
- [マイグレーションガイド v1.3.1](/docs/migration/v1.3.1) でアップグレード手順を確認してください。

---

## [1.3.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.3.0) (2026-05-21) {#v130}

### 新機能

- **core:** `AppSyncEventsService` を追加 — AWS AppSync Events API によるリアルタイム通知のオプトイン HTTP pub/sub トランスポート ([詳細を見る](/docs/notification-module#appsync-events-service)) ([PR #433](https://github.com/mbc-net/mbc-cqrs-serverless/pull/433))
  - `NOTIFICATION_TRANSPORTS` 環境変数（カンマ区切り）でトランスポートを選択。デフォルトは `appsync-graphql` — 既存の GraphQL サブスクリプションの動作は変わりません
  - チャンネル構造: `/{namespace}/{tenantCode}/{action}/{sanitizedId}` — クライアントは AppSync ワイルドカード（`/*`）で任意の粒度でサブスクライブ可能
  - 認証: Lambda/ECS パブリッシュには IAM SigV4、クライアントサブスクライブには API キー
  - デュアルパブリッシュモード: 移行中は `NOTIFICATION_TRANSPORTS=appsync-graphql,appsync-event` で両方のトランスポートに同時パブリッシュ
  - 新規環境変数: `NOTIFICATION_TRANSPORTS`, `APPSYNC_EVENTS_ENDPOINT`, `APPSYNC_EVENTS_NAMESPACE` ([詳細を見る](/docs/environment-variables#appsync-events-env))
  - `@NotificationTransport` デコレータ: プラグイン式トランスポート登録 — フレームワークコードを変更せずにカスタムトランスポートを追加可能
- **cli:** CDK インフラテンプレート: `Config` 型に `appsyncEvents` と `notificationTransports` を追加 — `EventApi` + `ChannelNamespace` をプロビジョニングし、Lambda/ECS に `NOTIFICATION_TRANSPORTS`、`APPSYNC_EVENTS_ENDPOINT`、`APPSYNC_EVENTS_NAMESPACE` を注入、`grantPublish()` で `appsync:EventPublish` IAM 権限を自動付与
- **mcp-server:** v1.3.0 向けスキルとアナライザーを更新 ([PR #436](https://github.com/mbc-net/mbc-cqrs-serverless/pull/436))
  - AP026 アンチパターン検出器を追加: `INotificationTransport` 実装クラスに `@NotificationTransport` と `@Injectable` を二重指定するケース
  - `mbc-migrate` スキル: v1.3.0 マイグレーションガイドおよびバージョン互換性テーブルを更新
  - `mbc-generate` スキル: カスタム通知トランスポートのコード生成テンプレートを追加
  - `mbc-review` スキル: チェックリストに AP026 を追加
- [マイグレーションガイド v1.3.0](/docs/migration/v1.3.0) でアップグレード手順を確認してください。

---

## [1.2.6](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.2.6) (2026-05-06) {#v126}

### 新機能

- **core:** Repository の Read-Your-Writes（RYW）改善 — データテーブルがセッションバージョンに追いついた／追い越した時点で陳腐化したRYWセッションを即時パージし、「stale override」読み取りを解消 ([詳細を見る](/docs/command-service#ryw-session-cleanup)) ([PR #410](https://github.com/mbc-net/mbc-cqrs-serverless/pull/410))
  - `getItem`: `existing.version >= session.version` の場合、バックグラウンドでセッションをパージし永続化済みデータを直接返却（不要な Command テーブル読み取りをスキップ）
  - `listItemsByPk`: マージループ中に同期済みセッションをその場でクリーンアップ
  - `listItems`（RDSパス）: セッションごとのチェックを `Promise.all` で並列化し、直列N+1のレイテンシを解消
  - 新しいオプション `mergeOptions.getVersion` により、RDS行が既に追いついていることを証明できる場合は追加のDynamoDB GetItemをスキップ可能
  - `SessionService.delete()` と `DynamoDbService.deleteItem()` を追加（fire-and-forgetでの利用に安全）
  - 後方互換: `getVersion` はオプション。`RYW_SESSION_TTL_MINUTES` 未設定のプロジェクトは影響なし
- **mcp-server:** AP021 アンチパターン検出器を追加 — `CommandService 内で publishAsync 直後にイベントをemit`（Severity: High） ([詳細を見る](/docs/mcp-server#code-analysis-tools)) ([PR #408](https://github.com/mbc-net/mbc-cqrs-serverless/pull/408))
  - `commandService.publishAsync/publishSync` から200文字以内の `eventEmitter.emit()` 呼び出しを検出
  - 推奨: `publishAsync` 後はDynamoDB Streams経由で非同期にデータテーブルが書き込まれるため、イベント発行は `IDataSyncHandler.up()`/`down()` 内で行うこと
- **mcp-server:** 検出器AP番号（`analyze.ts`）とskill-doc AP番号（`skills/mbc-review/SKILL.md`）のクロスリファレンス表を追加 — 両者は独立した番号体系で、コードが一致するのは AP016〜AP019 と AP021 のみ ([PR #411](https://github.com/mbc-net/mbc-cqrs-serverless/pull/411))
  - 検出器の出力に対応するskill-doc AP番号を併記するように変更（例: `AP005: Hardcoded Tenant (skill-doc: AP002)`）
  - `mbc-migrate` スキル: v1.2.5・v1.2.6セクションとマイグレーションマトリクスのエントリを追加
  - `mbc-debug` スキル: v1.2.6での（意図的な）RYWセッション早期パージに関するトラブルシューティング項目を追加

### バグ修正

- **mcp-server:** `server.ts` がパッケージバージョンをハードコードしており、`lerna version` のたびにサイレントにずれていた問題を修正。実行時に `package.json` から読み込むように変更 ([PR #411](https://github.com/mbc-net/mbc-cqrs-serverless/pull/411))

---

## [1.2.5](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.2.5) (2026-04-10) {#v125}

### 新機能

- **import:** ZIPインポート処理をリファクタリング — ZIPジョブ処理を`ImportService`に直接統合し、独立した`ZipImportQueueEventHandler`を削除 ([詳細を見る](/docs/import#zip-import-architecture)) ([PR #404](https://github.com/mbc-net/mbc-cqrs-serverless/pull/404))
  - `ZipImportQueueEventHandler`を削除。ZIPインポートジョブは`ImportService`内で直接処理されるように変更
  - `ImportEventHandler`が`ZIP_MASTER_JOB`イベントに対してSQSパブリッシュをスキップするように変更
  - `CreateZipImportDto`のZIPインポートバリデーションを強化
  - ZIP処理のエラーハンドリングとロギングを改善
- **mcp-server:** `mbc_check_anti_patterns`ツールにAP016〜AP020のアンチパターン検出器を追加（合計20パターン） ([PR #403](https://github.com/mbc-net/mbc-cqrs-serverless/pull/403))
  - AP016: リスロー前のエラーロギング欠落（High）
  - AP017: 部分更新時の属性マージ誤り（High）
  - AP018: Swaggerドキュメント / `@ApiTags` 欠落（Low）
  - AP019: リストクエリのページネーション欠落（High）
  - AP020: トレーシング用`getCommandSource`欠落（Low）
- **mcp-server:** `mbc-migrate`と`mbc-debug`スキルをv1.1.x・v1.2.x破壊的変更ガイドで更新 ([PR #403](https://github.com/mbc-net/mbc-cqrs-serverless/pull/403))

### 依存関係

- **mcp-server:** `@modelcontextprotocol/sdk`を1.26.0から1.29.0に更新 ([PR #403](https://github.com/mbc-net/mbc-cqrs-serverless/pull/403))

---

## [1.2.4](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.2.4) (2026-04-09) {#v124}

### 新機能

- **task:** `TaskModule.register()`がグローバルモジュールを返すようになり、複数のフィーチャーモジュールへの登録が不要になりました ([PR #398](https://github.com/mbc-net/mbc-cqrs-serverless/pull/398))
  - 以前はタスク機能が必要な各モジュールで`TaskModule.register()`を呼び出す必要がありましたが、`AppModule`で一度だけ登録すればよくなりました
- **mcp-server:** AP015アンチパターン検出器を追加 — v1.2.4以降で不要となった`TaskModule.register()`の重複呼び出しを検出します ([PR #399](https://github.com/mbc-net/mbc-cqrs-serverless/pull/399))

---

## [1.2.3](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.2.3) (2026-04-08) {#v123}

### バグ修正

- **import:** `CsvBatchProcessor`にSmart Retryパターンを実装してHead-of-Line Blocking（Poison Pill）を修正 ([詳細を見る](/docs/import#csv-batch-error-handling)) ([PR #394](https://github.com/mbc-net/mbc-cqrs-serverless/pull/394))
  - 以前は、先頭行に永続的なバリデーションエラーがあるとバッチ全体が即座にクラッシュしていた
  - 各行を独立して処理し、エラーを蓄積してバッチ終了後に集約エラーをスローするよう修正
  - 有効な行は正常に保存、失敗行はSQSリトライをトリガー、成功済み行はEQUAL比較でスキップ（冪等性維持）
- **import:** `ImportQueueEventHandler`が`SingleImportProcessor`に生のSQSペイロードを渡していた問題を修正 ([PR #394](https://github.com/mbc-net/mbc-cqrs-serverless/pull/394))
  - `singleImportProcessor.process()`に`event.payload`（生のSQSペイロード）ではなく`event.importEvent`（パース済みオブジェクト）を渡すよう修正

---

## [1.2.2](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.2.2) (2026-04-08) {#v122}

### 新機能

- **import:** SQS統合と親ジョブカウンタートラッキングでインポート処理を強化 ([PR #387](https://github.com/mbc-net/mbc-cqrs-serverless/pull/387))
  - `ImportQueueEventHandler`が分散処理のためにサブジョブイベントをSQSにパブリッシュするようになりました
  - 子ジョブがエンキューされたときに親ジョブカウンターが正しくインクリメントされるようになりました
- **import:** `CsvImportSfnEventHandler`がSUCCEEDEDとFAILEDの両方のStep Functions結果を処理するよう修正 ([PR #387](https://github.com/mbc-net/mbc-cqrs-serverless/pull/387))

### バグ修正

- **core:** `extractInvokeContext`で不正なJWTトークンを適切に処理するよう修正 ([PR #388](https://github.com/mbc-net/mbc-cqrs-serverless/pull/388))
  - 破損または予期しないJWTペイロードによる認証失敗を防止

---

## [1.2.1](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.2.1) (2026-04-06) {#v121}

### 新機能

- **core:** SQSメッセージ操作のための`SqsService`と`SqsClientFactory`を追加 ([詳細を見る](/docs/queue#sqs-service)) ([PR #383](https://github.com/mbc-net/mbc-cqrs-serverless/pull/383))
  - `sendMessage()` — SQSキューへ単一メッセージを送信
  - `sendMessageBatch()` — 1回のAPIコールで最大10件のメッセージを送信
  - `receiveMessages()` — `MaxNumberOfMessages`（デフォルト: 10）と`WaitTimeSeconds`（デフォルト: 0）を設定可能なメッセージ受信
  - `deleteMessage()` — 処理済み単一メッセージの確認・削除
  - `deleteMessageBatch()` — 1回のAPIコールで最大10件のメッセージを削除
  - `SqsService`は`QueueModule`（グローバル）に登録され、アプリケーション全体でインジェクション可能
  - システム属性受信のための`MessageSystemAttributeNames`をサポート（廃止済みの`AttributeNames`は非公開）
- **core:** `SnsClientFactory`をシングルトン`SNSClient`インスタンス方式にリファクタリング ([PR #383](https://github.com/mbc-net/mbc-cqrs-serverless/pull/383))
  - 以前はトピックARNごとに個別クライアントをキャッシュしていたが、全publishコールでシングルインスタンスを共有するように変更
  - `getClient()`のシグネチャが`getClient(topicArn: string)`から`getClient()`に変更

---

## [1.2.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.2.0) (2026-04-02) {#v120}

### 破壊的変更

- **core:** `publishSync()`と`publishPartialUpdateSync()`がコマンドに変更がない場合（no-op）に`null`を返すように変更 ([詳細を見る](/docs/command-service#publishsync-audit-trail)) ([PR #375](https://github.com/mbc-net/mbc-cqrs-serverless/pull/375))
  - 戻り値の型が`Promise<CommandModel>`から`Promise<CommandModel | null>`に変更
  - `publishAsync()`および`publishPartialUpdateAsync()`の既存の挙動に統一
  - 移行方法: 戻り値のプロパティにアクセスする前にnullチェックを追加

### 新機能

- **core:** `SessionService`と`Repository`によるRead-Your-Writes（RYW）一貫性を追加 ([詳細を見る](/docs/command-service#read-your-writes)) ([PR #375](https://github.com/mbc-net/mbc-cqrs-serverless/pull/375))
  - `publishAsync`後、DynamoDB Streamの同期が完了する前でも同一ユーザーの後続読み取りがペンディングコマンドデータを返すように
  - オプトイン: `RYW_SESSION_TTL_MINUTES`環境変数を設定して有効化（例: `5`）
  - `CommandModule` / `@mbc-cqrs-serverless/core`から`Repository`クラスをエクスポート — `getItem`・`listItemsByPk`・`listItems`でRYWマージを提供
  - セッションテーブル`{NODE_ENV}-{APP_NAME}-session`を作成する必要あり（`dynamodbs/session.json`参照）
  - `RYW_SESSION_TTL_MINUTES`未設定時は無効 — 既存プロジェクトへの影響なし
- **mcp-server:** v1.2.0破壊的変更向けのAP013・AP014アンチパターン検出を追加 ([PR #377](https://github.com/mbc-net/mbc-cqrs-serverless/pull/377))
  - AP013: nullチェックなしで`publishSync`/`publishPartialUpdateSync`の戻り値を使用するパターンを検出
  - AP014: 廃止された`genNewSequence()`の使用を検出
  - `migration_guide`プロンプトにv1.2.0セクションを追加
- 両方の破壊的変更の詳細なアップグレード手順については、[マイグレーションガイド v1.2.0](/docs/migration/v1.2.0)を参照してください。

### バグ修正

- **import:** ZIPオーケストレーターのインポートステータス処理を修正 ([PR #370](https://github.com/mbc-net/mbc-cqrs-serverless/pull/370))
  - `ImportStatusHandler`がジョブ失敗時に`importJobStatus`を含むタスク成功を送信するように修正
  - `ZipImportSfnEventHandler`がCSVタスクの失敗数を集計し最終ジョブステータスを調整

---

## [1.1.6](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.1.6) (2026-03-30) {#v116}

### バグ修正

- **import:** ZIPオーケストレーターのインポートステータス処理を修正 ([PR #371](https://github.com/mbc-net/mbc-cqrs-serverless/pull/371)) (v1.2.0からのバックポート)
  - `ImportStatusHandler`がジョブ失敗時に`importJobStatus`を含むタスク成功を送信するように修正
  - `ZipImportSfnEventHandler`がCSVタスクの失敗数を集計し最終ジョブステータスを調整

---

## [1.1.5](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.1.5) (2026-03-28) {#v115}

### 新機能

- **import:** 大規模CSVインポート向けv2バッチ処理アーキテクチャを実装 ([詳細を見る](/docs/import-export-patterns#v2-batch-processing)) ([PR #366](https://github.com/mbc-net/mbc-cqrs-serverless/pull/366))
  - 行ごとの`import_tmp`書き込みをLambda内直接コマンドパブリッシュに置き換え、Hot Partitionボトルネックを解消
  - Distributed Mapを`MaxItemsPerBatch: 100`・`MaxConcurrency: 50`に設定し、スループットを大幅向上
  - 新しい`finalize_parent_job`ステートがバッチサマリーを集約し、DynamoDB `UpdateItem`を1回だけ呼び出して最終ステータスを書き込む
  - `CommandFinishedHandler`から行ごとのアトミックカウンター更新を削除し、大規模時のDynamoDBスロットリングを解消
  - `ImportEntityProfile`に`ImportPublishMode`enum（`SYNC` / `ASYNC`）を追加し、エンティティごとのパブリッシュモード設定を可能に
  - 空の`processingResults`ガードを追加: バッチ結果が受信されない場合はジョブを`FAILED`としてマーク

### 破壊的変更

- **import:** CSVインポートでリアルタイムの行レベル進捗追跡が廃止 ([詳細を見る](/docs/import-export-patterns#v2-batch-processing-breaking-changes))
  - `processedRows`・`succeededRows`・`failedRows`カウンターはStep Functions実行完了時に一括集計されるように変更
  - 個別のCSV行は`import_tmp` DynamoDBテーブルに書き込まれなくなった
  - `import-csv`ステートマシンに新しい`finalize_parent_job`ステートと`resultPath: '$.processingResults'`が必要 — CDKと`serverless.yml`をこのパッケージと同時に更新すること

### テスト

- `ImportQueueEventHandler`のSYNC/ASYNCルーティングテストを追加（EQUAL/NOT_EXIST/CHANGED × SYNC/ASYNC + フォールバックの6テストケース）
- `CsvImportSfnEventHandler`の空`processingResults`ガードテストを追加
- バッチ集計テストを追加（1,000 + 500行、COMPLETEDおよびFAILEDシナリオ）

---

## [1.1.4](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.1.4) (2026-03-27) {#v114}

### 新機能

- **core:** `publishSync`の監査証跡とHistoryテーブルの一致を復元 ([詳細を見る](/docs/command-service#publishsync-audit-trail)) ([PR #363](https://github.com/mbc-net/mbc-cqrs-serverless/pull/363))
  - `publishSync`が`status: 'publish_sync:STARTED'`と`syncMode: 'SYNC'`でCommandテーブルに不変イベントを書き込むように
  - `publishSync`がHistoryテーブルに書き込むようになり、非同期Step Functionsパイプラインと一致
  - コマンドライフサイクルが`publish_sync:STARTED` → `finish:FINISHED`（エラー時は`publish_sync:FAILED`）に
  - `publishAsync`から`isNotCommandDirty`早期リターン最適化を移植 — 変更なしの場合は`null`を返す
  - DynamoDB Streamフィルターを更新し`syncMode=SYNC`レコードを除外、Step Functionsの二重実行を防止
  - `DefaultEventFactory`もローカル開発環境向けに`syncMode=SYNC`レコードをフィルタリング

### テスト

- `publishSync`の監査証跡とHistory一致の包括的なテストを追加

---

## [1.1.3](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.1.3) (2026-03-24) {#v113}

### バグ修正

- **import:** CSVインポートのDistributed Mapステート結果が256KB制限を超える問題を修正 ([詳細を見る](/docs/import-export-patterns#csv-total-row-counting)) ([PR #348](https://github.com/mbc-net/mbc-cqrs-serverless/pull/348))
  - Distributed Mapに`resultPath: DISCARD`を設定し、子実行結果がステートデータに集約されることを防止
  - `CsvImportSfnEventHandler`から`MapResult`依存を削除し、代わりにS3から`countCsvRows()`を使用
  - S3ストリームが読み取れない場合のエラーハンドリングを追加

### CI/CD

- npm OIDC trusted publishingに切り替え、`NPM_TOKEN`シークレットへの依存を排除 ([PR #357](https://github.com/mbc-net/mbc-cqrs-serverless/pull/357))
  - 組み込みOIDCサポートのためlernaをv8からv9にアップグレード
  - publishジョブに`id-token: write`パーミッションを追加
  - Node 22+互換性のためlockfile同期ステップを追加

### テスト

- `CsvImportSfnEventHandler`のfinalize_parent_jobロジックの包括的なテストを追加
  - failedRows > 0の場合のFAILEDステータスをテスト
  - 全行成功時のCOMPLETEDステータスをテスト
  - 処理が未完了の場合にステータスが更新されないことをテスト
  - S3ストリームが読み取れない場合のエラーハンドリングをテスト

---

## [1.1.2](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.1.2) (2026-02-25) {#v112}

### 新機能

- **master:** マスター設定とデータのビルトインupsertメソッドを追加 ([詳細を見る](/docs/master#upsert-pattern))
  - MasterSettingService用の`upsertTenantSetting()`、`upsertSetting()`、`upsertBulk()`
  - MasterDataService用の`upsert()`、`upsertSetting()`、`upsertBulk()`
  - 新規レコードの作成、変更レコードの更新、未変更レコードのスキップを自動的に行う
  - ソフト削除されたレコードの再作成をサポート
- **master:** 統合バルクupsert API（`/api/master-bulk/`）を追加 ([詳細を見る](/docs/master#unified-bulk-upsert))
  - 設定とデータの両方を処理する単一エンドポイント
  - `settingCode`フィールドの有無でアイテムをルーティング
  - レスポンスで元の入力順序を保持
  - テナントコードバリデーションを適用
- **master:** すべてのバルクDTOに`@ArrayMaxSize(100)`バリデーションを追加
- **master:** 個別のバルクエンドポイント（`/api/master-setting/bulk`、`/api/master-data/bulk`）にテナントコードバリデーションを追加

### バグ修正

- **core:** `checkVersion`のエラーメッセージが実際の`commandVersion`ではなくハードコードされた値を使用していた問題を修正 ([PR #331](https://github.com/mbc-net/mbc-cqrs-serverless/pull/331))
- **master:** `createSetting`で`seq === 0`がfalsyとして扱われる問題をnullチェック（`seq == null`）に変更して修正
- **master:** `createSetting`でseq変更前にattributesをクローンしてDTOミューテーションを修正

### テスト

- MasterBulkControllerの包括的なユニットテストを追加（8テストケース）
- MasterDataServiceのupsertおよびupsertBulkメソッドのユニットテストを追加
- MasterSettingServiceのupsertTenantSettingおよびupsertBulkメソッドのユニットテストを追加
- マスターデータと設定のupsertシナリオの統合テストを追加

---

## [1.1.1](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.1.1) (2026-02-07) {#v111}

### バグ修正

- **cli:** 不足していた`import_tmp.json` DynamoDBテーブルテンプレートを追加 ([詳細を見る](/docs/dynamodb#system-table-definitions)) ([PR #323](https://github.com/mbc-net/mbc-cqrs-serverless/pull/323))
  - CLIテンプレートに`import_tmp`テーブル定義が含まれておらず、`npm run offline:sls`が失敗していました
  - `serverless.yml`が参照する`LOCAL_DDB_IMPORT_TMP_STREAM`環境変数は、マイグレーション時にテーブルが作成される必要があります
  - 以前のバージョンを使用している場合の回避策は[よくある問題](/docs/common-issues#missing-import-tmp-table)を参照

---

## [1.1.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.1.0) (2026-02-03) {#v110}

### 破壊的変更

- **tenant:** `TENANT_COMMON`のenum値を`'COMMON'`から`'common'`（小文字）に変更
  - この変更はパーティションキーのフォーマットに影響します: `TENANT#COMMON` → `TENANT#common`
  - **マイグレーション必須:** `TENANT#COMMON`パーティションキーを持つ既存データの移行が必要です
  - 詳細な手順は[マイグレーションガイド](/docs/migration/v1.1.0)を参照してください
- **core:** 非推奨の`CommandService.publish()`メソッドを削除 ([詳細を見る](/docs/migration/v1.1.0#breaking-change-3-deprecated-methods-removed))
  - 代わりに`CommandService.publishAsync()`を使用してください
- **core:** 非推奨の`CommandService.publishPartialUpdate()`メソッドを削除
  - 代わりに`CommandService.publishPartialUpdateAsync()`を使用してください
- **sequence:** 非推奨の`SequencesService.genNewSequence()`メソッドを削除
  - 代わりに`SequencesService.generateSequenceItem()`を使用してください

### 新機能

- **core:** 大文字小文字を区別しないマッチングのためのテナントコード正規化を追加 ([詳細を見る](/docs/data-migration-patterns#tenant-code-normalization-migration))
  - テナントコードは自動的に小文字に正規化されるようになりました
  - `getUserContext()`は正規化されたテナントコードを返します
  - すべてのDynamoDB操作は一貫性のため正規化されたテナントコードを使用します
- **core:** 明示的な正規化のための`normalizeTenantCode()`ユーティリティ関数を追加
- **core:** 共通テナント検出のための`isCommonTenant()`ユーティリティ関数を追加
- **core:** AWS SESメールのカテゴリ分けとフィルタリング用EmailTagsサポートを追加 ([詳細を見る](/docs/notification-module#email-tags))
  - `EmailNotification`インターフェースに新しい`emailTags`オプション
  - タグはSESに渡されメールのカテゴリ分けとトラッキングに使用
- **core:** RolesGuardに拡張可能なテナント検証を追加 ([詳細を見る](/docs/authentication#tenant-verification))
  - `isHeaderOverride()`: ヘッダーベースのテナントオーバーライドを検出
  - `canOverrideTenant()`: クロステナントアクセスの権限をチェック
  - `getCommonTenantCodes()`: 設定可能な共通テナントリスト
  - `getCrossTenantRoles()`: 設定可能なクロステナントロール（デフォルト: 'system_admin'）
- **cli:** スキル更新用のnpmレジストリバージョンチェックを追加
  - ローカルのpackage.jsonではなくnpmレジストリから最新バージョンを取得
  - ネットワークリクエストを削減するための24時間キャッシュ
  - オフライン時はキャッシュバージョンにフォールバック

### セキュリティ

- **core:** テナントコードヘッダーオーバーライドをシステム管理者のみに制限
  - 以前は`custom:tenant` Cognito属性のないユーザーがヘッダー経由で任意のテナントを指定可能でした
  - 現在はグローバル`system_admin`ロールを持つユーザーのみが`x-tenant-code`ヘッダーでテナントコードをオーバーライド可能
  - 一般ユーザーはCognitoで`custom:tenant`を設定する必要があります

### バグ修正

- **master:** MasterSettingServiceとMasterDataServiceでの`TENANT_COMMON`定数の使用を修正
  - 以前ハードコードされていた`'COMMON'`文字列は`SettingTypeEnum.TENANT_COMMON`を使用するようになりました
  - フレームワーク全体で一貫したパーティションキー生成を保証

### テスト

- **tenant:** TenantServiceメソッドの包括的なテストを追加
  - `getTenant()`: 取得テスト
  - `updateTenant()`: 更新と属性マージテスト
  - `deleteTenant()`: ソフト削除テスト
  - `addTenantGroup()`: グループ管理テスト
  - `customizeSettingGroups()`: 設定カスタマイズテスト
  - `createTenantGroup()`: テナントグループ作成テスト
- **tenant:** SettingTypeEnum検証テストを追加
  - `TENANT_COMMON = 'common'`（小文字）を検証
  - enumの完全性と一貫性を保証
- **core:** テナントコード正規化テストを追加（70件以上のテストケース）
- **core:** テナント正規化コマンドテストを追加（30件以上のテストケース）
- **core:** 包括的な依存関係統合テストを追加（3400以上のテスト）
  - AWS SDK統合テスト（DynamoDB、S3、SNS、SQS、Step Functions、SES）
  - NestJS動作テスト（デコレーター、設定、DI、Swagger）
  - サードパーティライブラリテスト（class-transformer、class-validator、RxJS）

### ドキュメント

- v1.1.0テナントコード変更のマイグレーションガイドを追加

---

## [1.0.26](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.26) (2026-01-26) {#v1026}

### 新機能

- **cli:** 環境変数によるローカルサービスポートの設定機能を追加 ([詳細を見る](/docs/installation#configuring-local-ports)) ([PR #300](https://github.com/mbc-net/mbc-cqrs-serverless/pull/300))
  - `LOCAL_HTTP_PORT`、`LOCAL_DYNAMODB_PORT`、`LOCAL_RDS_PORT`などのポート変数をサポート
  - 他のサービスとのポート競合を解決可能に
  - 設定はDocker Compose、Serverless Offline、トリガースクリプトに自動的に適用

### セキュリティ

- セキュリティ修正のため`diff`パッケージを4.0.2から4.0.4に更新 ([PR #297](https://github.com/mbc-net/mbc-cqrs-serverless/pull/297), [PR #299](https://github.com/mbc-net/mbc-cqrs-serverless/pull/299))
- プロトタイプ汚染修正のため`lodash`パッケージを4.17.21から4.17.23に更新 ([PR #298](https://github.com/mbc-net/mbc-cqrs-serverless/pull/298))

---

## [1.0.25](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.25) (2026-01-19) {#v1025}

### 新機能

- **core:** 高度な変数置換によるインラインテンプレートメールの機能強化 ([詳細を見る](/docs/notification-module#advanced-template-features))
  - テンプレート変数のネストプロパティアクセスをサポート（例：二重波括弧プレースホルダーでの user.profile.name）
  - テンプレート変数でのUnicode/日本語キーのサポート
  - プレースホルダー内の空白トリミング（変数名前後のスペースを無視）
  - テンプレートコンパイルのローカル開発フォールバック機能の改善

---

## [1.0.24](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.24) (2026-01-17) {#v1024}

### 新機能

- **mcp-server:** ガイド付き開発支援のためのClaude Code Skillsを追加 ([詳細を見る](/docs/mcp-server#claude-code-skills))
  - `/mbc-generate`: ボイラープレートコードを生成（モジュール、サービス、コントローラー、DTO、ハンドラー）
  - `/mbc-review`: ベストプラクティスとアンチパターン（20パターン）のコードレビュー
  - `/mbc-migrate`: バージョン移行と破壊的変更のガイド
  - `/mbc-debug`: 一般的な問題のデバッグとトラブルシューティング
  - Skillsはnpmパッケージ経由で配布され、`~/.claude/skills/`または`.claude/skills/`にインストール可能
- **cli:** 簡単なskillsインストールのための`mbc install-skills`コマンドを追加 ([詳細を見る](/docs/cli#install-skills))
  - skillsを個人ディレクトリ（`~/.claude/skills/`）またはプロジェクトディレクトリ（`.claude/skills/`）にインストール
  - オプション: `--project`, `--force`, `--list`

### バグ修正

- **core:** パラメータ名のタイポを修正：`skExpession`を`skExpression`に
  - 影響するパッケージ: core, directory, master, task, ui-setting
  - これは古いパラメータ名を参照していたTypeScriptユーザーにとっては破壊的変更でした

---

## [1.0.23](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.23) (2026-01-16) {#v1023}

### 新機能

- **core:** インラインテンプレートメールサポートと`sendInlineTemplateEmail()`メソッドを追加 ([詳細を見る](/docs/notification-module#inline-template-emails))
  - EmailServiceに新しい`sendInlineTemplateEmail(msg: TemplatedEmailNotification)`メソッド
  - 動的データ置換によるインラインHTML/テキストテンプレートのサポート
  - SESが利用できない場合の手動テンプレートコンパイルによるローカル開発フォールバック
  - 新しいインターフェース: `InlineTemplateContent`, `TemplatedEmailNotification`

---

## [1.0.22](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.22) (2026-01-16) {#v1022}

### 新機能

- **mcp-server:** AI支援開発のためのコード分析ツールを追加 ([詳細を見る](/docs/mcp-server#code-analysis-tools))
  - `mbc_check_anti_patterns`: 重大度レベル付きでコード内の一般的なアンチパターンを検出
  - `mbc_health_check`: プロジェクトヘルスチェック（依存関係、構造、設定）
  - `mbc_explain_code`: MBC CQRSコンテキストでコードを分析・説明

### バグ修正

- **mcp-server:** コード分析ツールの堅牢性を向上
  - アンチパターンを連番で再採番（AP001-AP010）
  - 誤検出を防ぐため正規表現のマッチ範囲を制限
  - ファイル読み取りとJSON解析のエラーハンドリングを追加
  - 分析ツールに18のユニットテストを追加

### セキュリティ

- 依存関係のセキュリティ脆弱性を修正: qs, express, body-parser

### 依存関係

- qsを6.13.0から6.14.1に更新
- @nestjs/platform-expressを10.4.20から10.4.22に更新
- expressを4.21.2から4.22.1に更新
- body-parserを1.20.3から1.20.4に更新

---

## [1.0.21](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.21) (2026-01-15) {#v1021}

### 新機能

- **import:** ImportModuleにZIPファイナライゼーションフックのサポートを追加
  - カスタムインポート後処理用の新しい`IZipFinalizationHook`インターフェース
  - `ImportModule.register()`の`zipFinalizationHooks`オプションでフックを登録
  - フックは結果、ステータス、実行入力を含む`ZipFinalizationContext`を受け取る

---

## [1.0.20](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.20) (2026-01-11) {#v1020}

### バグ修正

- **import:** Step Functions CSVハンドラーが子ジョブの失敗に関わらず常にCOMPLETEDステータスを設定する問題を修正
  - `CsvImportSfnEventHandler.finalizeParentJob()`を修正し、子ジョブが失敗した場合に正しくFAILEDステータスを設定
  - `csv_loader`ステートの`CsvImportSfnEventHandler`を修正し、失敗を伴う早期終了時に正しくステータスを設定
  - 以前は三項演算子が両方のケースでCOMPLETEDを返していました: `failedRows > 0 ? COMPLETED : COMPLETED`
  - failedRows > 0の場合、正しくFAILEDを返すように修正: `failedRows > 0 ? FAILED : COMPLETED`
  - このバグにより、子インポートジョブが失敗してもStep FunctionsがSUCCESSを報告していました
  - 詳細は[CsvImportSfnEventHandler](/docs/import-export-patterns#csvimportsfneventhandler)を参照

---

## [1.0.19](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.19) (2026-01-11) {#v1019}

### バグ修正

- **import:** 子インポートジョブが失敗した際にマスタージョブのステータスがFAILEDに更新されない問題を修正
  - 以前は、子インポートジョブが`ConditionalCheckFailedException`などのエラーで失敗した場合、マスタージョブのステータスが無期限に`PROCESSING`のままでした
  - `incrementParentJobCounters`を修正し、子ジョブが失敗した場合にマスタージョブのステータスを正しく`FAILED`に設定（以前は常に`COMPLETED`を設定）
  - `ImportQueueEventHandler.handleImport`がエラー時に`incrementParentJobCounters`を呼び出すように修正し、親カウンターが更新されることを保証
  - エラーハンドラーから`throw error`を削除し、Lambdaのクラッシュを防ぎ、適切なステータス伝播を可能に
  - この修正はv1.0.18で開始したStep Functionsエラーハンドリングを完成させ、`SendTaskFailure`が適切にトリガーされることを保証
  - 詳細は[ImportQueueEventHandlerエラーハンドリング](/docs/import-export-patterns#import-error-handling)を参照

---

## [1.0.18](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.18) (2026-01-10) {#v1018}

### バグ修正

- **import:** Step Functionsの適切なエラーハンドリングのため、`ImportStatusHandler`に`SendTaskFailure`サポートを追加
  - 以前は、インポートジョブが失敗した際、`SendTaskSuccess`のみ実装されていたため、Step Functionが無期限に待機していました
  - ジョブが失敗した際にハンドラーが適切に`SendTaskFailure`を送信し、Step Functionsがエラーを正しく処理できるようになりました
  - `SendTaskFailureCommand`を送信する`sendTaskFailure()`メソッドを追加
  - ハンドラーがCSVインポートジョブの`COMPLETED`と`FAILED`の両方のステータスを処理するようになりました
  - 詳細は[ImportStatusHandler API](/docs/import-export-patterns#importstatushandler-api)を参照

---

## [1.0.17](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.17) (2026-01-08) {#v1017}

### バグ修正

- **master:** `MasterDataService.search()`の`masterTypeCode`比較を修正 - `settingCode`検索パラメータを部分一致（`contains`）から完全一致に変更 ([詳細を見る](/docs/master#search-parameters))
- **cli:** setTimeoutを削除してAbstractRunnerテストを安定化し、CIの不安定なテスト失敗を修正

### セキュリティ

- 依存関係のセキュリティ脆弱性を修正: jws (HMAC署名検証の問題), nodemailer (DoS脆弱性)

### 依存関係

- validatorを13.15.20から13.15.26に更新
- @modelcontextprotocol/sdkを1.25.1から1.25.2に更新

### ドキュメント

- すべてのパッケージのREADMEファイルを包括的なAPIリファレンスと使用例で更新
- tenantパッケージのREADMEで`createTenantGroup`パラメータ名を修正
- 日本語ガイドのリンクを公式ドキュメントに更新

---

## [1.0.16](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.16) (2025-12-31) {#v1016}

### バグ修正

- **cli:** テスト生成ファイルのクリーンアップを追加し、.gitignoreを更新
- **master, directory, task, cli:** エラーメッセージを改善してわかりやすく

### 新機能

- インポート作成時のattributesに__s3Keyを含める
- Zipモードでテーブル名を提供
- CreateImportDtoにオプションのs3Keyを追加

---

## [1.0.15](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.15) (2025-12-31) {#v1015}

### バグ修正

- **ui-setting:** エラーメッセージを改善してわかりやすく
- **mcp-server:** ERROR_CATALOG.mdの検索にMBC_PROJECT_PATHを使用

---

## [1.0.14](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.14) (2025-12-29) {#v1014}

### 新機能

- **mcp-server:** AIツール統合用のMCPサーバーパッケージを追加

### ドキュメント

- 包括的なエラーメッセージカタログを追加
- コアインターフェースにJSDocコメントを追加
- 運用ドキュメント（FAQ、トラブルシューティング、セキュリティ）を追加
- AI対応ドキュメントファイルを追加

---

## [1.0.13](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.13) (2025-12-26) {#v1013}

### 新機能

- CreateZipImportDtoとZipImportQueueEventHandlerを強化

---

## [1.0.12](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.12) (2025-12-23) {#v1012}

### バグ修正

- TenantServiceでテナント属性をマージ

---

## [1.0.11](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.11) (2025-12-22) {#v1011}

### バグ修正

- SequencesServiceで不明なソースIPを処理

---

## [1.0.10](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.10) (2025-11-28) {#v1010}

### バグ修正

- TenantServiceのcreateTenantGroupメソッドを修正

---

## [1.0.9](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.9) (2025-11-26) {#v109}

### バグ修正

- Node.js 24互換性のためLambdaハンドラーからコールバックパラメーターを削除

---

## [1.0.8](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.8) (2025-11-17) {#v108}

### セキュリティ

- セキュリティ修正のためjws依存関係を更新

---

## [1.0.7](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.7) (2025-11-07) {#v107}

### セキュリティ

- サンプルのvalidator依存関係を更新
- セキュリティ修正のためjs-yaml依存関係を更新

---

## [1.0.6](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.6) (2025-11-05) {#v106}

### 新機能

- **master:** MasterDataCreateDtoにtenantCodeサポートを追加し、サービスロジックを更新

---

## [1.0.5](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.5) (2025-11-04) {#v105}

### 新機能

- **master:** DTOとサービスロジックにtenantCodeサポートを追加してマスター設定を強化

---

## [1.0.4](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.4) (2025-10-29) {#v104}

### 新機能

- **core:** ブートストラップと環境検証に設定可能なリクエストボディサイズ制限を追加
- **master:** マスターデータと設定のバルク作成エンドポイントを追加

### 依存関係

- validatorを13.11.0/13.12.0から13.15.20に更新
- multerを1.4.4-lts.1から2.0.2に、@nestjs/platform-expressを10.4.4から10.4.20に更新
- CLIテンプレートでaxiosを1.7.7から1.13.1に更新

---

## [1.0.3](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.3) (2025-10-23) {#v103}

### 新機能

- **master:** マスターデータと設定のバルク作成エンドポイントを追加し、効率向上のためのバッチ操作を実現

---

## [1.0.2](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.2) (2025-10-16) {#v102}

### 新機能

- **survey:** サーベイテンプレート管理用のサーベイテンプレートAPIを追加

### 依存関係

- /examples/masterで@nestjs/commonを10.3.0から10.4.16に更新
- /examples/seqでmulterを1.4.4-lts.1から2.0.2に、@nestjs/platform-expressを10.4.15から10.4.20に更新
- @nestjs/cliを10.4.5から11.0.10に、inquirerを8.2.6から8.2.7に更新

---

## [1.0.1](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.1) (2025-09-19) {#v101}

### 新機能

- **import:** インポートモジュールにzipモードサポートを追加し、圧縮ファイルのインポートを実現

---

## [1.0.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.0) (2025-09-18) {#v100}

### ハイライト

- 初の安定版プロダクションリリース
- ベータ版0.1.74がベース

---

## ベータリリース (0.1.x) {#beta-releases}

## [0.1.75-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.74-beta.0...v0.1.75-beta.0)

### バグ修正

- **import:** Step Functionsの適切なエラーハンドリングのため、`ImportStatusHandler`に`SendTaskFailure`サポートを追加
  - 以前は、インポートジョブが失敗した際、`SendTaskSuccess`のみ実装されていたため、Step Functionが無期限に待機していました
  - ジョブが失敗した際にハンドラーが適切に`SendTaskFailure`を送信し、Step Functionsがエラーを正しく処理できるようになりました
  - `SendTaskFailureCommand`を送信する`sendTaskFailure()`メソッドを追加
  - ハンドラーがCSVインポートジョブの`COMPLETED`と`FAILED`の両方のステータスを処理するようになりました
  - 詳細は[ImportStatusHandler API](/docs/import-export-patterns#importstatushandler-api)を参照

---

## [0.1.74-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.73-beta.0...v0.1.74-beta.0) (2025-08-25)

### 新機能

- インポートモジュールの実装
- インポートモジュール用のインフラ更新
- インポートモジュール用のローカルインフラ更新

---

## [0.1.73-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.72-beta.0...v0.1.73-beta.0) (2025-07-31)

### バグ修正

- **master:** パッケージインストールの問題を修正

---

## [0.1.72-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.71-beta.0...v0.1.72-beta.0) (2025-07-24)

### 新機能

- マスターデータと設定の大文字小文字を区別しない検索を追加

---

## [0.1.71-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.70-beta.0...v0.1.71-beta.0) (2025-07-18)

### バグ修正

- CIをブロックしていたコアパッケージのテスト失敗を修正
- GitHubワークフローの問題を修正
- Step Function名の長さ制限を処理
- StepFunctionServiceの実行名長さバリデーション

### 新機能

- CLIパッケージの包括的なテスト強化
- コアパッケージサービスのユニットテスト強化
- コントローラーの包括的なユニットテストを実装
- マスターパッケージサービスのユニットテスト強化
- シーケンスサービスのテスト強化
- タスクサービスのユニットテスト強化
- 不足していたサービスのユニットテストを実装
- 高優先度パッケージのユニットテストを実装

---

## [0.1.70-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.69-beta.0...v0.1.70-beta.0) (2025-07-14)

### バグ修正

- **master:** マスター設定のユニットテストを修正
- パッケージバージョンを更新

### 新機能

- **master:** テナントへのコピー機能を追加

---

## [0.1.69-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.68-beta.0...v0.1.69-beta.0) (2025-07-07)

### バグ修正

- **master:** ユニットテストを更新

### 新機能

- **master:** Prismaオプションを追加

---

## [0.1.68-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.67-beta.0...v0.1.68-beta.0) (2025-07-01)

### バグ修正

- ビルドライブラリCIを修正
- インポートテンプレートマスターデータモジュールを更新

### 新機能

- テンプレートマスターAPIを追加

---

## [0.1.67-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.66-beta.0...v0.1.67-beta.0) (2025-06-10)

### 新機能

- EmailServiceを添付ファイルサポートに拡張

---

## [0.1.65-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.64-beta.0...v0.1.65-beta.0) (2025-05-19)

### バグ修正

- 空のAppSync URL問題を修正
- テストAppSync URLを修正

### 新機能

- 2番目のAppSyncサポートを追加

---

## [0.1.58-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.57-beta.0...v0.1.58-beta.0) (2025-04-24)

### バグ修正

- マスターデータアイテムからのフォーマットシーケンス取得を修正

---

## [0.1.55-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.54-beta.0...v0.1.55-beta.0) (2025-02-14)

### 新機能

- Node 20ランタイムを使用するようテンプレートを更新

---

## [0.1.53-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.52-beta.0...v0.1.53-beta.0) (2025-02-12)

### 新機能

- タスク処理用のキューとStep Functionを追加
- Step Functionによるタスク処理

---

## [0.1.51-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.50-beta.0...v0.1.51-beta.0) (2025-01-17)

### バグ修正

- 説明テキストを修正

### 新機能

- ロガーを追加
- スキーマティック説明を追加
- コントローラー生成用スキーマティックを追加
- DTO、サービス、エンティティ生成用スキーマティックを追加
- モジュール生成用スキーマティックを追加

---

## [0.1.50-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.49-beta.0...v0.1.50-beta.0) (2025-01-14)

### バグ修正

- シリアライズヘルパーのエンティティフィールド処理を修正

### 新機能

- 内部/外部構造変換用のシリアライズヘルパー関数を追加

---


## 関連ドキュメント

- [マイグレーションガイド v1.8.0](/docs/migration/v1.8.0) - v1.8.0アップグレードガイド（マスターのキールール、アクセス制御、コピー）
- [マイグレーションガイド v1.7.0](/docs/migration/v1.7.0) - v1.7.0アップグレードガイド（コマンドアドミッション条件）
- [マイグレーションガイド v1.6.0](/docs/migration/v1.6.0) - v1.6.0アップグレードガイド（Node.js 22）
- [マイグレーションガイド v1.3.0](/docs/migration/v1.3.0) - v1.3.0アップグレードガイド（nodemailer v8）
- [マイグレーションガイド v1.2.0](/docs/migration/v1.2.0) - v1.2.0アップグレードガイド（publishSyncのnull返却）
- [マイグレーションガイド v1.1.0](/docs/migration/v1.1.0) - v1.1.0アップグレードガイド（TENANT_COMMON、テナントコードの正規化）
- [バージョン競合ガイド](/docs/version-conflict-guide) - アップグレード時のバージョン競合処理
- [Web変更履歴](/docs/web-changelog) - master-webおよびsurvey-webフロントエンドパッケージのリリースノート

## 関連リンク

- [GitHub Releases](https://github.com/mbc-net/mbc-cqrs-serverless/releases)
- [npm Package](https://www.npmjs.com/package/@mbc-cqrs-serverless/core)
