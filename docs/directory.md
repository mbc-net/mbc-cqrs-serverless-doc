---
sidebar_position: 7
description: {{Directory management module with S3 integration for file and folder management in multi-tenant serverless applications.}}
---

# {{Directory}}

{{Directory management functionality with S3 integration for the MBC CQRS Serverless framework.}}

## {{Installation}} {#installation}

```bash
npm install @mbc-cqrs-serverless/directory
```

## {{Overview}} {#overview}

{{The Directory package provides comprehensive file and folder management in a multi-tenant CQRS architecture. It integrates with Amazon S3 for file storage and supports granular access permissions.}}

## {{Features}} {#features}

- **{{Directory CRUD Operations}}**: {{Create, read, update, and delete folders and files}}
- **{{S3 Integration}}**: {{Full file management with Amazon S3}}
- **{{Access Permissions}}**: {{Granular permissions for specific folders and files}}
- **{{Multi-tenant Support}}**: {{Tenant-isolated directory management}}
- **{{Event-Driven Architecture}}**: {{Built on CQRS pattern with command/event handling}}
- **{{RESTful API}}**: {{Complete REST API for directory operations}}
- **{{Version History}}**: {{Track and restore previous versions of files and folders}}

## {{Basic Setup}} {#basic-setup}

### {{Module Configuration}}

```typescript
import { DirectoryStorageModule } from '@mbc-cqrs-serverless/directory';
import { Module } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Module({
  imports: [
    DirectoryStorageModule.register({
      enableController: true,  // {{Enable REST API endpoints}}
      prismaService: PrismaService,  // {{Required (the directory service injects it)}}
      dataSyncHandlers: [],  // {{Optional data sync handlers}}
    }),
  ],
})
export class AppModule {}
```

## {{Configurable table name}} {#configurable-table-name}

{{By default the module uses the `directory` DynamoDB table. You can override the table name and related identifiers with backward-compatible options — omitting them keeps the current behavior. Both `register` and `registerAsync` accept them.}}

| {{Option}} | {{Default}} | {{Description}} |
|--------|---------|-------------|
| `tableName` | `directory` | {{Raw DynamoDB base table name. Physical tables become `${NODE_ENV}-${APP_NAME}-${tableName}` with `-command` / `-data` / `-history` suffixes.}} |
| `pkPrefix` | `DIRECTORY` | {{Partition-key prefix (before the `#` separator).}} |
| `prismaModelName` | `directory` | {{Prisma model accessor used for RDS reads.}} |

```typescript
// {{Opt in to running the directory module as "document"}}
DirectoryStorageModule.register({
  enableController: true,
  prismaService: PrismaService,
  tableName: 'document',
  pkPrefix: 'DOCUMENT',
  prismaModelName: 'document',
});

// {{Async configuration — the factory must resolve and return the PrismaService instance}}
DirectoryStorageModule.registerAsync({
  tableName: 'document',
  pkPrefix: 'DOCUMENT',
  prismaModelName: 'document',
  imports: [PrismaModule],
  inject: [PrismaService],
  useFactory: (prisma) => ({ prismaService: prisma }),
});
```

:::warning {{Set the three options together}}
{{Changing only `tableName` leaves the partition key as `DIRECTORY#` and reads `prismaService.directory`, which is inconsistent. Set `tableName`, `pkPrefix`, and `prismaModelName` together.}}
:::

### {{Provisioning and data migration}}

{{Using a custom table name requires application-side provisioning:}}

1. {{**DynamoDB:** add the raw base name (e.g. `"document"`) — not the `-command`/`-data`/`-history` variants — to `prisma/dynamodbs/cqrs.json`, then run `npm run migrate:ddb`. This creates the three physical tables. A custom name must be added manually (only the master module's postinstall auto-adds its default). Mirror the tables in your IaC.}}
2. {{**RDS:** add the matching Prisma model (e.g. `model Document { ... }`) to `schema.prisma`, then run `npm run migrate:rds`.}}
3. {{**Data:** the migrate commands only create empty tables. Copying existing data from `directory-*` / `DIRECTORY#` / the `directory` model to the new targets is your responsibility.}}

:::info {{Version Note}}
{{Configurable table names (`tableName`, `pkPrefix`, `prismaModelName`) and `registerAsync` were added in [version 1.4.0](/docs/changelog#v140).}}
:::

## {{API Endpoints}} {#api-endpoints}

| {{Method}} | {{Endpoint}} | {{Description}} |
|--------|----------|-------------|
| POST | `/api/directory/` | {{Create a new file or folder}} |
| GET | `/api/directory/summary` | {{Get tenant file size summary}} |
| GET | `/api/directory/:id` | {{Get details for a specific file or folder}} |
| GET | `/api/directory/:id/history` | {{Get version history of a file or folder}} |
| POST | `/api/directory/:id/history/:version/restore` | {{Restore a specific version}} |
| PUT | `/api/directory/:id/restore` | {{Restore a temporarily deleted item}} |
| PATCH | `/api/directory/:id` | {{Update a specific file or folder}} |
| PATCH | `/api/directory/:id/permission` | {{Update permissions for a file or folder}} |
| PATCH | `/api/directory/:id/rename` | {{Rename a file or folder}} |
| PATCH | `/api/directory/:id/copy` | {{Copy a file or folder}} |
| PATCH | `/api/directory/:id/move` | {{Move a file or folder}} |
| DELETE | `/api/directory/:id` | {{Soft delete a file or folder}} |
| DELETE | `/api/directory/:id/bin` | {{Permanently delete a file and remove from S3}} |
| POST | `/api/directory/file/view` | {{Generate a presigned URL for viewing a file}} |
| POST | `/api/directory/file` | {{Generate a presigned URL for uploading a file}} |

## {{Authorization and Tenant Isolation}} {#authorization}

{{Every directory operation identifies the caller from the authenticated JWT. Request fields never decide who the caller is or which tenant is accessed.}}

- **{{Tenant}}**: {{The tenant comes from `getUserContext()`. An item whose partition key belongs to another tenant is rejected with 400 before it is read or changed.}}
- **{{Email}}**: {{`RESTRICTED` and `DOMAIN` permissions are matched against the `email` claim of the JWT. The `email` field of the request DTOs is deprecated and ignored. If the JWT has no `email` claim, only `TENANT` permissions can match.}}
- **{{File view}}**: {{`POST /api/directory/file/view` takes the directory item `id` (`{pk}#{sk}`), checks read permission on that item, and presigns the `s3Key` stored on it. A client-supplied S3 key is never signed.}}
- **{{File upload}}**: {{`POST /api/directory/file` presigns an upload under the caller's own tenant prefix (`{tenant}/{NODE_ENV}/files/{path}/{filename}`). The `tenant` field of the request body is ignored.}}
- **{{Copy}}**: {{`PATCH /api/directory/:id/copy` requires read permission on the source item and rejects a `path` outside the caller's tenant prefix.}}
- **{{File size summary}}**: {{`GET /api/directory/summary` returns every tenant only to a `system_admin`, including a tenant-wide `system_admin` (a `custom:roles` entry without a tenant) whose JWT has no `custom:tenant`. Any other caller receives only their own tenant's entry; a caller without a resolved tenant gets 403.}}

```jsonc
// POST /api/directory/file/view
{
  "id": "DIRECTORY#tenant-a#01HXXXXXXXXXXXXXXXXXXXXXXX",
  "filename": "report.pdf"
}
```

:::danger {{Breaking Change (v1.8.4)}}
{{In versions prior to v1.8.4, the directory module took the caller's email from the request, did not compare the item's tenant with the caller's on read, history, restore, rename, move and copy, and presigned S3 URLs for any key or tenant sent by the client. An authenticated user could read another tenant's file records and download or upload files in another tenant's prefix ([GHSA-cqmq-8pr7-47f5](https://github.com/mbc-net/mbc-cqrs-serverless/security/advisories/GHSA-cqmq-8pr7-47f5)).}}

{{Upgrade to v1.8.4 and update clients: send `id` instead of `key` to `POST /api/directory/file/view`, and stop relying on the `email` and `tenant` request fields. Projects scaffolded before v1.8.1 must also apply the [v1.8.1 Cognito app-client fix](/docs/migration/v1.8.1); otherwise a user who can rewrite their own `email` attribute can match another user's permissions within the same tenant.}}

{{See also:}} [{{Changelog v1.8.4}}](/docs/changelog#v184)
:::

:::warning {{Behaviour Change (v1.8.5)}}
{{In versions prior to v1.8.5, `GET /api/directory/summary` returned every tenant's code, file count and total file size to any authenticated user ([GHSA-gh25-vx8x-29r8](https://github.com/mbc-net/mbc-cqrs-serverless/security/advisories/GHSA-gh25-vx8x-29r8)). Upgrade to v1.8.5; `DirectoryService.getTenantFileSizeSummary()` now takes `{ invokeContext }`.}}

{{See also:}} [{{Changelog v1.8.5}}](/docs/changelog#v185)
:::

## {{Creating Folders}} {#creating-folders}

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

## {{Uploading Files}} {#uploading-files}

```typescript
async uploadFile(
  createDto: DirectoryCreateDto,
  invokeContext: IInvoke,
): Promise<DirectoryDataEntity> {
  // {{File upload is handled through the create method with file content}}
  return this.directoryService.create(createDto, { invokeContext });
}
```

## {{Listing Contents}} {#listing-contents}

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

## {{File Operations}} {#file-operations}

```typescript
// {{Get file attributes}}
async getFileAttributes(detailDto: DetailDto): Promise<DirectoryAttributes> {
  return this.directoryService.getItemAttributes(detailDto);
}

// {{Get file item}}
async getFile(detailDto: DetailDto): Promise<DirectoryDataEntity> {
  return this.directoryService.getItem(detailDto);
}

// {{Soft delete (marks as deleted)}}
async removeItem(
  detailDto: DetailDto,
  invokeContext: IInvoke,
  queryDto: DirectoryDetailDto,
): Promise<DirectoryDataEntity> {
  return this.directoryService.remove(detailDto, { invokeContext }, queryDto);
}

// {{Permanently remove file and delete from S3}}
async removeFile(
  detailDto: DetailDto,
  invokeContext: IInvoke,
  queryDto: DirectoryDetailDto,
): Promise<DirectoryDataEntity> {
  return this.directoryService.removeFile(detailDto, { invokeContext }, queryDto);
}
```

## {{Updating Items}} {#updating-items}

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

## {{Renaming Items}} {#renaming-items}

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

## {{Managing Permissions}} {#managing-permissions}

### {{Permission Types}}

{{The directory package supports different permission types:}}

```typescript
enum FilePermission {
  GENERAL = 'GENERAL',      // {{General access for everyone}}
  RESTRICTED = 'RESTRICTED', // {{Restricted to specific users}}
  DOMAIN = 'DOMAIN',        // {{Restricted to specific email domain}}
  TENANT = 'TENANT',        // {{Restricted to tenant members}}
}

enum FileRole {
  READ = 'READ',
  WRITE = 'WRITE',
  DELETE = 'DELETE',
  CHANGE_PERMISSION = 'CHANGE_PERMISSION',
  TAKE_OWNERSHIP = 'TAKE_OWNERSHIP',
}

enum EmailType {
  EMAIL = 'EMAIL',           // {{Individual email address}}
  EMAIL_GROUP = 'EMAIL_GROUP', // {{Email group or distribution list}}
}
```

### {{Directory Attributes}}

{{The DirectoryAttributes interface defines the metadata for files and folders:}}

```typescript
interface DirectoryAttributes {
  expirationTime?: string;   // {{Expiration time for the item}}
  fileSize?: number;         // {{File size in bytes}}
  fileType?: string;         // {{MIME type of the file}}
  parentId?: string;         // {{Parent folder ID}}
  owner: OwnerDto;           // {{Owner information}}
  s3Key?: string;            // {{S3 object key}}
  ancestors?: string[];      // {{Array of ancestor folder IDs}}
  inheritance?: boolean;     // {{Whether to inherit parent permissions}}
  tags?: string[];           // {{Tags for categorization}}
  permission?: PermissionDto; // {{Permission settings}}
}

interface OwnerDto {
  email: string;   // {{Owner's email address}}
  ownerId: string; // {{Owner's user ID}}
}

interface PermissionDto {
  type: FilePermission;        // {{Permission type}}
  role: FileRole;              // {{Default role for this permission}}
  domain?: DomainDto;          // {{Domain restriction (for DOMAIN type)}}
  users?: UserPermissionDto[]; // {{User-specific permissions (for RESTRICTED type)}}
}

interface DomainDto {
  email: string; // {{Email domain (e.g., "example.com")}}
}

interface UserPermissionDto {
  email: string;    // {{User's email address}}
  role: FileRole;   // {{Role assigned to this user}}
  id: string;       // {{User ID}}
  type: EmailType;  // {{Email type (EMAIL or EMAIL_GROUP)}}
}
```

### {{Updating Permissions}}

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

### {{Checking Permissions}}

{{`hasPermission()` returns `true` when the user holds at least one of the required roles on the item. `getEffectiveRole()` returns the highest role the user holds, or `null` if they have no access.}}

```typescript
// {{Returns true if user holds any of the required roles on the item}}
async hasPermission(
  itemId: DetailDto,
  requiredRole: FileRole[],
  user?: { email?: string; tenant?: string },
): Promise<boolean> {
  return this.directoryService.hasPermission(itemId, requiredRole, user);
}

// {{Returns the effective FileRole the user holds, or null if no access}}
async getEffectiveRole(
  itemId: DetailDto,
  user?: { email?: string; tenant?: string },
): Promise<FileRole | null> {
  return this.directoryService.getEffectiveRole(itemId, user);
}
```

## {{Moving and Copying}} {#moving-copying}

### {{Move Item}}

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

### {{Copy Item}}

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

## {{Version History}} {#version-history}

### {{Restore Previous Version}}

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

### {{Restore Temporarily Deleted Item}}

```typescript
async restoreTemporary(
  detailDto: DetailDto,
  queryDto: DirectoryDetailDto,
  invokeContext: IInvoke,
): Promise<DirectoryDataEntity> {
  return this.directoryService.restoreTemporary(detailDto, queryDto, { invokeContext });
}
```

## {{Directory DTOs}} {#directory-dtos}

{{The directory package provides several DTOs for different operations:}}

### DirectoryCreateDto

```typescript
interface DirectoryCreateDto {
  name: string;              // {{Item name}}
  type: string;              // {{Item type (e.g., 'folder', 'file')}}
  attributes?: DirectoryAttributes; // {{Optional attributes}}
}
```

### DirectoryUpdateDto

```typescript
interface DirectoryUpdateDto {
  email?: string;                   // {{Deprecated and ignored; the caller's email is read from the JWT}}
  name?: string;                    // {{New name (optional)}}
  isDeleted?: boolean;              // {{Deletion flag}}
  attributes?: DirectoryAttributes; // {{Updated attributes}}
}
```

### DirectoryRenameDto

```typescript
interface DirectoryRenameDto {
  name: string;  // {{New name}}
  email?: string; // {{Deprecated and ignored; the caller's email is read from the JWT}}
}
```

### DirectoryMoveDto

```typescript
interface DirectoryMoveDto {
  parentId?: string; // {{Target parent folder ID}}
  email?: string;    // {{Deprecated and ignored; the caller's email is read from the JWT}}
}
```

### DirectoryCopyDto

```typescript
interface DirectoryCopyDto {
  path: string;       // {{S3 path for the copied file; must start with the caller's tenant code}}
  parentId?: string;  // {{Target parent folder ID}}
  email?: string;     // {{Deprecated and ignored; the caller's email is read from the JWT}}
}
```

### DirectoryDetailDto

```typescript
interface DirectoryDetailDto {
  email?: string; // {{Deprecated and ignored; the caller's email is read from the JWT}}
}
```

### DirectoryUpdatePermissionDto

```typescript
interface DirectoryUpdatePermissionDto {
  email?: string;    // {{Deprecated and ignored; the caller's email is read from the JWT}}
  attributes?: {
    permission?: PermissionDto; // {{New permission settings}}
    inheritance?: boolean;      // {{Whether to inherit parent permissions}}
  };
}
```

## {{Directory Structure}} {#directory-structure}

{{Example directory structure:}}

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

## {{Multi-tenant Isolation}} {#multi-tenant-isolation}

{{Directories are automatically isolated by tenant through the invoke context. The service compares the tenant in the item's partition key with the caller's tenant on every operation ([details](/docs/directory#authorization)):}}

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
    // {{The service rejects items of other tenants and reads the caller's email from the JWT}}
    return this.directoryService.findOne(detailDto, { invokeContext }, queryDto);
  }
}
```

## {{Event Handling}} {#event-handling}

{{Handle directory data synchronization using data sync handlers:}}

```typescript
import { CommandModel, IDataSyncHandler } from '@mbc-cqrs-serverless/core';
import { Injectable } from '@nestjs/common';
import { PrismaService } from 'src/prisma';

@Injectable()
export class DirectoryDataSyncHandler implements IDataSyncHandler {
  constructor(private readonly prisma: PrismaService) {}

  async up(cmd: CommandModel): Promise<any> {
    // {{Called automatically on every command event — sync to RDS, notify users, update indexes, etc.}}
    await this.prisma.directory.upsert({
      where: { sk: cmd.sk },
      create: { sk: cmd.sk, pk: cmd.pk, name: cmd.name, ...cmd.attributes },
      update: { name: cmd.name, ...cmd.attributes },
    });
  }

  async down(cmd: CommandModel): Promise<any> {
    // {{Reserved for manual rollback — not called automatically by the framework}}
    await this.prisma.directory.delete({ where: { sk: cmd.sk } });
  }
}
```

## {{Best Practices}} {#best-practices}

1. **{{Use Folders for Organization}}**: {{Create a logical folder structure for easy navigation}}
2. **{{Set Permissions Early}}**: {{Configure permissions when creating directories}}
3. **{{Handle Large Files}}**: {{For large files, use presigned URLs for direct S3 upload}}
4. **{{Clean Up}}**: {{Implement retention policies for temporary files}}
5. **{{Audit Trail}}**: {{Use events to maintain an audit trail of all operations}}
6. **{{Use Soft Delete}}**: {{Prefer soft delete (remove) over permanent delete (removeFile) for data recovery}}


## {{Related Documentation}}

- [{{Multi-Tenant Patterns}}](/docs/multi-tenant-patterns) - {{Tenant file isolation}}
- [{{Environment Variables}}](/docs/environment-variables) - {{S3 configuration}}
- [{{Interfaces}}](/docs/interfaces) - {{Directory interfaces}}
- [{{Data Sync Handler Examples}}](/docs/data-sync-handler-examples) - {{Sync directory events to RDS}}
