---
sidebar_position: 7
description: マルチテナントサーバーレスアプリケーションでのファイルとフォルダー管理のためのS3統合を持つディレクトリ管理モジュール。
---

# ディレクトリモジュール

MBC CQRS ServerlessフレームワークのためのS3統合を備えたディレクトリ管理機能です。

## インストール {#installation}

```bash
npm install @mbc-cqrs-serverless/directory
```

## 概要 {#overview}

Directoryパッケージは、マルチテナントCQRSアーキテクチャにおける包括的なファイルとフォルダの管理を提供します。Amazon S3と統合してファイルストレージを管理し、詳細なアクセス権限をサポートします。

## 機能 {#features}

- **ディレクトリCRUD操作**: フォルダとファイルの作成、読み取り、更新、削除
- **S3統合**: Amazon S3との完全なファイル管理
- **アクセス権限**: 特定のフォルダとファイルに対する詳細な権限
- **マルチテナントサポート**: テナント分離されたディレクトリ管理
- **イベント駆動アーキテクチャ**: コマンド/イベントハンドリングを備えたCQRSパターン上に構築
- **RESTful API**: ディレクトリ操作のための完全なREST API
- **バージョン履歴**: ファイルとフォルダの以前のバージョンを追跡および復元

## 基本セットアップ {#basic-setup}

### モジュール設定

```typescript
import { DirectoryStorageModule } from '@mbc-cqrs-serverless/directory';
import { Module } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Module({
  imports: [
    DirectoryStorageModule.register({
      enableController: true,  // Enable REST API endpoints (REST APIエンドポイントを有効化)
      prismaService: PrismaService,  // 必須（directory サービスが注入する）
      dataSyncHandlers: [],  // Optional data sync handlers (オプションのデータ同期ハンドラー)
    }),
  ],
})
export class AppModule {}
```

## テーブル名の設定 {#configurable-table-name}

モジュールは既定で `directory` DynamoDB テーブルを使用する。後方互換オプションでテーブル名と関連識別子を上書きでき、省略すれば現行の挙動が維持される。`register` と `registerAsync` の両方が受け付ける。

| オプション | 既定値 | 説明 |
|--------|---------|-------------|
| `tableName` | `directory` | DynamoDB の raw ベーステーブル名。物理テーブルは `${NODE_ENV}-${APP_NAME}-${tableName}` に `-command` / `-data` / `-history` サフィックスが付く。 |
| `pkPrefix` | `DIRECTORY` | パーティションキーのプレフィックス（`#` 区切りの前）。 |
| `prismaModelName` | `directory` | RDS 読み取りに使う Prisma モデルのアクセサ名。 |

```typescript
// directory モジュールを「document」として運用する opt-in 例
DirectoryStorageModule.register({
  enableController: true,
  prismaService: PrismaService,
  tableName: 'document',
  pkPrefix: 'DOCUMENT',
  prismaModelName: 'document',
});

// 非同期設定 — factory は PrismaService の**インスタンス**を解決して返すこと
DirectoryStorageModule.registerAsync({
  tableName: 'document',
  pkPrefix: 'DOCUMENT',
  prismaModelName: 'document',
  imports: [PrismaModule],
  inject: [PrismaService],
  useFactory: (prisma) => ({ prismaService: prisma }),
});
```

:::warning 3つのオプションはセットで設定する
`tableName` だけを変更すると、パーティションキーは `DIRECTORY#` のまま `prismaService.directory` を読むという不整合になる。`tableName`・`pkPrefix`・`prismaModelName` をセットで設定すること。
:::

### プロビジョニングとデータ移行

custom テーブル名を使うにはアプリ側のプロビジョニングが必要:

1. **DynamoDB:** raw ベース名（例 `"document"`。`-command`/`-data`/`-history` 付きではない）を `prisma/dynamodbs/cqrs.json` に追加し、`npm run migrate:ddb` を実行する。これで3つの物理テーブルが作成される。custom 名は手動追加が必要（master モジュールの postinstall のみが既定名を自動追加）。IaC でも同テーブルを定義すること。
2. **RDS:** 対応する Prisma モデル（例 `model Document { ... }`）を `schema.prisma` に追加し、`npm run migrate:rds` を実行する。
3. **データ:** migrate コマンドは空テーブルを作成するだけである。既存データを `directory-*` / `DIRECTORY#` / `directory` モデルから新しい対象へコピーするのはアプリ側の責務である。

:::info バージョン情報
設定可能なテーブル名（`tableName`、`pkPrefix`、`prismaModelName`）と `registerAsync` は [バージョン 1.4.0](/docs/changelog#v140) で追加された。
:::

## APIエンドポイント {#api-endpoints}

| メソッド | エンドポイント | 説明 |
|--------|----------|-------------|
| POST | `/api/directory/` | 新しいファイルまたはフォルダを作成 |
| GET | `/api/directory/summary` | テナントのファイルサイズサマリーを取得 |
| GET | `/api/directory/:id` | 特定のファイルまたはフォルダの詳細を取得 |
| GET | `/api/directory/:id/history` | ファイルまたはフォルダのバージョン履歴を取得 |
| POST | `/api/directory/:id/history/:version/restore` | 特定のバージョンを復元 |
| PUT | `/api/directory/:id/restore` | 一時削除されたアイテムを復元 |
| PATCH | `/api/directory/:id` | 特定のファイルまたはフォルダを更新 |
| PATCH | `/api/directory/:id/permission` | ファイルまたはフォルダの権限を更新 |
| PATCH | `/api/directory/:id/rename` | ファイルまたはフォルダの名前を変更 |
| PATCH | `/api/directory/:id/copy` | ファイルまたはフォルダをコピー |
| PATCH | `/api/directory/:id/move` | ファイルまたはフォルダを移動 |
| DELETE | `/api/directory/:id` | ファイルまたはフォルダを論理削除 |
| DELETE | `/api/directory/:id/bin` | ファイルを完全に削除してS3からも削除 |
| POST | `/api/directory/file/view` | ファイル閲覧用の署名付きURLを生成 |
| POST | `/api/directory/file` | ファイルアップロード用の署名付きURLを生成 |

## 認可とテナント分離 {#authorization}

ディレクトリのすべての操作は、認証済みの JWT から呼び出し元を識別します。呼び出し元が誰か、どのテナントにアクセスするかを、リクエストの値で決めることはありません。

- **テナント**: テナントは `getUserContext()` から取得します。パーティションキーが他テナントのものであるアイテムは、読み取りや変更の前に 400 で拒否されます。
- **メールアドレス**: `RESTRICTED` 権限と `DOMAIN` 権限は、JWT の `email` クレームと照合します。リクエスト DTO の `email` フィールドは非推奨で、無視されます。JWT に `email` クレームがない場合は、`TENANT` 権限だけが一致します。
- **ファイルの閲覧**: `POST /api/directory/file/view` はディレクトリアイテムの `id`（`{pk}#{sk}`）を受け取り、そのアイテムの読み取り権限を確認したうえで、アイテムに保存された `s3Key` に署名します。クライアントが指定した S3 キーに署名することはありません。
- **ファイルのアップロード**: `POST /api/directory/file` は、呼び出し元のテナント配下（`{tenant}/{NODE_ENV}/files/{path}/{filename}`）へのアップロード URL に署名します。リクエスト body の `tenant` フィールドは無視されます。
- **コピー**: `PATCH /api/directory/:id/copy` は、コピー元アイテムの読み取り権限を必要とし、呼び出し元のテナント外の `path` を拒否します。
- **ファイルサイズの集計**: `GET /api/directory/summary` で全テナントの集計を返すのは `system_admin` だけです。`custom:tenant` を持たないテナント共通の `system_admin`（テナントを指定しない `custom:roles` のエントリ）も含みます。それ以外の呼び出し元には自分のテナントの集計だけを返し、テナントが決まらない呼び出し元には 403 を返します。

```jsonc
// POST /api/directory/file/view
{
  "id": "DIRECTORY#tenant-a#01HXXXXXXXXXXXXXXXXXXXXXXX",
  "filename": "report.pdf"
}
```

:::danger 破壊的変更 (v1.8.4)
v1.8.4 より前のバージョンでは、ディレクトリモジュールは呼び出し元のメールアドレスをリクエストから取得していました。また、読み取り、履歴、復元、名前変更、移動、コピーでアイテムのテナントと呼び出し元のテナントを比較せず、クライアントが指定した任意のキーやテナントに対して署名付き S3 URL を発行していました。そのため、認証済みのユーザーが他テナントのファイル情報を読み、他テナントの領域のファイルをダウンロード・アップロードできました（[GHSA-cqmq-8pr7-47f5](https://github.com/mbc-net/mbc-cqrs-serverless/security/advisories/GHSA-cqmq-8pr7-47f5)）。

v1.8.4 に更新し、クライアントを修正してください。`POST /api/directory/file/view` には `key` ではなく `id` を送り、リクエストの `email` と `tenant` に依存しないようにします。v1.8.1 より前に作成したプロジェクトは、[v1.8.1 の Cognito アプリクライアント修正](/docs/migration/v1.8.1)も適用してください。適用しないと、自分の `email` 属性を書き換えられるユーザーが、同じテナント内の他のユーザーの権限に一致できてしまいます。

関連項目: [変更履歴 v1.8.4](/docs/changelog#v184)
:::

:::warning 動作の変更（v1.8.5）
v1.8.5 より前は、`GET /api/directory/summary` が認証済みのすべてのユーザーに、全テナントのテナントコード・ファイル数・合計ファイルサイズを返していました（[GHSA-gh25-vx8x-29r8](https://github.com/mbc-net/mbc-cqrs-serverless/security/advisories/GHSA-gh25-vx8x-29r8)）。v1.8.5 に更新してください。`DirectoryService.getTenantFileSizeSummary()` は `{ invokeContext }` を受け取るようになりました。

関連項目: [変更履歴 v1.8.5](/docs/changelog#v185)
:::

## フォルダの作成 {#creating-folders}

```typescript
import { DirectoryService, DirectoryCreateDto, DirectoryDataEntity } from '@mbc-cqrs-serverless/directory';
import { IInvoke } from '@mbc-cqrs-serverless/core';
import { Injectable } from '@nestjs/common';

@Injectable()
export class FolderService {
  constructor(private readonly directoryService: DirectoryService) {}

  async createFolder(
    createDto: DirectoryCreateDto,
    invokeContext: IInvoke,
  ): Promise<DirectoryDataEntity> {
    return this.directoryService.create(createDto, { invokeContext });
  }
}
```

## ファイルのアップロード {#uploading-files}

```typescript
async uploadFile(
  createDto: DirectoryCreateDto,
  invokeContext: IInvoke,
): Promise<DirectoryDataEntity> {
  // File upload is handled through the create method with file content (ファイルアップロードはcreateメソッドを通じて処理されます)
  return this.directoryService.create(createDto, { invokeContext });
}
```

## コンテンツの一覧表示 {#listing-contents}

```typescript
async getDirectory(
  detailDto: DetailDto,
  invokeContext: IInvoke,
  queryDto: DirectoryDetailDto,
): Promise<DirectoryDataEntity> {
  return this.directoryService.findOne(detailDto, { invokeContext }, queryDto);
}

async getDirectoryHistory(
  detailDto: DetailDto,
  invokeContext: IInvoke,
  queryDto: DirectoryDetailDto,
): Promise<DirectoryDataListEntity> {
  return this.directoryService.findHistory(detailDto, { invokeContext }, queryDto);
}
```

## ファイル操作 {#file-operations}

```typescript
// Get file attributes (ファイル属性を取得)
async getFileAttributes(detailDto: DetailDto): Promise<DirectoryAttributes> {
  return this.directoryService.getItemAttributes(detailDto);
}

// Get file item (ファイルアイテムを取得)
async getFile(detailDto: DetailDto): Promise<DirectoryDataEntity> {
  return this.directoryService.getItem(detailDto);
}

// Soft delete (marks as deleted) (論理削除、削除済みとしてマーク)
async removeItem(
  detailDto: DetailDto,
  invokeContext: IInvoke,
  queryDto: DirectoryDetailDto,
): Promise<DirectoryDataEntity> {
  return this.directoryService.remove(detailDto, { invokeContext }, queryDto);
}

// Permanently remove file and delete from S3 (ファイルを完全に削除してS3からも削除)
async removeFile(
  detailDto: DetailDto,
  invokeContext: IInvoke,
  queryDto: DirectoryDetailDto,
): Promise<DirectoryDataEntity> {
  return this.directoryService.removeFile(detailDto, { invokeContext }, queryDto);
}
```

## アイテムの更新 {#updating-items}

```typescript
import { DirectoryUpdateDto } from '@mbc-cqrs-serverless/directory';

async updateItem(
  detailDto: DetailDto,
  updateDto: DirectoryUpdateDto,
  invokeContext: IInvoke,
): Promise<DirectoryDataEntity> {
  return this.directoryService.update(detailDto, updateDto, { invokeContext });
}
```

## アイテムの名前変更 {#renaming-items}

```typescript
import { DirectoryRenameDto } from '@mbc-cqrs-serverless/directory';

async renameItem(
  detailDto: DetailDto,
  renameDto: DirectoryRenameDto,
  invokeContext: IInvoke,
): Promise<DirectoryDataEntity> {
  return this.directoryService.rename(detailDto, renameDto, { invokeContext });
}
```

## 権限の管理 {#managing-permissions}

### 権限タイプ

ディレクトリパッケージは以下の権限タイプをサポートしています：

```typescript
enum FilePermission {
  GENERAL = 'GENERAL',      // General access for everyone (全員に対する一般アクセス)
  RESTRICTED = 'RESTRICTED', // Restricted to specific users (特定ユーザーに制限)
  DOMAIN = 'DOMAIN',        // Restricted to specific email domain (特定メールドメインに制限)
  TENANT = 'TENANT',        // Restricted to tenant members (テナントメンバーに制限)
}

enum FileRole {
  READ = 'READ',
  WRITE = 'WRITE',
  DELETE = 'DELETE',
  CHANGE_PERMISSION = 'CHANGE_PERMISSION',
  TAKE_OWNERSHIP = 'TAKE_OWNERSHIP',
}

enum EmailType {
  EMAIL = 'EMAIL',           // Individual email address (個人のメールアドレス)
  EMAIL_GROUP = 'EMAIL_GROUP', // Email group or distribution list (メールグループまたは配布リスト)
}
```

### ディレクトリ属性

DirectoryAttributesインターフェースはファイルとフォルダのメタデータを定義します：

```typescript
interface DirectoryAttributes {
  expirationTime?: string;   // Expiration time for the item (アイテムの有効期限)
  fileSize?: number;         // File size in bytes (バイト単位のファイルサイズ)
  fileType?: string;         // MIME type of the file (ファイルのMIMEタイプ)
  parentId?: string;         // Parent folder ID (親フォルダID)
  owner: OwnerDto;           // Owner information (所有者情報)
  s3Key?: string;            // S3 object key (S3オブジェクトキー)
  ancestors?: string[];      // Array of ancestor folder IDs (祖先フォルダIDの配列)
  inheritance?: boolean;     // Whether to inherit parent permissions (親の権限を継承するかどうか)
  tags?: string[];           // Tags for categorization (分類用タグ)
  permission?: PermissionDto; // Permission settings (権限設定)
}

interface OwnerDto {
  email: string;   // Owner's email address (所有者のメールアドレス)
  ownerId: string; // Owner's user ID (所有者のユーザーID)
}

interface PermissionDto {
  type: FilePermission;        // Permission type (権限タイプ)
  role: FileRole;              // Default role for this permission (この権限のデフォルトロール)
  domain?: DomainDto;          // Domain restriction (for DOMAIN type) (DOMAINタイプ用のドメイン制限)
  users?: UserPermissionDto[]; // User-specific permissions (for RESTRICTED type) (RESTRICTEDタイプ用のユーザー固有権限)
}

interface DomainDto {
  email: string; // Email domain (e.g., "example.com") (メールドメイン、例：「example.com」)
}

interface UserPermissionDto {
  email: string;    // User's email address (ユーザーのメールアドレス)
  role: FileRole;   // Role assigned to this user (このユーザーに割り当てられたロール)
  id: string;       // User ID (ユーザーID)
  type: EmailType;  // Email type (EMAIL or EMAIL_GROUP) (メールタイプ、EMAILまたはEMAIL_GROUP)
}
```

### 権限の更新

```typescript
import { DirectoryUpdatePermissionDto } from '@mbc-cqrs-serverless/directory';

async updatePermission(
  detailDto: DetailDto,
  updateDto: DirectoryUpdatePermissionDto,
  invokeContext: IInvoke,
): Promise<DirectoryDataEntity> {
  return this.directoryService.updatePermission(detailDto, updateDto, { invokeContext });
}
```

### 権限の確認

`hasPermission()`はユーザーがアイテムに対して必要なロールのいずれかを保有する場合に`true`を返します。`getEffectiveRole()`はユーザーが保有する最上位ロールを返し、アクセス権がない場合は`null`を返します。

```typescript
// Returns true if user holds any of the required roles on the item (ユーザーがアイテムへの必要なロールのいずれかを保有する場合trueを返す)
async hasPermission(
  itemId: DetailDto,
  requiredRole: FileRole[],
  user?: { email?: string; tenant?: string },
): Promise<boolean> {
  return this.directoryService.hasPermission(itemId, requiredRole, user);
}

// Returns the effective FileRole the user holds, or null if no access (ユーザーが保有する実効FilRole、アクセス権なしの場合はnull)
async getEffectiveRole(
  itemId: DetailDto,
  user?: { email?: string; tenant?: string },
): Promise<FileRole | null> {
  return this.directoryService.getEffectiveRole(itemId, user);
}
```

## 移動とコピー {#moving-copying}

### アイテムの移動

```typescript
import { DirectoryMoveDto } from '@mbc-cqrs-serverless/directory';

async moveItem(
  detailDto: DetailDto,
  moveDto: DirectoryMoveDto,
  invokeContext: IInvoke,
): Promise<DirectoryDataEntity> {
  return this.directoryService.move(detailDto, moveDto, { invokeContext });
}
```

### アイテムのコピー

```typescript
import { DirectoryCopyDto } from '@mbc-cqrs-serverless/directory';

async copyItem(
  detailDto: DetailDto,
  copyDto: DirectoryCopyDto,
  invokeContext: IInvoke,
): Promise<DirectoryDataEntity> {
  return this.directoryService.copy(detailDto, copyDto, { invokeContext });
}
```

## バージョン履歴 {#version-history}

### 以前のバージョンを復元

```typescript
async restoreVersion(
  detailDto: DetailDto,
  version: string,
  queryDto: DirectoryDetailDto,
  invokeContext: IInvoke,
): Promise<DirectoryDataEntity> {
  return this.directoryService.restoreHistoryItem(detailDto, version, queryDto, { invokeContext });
}
```

### 一時削除されたアイテムを復元

```typescript
async restoreTemporary(
  detailDto: DetailDto,
  queryDto: DirectoryDetailDto,
  invokeContext: IInvoke,
): Promise<DirectoryDataEntity> {
  return this.directoryService.restoreTemporary(detailDto, queryDto, { invokeContext });
}
```

## ディレクトリDTO {#directory-dtos}

ディレクトリパッケージは各種操作用にいくつかのDTOを提供しています：

### DirectoryCreateDto

```typescript
interface DirectoryCreateDto {
  name: string;              // Item name (アイテム名)
  type: string;              // Item type (e.g., 'folder', 'file') (アイテムタイプ、例: 'folder', 'file')
  attributes?: DirectoryAttributes; // Optional attributes (オプションの属性)
}
```

### DirectoryUpdateDto

```typescript
interface DirectoryUpdateDto {
  email?: string;                   // 非推奨で、無視されます。呼び出し元のメールアドレスは JWT から取得します
  name?: string;                    // New name (optional) (新しい名前、オプション)
  isDeleted?: boolean;              // Deletion flag (削除フラグ)
  attributes?: DirectoryAttributes; // Updated attributes (更新された属性)
}
```

### DirectoryRenameDto

```typescript
interface DirectoryRenameDto {
  name: string;  // New name (新しい名前)
  email?: string; // 非推奨で、無視されます。呼び出し元のメールアドレスは JWT から取得します
}
```

### DirectoryMoveDto

```typescript
interface DirectoryMoveDto {
  parentId?: string; // Target parent folder ID (移動先の親フォルダID)
  email?: string;    // 非推奨で、無視されます。呼び出し元のメールアドレスは JWT から取得します
}
```

### DirectoryCopyDto

```typescript
interface DirectoryCopyDto {
  path: string;       // コピー先の S3 パス。呼び出し元のテナントコードで始まる必要があります
  parentId?: string;  // Target parent folder ID (移動先の親フォルダID)
  email?: string;     // 非推奨で、無視されます。呼び出し元のメールアドレスは JWT から取得します
}
```

### DirectoryDetailDto

```typescript
interface DirectoryDetailDto {
  email?: string; // 非推奨で、無視されます。呼び出し元のメールアドレスは JWT から取得します
}
```

### DirectoryUpdatePermissionDto

```typescript
interface DirectoryUpdatePermissionDto {
  email?: string;    // 非推奨で、無視されます。呼び出し元のメールアドレスは JWT から取得します
  attributes?: {
    permission?: PermissionDto; // New permission settings (新しい権限設定)
    inheritance?: boolean;      // Whether to inherit parent permissions (親の権限を継承するかどうか)
  };
}
```

## ディレクトリ構造 {#directory-structure}

ディレクトリ構造の例：

```text
/
├── documents/
│   ├── reports/
│   │   ├── 2024-Q1-report.pdf
│   │   └── 2024-Q2-report.pdf
│   └── contracts/
│       └── contract-001.pdf
├── images/
│   ├── logo.png
│   └── banner.jpg
└── templates/
    └── invoice-template.docx
```

## マルチテナント分離 {#multi-tenant-isolation}

ディレクトリは、invoke コンテキストによって自動的にテナントごとに分離されます。サービスはすべての操作で、アイテムのパーティションキーに含まれるテナントと呼び出し元のテナントを比較します（[詳細](/docs/directory#authorization)）:

```typescript
@Controller('api/directory')
export class DirectoryController {
  constructor(private readonly directoryService: DirectoryService) {}

  @Get(':id')
  async findOne(
    @INVOKE_CONTEXT() invokeContext: IInvoke,
    @DetailKeys() detailDto: DetailDto,
    @Query() queryDto: DirectoryDetailDto,
  ): Promise<DirectoryDataEntity> {
    // サービスは他テナントのアイテムを拒否し、呼び出し元のメールアドレスを JWT から取得します
    return this.directoryService.findOne(detailDto, { invokeContext }, queryDto);
  }
}
```

## イベント処理 {#event-handling}

データ同期ハンドラーを使用してディレクトリデータの同期を処理：

```typescript
import { CommandModel, IDataSyncHandler } from '@mbc-cqrs-serverless/core';
import { Injectable } from '@nestjs/common';
import { PrismaService } from 'src/prisma';

@Injectable()
export class DirectoryDataSyncHandler implements IDataSyncHandler {
  constructor(private readonly prisma: PrismaService) {}

  async up(cmd: CommandModel): Promise<any> {
    // Called automatically on every command event — sync to RDS, notify users, update indexes, etc. (すべてのコマンドイベントで自動呼び出し — RDSへの同期、ユーザーへの通知、インデックスの更新など)
    await this.prisma.directory.upsert({
      where: { sk: cmd.sk },
      create: { sk: cmd.sk, pk: cmd.pk, name: cmd.name, ...cmd.attributes },
      update: { name: cmd.name, ...cmd.attributes },
    });
  }

  async down(cmd: CommandModel): Promise<any> {
    // Reserved for manual rollback — not called automatically by the framework (手動ロールバック用 — フレームワークから自動的には呼び出されません)
    await this.prisma.directory.delete({ where: { sk: cmd.sk } });
  }
}
```

## ベストプラクティス {#best-practices}

1. **整理のためにフォルダを使用**: 簡単なナビゲーションのための論理的なフォルダ構造を作成
2. **早期に権限を設定**: ディレクトリ作成時に権限を設定
3. **大きなファイルの処理**: 大きなファイルには、S3への直接アップロード用の署名付きURLを使用
4. **クリーンアップ**: 一時ファイルの保持ポリシーを実装
5. **監査証跡**: すべての操作の監査証跡を維持するためにイベントを使用
6. **論理削除を使用**: データ復旧のために完全削除（removeFile）よりも論理削除（remove）を推奨


## 関連ドキュメント

- [マルチテナントパターン](/docs/multi-tenant-patterns) - テナントファイル分離
- [環境変数](/docs/environment-variables) - S3設定
- [インターフェース](/docs/interfaces) - ディレクトリインターフェース
- [データ同期ハンドラー例](/docs/data-sync-handler-examples) - ディレクトリイベントをRDSに同期
