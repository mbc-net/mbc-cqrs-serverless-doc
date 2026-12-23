---
sidebar_position: 100
sidebar_label: "Backend (Framework)"
description: Track all notable changes, new features, and bug fixes in MBC CQRS Serverless releases.
---

# Changelog

All notable changes to MBC CQRS Serverless are documented here. This project follows [Semantic Versioning](https://semver.org/) and [Conventional Commits](https://conventionalcommits.org/).

## Version Scheme {#version-scheme}

- `x.y.z` - Production releases
- `x.y.z-beta.n` - Beta releases for testing
- `x.y.z-alpha.n` - Alpha releases for early access

---

## Stable Releases (1.x) {#stable-releases}

## [1.9.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.9.0) (2026-12-23) {#v190}

### Breaking Changes

- **core:** Move to NestJS 11 (`@nestjs/common`, `@nestjs/core` and `@nestjs/platform-express` `^11.2.14`), Express 5 and `@nestjs/swagger` 11. Applications must upgrade their own NestJS packages to v11 so that only one NestJS is installed. Core keeps the extended query parser, so nested and array query parameters are parsed as before. ([See Details](/docs/migration/v1.9.0#breaking-changes-summary)) ([PR #546](https://github.com/mbc-net/mbc-cqrs-serverless/pull/546))

### Features

- **core:** Add opt-in `diagnosticLogPrivacy: 'metadata-only-v1'`, which replaces framework and application log output with fixed metadata records and returns generic DynamoDB error bodies. ([See Details](/docs/migration/v1.9.0#diagnostic-log-privacy)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **core/task:** Add opt-in `alarmMessagePrivacy: 'metadata-only-v1'` for core command and task SNS alarms. It requires diagnostic log privacy and a separate `SNS_ALARM_TOPIC_ARN`. Import alarms are not covered yet. ([See Details](/docs/migration/v1.9.0#alarm-message-privacy)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **core:** Add the opt-in `strictPublication` option of `CommandModule`, which exposes a publication-only `StrictPublicationPort` for domains that coordinate DynamoDB ledger ownership, and the `strict-inline-v1` safety profile. ([See Details](/docs/migration/v1.9.0#strict-publication)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **master:** Add the `validateDataWriteKey()` hook and the `masterDataService` module option, so that a `MasterDataService` subclass can validate write keys for the built-in routes, bulk upsert and copy task. `prepareBulkKeys()` is now public. ([See Details](/docs/migration/v1.9.0#master-validation-hook)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **cli:** Align the NestJS, Swagger, testing and Express type versions of a generated project with the selected core release. ([See Details](/docs/migration/v1.9.0#new-projects)) ([PR #546](https://github.com/mbc-net/mbc-cqrs-serverless/pull/546))

### Bug Fixes

- **core:** `CommandService.updateTtl()` now updates only the `ttl` attribute of the previous command version and no longer re-creates a row that was deleted in the meantime. ([See Details](/docs/migration/v1.9.0#update-ttl)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **core:** Preserve JSON request parsing with Express 5 by pinning `@codegenie/serverless-express` 4.17.0, and declare the runtime dependencies core needs outside the workspace (AWS SDK clients, Smithy utilities, RxJS, Express). ([PR #546](https://github.com/mbc-net/mbc-cqrs-serverless/pull/546))
- **master:** `MasterSettingService.checkExistCode()` now matches the setting sort key, rejects codes with `#` or `@`, and no longer matches personal or group settings. The RDS sync handler template now stores the full code in `masterCode`. ([See Details](/docs/migration/v1.9.0#check-exist-code)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))

### Security

- The NestJS 11 floor includes the fix for [CVE-2026-35515](https://github.com/advisories/GHSA-36xv-jgw5-4q75). ([PR #546](https://github.com/mbc-net/mbc-cqrs-serverless/pull/546))
- Update audited dependencies in the workspace and in the local AppSync and Cognito simulators. ([PR #545](https://github.com/mbc-net/mbc-cqrs-serverless/pull/545))
- Update `simple-git` to 4.3.0 in the workspace and the CLI template, with a compatibility adapter for the Serverless Dashboard plugin. ([PR #547](https://github.com/mbc-net/mbc-cqrs-serverless/pull/547))
- **mcp-server:** Update `@hono/node-server` to 2.1.13 in the workspace. Existing applications should update it in their own lockfiles. ([PR #549](https://github.com/mbc-net/mbc-cqrs-serverless/pull/549))
- **cli:** Remove the `rimraf` dependency, which pulled in vulnerable `glob` and `minimatch` releases ([GHSA-3g3m-2fjr-6pw4](https://github.com/advisories/GHSA-3g3m-2fjr-6pw4), [GHSA-c859-jr93-m5j4](https://github.com/advisories/GHSA-c859-jr93-m5j4), [GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249)). `mbc ui-common` now removes files with Node's `fs.promises.rm`. ([PR #569](https://github.com/mbc-net/mbc-cqrs-serverless/pull/569))
- **cli:** Update `http-cache-semantics`, `nodemailer` and `aws-ses-v2-local` in the CLI template lockfile. These changes only reach newly generated projects. ([PR #562](https://github.com/mbc-net/mbc-cqrs-serverless/pull/562), [PR #565](https://github.com/mbc-net/mbc-cqrs-serverless/pull/565))

### Upgrade Notes

- Update every `@mbc-cqrs-serverless/*` package and every `@nestjs/*` package together, then run `npm ls @nestjs/core` to confirm a single 11.x installation. Name Express 5 wildcard routes (`*splat`) and update `@types/express` to v5. See [Migration Guide v1.9.0](/docs/migration/v1.9.0).

## [1.8.5](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.5) (2026-12-16) {#v185}

### Security

- **directory:** Scope `GET /api/directory/summary` to the caller's tenant. In 1.8.4 and earlier, any authenticated user received every tenant's code, file count and total file size. A `system_admin` still receives every tenant. ([See Details](/docs/directory#authorization)) ([GHSA-gh25-vx8x-29r8](https://github.com/mbc-net/mbc-cqrs-serverless/security/advisories/GHSA-gh25-vx8x-29r8))

### Upgrade Notes

- Upgrade `@mbc-cqrs-serverless/directory` to 1.8.5. Non-admin callers of `GET /api/directory/summary` now receive only their own tenant, and a caller without a resolved tenant gets 403. Code that calls `DirectoryService.getTenantFileSizeSummary()` directly must pass `{ invokeContext }`. ([See Details](/docs/directory#authorization))

## [1.8.4](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.4) (2026-12-16) {#v184}

### Security

- **directory:** Enforce tenant isolation and caller identity on every directory operation. In 1.8.3 and earlier, an authenticated user could read another tenant's file records by supplying a permitted email address, and obtain presigned S3 URLs to download any file in the private bucket or upload into another tenant's prefix. All operations now take the tenant and email from the JWT, reject items from other tenants, and presign only keys the caller may access. ([See Details](/docs/directory#authorization)) ([GHSA-cqmq-8pr7-47f5](https://github.com/mbc-net/mbc-cqrs-serverless/security/advisories/GHSA-cqmq-8pr7-47f5)) ([PR #537](https://github.com/mbc-net/mbc-cqrs-serverless/pull/537)) Reported by [@kta1kri](https://github.com/kta1kri) / Fixed by [@tudang-z](https://github.com/tudang-z)

### Upgrade Notes

- Every application that mounts the directory controller should upgrade `@mbc-cqrs-serverless/directory` to 1.8.4 and update its clients. `POST /api/directory/file/view` now requires the directory item `id` instead of an S3 `key`; the `email` and `tenant` request fields are ignored; the caller's JWT must contain an `email` claim for `RESTRICTED` and `DOMAIN` permissions. Projects scaffolded before v1.8.1 must also apply the [v1.8.1 Cognito app-client fix](/docs/migration/v1.8.1). ([See Details](/docs/directory#authorization))

## [1.8.3](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.3) (2026-12-06) {#v183}

### Bug Fixes

- **core:** Preserve `consistentRead` through `CommandService.getItem` with a versionless sort key and `getLatestItem`, including every command-version lookup and the initial data-table read. `DataService.getItem` now accepts the same optional read options. Calls without options retain eventually consistent reads. ([See Details](/docs/command-service#read-consistency)) ([PR #531](https://github.com/mbc-net/mbc-cqrs-serverless/pull/531))

### Dependencies

- Bump `cross-spawn` to 7.1.2 and 6.0.10. ([PR #532](https://github.com/mbc-net/mbc-cqrs-serverless/pull/532))

## [1.8.2](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.2) (2026-11-25) {#v182}

### Features

- **core:** Add opt-in explicit tenant selection through `EXPLICIT_TENANT_SELECTION_CODES`. `getUserContext()` and `RolesGuard` consistently select an authorized header tenant before the JWT home tenant, isolate the selected tenant's direct roles and groups, and retain `system_admin` authority. The default is empty (disabled). ([See Details](/docs/authentication#explicit-tenant-selection)) ([PR #522](https://github.com/mbc-net/mbc-cqrs-serverless/pull/522))

### Bug Fixes

- **core:** Reject unauthorized wildcard selections, literal wildcard headers while the opt-in is enabled, and no-home empty or whitespace headers instead of resolving an unintended tenant. `COMMON_TENANT_CODES` and `CROSS_TENANT_ROLES` defaults remain unchanged. ([See Details](/docs/authentication#explicit-tenant-selection))
- **cli/build:** Await the CLI generation runner, isolate child-process tests, correct the JSONStream type alias and picomatch lock entry, and exclude raw EJS assets from coverage while keeping schematic implementation coverage. ([PR #522](https://github.com/mbc-net/mbc-cqrs-serverless/pull/522))

### Upgrade Notes

- Deploy clients that omit `x-tenant-code` when no tenant is selected before enabling the server setting. Use `common` for named selection or `common,*` for named common plus authorized selection of other tenants. See [Migration Guide v1.8.2](/docs/migration/v1.8.2).

## [1.8.1](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.1) (2026-11-25) {#v181}

### Security

- Restrict the generated Cognito app client to writing only `name`. Previously a signed-in user could rewrite `custom:roles`, `custom:tenant` and `custom:groups` with their own access token. Grant the ECS task role the same Cognito admin actions as Lambda for server-side user management. ([See Details](/docs/authentication#app-client-write-attributes)) ([PR #523](https://github.com/mbc-net/mbc-cqrs-serverless/pull/523))

### Upgrade Notes

- Every existing scaffolded project must edit and deploy its own infrastructure; updating packages alone does not fix deployed pools. Review frontend attribute writes and audit all users. See [Migration Guide v1.8.1](/docs/migration/v1.8.1) for the stack change, temporary CLI remediation, ECS permissions and audit steps.

## [1.8.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.0) (2026-11-15) {#v180}

### Breaking Changes

- **master:** Key segments are now validated for every application. A setting code, the `settingCode` and `code` of master data, and the `userId` and `groupId` of group and user settings must be non-empty and must not contain `#` or `@`, and a setting code must not be `MASTER_SETTING`. Otherwise every create, upsert and bulk request, `getSetting` (`GET /api/master-setting/:code`) and `MasterDataService.list` (`GET /api/master-data`) return 400. Updates and deletes by key (`PATCH`/`DELETE /api/master-setting/:pk/:sk`, `PUT`/`DELETE /api/master-data/:pk/:sk`) also reject a sort key that contains `@`. Rows already stored with `@` in their key are therefore no longer reachable through the API and must be re-created under a valid key ([See Details](/docs/master#key-rules)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
  - In 1.7.0, core cut a sort key at its last `@`, the version separator. A value with one `@`, such as an e-mail address used as a `userId` or code, was silently stored under a truncated, different key, and a code with two or more `@` (for example `X@Y@Z`) could store a row whose key still contains `@` (`MASTER_SETTING#X@Y`). Rows whose key contains `@` can no longer be read, updated or deleted through the API. Find them (a sort key containing `@` in the DynamoDB data table or the RDS master table) and re-create them under a valid key
  - A `#` in a code built the key of another row, such as a user's personal setting. Master data rows already stored with `#` in their `code` stay readable and can still be updated or deleted by key, but a create or upsert that sends such a code is rejected. Check integrations that generate codes, user IDs or group IDs with `#` or `@` before upgrading
- **master:** Setting rows and data rows are now changed only through their own routes. `PUT`/`DELETE /api/master-data/:pk/:sk` (`MasterDataService.update`/`delete`) reject a `MASTER_SETTING#...` key, and `PATCH`/`DELETE /api/master-setting/:pk/:sk` (`MasterSettingService.updateSetting`/`deleteSetting`) reject a key that is not `MASTER_SETTING#` followed by a code. Group and user keys such as `MASTER_SETTING#USER#u1#S1` are still accepted ([See Details](/docs/master#key-rules)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Master copy is restricted to system administrators. With `controllerAuth` set, `POST /api/master-setting/copy` requires the `system_admin` role from the `custom:roles` claim; roles in `controllerAuth.write` and group-derived roles do not allow it. With an access resolver registered, `MasterSettingService.copy` also requires a write grant whose `systemId` and `settingCode` are both `*` ([See Details](/docs/master#master-copy-access)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** `POST /api/master-bulk` now upserts the settings first and the data rows after, instead of both at once, so data rows can use a setting created in the same request. The keys of every item are validated before the first write, but the request is not atomic across settings and data: with an access resolver registered, the access checks of the data items run after the settings are written, so a forbidden data item fails the request and leaves the settings written ([See Details](/docs/master#unified-bulk-upsert)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** `GET /api/tasks/sfn-task-parent` now resolves the tenant like the rest of the framework: the `custom:tenant` claim wins over the `x-tenant-code` header. It used to read a `custom:tenant_code` claim that nobody sets, so it always took the tenant from the header ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))

### Features

- **master:** Add the opt-in `controllerAuth` module option, which guards the built-in master routes. Reads need a role in `read` (default: any logged-in user), writes need a role in `write` (default: `system_admin`), and the requested tenant must be the caller's tenant unless the request only reads the common tenant or the caller has a cross-tenant role. Without it the routes stay unguarded and the module logs a startup warning ([See Details](/docs/master#controller-auth)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Scope master data per system. A master setting can carry a `systemId` (stored in lower case; `shared` is reserved for data every system receives), and its data rows inherit it. Register one class with `@MasterAccessResolver()` to grant read and write per system and per setting. The services then check the grants in every method, and the list endpoints filter in the SQL query, so pagination and totals stay correct ([See Details](/docs/master#access-control)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Add `GET /api/master-access`, which tells a UI whether access control is enabled and returns the caller's grants, and `MasterSettingService.assignSystem`, which tags existing untagged rows of a setting code with a `systemId` ([See Details](/docs/master#master-access-endpoint)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Add `includeCommon` to the master setting and master data list searches. It adds the common tenant's rows whose code the caller's tenant does not have ([See Details](/docs/master#include-common)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Add the `commonTenantCode` module option (the tenant that holds common master data, default `common`) and the `enableCopyTask` module option (registers the master copy handler, default: the value of `enableController`) ([See Details](/docs/master#module-options)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Add a nullable `system_id` column to the RDS master table of the project template, written by the template's RDS handler, and return `systemId` at the top level of API responses ([See Details](/docs/master#rds-system-id)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master, survey-template:** Add the `databaseProvider` module option (`postgresql` or `mysql`). By default it is detected from the Prisma client ([See Details](/docs/master#database-provider)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))

### Bug Fixes

- **master:** Master copy now reads data from the source setting's tenant. It used to read from a hard-coded `meltec` tenant ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Master copy now copies sequences. Both keys used to be built from the target tenant, so nothing was ever copied. A target sequence behind the source jumps to the source's value; the write is conditional, so a target that issued numbers in the meantime is never moved back ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master, survey-template:** Name, code and keyword searches failed on MySQL, the default database of `mbc new`, because they always sent the PostgreSQL-only `mode: 'insensitive'`. The setting description search used a JSON path that fit neither database; it now uses `['description']` on PostgreSQL and `'$.description'` on MySQL ([See Details](/docs/master#database-provider)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** A setting update that omits `settingValue` no longer clears the setting's attributes, one that omits `name` keeps the name, and a master data update that omits `seq` keeps it ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))

### Upgrade Notes

- For an application that sets neither `controllerAuth` nor a resolver, the other changes are: a `__systemId` key sent by a client in `attributes` is always removed; responses go through `toPublicRow`, so a row stored earlier with a client-planted `__systemId` returns it as a top-level `systemId`; `GET /api/master-access` is added when the controllers are enabled; and the DTOs accept `systemId` and `includeCommon`, which are ignored without a resolver
- New projects get an empty `controllerAuth` object in `src/master/master.module.ts`, so master writes need `system_admin` until roles are configured. Existing projects are not changed
- With a resolver registered, read methods called without `invokeContext` are denied. Server-side code must pass `invokeContext`, or `skipAccessCheck: true` for trusted internal work
- Applications generated earlier must add a nullable `system_id` column and write `systemId: getSystemId(cmd)` in their own RDS handler before registering a resolver, because `update-scheme.ts` does not change an existing schema or handler. With a resolver registered, the application refuses to start if the Prisma `Master` model has no `systemId` field
- With a resolver registered, creating a tenant-level override of a common setting that has no `systemId` treats that setting as `shared`: a requested `systemId` other than `shared` is rejected with 400, write access to `shared` is required, and the override stores no `systemId`
- `includeCommon` is bounded. A master data list with `includeCommon` requires `settingCode` unless the caller is in the common tenant, and a tenant holding more than 10,000 matching rows gets a 400 instead of a database error; results are not truncated. A settings list with `includeCommon` does not merge the common tenant's group and user setting rows
- With `registerAsync`, the static `commonTenantCode`, `databaseProvider` and `controllerAuth` options override the values the factory returns, even when the static value is undefined, so pass them statically
- List searches now work on MySQL, so applications that patched `mode: 'insensitive'` out of the dist files (for example with `patch-package`) can drop the patch. Set `databaseProvider` if a startup warning says the database could not be detected
- With `controllerAuth`, a caller whose token has no `custom:tenant` claim and who names the common tenant in `x-tenant-code` may get 403 when `commonTenantCode` is not listed in the `COMMON_TENANT_CODES` environment variable, because the tenant-override check of the base guard reads that variable. Keep the two in sync
- See [Migration Guide v1.8.0](/docs/migration/v1.8.0) for upgrade instructions.

### Documentation

- **master:** Add the framework guide [Master data access control and per-system sync](https://github.com/mbc-net/mbc-cqrs-serverless/blob/main/docs/development/master-access-and-sync.md), which covers the resolver, the rollout order on the hub and publishing changes to SNS per system ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))

## [1.7.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.7.0) (2026-11-09) {#v170}

### Features

- **core:** Add the protected `CommandService.getCommandAdmissionConditions` hook for atomic command admission. A `CommandService` subclass can return DynamoDB `ConditionCheck` entries, which are committed with the initial command write in a single `TransactWriteItems` request. A command is then accepted only if, for example, a maintenance gate is still open at the generation the request observed, which closes the race between a preflight gate check and a gate that closes in the meantime. The default returns no checks and keeps the plain `PutItem` path, so existing apps behave as before ([See Details](/docs/command-service#command-admission)) ([PR #515](https://github.com/mbc-net/mbc-cqrs-serverless/pull/515))
  - The hook runs for `publishSync`, `publishAsync`, the partial update methods and `duplicate`, immediately before the initial command is written. An update that changes nothing still returns without calling the hook
- **core:** Add `CommandAdmissionRejectedException` (HTTP 409) for a failed admission check and `CommandAdmissionContentionException` (HTTP 503) for a transaction cancelled by `TransactionConflict`. A version conflict on the command write is still reported as `ConditionalCheckFailedException` (409), and any other cancellation is rethrown as the original `TransactionCanceledException` (500). Core does not retry ([See Details](/docs/error-catalog#command-admission-rejected)) ([PR #515](https://github.com/mbc-net/mbc-cqrs-serverless/pull/515))
- **cli:** The infrastructure template now grants `dynamodb:ConditionCheckItem` on the stack-prefixed DynamoDB tables, which the admission transaction needs on witness tables ([See Details](/docs/architecture/cdk-infrastructure#iam-permissions)) ([PR #515](https://github.com/mbc-net/mbc-cqrs-serverless/pull/515))

### Upgrade Notes

- No code changes are needed unless you override the new hook. Unit tests that run a real `CommandService` with a hand-written `DynamoDbService` mock that only defines `putItem` must also mock `putItemWithConditions`, because `CommandService` now writes every initial command through it ([See Details](/docs/unit-test#mocking-dynamodbservice))
  - With a `createMock` auto-mock from `@golevelup/ts-jest`, the test does not throw, but `putItem` is never reached because `putItemWithConditions` is auto-mocked, so assertions on `putItem` fail without an obvious reason. Assert on `putItemWithConditions` instead, or stub it to call `putItem`. A spy on the `putItem` of a real `DynamoDbService` keeps working, because `putItemWithConditions` delegates to `putItem` when there are no conditions ([PR #516](https://github.com/mbc-net/mbc-cqrs-serverless/pull/516))
- Using the hook requires `dynamodb:ConditionCheckItem` on every witness table. Projects generated from an earlier CLI template must add it by hand
- Every item in a transaction consumes double write capacity, even when the transaction is cancelled. Concurrent commands that check the same witness item can cancel each other with `TransactionConflict`. This contention has not been measured on the DynamoDB service and DynamoDB Local does not reproduce it, so load test the expected concurrency in a real environment
- See [Migration Guide v1.7.0](/docs/migration/v1.7.0) for upgrade instructions.

## [1.6.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.6.0) (2026-11-03) {#v160}

### Breaking Changes

- **all packages:** Require Node.js 22 or later (`engines.node` is now `>=22`). Node.js 18 and 20 are end of life and will not receive the fix for CVE-2026-111497 (Node2Shell), a remote code execution vulnerability in the Brotli decoder bundled with Node.js. The fix ships in Node.js 22.23.4, 24.22.1 and 26.12.1. `@mbc-cqrs-serverless/core` also now depends on nodemailer 10, which itself requires Node.js 20 or later. CI tests Node.js 22 and 24 ([See Details](/docs/migration/v1.6.0#nodejs-22)) ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))
  - Migration: run your application, Lambda functions and Docker images on Node.js 22.23.4 or later. On Node.js 18 or 20, `npm install` reports `EBADENGINE`, and fails when `engine-strict` is enabled
- **core:** nodemailer 10 ships its own type definitions, and its default export is no longer a namespace. Code that uses `nodemailer.SendMailOptions`, `nodemailer.Transporter` or `nodemailer.SentMessageInfo` must import these types by name from `nodemailer` instead, and `@types/nodemailer` should be removed. Apps that only use `EmailService` need no code changes ([See Details](/docs/migration/v1.6.0#nodemailer-10-types)) ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))
- **cli:** New projects use Node.js 22. The Lambda function and layer use `NODEJS_22_X`, the Docker image is based on `node:22-bookworm-slim` and installs `openssl` (Prisma's query engine needs libssl, which bookworm-slim does not ship), the `infra-local` images use `node:22-alpine`, and `serverless.yml` uses `nodejs22.x` with serverless-offline `^13.9.0`. The CDK pipeline pins Node.js 22 for its CodeBuild projects, and `@types/node` moves to 22 ([See Details](/docs/migration/v1.6.0#cli-templates)) ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))
  - Existing projects are not changed. To follow, update the same places by hand. If you move a Dockerfile to bookworm-slim and use Prisma, also install `openssl` in the image

### Security

- Clear high and critical advisories in production dependencies: proxy-addr 2.0.8, body-parser 1.20.9 / 2.4.0, multer 2.5.0, nodemailer 10.3.1, @modelcontextprotocol/sdk 1.32.2, zod 4.6.7 ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))
- The CLI project template's dependency overrides now also pin proxy-addr 2.0.8, body-parser 1.20.9 / 2.4.0 and multer 2.5.0, so newly scaffolded projects no longer ship these advisories. The `qs` override, in the framework and the template, moves to `^6.16.1`, the minimum that the patched body-parser and express 5 require ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))

### Documentation

- **mcp-server:** Add the v1.5.0 → v1.6.0 migration guide (Node.js 22, nodemailer 10 types) to the `mbc-migrate` skill and add Node.js 22 to its compatibility matrix ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))

## [1.5.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.5.0) (2026-09-24) {#v150}

### Breaking Changes

- **cli:** Replace LocalStack with Floci (`floci/floci:1.6.0`) as the local S3 emulator in the scaffolded local development stack. LocalStack Community Edition reached end of life in March 2026. Floci serves S3 on the same port (`4566`) with path-style addressing, so application code and `.env` values do not change, and deployed environments are not affected ([See Details](/docs/installation#local-s3-floci)) ([PR #503](https://github.com/mbc-net/mbc-cqrs-serverless/pull/503))
  - Existing projects: replace the `localstack` service in `infra-local/docker-compose.yml`, remove `serverless-localstack`, and add a bucket CORS rule so presigned upload/view URLs keep working in the browser

### Features

- **directory:** `DirectoryService` methods now take `ICommandOptions` instead of an options type that only allowed `invokeContext`, so callers can pass `source` and `requestId` through to the command for tracing. Backward compatible: `invokeContext` is still the only required field ([PR #505](https://github.com/mbc-net/mbc-cqrs-serverless/pull/505))

### Bug Fixes

- **cli:** Fix `mbc new` failing at dependency installation with `EOVERRIDE: Override for js-yaml@^4.1.0 conflicts with direct dependency` (broken since v1.3.5). The template's `js-yaml` override now references the direct dependency, which moves to `^4.3.2` and also clears a high-severity `js-yaml` advisory ([PR #508](https://github.com/mbc-net/mbc-cqrs-serverless/pull/508))
- **cli:** Fix `npm run migrate` in newly scaffolded projects. Prisma does not expand the `:-` default syntax used for `LOCAL_RDS_PORT` in `DATABASE_URL` (`P1013`), and `prisma/ddb.ts` did not expand the endpoint variables at all (`Invalid URL`). Existing projects can apply the same fix: reference `LOCAL_RDS_PORT` without a `:-` default in `DATABASE_URL`, and load `.env` in `prisma/ddb.ts` with `expand(dotenv.config())` from `dotenv-expand` ([PR #508](https://github.com/mbc-net/mbc-cqrs-serverless/pull/508))
- **mcp-server:** Ship the Claude Code skills in the published npm package. They were missing from the package, so `mbc install-skills` and the manual `cp -r node_modules/@mbc-cqrs-serverless/mcp-server/skills/*` step could not find them ([See Details](/docs/mcp-server#installing-skills)) ([PR #506](https://github.com/mbc-net/mbc-cqrs-serverless/pull/506))

### Documentation

- **mcp-server:** Add the v1.4.0 → v1.5.0 migration guide (LocalStack → Floci, bucket CORS) to the `mbc-migrate` skill and update the Floci commands in the `mbc-debug` skill ([PR #506](https://github.com/mbc-net/mbc-cqrs-serverless/pull/506))

## [1.4.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.4.0) (2026-08-02) {#v140}

### Features

- **core, master, directory, survey-template, ui-setting:** Make the DynamoDB table names of the domain modules configurable via a backward-compatible `tableName?` option, and add `registerAsync` support to all four modules. Defaults are unchanged (`master` / `directory` / `survey` / `master`), so existing apps upgrade with no code changes ([See Details](/docs/directory#configurable-table-name)) ([PR #493](https://github.com/mbc-net/mbc-cqrs-serverless/pull/493))
  - `DirectoryStorageModule` additionally accepts `pkPrefix?` (default `DIRECTORY`) and `prismaModelName?` (default `directory`)
  - The `directory` → `document` rename ([PR #469](https://github.com/mbc-net/mbc-cqrs-serverless/pull/469)) is now expressed as opt-in configuration (`tableName: 'document'`, `pkPrefix: 'DOCUMENT'`, `prismaModelName: 'document'`) rather than a forced default

### Changes

- **master, directory, survey-template:** `prismaService` is now always required at registration (previously validated only when `enableController: true`). A missing value now fails fast at startup with a clear message instead of a cryptic dependency-resolution error. Pass `prismaService` explicitly if you registered with `enableController: false` and relied on a globally-provided token
- **master, ui-setting:** When `MasterModule` and `SettingModule` share the default `master` table, the framework logs a startup warning if both own the `master_CommandEventHandler` alias (data-sync ownership becomes import-order dependent). Set `registerEventHandlerAlias: false` on `SettingModule` so `MasterModule` owns the alias
- **master:** `MasterModule` logs a warning if its `tableName` is overridden — the `master` table is a framework-wide config store read at a fixed `master-data` name by `TtlService` and the sequence package, so renaming it is not fully supported

## [1.3.5](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.3.5) (2026-08-01) {#v135}

### Bug Fixes

- **core:** Harden command-handler resume against read-after-write races — `waitConfirmToken` now self-resumes when the predecessor command has already finished, closes the residual TOCTOU window via `STARTED|FINISHED` status checks, retries the predecessor `getItem` with exponential backoff, and classifies `checkNextToken` resume failures so a stuck resume raises an alarm instead of failing silently ([PR #465](https://github.com/mbc-net/mbc-cqrs-serverless/pull/465))
- **core:** Add `ConsistentRead` support to `DynamoDbService.getItem` and thread it through `CommandService.getItem` / `getNextCommand`, so resume decisions read the latest committed state instead of a possibly stale replica ([PR #465](https://github.com/mbc-net/mbc-cqrs-serverless/pull/465))
- **cli:** Fix the scaffolded infra template failing `cdk synth`/`deploy` — the import-CSV Step Functions definition referenced an undefined `aws_stepfunctions` identifier (corrected to `cdk.aws_stepfunctions`), which broke every project scaffolded with `mbc new` on v1.3.4. Upgrade to v1.3.5 to restore deployability ([PR #465](https://github.com/mbc-net/mbc-cqrs-serverless/pull/465))

### Features

- **infra:** Add CloudWatch alarms on the command-handler Step Functions state machine (`ExecutionsFailed` and degraded self-resume paths), add a 24h timeout and catch on `wait_prev_command`, and scope the `SendTaskSuccess` IAM permission to the command state machine ARN ([PR #465](https://github.com/mbc-net/mbc-cqrs-serverless/pull/465))
- **cli:** Local development tooling for `mbc new` projects — make the local infra ports configurable via `LOCAL_*_PORT` env vars (defaults unchanged), keep cognito-local's JWT issuer in sync with `LOCAL_COGNITO_PORT`, and harden Step Functions Local pre-registration (readiness wait, fail-fast on real errors, tolerate already-registered state machines); no runtime impact on deployed apps ([PR #337](https://github.com/mbc-net/mbc-cqrs-serverless/pull/337))

### Security

- Restore the blocking `npm audit --omit=dev --audit-level=high` CI gate that was temporarily disabled, and patch `brace-expansion` (top-level `brace-expansion@2` → `5.0.8`); root production audit: 0 critical/high ([PR #482](https://github.com/mbc-net/mbc-cqrs-serverless/pull/482))
  - Scope note: the "0 critical/high" figure applies to the root workspace only. The scaffolded infra template (`packages/cli/templates/infra`) is not an npm workspace member and ships `@aws/pdk` (build-time cdk-graph tooling) whose transitive tree still carries high advisories; it is now audited in CI (non-blocking) and tracked separately in [issue #486](https://github.com/mbc-net/mbc-cqrs-serverless/issues/486)

---

## [1.3.4](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.3.4) (2026-07-17) {#v134}

### Bug Fixes

- **core, cli:** Lower the default `ATTRIBUTE_LIMIT_SIZE` from `389120` (380 KB) to `102400` (100 KB) in CDK infra templates and env examples — the previous default was sized for DynamoDB's 400 KB item limit, but Step Functions enforces a 256 KB payload limit per state, and the command state machine passes the DynamoDB stream event twice (`input.---
sidebar_position: 100
sidebar_label: "Backend (Framework)"
description: Track all notable changes, new features, and bug fixes in MBC CQRS Serverless releases.
---

# Changelog

All notable changes to MBC CQRS Serverless are documented here. This project follows [Semantic Versioning](https://semver.org/) and [Conventional Commits](https://conventionalcommits.org/).

## Version Scheme {#version-scheme}

- `x.y.z` - Production releases
- `x.y.z-beta.n` - Beta releases for testing
- `x.y.z-alpha.n` - Alpha releases for early access

---

## Stable Releases (1.x) {#stable-releases}

## [1.9.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.9.0) (2026-12-23) {#v190}

### Breaking Changes

- **core:** Move to NestJS 11 (`@nestjs/common`, `@nestjs/core` and `@nestjs/platform-express` `^11.2.14`), Express 5 and `@nestjs/swagger` 11. Applications must upgrade their own NestJS packages to v11 so that only one NestJS is installed. Core keeps the extended query parser, so nested and array query parameters are parsed as before. ([See Details](/docs/migration/v1.9.0#breaking-changes-summary)) ([PR #546](https://github.com/mbc-net/mbc-cqrs-serverless/pull/546))

### Features

- **core:** Add opt-in `diagnosticLogPrivacy: 'metadata-only-v1'`, which replaces framework and application log output with fixed metadata records and returns generic DynamoDB error bodies. ([See Details](/docs/migration/v1.9.0#diagnostic-log-privacy)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **core/task:** Add opt-in `alarmMessagePrivacy: 'metadata-only-v1'` for core command and task SNS alarms. It requires diagnostic log privacy and a separate `SNS_ALARM_TOPIC_ARN`. Import alarms are not covered yet. ([See Details](/docs/migration/v1.9.0#alarm-message-privacy)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **core:** Add the opt-in `strictPublication` option of `CommandModule`, which exposes a publication-only `StrictPublicationPort` for domains that coordinate DynamoDB ledger ownership, and the `strict-inline-v1` safety profile. ([See Details](/docs/migration/v1.9.0#strict-publication)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **master:** Add the `validateDataWriteKey()` hook and the `masterDataService` module option, so that a `MasterDataService` subclass can validate write keys for the built-in routes, bulk upsert and copy task. `prepareBulkKeys()` is now public. ([See Details](/docs/migration/v1.9.0#master-validation-hook)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **cli:** Align the NestJS, Swagger, testing and Express type versions of a generated project with the selected core release. ([See Details](/docs/migration/v1.9.0#new-projects)) ([PR #546](https://github.com/mbc-net/mbc-cqrs-serverless/pull/546))

### Bug Fixes

- **core:** `CommandService.updateTtl()` now updates only the `ttl` attribute of the previous command version and no longer re-creates a row that was deleted in the meantime. ([See Details](/docs/migration/v1.9.0#update-ttl)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **core:** Preserve JSON request parsing with Express 5 by pinning `@codegenie/serverless-express` 4.17.0, and declare the runtime dependencies core needs outside the workspace (AWS SDK clients, Smithy utilities, RxJS, Express). ([PR #546](https://github.com/mbc-net/mbc-cqrs-serverless/pull/546))
- **master:** `MasterSettingService.checkExistCode()` now matches the setting sort key, rejects codes with `#` or `@`, and no longer matches personal or group settings. The RDS sync handler template now stores the full code in `masterCode`. ([See Details](/docs/migration/v1.9.0#check-exist-code)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))

### Security

- The NestJS 11 floor includes the fix for [CVE-2026-35515](https://github.com/advisories/GHSA-36xv-jgw5-4q75). ([PR #546](https://github.com/mbc-net/mbc-cqrs-serverless/pull/546))
- Update audited dependencies in the workspace and in the local AppSync and Cognito simulators. ([PR #545](https://github.com/mbc-net/mbc-cqrs-serverless/pull/545))
- Update `simple-git` to 4.3.0 in the workspace and the CLI template, with a compatibility adapter for the Serverless Dashboard plugin. ([PR #547](https://github.com/mbc-net/mbc-cqrs-serverless/pull/547))
- **mcp-server:** Update `@hono/node-server` to 2.1.13 in the workspace. Existing applications should update it in their own lockfiles. ([PR #549](https://github.com/mbc-net/mbc-cqrs-serverless/pull/549))
- **cli:** Remove the `rimraf` dependency, which pulled in vulnerable `glob` and `minimatch` releases ([GHSA-3g3m-2fjr-6pw4](https://github.com/advisories/GHSA-3g3m-2fjr-6pw4), [GHSA-c859-jr93-m5j4](https://github.com/advisories/GHSA-c859-jr93-m5j4), [GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249)). `mbc ui-common` now removes files with Node's `fs.promises.rm`. ([PR #569](https://github.com/mbc-net/mbc-cqrs-serverless/pull/569))
- **cli:** Update `http-cache-semantics`, `nodemailer` and `aws-ses-v2-local` in the CLI template lockfile. These changes only reach newly generated projects. ([PR #562](https://github.com/mbc-net/mbc-cqrs-serverless/pull/562), [PR #565](https://github.com/mbc-net/mbc-cqrs-serverless/pull/565))

### Upgrade Notes

- Update every `@mbc-cqrs-serverless/*` package and every `@nestjs/*` package together, then run `npm ls @nestjs/core` to confirm a single 11.x installation. Name Express 5 wildcard routes (`*splat`) and update `@types/express` to v5. See [Migration Guide v1.9.0](/docs/migration/v1.9.0).

## [1.8.5](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.5) (2026-12-16) {#v185}

### Security

- **directory:** Scope `GET /api/directory/summary` to the caller's tenant. In 1.8.4 and earlier, any authenticated user received every tenant's code, file count and total file size. A `system_admin` still receives every tenant. ([See Details](/docs/directory#authorization)) ([GHSA-gh25-vx8x-29r8](https://github.com/mbc-net/mbc-cqrs-serverless/security/advisories/GHSA-gh25-vx8x-29r8))

### Upgrade Notes

- Upgrade `@mbc-cqrs-serverless/directory` to 1.8.5. Non-admin callers of `GET /api/directory/summary` now receive only their own tenant, and a caller without a resolved tenant gets 403. Code that calls `DirectoryService.getTenantFileSizeSummary()` directly must pass `{ invokeContext }`. ([See Details](/docs/directory#authorization))

## [1.8.4](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.4) (2026-12-16) {#v184}

### Security

- **directory:** Enforce tenant isolation and caller identity on every directory operation. In 1.8.3 and earlier, an authenticated user could read another tenant's file records by supplying a permitted email address, and obtain presigned S3 URLs to download any file in the private bucket or upload into another tenant's prefix. All operations now take the tenant and email from the JWT, reject items from other tenants, and presign only keys the caller may access. ([See Details](/docs/directory#authorization)) ([GHSA-cqmq-8pr7-47f5](https://github.com/mbc-net/mbc-cqrs-serverless/security/advisories/GHSA-cqmq-8pr7-47f5)) ([PR #537](https://github.com/mbc-net/mbc-cqrs-serverless/pull/537)) Reported by [@kta1kri](https://github.com/kta1kri) / Fixed by [@tudang-z](https://github.com/tudang-z)

### Upgrade Notes

- Every application that mounts the directory controller should upgrade `@mbc-cqrs-serverless/directory` to 1.8.4 and update its clients. `POST /api/directory/file/view` now requires the directory item `id` instead of an S3 `key`; the `email` and `tenant` request fields are ignored; the caller's JWT must contain an `email` claim for `RESTRICTED` and `DOMAIN` permissions. Projects scaffolded before v1.8.1 must also apply the [v1.8.1 Cognito app-client fix](/docs/migration/v1.8.1). ([See Details](/docs/directory#authorization))

## [1.8.3](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.3) (2026-12-06) {#v183}

### Bug Fixes

- **core:** Preserve `consistentRead` through `CommandService.getItem` with a versionless sort key and `getLatestItem`, including every command-version lookup and the initial data-table read. `DataService.getItem` now accepts the same optional read options. Calls without options retain eventually consistent reads. ([See Details](/docs/command-service#read-consistency)) ([PR #531](https://github.com/mbc-net/mbc-cqrs-serverless/pull/531))

### Dependencies

- Bump `cross-spawn` to 7.1.2 and 6.0.10. ([PR #532](https://github.com/mbc-net/mbc-cqrs-serverless/pull/532))

## [1.8.2](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.2) (2026-11-25) {#v182}

### Features

- **core:** Add opt-in explicit tenant selection through `EXPLICIT_TENANT_SELECTION_CODES`. `getUserContext()` and `RolesGuard` consistently select an authorized header tenant before the JWT home tenant, isolate the selected tenant's direct roles and groups, and retain `system_admin` authority. The default is empty (disabled). ([See Details](/docs/authentication#explicit-tenant-selection)) ([PR #522](https://github.com/mbc-net/mbc-cqrs-serverless/pull/522))

### Bug Fixes

- **core:** Reject unauthorized wildcard selections, literal wildcard headers while the opt-in is enabled, and no-home empty or whitespace headers instead of resolving an unintended tenant. `COMMON_TENANT_CODES` and `CROSS_TENANT_ROLES` defaults remain unchanged. ([See Details](/docs/authentication#explicit-tenant-selection))
- **cli/build:** Await the CLI generation runner, isolate child-process tests, correct the JSONStream type alias and picomatch lock entry, and exclude raw EJS assets from coverage while keeping schematic implementation coverage. ([PR #522](https://github.com/mbc-net/mbc-cqrs-serverless/pull/522))

### Upgrade Notes

- Deploy clients that omit `x-tenant-code` when no tenant is selected before enabling the server setting. Use `common` for named selection or `common,*` for named common plus authorized selection of other tenants. See [Migration Guide v1.8.2](/docs/migration/v1.8.2).

## [1.8.1](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.1) (2026-11-25) {#v181}

### Security

- Restrict the generated Cognito app client to writing only `name`. Previously a signed-in user could rewrite `custom:roles`, `custom:tenant` and `custom:groups` with their own access token. Grant the ECS task role the same Cognito admin actions as Lambda for server-side user management. ([See Details](/docs/authentication#app-client-write-attributes)) ([PR #523](https://github.com/mbc-net/mbc-cqrs-serverless/pull/523))

### Upgrade Notes

- Every existing scaffolded project must edit and deploy its own infrastructure; updating packages alone does not fix deployed pools. Review frontend attribute writes and audit all users. See [Migration Guide v1.8.1](/docs/migration/v1.8.1) for the stack change, temporary CLI remediation, ECS permissions and audit steps.

## [1.8.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.0) (2026-11-15) {#v180}

### Breaking Changes

- **master:** Key segments are now validated for every application. A setting code, the `settingCode` and `code` of master data, and the `userId` and `groupId` of group and user settings must be non-empty and must not contain `#` or `@`, and a setting code must not be `MASTER_SETTING`. Otherwise every create, upsert and bulk request, `getSetting` (`GET /api/master-setting/:code`) and `MasterDataService.list` (`GET /api/master-data`) return 400. Updates and deletes by key (`PATCH`/`DELETE /api/master-setting/:pk/:sk`, `PUT`/`DELETE /api/master-data/:pk/:sk`) also reject a sort key that contains `@`. Rows already stored with `@` in their key are therefore no longer reachable through the API and must be re-created under a valid key ([See Details](/docs/master#key-rules)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
  - In 1.7.0, core cut a sort key at its last `@`, the version separator. A value with one `@`, such as an e-mail address used as a `userId` or code, was silently stored under a truncated, different key, and a code with two or more `@` (for example `X@Y@Z`) could store a row whose key still contains `@` (`MASTER_SETTING#X@Y`). Rows whose key contains `@` can no longer be read, updated or deleted through the API. Find them (a sort key containing `@` in the DynamoDB data table or the RDS master table) and re-create them under a valid key
  - A `#` in a code built the key of another row, such as a user's personal setting. Master data rows already stored with `#` in their `code` stay readable and can still be updated or deleted by key, but a create or upsert that sends such a code is rejected. Check integrations that generate codes, user IDs or group IDs with `#` or `@` before upgrading
- **master:** Setting rows and data rows are now changed only through their own routes. `PUT`/`DELETE /api/master-data/:pk/:sk` (`MasterDataService.update`/`delete`) reject a `MASTER_SETTING#...` key, and `PATCH`/`DELETE /api/master-setting/:pk/:sk` (`MasterSettingService.updateSetting`/`deleteSetting`) reject a key that is not `MASTER_SETTING#` followed by a code. Group and user keys such as `MASTER_SETTING#USER#u1#S1` are still accepted ([See Details](/docs/master#key-rules)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Master copy is restricted to system administrators. With `controllerAuth` set, `POST /api/master-setting/copy` requires the `system_admin` role from the `custom:roles` claim; roles in `controllerAuth.write` and group-derived roles do not allow it. With an access resolver registered, `MasterSettingService.copy` also requires a write grant whose `systemId` and `settingCode` are both `*` ([See Details](/docs/master#master-copy-access)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** `POST /api/master-bulk` now upserts the settings first and the data rows after, instead of both at once, so data rows can use a setting created in the same request. The keys of every item are validated before the first write, but the request is not atomic across settings and data: with an access resolver registered, the access checks of the data items run after the settings are written, so a forbidden data item fails the request and leaves the settings written ([See Details](/docs/master#unified-bulk-upsert)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** `GET /api/tasks/sfn-task-parent` now resolves the tenant like the rest of the framework: the `custom:tenant` claim wins over the `x-tenant-code` header. It used to read a `custom:tenant_code` claim that nobody sets, so it always took the tenant from the header ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))

### Features

- **master:** Add the opt-in `controllerAuth` module option, which guards the built-in master routes. Reads need a role in `read` (default: any logged-in user), writes need a role in `write` (default: `system_admin`), and the requested tenant must be the caller's tenant unless the request only reads the common tenant or the caller has a cross-tenant role. Without it the routes stay unguarded and the module logs a startup warning ([See Details](/docs/master#controller-auth)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Scope master data per system. A master setting can carry a `systemId` (stored in lower case; `shared` is reserved for data every system receives), and its data rows inherit it. Register one class with `@MasterAccessResolver()` to grant read and write per system and per setting. The services then check the grants in every method, and the list endpoints filter in the SQL query, so pagination and totals stay correct ([See Details](/docs/master#access-control)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Add `GET /api/master-access`, which tells a UI whether access control is enabled and returns the caller's grants, and `MasterSettingService.assignSystem`, which tags existing untagged rows of a setting code with a `systemId` ([See Details](/docs/master#master-access-endpoint)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Add `includeCommon` to the master setting and master data list searches. It adds the common tenant's rows whose code the caller's tenant does not have ([See Details](/docs/master#include-common)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Add the `commonTenantCode` module option (the tenant that holds common master data, default `common`) and the `enableCopyTask` module option (registers the master copy handler, default: the value of `enableController`) ([See Details](/docs/master#module-options)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Add a nullable `system_id` column to the RDS master table of the project template, written by the template's RDS handler, and return `systemId` at the top level of API responses ([See Details](/docs/master#rds-system-id)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master, survey-template:** Add the `databaseProvider` module option (`postgresql` or `mysql`). By default it is detected from the Prisma client ([See Details](/docs/master#database-provider)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))

### Bug Fixes

- **master:** Master copy now reads data from the source setting's tenant. It used to read from a hard-coded `meltec` tenant ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Master copy now copies sequences. Both keys used to be built from the target tenant, so nothing was ever copied. A target sequence behind the source jumps to the source's value; the write is conditional, so a target that issued numbers in the meantime is never moved back ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master, survey-template:** Name, code and keyword searches failed on MySQL, the default database of `mbc new`, because they always sent the PostgreSQL-only `mode: 'insensitive'`. The setting description search used a JSON path that fit neither database; it now uses `['description']` on PostgreSQL and `'$.description'` on MySQL ([See Details](/docs/master#database-provider)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** A setting update that omits `settingValue` no longer clears the setting's attributes, one that omits `name` keeps the name, and a master data update that omits `seq` keeps it ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))

### Upgrade Notes

- For an application that sets neither `controllerAuth` nor a resolver, the other changes are: a `__systemId` key sent by a client in `attributes` is always removed; responses go through `toPublicRow`, so a row stored earlier with a client-planted `__systemId` returns it as a top-level `systemId`; `GET /api/master-access` is added when the controllers are enabled; and the DTOs accept `systemId` and `includeCommon`, which are ignored without a resolver
- New projects get an empty `controllerAuth` object in `src/master/master.module.ts`, so master writes need `system_admin` until roles are configured. Existing projects are not changed
- With a resolver registered, read methods called without `invokeContext` are denied. Server-side code must pass `invokeContext`, or `skipAccessCheck: true` for trusted internal work
- Applications generated earlier must add a nullable `system_id` column and write `systemId: getSystemId(cmd)` in their own RDS handler before registering a resolver, because `update-scheme.ts` does not change an existing schema or handler. With a resolver registered, the application refuses to start if the Prisma `Master` model has no `systemId` field
- With a resolver registered, creating a tenant-level override of a common setting that has no `systemId` treats that setting as `shared`: a requested `systemId` other than `shared` is rejected with 400, write access to `shared` is required, and the override stores no `systemId`
- `includeCommon` is bounded. A master data list with `includeCommon` requires `settingCode` unless the caller is in the common tenant, and a tenant holding more than 10,000 matching rows gets a 400 instead of a database error; results are not truncated. A settings list with `includeCommon` does not merge the common tenant's group and user setting rows
- With `registerAsync`, the static `commonTenantCode`, `databaseProvider` and `controllerAuth` options override the values the factory returns, even when the static value is undefined, so pass them statically
- List searches now work on MySQL, so applications that patched `mode: 'insensitive'` out of the dist files (for example with `patch-package`) can drop the patch. Set `databaseProvider` if a startup warning says the database could not be detected
- With `controllerAuth`, a caller whose token has no `custom:tenant` claim and who names the common tenant in `x-tenant-code` may get 403 when `commonTenantCode` is not listed in the `COMMON_TENANT_CODES` environment variable, because the tenant-override check of the base guard reads that variable. Keep the two in sync
- See [Migration Guide v1.8.0](/docs/migration/v1.8.0) for upgrade instructions.

### Documentation

- **master:** Add the framework guide [Master data access control and per-system sync](https://github.com/mbc-net/mbc-cqrs-serverless/blob/main/docs/development/master-access-and-sync.md), which covers the resolver, the rollout order on the hub and publishing changes to SNS per system ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))

## [1.7.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.7.0) (2026-11-09) {#v170}

### Features

- **core:** Add the protected `CommandService.getCommandAdmissionConditions` hook for atomic command admission. A `CommandService` subclass can return DynamoDB `ConditionCheck` entries, which are committed with the initial command write in a single `TransactWriteItems` request. A command is then accepted only if, for example, a maintenance gate is still open at the generation the request observed, which closes the race between a preflight gate check and a gate that closes in the meantime. The default returns no checks and keeps the plain `PutItem` path, so existing apps behave as before ([See Details](/docs/command-service#command-admission)) ([PR #515](https://github.com/mbc-net/mbc-cqrs-serverless/pull/515))
  - The hook runs for `publishSync`, `publishAsync`, the partial update methods and `duplicate`, immediately before the initial command is written. An update that changes nothing still returns without calling the hook
- **core:** Add `CommandAdmissionRejectedException` (HTTP 409) for a failed admission check and `CommandAdmissionContentionException` (HTTP 503) for a transaction cancelled by `TransactionConflict`. A version conflict on the command write is still reported as `ConditionalCheckFailedException` (409), and any other cancellation is rethrown as the original `TransactionCanceledException` (500). Core does not retry ([See Details](/docs/error-catalog#command-admission-rejected)) ([PR #515](https://github.com/mbc-net/mbc-cqrs-serverless/pull/515))
- **cli:** The infrastructure template now grants `dynamodb:ConditionCheckItem` on the stack-prefixed DynamoDB tables, which the admission transaction needs on witness tables ([See Details](/docs/architecture/cdk-infrastructure#iam-permissions)) ([PR #515](https://github.com/mbc-net/mbc-cqrs-serverless/pull/515))

### Upgrade Notes

- No code changes are needed unless you override the new hook. Unit tests that run a real `CommandService` with a hand-written `DynamoDbService` mock that only defines `putItem` must also mock `putItemWithConditions`, because `CommandService` now writes every initial command through it ([See Details](/docs/unit-test#mocking-dynamodbservice))
  - With a `createMock` auto-mock from `@golevelup/ts-jest`, the test does not throw, but `putItem` is never reached because `putItemWithConditions` is auto-mocked, so assertions on `putItem` fail without an obvious reason. Assert on `putItemWithConditions` instead, or stub it to call `putItem`. A spy on the `putItem` of a real `DynamoDbService` keeps working, because `putItemWithConditions` delegates to `putItem` when there are no conditions ([PR #516](https://github.com/mbc-net/mbc-cqrs-serverless/pull/516))
- Using the hook requires `dynamodb:ConditionCheckItem` on every witness table. Projects generated from an earlier CLI template must add it by hand
- Every item in a transaction consumes double write capacity, even when the transaction is cancelled. Concurrent commands that check the same witness item can cancel each other with `TransactionConflict`. This contention has not been measured on the DynamoDB service and DynamoDB Local does not reproduce it, so load test the expected concurrency in a real environment
- See [Migration Guide v1.7.0](/docs/migration/v1.7.0) for upgrade instructions.

## [1.6.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.6.0) (2026-11-03) {#v160}

### Breaking Changes

- **all packages:** Require Node.js 22 or later (`engines.node` is now `>=22`). Node.js 18 and 20 are end of life and will not receive the fix for CVE-2026-111497 (Node2Shell), a remote code execution vulnerability in the Brotli decoder bundled with Node.js. The fix ships in Node.js 22.23.4, 24.22.1 and 26.12.1. `@mbc-cqrs-serverless/core` also now depends on nodemailer 10, which itself requires Node.js 20 or later. CI tests Node.js 22 and 24 ([See Details](/docs/migration/v1.6.0#nodejs-22)) ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))
  - Migration: run your application, Lambda functions and Docker images on Node.js 22.23.4 or later. On Node.js 18 or 20, `npm install` reports `EBADENGINE`, and fails when `engine-strict` is enabled
- **core:** nodemailer 10 ships its own type definitions, and its default export is no longer a namespace. Code that uses `nodemailer.SendMailOptions`, `nodemailer.Transporter` or `nodemailer.SentMessageInfo` must import these types by name from `nodemailer` instead, and `@types/nodemailer` should be removed. Apps that only use `EmailService` need no code changes ([See Details](/docs/migration/v1.6.0#nodemailer-10-types)) ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))
- **cli:** New projects use Node.js 22. The Lambda function and layer use `NODEJS_22_X`, the Docker image is based on `node:22-bookworm-slim` and installs `openssl` (Prisma's query engine needs libssl, which bookworm-slim does not ship), the `infra-local` images use `node:22-alpine`, and `serverless.yml` uses `nodejs22.x` with serverless-offline `^13.9.0`. The CDK pipeline pins Node.js 22 for its CodeBuild projects, and `@types/node` moves to 22 ([See Details](/docs/migration/v1.6.0#cli-templates)) ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))
  - Existing projects are not changed. To follow, update the same places by hand. If you move a Dockerfile to bookworm-slim and use Prisma, also install `openssl` in the image

### Security

- Clear high and critical advisories in production dependencies: proxy-addr 2.0.8, body-parser 1.20.9 / 2.4.0, multer 2.5.0, nodemailer 10.3.1, @modelcontextprotocol/sdk 1.32.2, zod 4.6.7 ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))
- The CLI project template's dependency overrides now also pin proxy-addr 2.0.8, body-parser 1.20.9 / 2.4.0 and multer 2.5.0, so newly scaffolded projects no longer ship these advisories. The `qs` override, in the framework and the template, moves to `^6.16.1`, the minimum that the patched body-parser and express 5 require ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))

### Documentation

- **mcp-server:** Add the v1.5.0 → v1.6.0 migration guide (Node.js 22, nodemailer 10 types) to the `mbc-migrate` skill and add Node.js 22 to its compatibility matrix ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))

## [1.5.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.5.0) (2026-09-24) {#v150}

### Breaking Changes

- **cli:** Replace LocalStack with Floci (`floci/floci:1.6.0`) as the local S3 emulator in the scaffolded local development stack. LocalStack Community Edition reached end of life in March 2026. Floci serves S3 on the same port (`4566`) with path-style addressing, so application code and `.env` values do not change, and deployed environments are not affected ([See Details](/docs/installation#local-s3-floci)) ([PR #503](https://github.com/mbc-net/mbc-cqrs-serverless/pull/503))
  - Existing projects: replace the `localstack` service in `infra-local/docker-compose.yml`, remove `serverless-localstack`, and add a bucket CORS rule so presigned upload/view URLs keep working in the browser

### Features

- **directory:** `DirectoryService` methods now take `ICommandOptions` instead of an options type that only allowed `invokeContext`, so callers can pass `source` and `requestId` through to the command for tracing. Backward compatible: `invokeContext` is still the only required field ([PR #505](https://github.com/mbc-net/mbc-cqrs-serverless/pull/505))

### Bug Fixes

- **cli:** Fix `mbc new` failing at dependency installation with `EOVERRIDE: Override for js-yaml@^4.1.0 conflicts with direct dependency` (broken since v1.3.5). The template's `js-yaml` override now references the direct dependency, which moves to `^4.3.2` and also clears a high-severity `js-yaml` advisory ([PR #508](https://github.com/mbc-net/mbc-cqrs-serverless/pull/508))
- **cli:** Fix `npm run migrate` in newly scaffolded projects. Prisma does not expand the `:-` default syntax used for `LOCAL_RDS_PORT` in `DATABASE_URL` (`P1013`), and `prisma/ddb.ts` did not expand the endpoint variables at all (`Invalid URL`). Existing projects can apply the same fix: reference `LOCAL_RDS_PORT` without a `:-` default in `DATABASE_URL`, and load `.env` in `prisma/ddb.ts` with `expand(dotenv.config())` from `dotenv-expand` ([PR #508](https://github.com/mbc-net/mbc-cqrs-serverless/pull/508))
- **mcp-server:** Ship the Claude Code skills in the published npm package. They were missing from the package, so `mbc install-skills` and the manual `cp -r node_modules/@mbc-cqrs-serverless/mcp-server/skills/*` step could not find them ([See Details](/docs/mcp-server#installing-skills)) ([PR #506](https://github.com/mbc-net/mbc-cqrs-serverless/pull/506))

### Documentation

- **mcp-server:** Add the v1.4.0 → v1.5.0 migration guide (LocalStack → Floci, bucket CORS) to the `mbc-migrate` skill and update the Floci commands in the `mbc-debug` skill ([PR #506](https://github.com/mbc-net/mbc-cqrs-serverless/pull/506))

## [1.4.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.4.0) (2026-08-02) {#v140}

### Features

- **core, master, directory, survey-template, ui-setting:** Make the DynamoDB table names of the domain modules configurable via a backward-compatible `tableName?` option, and add `registerAsync` support to all four modules. Defaults are unchanged (`master` / `directory` / `survey` / `master`), so existing apps upgrade with no code changes ([See Details](/docs/directory#configurable-table-name)) ([PR #493](https://github.com/mbc-net/mbc-cqrs-serverless/pull/493))
  - `DirectoryStorageModule` additionally accepts `pkPrefix?` (default `DIRECTORY`) and `prismaModelName?` (default `directory`)
  - The `directory` → `document` rename ([PR #469](https://github.com/mbc-net/mbc-cqrs-serverless/pull/469)) is now expressed as opt-in configuration (`tableName: 'document'`, `pkPrefix: 'DOCUMENT'`, `prismaModelName: 'document'`) rather than a forced default

### Changes

- **master, directory, survey-template:** `prismaService` is now always required at registration (previously validated only when `enableController: true`). A missing value now fails fast at startup with a clear message instead of a cryptic dependency-resolution error. Pass `prismaService` explicitly if you registered with `enableController: false` and relied on a globally-provided token
- **master, ui-setting:** When `MasterModule` and `SettingModule` share the default `master` table, the framework logs a startup warning if both own the `master_CommandEventHandler` alias (data-sync ownership becomes import-order dependent). Set `registerEventHandlerAlias: false` on `SettingModule` so `MasterModule` owns the alias
- **master:** `MasterModule` logs a warning if its `tableName` is overridden — the `master` table is a framework-wide config store read at a fixed `master-data` name by `TtlService` and the sequence package, so renaming it is not fully supported

## [1.3.5](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.3.5) (2026-08-01) {#v135}

### Bug Fixes

- **core:** Harden command-handler resume against read-after-write races — `waitConfirmToken` now self-resumes when the predecessor command has already finished, closes the residual TOCTOU window via `STARTED|FINISHED` status checks, retries the predecessor `getItem` with exponential backoff, and classifies `checkNextToken` resume failures so a stuck resume raises an alarm instead of failing silently ([PR #465](https://github.com/mbc-net/mbc-cqrs-serverless/pull/465))
- **core:** Add `ConsistentRead` support to `DynamoDbService.getItem` and thread it through `CommandService.getItem` / `getNextCommand`, so resume decisions read the latest committed state instead of a possibly stale replica ([PR #465](https://github.com/mbc-net/mbc-cqrs-serverless/pull/465))
- **cli:** Fix the scaffolded infra template failing `cdk synth`/`deploy` — the import-CSV Step Functions definition referenced an undefined `aws_stepfunctions` identifier (corrected to `cdk.aws_stepfunctions`), which broke every project scaffolded with `mbc new` on v1.3.4. Upgrade to v1.3.5 to restore deployability ([PR #465](https://github.com/mbc-net/mbc-cqrs-serverless/pull/465))

### Features

- **infra:** Add CloudWatch alarms on the command-handler Step Functions state machine (`ExecutionsFailed` and degraded self-resume paths), add a 24h timeout and catch on `wait_prev_command`, and scope the `SendTaskSuccess` IAM permission to the command state machine ARN ([PR #465](https://github.com/mbc-net/mbc-cqrs-serverless/pull/465))
- **cli:** Local development tooling for `mbc new` projects — make the local infra ports configurable via `LOCAL_*_PORT` env vars (defaults unchanged), keep cognito-local's JWT issuer in sync with `LOCAL_COGNITO_PORT`, and harden Step Functions Local pre-registration (readiness wait, fail-fast on real errors, tolerate already-registered state machines); no runtime impact on deployed apps ([PR #337](https://github.com/mbc-net/mbc-cqrs-serverless/pull/337))

### Security

- Restore the blocking `npm audit --omit=dev --audit-level=high` CI gate that was temporarily disabled, and patch `brace-expansion` (top-level `brace-expansion@2` → `5.0.8`); root production audit: 0 critical/high ([PR #482](https://github.com/mbc-net/mbc-cqrs-serverless/pull/482))
  - Scope note: the "0 critical/high" figure applies to the root workspace only. The scaffolded infra template (`packages/cli/templates/infra`) is not an npm workspace member and ships `@aws/pdk` (build-time cdk-graph tooling) whose transitive tree still carries high advisories; it is now audited in CI (non-blocking) and tracked separately in [issue #486](https://github.com/mbc-net/mbc-cqrs-serverless/issues/486)

---

## [1.3.4](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.3.4) (2026-07-17) {#v134}

### Bug Fixes

- **core, cli:**  + `context.---
sidebar_position: 100
sidebar_label: "Backend (Framework)"
description: Track all notable changes, new features, and bug fixes in MBC CQRS Serverless releases.
---

# Changelog

All notable changes to MBC CQRS Serverless are documented here. This project follows [Semantic Versioning](https://semver.org/) and [Conventional Commits](https://conventionalcommits.org/).

## Version Scheme {#version-scheme}

- `x.y.z` - Production releases
- `x.y.z-beta.n` - Beta releases for testing
- `x.y.z-alpha.n` - Alpha releases for early access

---

## Stable Releases (1.x) {#stable-releases}

## [1.9.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.9.0) (2026-12-23) {#v190}

### Breaking Changes

- **core:** Move to NestJS 11 (`@nestjs/common`, `@nestjs/core` and `@nestjs/platform-express` `^11.2.14`), Express 5 and `@nestjs/swagger` 11. Applications must upgrade their own NestJS packages to v11 so that only one NestJS is installed. Core keeps the extended query parser, so nested and array query parameters are parsed as before. ([See Details](/docs/migration/v1.9.0#breaking-changes-summary)) ([PR #546](https://github.com/mbc-net/mbc-cqrs-serverless/pull/546))

### Features

- **core:** Add opt-in `diagnosticLogPrivacy: 'metadata-only-v1'`, which replaces framework and application log output with fixed metadata records and returns generic DynamoDB error bodies. ([See Details](/docs/migration/v1.9.0#diagnostic-log-privacy)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **core/task:** Add opt-in `alarmMessagePrivacy: 'metadata-only-v1'` for core command and task SNS alarms. It requires diagnostic log privacy and a separate `SNS_ALARM_TOPIC_ARN`. Import alarms are not covered yet. ([See Details](/docs/migration/v1.9.0#alarm-message-privacy)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **core:** Add the opt-in `strictPublication` option of `CommandModule`, which exposes a publication-only `StrictPublicationPort` for domains that coordinate DynamoDB ledger ownership, and the `strict-inline-v1` safety profile. ([See Details](/docs/migration/v1.9.0#strict-publication)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **master:** Add the `validateDataWriteKey()` hook and the `masterDataService` module option, so that a `MasterDataService` subclass can validate write keys for the built-in routes, bulk upsert and copy task. `prepareBulkKeys()` is now public. ([See Details](/docs/migration/v1.9.0#master-validation-hook)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **cli:** Align the NestJS, Swagger, testing and Express type versions of a generated project with the selected core release. ([See Details](/docs/migration/v1.9.0#new-projects)) ([PR #546](https://github.com/mbc-net/mbc-cqrs-serverless/pull/546))

### Bug Fixes

- **core:** `CommandService.updateTtl()` now updates only the `ttl` attribute of the previous command version and no longer re-creates a row that was deleted in the meantime. ([See Details](/docs/migration/v1.9.0#update-ttl)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))
- **core:** Preserve JSON request parsing with Express 5 by pinning `@codegenie/serverless-express` 4.17.0, and declare the runtime dependencies core needs outside the workspace (AWS SDK clients, Smithy utilities, RxJS, Express). ([PR #546](https://github.com/mbc-net/mbc-cqrs-serverless/pull/546))
- **master:** `MasterSettingService.checkExistCode()` now matches the setting sort key, rejects codes with `#` or `@`, and no longer matches personal or group settings. The RDS sync handler template now stores the full code in `masterCode`. ([See Details](/docs/migration/v1.9.0#check-exist-code)) ([PR #536](https://github.com/mbc-net/mbc-cqrs-serverless/pull/536))

### Security

- The NestJS 11 floor includes the fix for [CVE-2026-35515](https://github.com/advisories/GHSA-36xv-jgw5-4q75). ([PR #546](https://github.com/mbc-net/mbc-cqrs-serverless/pull/546))
- Update audited dependencies in the workspace and in the local AppSync and Cognito simulators. ([PR #545](https://github.com/mbc-net/mbc-cqrs-serverless/pull/545))
- Update `simple-git` to 4.3.0 in the workspace and the CLI template, with a compatibility adapter for the Serverless Dashboard plugin. ([PR #547](https://github.com/mbc-net/mbc-cqrs-serverless/pull/547))
- **mcp-server:** Update `@hono/node-server` to 2.1.13 in the workspace. Existing applications should update it in their own lockfiles. ([PR #549](https://github.com/mbc-net/mbc-cqrs-serverless/pull/549))
- **cli:** Remove the `rimraf` dependency, which pulled in vulnerable `glob` and `minimatch` releases ([GHSA-3g3m-2fjr-6pw4](https://github.com/advisories/GHSA-3g3m-2fjr-6pw4), [GHSA-c859-jr93-m5j4](https://github.com/advisories/GHSA-c859-jr93-m5j4), [GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249)). `mbc ui-common` now removes files with Node's `fs.promises.rm`. ([PR #569](https://github.com/mbc-net/mbc-cqrs-serverless/pull/569))
- **cli:** Update `http-cache-semantics`, `nodemailer` and `aws-ses-v2-local` in the CLI template lockfile. These changes only reach newly generated projects. ([PR #562](https://github.com/mbc-net/mbc-cqrs-serverless/pull/562), [PR #565](https://github.com/mbc-net/mbc-cqrs-serverless/pull/565))

### Upgrade Notes

- Update every `@mbc-cqrs-serverless/*` package and every `@nestjs/*` package together, then run `npm ls @nestjs/core` to confirm a single 11.x installation. Name Express 5 wildcard routes (`*splat`) and update `@types/express` to v5. See [Migration Guide v1.9.0](/docs/migration/v1.9.0).

## [1.8.5](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.5) (2026-12-16) {#v185}

### Security

- **directory:** Scope `GET /api/directory/summary` to the caller's tenant. In 1.8.4 and earlier, any authenticated user received every tenant's code, file count and total file size. A `system_admin` still receives every tenant. ([See Details](/docs/directory#authorization)) ([GHSA-gh25-vx8x-29r8](https://github.com/mbc-net/mbc-cqrs-serverless/security/advisories/GHSA-gh25-vx8x-29r8))

### Upgrade Notes

- Upgrade `@mbc-cqrs-serverless/directory` to 1.8.5. Non-admin callers of `GET /api/directory/summary` now receive only their own tenant, and a caller without a resolved tenant gets 403. Code that calls `DirectoryService.getTenantFileSizeSummary()` directly must pass `{ invokeContext }`. ([See Details](/docs/directory#authorization))

## [1.8.4](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.4) (2026-12-16) {#v184}

### Security

- **directory:** Enforce tenant isolation and caller identity on every directory operation. In 1.8.3 and earlier, an authenticated user could read another tenant's file records by supplying a permitted email address, and obtain presigned S3 URLs to download any file in the private bucket or upload into another tenant's prefix. All operations now take the tenant and email from the JWT, reject items from other tenants, and presign only keys the caller may access. ([See Details](/docs/directory#authorization)) ([GHSA-cqmq-8pr7-47f5](https://github.com/mbc-net/mbc-cqrs-serverless/security/advisories/GHSA-cqmq-8pr7-47f5)) ([PR #537](https://github.com/mbc-net/mbc-cqrs-serverless/pull/537)) Reported by [@kta1kri](https://github.com/kta1kri) / Fixed by [@tudang-z](https://github.com/tudang-z)

### Upgrade Notes

- Every application that mounts the directory controller should upgrade `@mbc-cqrs-serverless/directory` to 1.8.4 and update its clients. `POST /api/directory/file/view` now requires the directory item `id` instead of an S3 `key`; the `email` and `tenant` request fields are ignored; the caller's JWT must contain an `email` claim for `RESTRICTED` and `DOMAIN` permissions. Projects scaffolded before v1.8.1 must also apply the [v1.8.1 Cognito app-client fix](/docs/migration/v1.8.1). ([See Details](/docs/directory#authorization))

## [1.8.3](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.3) (2026-12-06) {#v183}

### Bug Fixes

- **core:** Preserve `consistentRead` through `CommandService.getItem` with a versionless sort key and `getLatestItem`, including every command-version lookup and the initial data-table read. `DataService.getItem` now accepts the same optional read options. Calls without options retain eventually consistent reads. ([See Details](/docs/command-service#read-consistency)) ([PR #531](https://github.com/mbc-net/mbc-cqrs-serverless/pull/531))

### Dependencies

- Bump `cross-spawn` to 7.1.2 and 6.0.10. ([PR #532](https://github.com/mbc-net/mbc-cqrs-serverless/pull/532))

## [1.8.2](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.2) (2026-11-25) {#v182}

### Features

- **core:** Add opt-in explicit tenant selection through `EXPLICIT_TENANT_SELECTION_CODES`. `getUserContext()` and `RolesGuard` consistently select an authorized header tenant before the JWT home tenant, isolate the selected tenant's direct roles and groups, and retain `system_admin` authority. The default is empty (disabled). ([See Details](/docs/authentication#explicit-tenant-selection)) ([PR #522](https://github.com/mbc-net/mbc-cqrs-serverless/pull/522))

### Bug Fixes

- **core:** Reject unauthorized wildcard selections, literal wildcard headers while the opt-in is enabled, and no-home empty or whitespace headers instead of resolving an unintended tenant. `COMMON_TENANT_CODES` and `CROSS_TENANT_ROLES` defaults remain unchanged. ([See Details](/docs/authentication#explicit-tenant-selection))
- **cli/build:** Await the CLI generation runner, isolate child-process tests, correct the JSONStream type alias and picomatch lock entry, and exclude raw EJS assets from coverage while keeping schematic implementation coverage. ([PR #522](https://github.com/mbc-net/mbc-cqrs-serverless/pull/522))

### Upgrade Notes

- Deploy clients that omit `x-tenant-code` when no tenant is selected before enabling the server setting. Use `common` for named selection or `common,*` for named common plus authorized selection of other tenants. See [Migration Guide v1.8.2](/docs/migration/v1.8.2).

## [1.8.1](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.1) (2026-11-25) {#v181}

### Security

- Restrict the generated Cognito app client to writing only `name`. Previously a signed-in user could rewrite `custom:roles`, `custom:tenant` and `custom:groups` with their own access token. Grant the ECS task role the same Cognito admin actions as Lambda for server-side user management. ([See Details](/docs/authentication#app-client-write-attributes)) ([PR #523](https://github.com/mbc-net/mbc-cqrs-serverless/pull/523))

### Upgrade Notes

- Every existing scaffolded project must edit and deploy its own infrastructure; updating packages alone does not fix deployed pools. Review frontend attribute writes and audit all users. See [Migration Guide v1.8.1](/docs/migration/v1.8.1) for the stack change, temporary CLI remediation, ECS permissions and audit steps.

## [1.8.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.8.0) (2026-11-15) {#v180}

### Breaking Changes

- **master:** Key segments are now validated for every application. A setting code, the `settingCode` and `code` of master data, and the `userId` and `groupId` of group and user settings must be non-empty and must not contain `#` or `@`, and a setting code must not be `MASTER_SETTING`. Otherwise every create, upsert and bulk request, `getSetting` (`GET /api/master-setting/:code`) and `MasterDataService.list` (`GET /api/master-data`) return 400. Updates and deletes by key (`PATCH`/`DELETE /api/master-setting/:pk/:sk`, `PUT`/`DELETE /api/master-data/:pk/:sk`) also reject a sort key that contains `@`. Rows already stored with `@` in their key are therefore no longer reachable through the API and must be re-created under a valid key ([See Details](/docs/master#key-rules)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
  - In 1.7.0, core cut a sort key at its last `@`, the version separator. A value with one `@`, such as an e-mail address used as a `userId` or code, was silently stored under a truncated, different key, and a code with two or more `@` (for example `X@Y@Z`) could store a row whose key still contains `@` (`MASTER_SETTING#X@Y`). Rows whose key contains `@` can no longer be read, updated or deleted through the API. Find them (a sort key containing `@` in the DynamoDB data table or the RDS master table) and re-create them under a valid key
  - A `#` in a code built the key of another row, such as a user's personal setting. Master data rows already stored with `#` in their `code` stay readable and can still be updated or deleted by key, but a create or upsert that sends such a code is rejected. Check integrations that generate codes, user IDs or group IDs with `#` or `@` before upgrading
- **master:** Setting rows and data rows are now changed only through their own routes. `PUT`/`DELETE /api/master-data/:pk/:sk` (`MasterDataService.update`/`delete`) reject a `MASTER_SETTING#...` key, and `PATCH`/`DELETE /api/master-setting/:pk/:sk` (`MasterSettingService.updateSetting`/`deleteSetting`) reject a key that is not `MASTER_SETTING#` followed by a code. Group and user keys such as `MASTER_SETTING#USER#u1#S1` are still accepted ([See Details](/docs/master#key-rules)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Master copy is restricted to system administrators. With `controllerAuth` set, `POST /api/master-setting/copy` requires the `system_admin` role from the `custom:roles` claim; roles in `controllerAuth.write` and group-derived roles do not allow it. With an access resolver registered, `MasterSettingService.copy` also requires a write grant whose `systemId` and `settingCode` are both `*` ([See Details](/docs/master#master-copy-access)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** `POST /api/master-bulk` now upserts the settings first and the data rows after, instead of both at once, so data rows can use a setting created in the same request. The keys of every item are validated before the first write, but the request is not atomic across settings and data: with an access resolver registered, the access checks of the data items run after the settings are written, so a forbidden data item fails the request and leaves the settings written ([See Details](/docs/master#unified-bulk-upsert)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** `GET /api/tasks/sfn-task-parent` now resolves the tenant like the rest of the framework: the `custom:tenant` claim wins over the `x-tenant-code` header. It used to read a `custom:tenant_code` claim that nobody sets, so it always took the tenant from the header ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))

### Features

- **master:** Add the opt-in `controllerAuth` module option, which guards the built-in master routes. Reads need a role in `read` (default: any logged-in user), writes need a role in `write` (default: `system_admin`), and the requested tenant must be the caller's tenant unless the request only reads the common tenant or the caller has a cross-tenant role. Without it the routes stay unguarded and the module logs a startup warning ([See Details](/docs/master#controller-auth)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Scope master data per system. A master setting can carry a `systemId` (stored in lower case; `shared` is reserved for data every system receives), and its data rows inherit it. Register one class with `@MasterAccessResolver()` to grant read and write per system and per setting. The services then check the grants in every method, and the list endpoints filter in the SQL query, so pagination and totals stay correct ([See Details](/docs/master#access-control)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Add `GET /api/master-access`, which tells a UI whether access control is enabled and returns the caller's grants, and `MasterSettingService.assignSystem`, which tags existing untagged rows of a setting code with a `systemId` ([See Details](/docs/master#master-access-endpoint)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Add `includeCommon` to the master setting and master data list searches. It adds the common tenant's rows whose code the caller's tenant does not have ([See Details](/docs/master#include-common)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Add the `commonTenantCode` module option (the tenant that holds common master data, default `common`) and the `enableCopyTask` module option (registers the master copy handler, default: the value of `enableController`) ([See Details](/docs/master#module-options)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Add a nullable `system_id` column to the RDS master table of the project template, written by the template's RDS handler, and return `systemId` at the top level of API responses ([See Details](/docs/master#rds-system-id)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master, survey-template:** Add the `databaseProvider` module option (`postgresql` or `mysql`). By default it is detected from the Prisma client ([See Details](/docs/master#database-provider)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))

### Bug Fixes

- **master:** Master copy now reads data from the source setting's tenant. It used to read from a hard-coded `meltec` tenant ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** Master copy now copies sequences. Both keys used to be built from the target tenant, so nothing was ever copied. A target sequence behind the source jumps to the source's value; the write is conditional, so a target that issued numbers in the meantime is never moved back ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master, survey-template:** Name, code and keyword searches failed on MySQL, the default database of `mbc new`, because they always sent the PostgreSQL-only `mode: 'insensitive'`. The setting description search used a JSON path that fit neither database; it now uses `['description']` on PostgreSQL and `'$.description'` on MySQL ([See Details](/docs/master#database-provider)) ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))
- **master:** A setting update that omits `settingValue` no longer clears the setting's attributes, one that omits `name` keeps the name, and a master data update that omits `seq` keeps it ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))

### Upgrade Notes

- For an application that sets neither `controllerAuth` nor a resolver, the other changes are: a `__systemId` key sent by a client in `attributes` is always removed; responses go through `toPublicRow`, so a row stored earlier with a client-planted `__systemId` returns it as a top-level `systemId`; `GET /api/master-access` is added when the controllers are enabled; and the DTOs accept `systemId` and `includeCommon`, which are ignored without a resolver
- New projects get an empty `controllerAuth` object in `src/master/master.module.ts`, so master writes need `system_admin` until roles are configured. Existing projects are not changed
- With a resolver registered, read methods called without `invokeContext` are denied. Server-side code must pass `invokeContext`, or `skipAccessCheck: true` for trusted internal work
- Applications generated earlier must add a nullable `system_id` column and write `systemId: getSystemId(cmd)` in their own RDS handler before registering a resolver, because `update-scheme.ts` does not change an existing schema or handler. With a resolver registered, the application refuses to start if the Prisma `Master` model has no `systemId` field
- With a resolver registered, creating a tenant-level override of a common setting that has no `systemId` treats that setting as `shared`: a requested `systemId` other than `shared` is rejected with 400, write access to `shared` is required, and the override stores no `systemId`
- `includeCommon` is bounded. A master data list with `includeCommon` requires `settingCode` unless the caller is in the common tenant, and a tenant holding more than 10,000 matching rows gets a 400 instead of a database error; results are not truncated. A settings list with `includeCommon` does not merge the common tenant's group and user setting rows
- With `registerAsync`, the static `commonTenantCode`, `databaseProvider` and `controllerAuth` options override the values the factory returns, even when the static value is undefined, so pass them statically
- List searches now work on MySQL, so applications that patched `mode: 'insensitive'` out of the dist files (for example with `patch-package`) can drop the patch. Set `databaseProvider` if a startup warning says the database could not be detected
- With `controllerAuth`, a caller whose token has no `custom:tenant` claim and who names the common tenant in `x-tenant-code` may get 403 when `commonTenantCode` is not listed in the `COMMON_TENANT_CODES` environment variable, because the tenant-override check of the base guard reads that variable. Keep the two in sync
- See [Migration Guide v1.8.0](/docs/migration/v1.8.0) for upgrade instructions.

### Documentation

- **master:** Add the framework guide [Master data access control and per-system sync](https://github.com/mbc-net/mbc-cqrs-serverless/blob/main/docs/development/master-access-and-sync.md), which covers the resolver, the rollout order on the hub and publishing changes to SNS per system ([PR #518](https://github.com/mbc-net/mbc-cqrs-serverless/pull/518))

## [1.7.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.7.0) (2026-11-09) {#v170}

### Features

- **core:** Add the protected `CommandService.getCommandAdmissionConditions` hook for atomic command admission. A `CommandService` subclass can return DynamoDB `ConditionCheck` entries, which are committed with the initial command write in a single `TransactWriteItems` request. A command is then accepted only if, for example, a maintenance gate is still open at the generation the request observed, which closes the race between a preflight gate check and a gate that closes in the meantime. The default returns no checks and keeps the plain `PutItem` path, so existing apps behave as before ([See Details](/docs/command-service#command-admission)) ([PR #515](https://github.com/mbc-net/mbc-cqrs-serverless/pull/515))
  - The hook runs for `publishSync`, `publishAsync`, the partial update methods and `duplicate`, immediately before the initial command is written. An update that changes nothing still returns without calling the hook
- **core:** Add `CommandAdmissionRejectedException` (HTTP 409) for a failed admission check and `CommandAdmissionContentionException` (HTTP 503) for a transaction cancelled by `TransactionConflict`. A version conflict on the command write is still reported as `ConditionalCheckFailedException` (409), and any other cancellation is rethrown as the original `TransactionCanceledException` (500). Core does not retry ([See Details](/docs/error-catalog#command-admission-rejected)) ([PR #515](https://github.com/mbc-net/mbc-cqrs-serverless/pull/515))
- **cli:** The infrastructure template now grants `dynamodb:ConditionCheckItem` on the stack-prefixed DynamoDB tables, which the admission transaction needs on witness tables ([See Details](/docs/architecture/cdk-infrastructure#iam-permissions)) ([PR #515](https://github.com/mbc-net/mbc-cqrs-serverless/pull/515))

### Upgrade Notes

- No code changes are needed unless you override the new hook. Unit tests that run a real `CommandService` with a hand-written `DynamoDbService` mock that only defines `putItem` must also mock `putItemWithConditions`, because `CommandService` now writes every initial command through it ([See Details](/docs/unit-test#mocking-dynamodbservice))
  - With a `createMock` auto-mock from `@golevelup/ts-jest`, the test does not throw, but `putItem` is never reached because `putItemWithConditions` is auto-mocked, so assertions on `putItem` fail without an obvious reason. Assert on `putItemWithConditions` instead, or stub it to call `putItem`. A spy on the `putItem` of a real `DynamoDbService` keeps working, because `putItemWithConditions` delegates to `putItem` when there are no conditions ([PR #516](https://github.com/mbc-net/mbc-cqrs-serverless/pull/516))
- Using the hook requires `dynamodb:ConditionCheckItem` on every witness table. Projects generated from an earlier CLI template must add it by hand
- Every item in a transaction consumes double write capacity, even when the transaction is cancelled. Concurrent commands that check the same witness item can cancel each other with `TransactionConflict`. This contention has not been measured on the DynamoDB service and DynamoDB Local does not reproduce it, so load test the expected concurrency in a real environment
- See [Migration Guide v1.7.0](/docs/migration/v1.7.0) for upgrade instructions.

## [1.6.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.6.0) (2026-11-03) {#v160}

### Breaking Changes

- **all packages:** Require Node.js 22 or later (`engines.node` is now `>=22`). Node.js 18 and 20 are end of life and will not receive the fix for CVE-2026-111497 (Node2Shell), a remote code execution vulnerability in the Brotli decoder bundled with Node.js. The fix ships in Node.js 22.23.4, 24.22.1 and 26.12.1. `@mbc-cqrs-serverless/core` also now depends on nodemailer 10, which itself requires Node.js 20 or later. CI tests Node.js 22 and 24 ([See Details](/docs/migration/v1.6.0#nodejs-22)) ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))
  - Migration: run your application, Lambda functions and Docker images on Node.js 22.23.4 or later. On Node.js 18 or 20, `npm install` reports `EBADENGINE`, and fails when `engine-strict` is enabled
- **core:** nodemailer 10 ships its own type definitions, and its default export is no longer a namespace. Code that uses `nodemailer.SendMailOptions`, `nodemailer.Transporter` or `nodemailer.SentMessageInfo` must import these types by name from `nodemailer` instead, and `@types/nodemailer` should be removed. Apps that only use `EmailService` need no code changes ([See Details](/docs/migration/v1.6.0#nodemailer-10-types)) ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))
- **cli:** New projects use Node.js 22. The Lambda function and layer use `NODEJS_22_X`, the Docker image is based on `node:22-bookworm-slim` and installs `openssl` (Prisma's query engine needs libssl, which bookworm-slim does not ship), the `infra-local` images use `node:22-alpine`, and `serverless.yml` uses `nodejs22.x` with serverless-offline `^13.9.0`. The CDK pipeline pins Node.js 22 for its CodeBuild projects, and `@types/node` moves to 22 ([See Details](/docs/migration/v1.6.0#cli-templates)) ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))
  - Existing projects are not changed. To follow, update the same places by hand. If you move a Dockerfile to bookworm-slim and use Prisma, also install `openssl` in the image

### Security

- Clear high and critical advisories in production dependencies: proxy-addr 2.0.8, body-parser 1.20.9 / 2.4.0, multer 2.5.0, nodemailer 10.3.1, @modelcontextprotocol/sdk 1.32.2, zod 4.6.7 ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))
- The CLI project template's dependency overrides now also pin proxy-addr 2.0.8, body-parser 1.20.9 / 2.4.0 and multer 2.5.0, so newly scaffolded projects no longer ship these advisories. The `qs` override, in the framework and the template, moves to `^6.16.1`, the minimum that the patched body-parser and express 5 require ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))

### Documentation

- **mcp-server:** Add the v1.5.0 → v1.6.0 migration guide (Node.js 22, nodemailer 10 types) to the `mbc-migrate` skill and add Node.js 22 to its compatibility matrix ([PR #512](https://github.com/mbc-net/mbc-cqrs-serverless/pull/512))

## [1.5.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.5.0) (2026-09-24) {#v150}

### Breaking Changes

- **cli:** Replace LocalStack with Floci (`floci/floci:1.6.0`) as the local S3 emulator in the scaffolded local development stack. LocalStack Community Edition reached end of life in March 2026. Floci serves S3 on the same port (`4566`) with path-style addressing, so application code and `.env` values do not change, and deployed environments are not affected ([See Details](/docs/installation#local-s3-floci)) ([PR #503](https://github.com/mbc-net/mbc-cqrs-serverless/pull/503))
  - Existing projects: replace the `localstack` service in `infra-local/docker-compose.yml`, remove `serverless-localstack`, and add a bucket CORS rule so presigned upload/view URLs keep working in the browser

### Features

- **directory:** `DirectoryService` methods now take `ICommandOptions` instead of an options type that only allowed `invokeContext`, so callers can pass `source` and `requestId` through to the command for tracing. Backward compatible: `invokeContext` is still the only required field ([PR #505](https://github.com/mbc-net/mbc-cqrs-serverless/pull/505))

### Bug Fixes

- **cli:** Fix `mbc new` failing at dependency installation with `EOVERRIDE: Override for js-yaml@^4.1.0 conflicts with direct dependency` (broken since v1.3.5). The template's `js-yaml` override now references the direct dependency, which moves to `^4.3.2` and also clears a high-severity `js-yaml` advisory ([PR #508](https://github.com/mbc-net/mbc-cqrs-serverless/pull/508))
- **cli:** Fix `npm run migrate` in newly scaffolded projects. Prisma does not expand the `:-` default syntax used for `LOCAL_RDS_PORT` in `DATABASE_URL` (`P1013`), and `prisma/ddb.ts` did not expand the endpoint variables at all (`Invalid URL`). Existing projects can apply the same fix: reference `LOCAL_RDS_PORT` without a `:-` default in `DATABASE_URL`, and load `.env` in `prisma/ddb.ts` with `expand(dotenv.config())` from `dotenv-expand` ([PR #508](https://github.com/mbc-net/mbc-cqrs-serverless/pull/508))
- **mcp-server:** Ship the Claude Code skills in the published npm package. They were missing from the package, so `mbc install-skills` and the manual `cp -r node_modules/@mbc-cqrs-serverless/mcp-server/skills/*` step could not find them ([See Details](/docs/mcp-server#installing-skills)) ([PR #506](https://github.com/mbc-net/mbc-cqrs-serverless/pull/506))

### Documentation

- **mcp-server:** Add the v1.4.0 → v1.5.0 migration guide (LocalStack → Floci, bucket CORS) to the `mbc-migrate` skill and update the Floci commands in the `mbc-debug` skill ([PR #506](https://github.com/mbc-net/mbc-cqrs-serverless/pull/506))

## [1.4.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.4.0) (2026-08-02) {#v140}

### Features

- **core, master, directory, survey-template, ui-setting:** Make the DynamoDB table names of the domain modules configurable via a backward-compatible `tableName?` option, and add `registerAsync` support to all four modules. Defaults are unchanged (`master` / `directory` / `survey` / `master`), so existing apps upgrade with no code changes ([See Details](/docs/directory#configurable-table-name)) ([PR #493](https://github.com/mbc-net/mbc-cqrs-serverless/pull/493))
  - `DirectoryStorageModule` additionally accepts `pkPrefix?` (default `DIRECTORY`) and `prismaModelName?` (default `directory`)
  - The `directory` → `document` rename ([PR #469](https://github.com/mbc-net/mbc-cqrs-serverless/pull/469)) is now expressed as opt-in configuration (`tableName: 'document'`, `pkPrefix: 'DOCUMENT'`, `prismaModelName: 'document'`) rather than a forced default

### Changes

- **master, directory, survey-template:** `prismaService` is now always required at registration (previously validated only when `enableController: true`). A missing value now fails fast at startup with a clear message instead of a cryptic dependency-resolution error. Pass `prismaService` explicitly if you registered with `enableController: false` and relied on a globally-provided token
- **master, ui-setting:** When `MasterModule` and `SettingModule` share the default `master` table, the framework logs a startup warning if both own the `master_CommandEventHandler` alias (data-sync ownership becomes import-order dependent). Set `registerEventHandlerAlias: false` on `SettingModule` so `MasterModule` owns the alias
- **master:** `MasterModule` logs a warning if its `tableName` is overridden — the `master` table is a framework-wide config store read at a fixed `master-data` name by `TtlService` and the sequence package, so renaming it is not fully supported

## [1.3.5](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.3.5) (2026-08-01) {#v135}

### Bug Fixes

- **core:** Harden command-handler resume against read-after-write races — `waitConfirmToken` now self-resumes when the predecessor command has already finished, closes the residual TOCTOU window via `STARTED|FINISHED` status checks, retries the predecessor `getItem` with exponential backoff, and classifies `checkNextToken` resume failures so a stuck resume raises an alarm instead of failing silently ([PR #465](https://github.com/mbc-net/mbc-cqrs-serverless/pull/465))
- **core:** Add `ConsistentRead` support to `DynamoDbService.getItem` and thread it through `CommandService.getItem` / `getNextCommand`, so resume decisions read the latest committed state instead of a possibly stale replica ([PR #465](https://github.com/mbc-net/mbc-cqrs-serverless/pull/465))
- **cli:** Fix the scaffolded infra template failing `cdk synth`/`deploy` — the import-CSV Step Functions definition referenced an undefined `aws_stepfunctions` identifier (corrected to `cdk.aws_stepfunctions`), which broke every project scaffolded with `mbc new` on v1.3.4. Upgrade to v1.3.5 to restore deployability ([PR #465](https://github.com/mbc-net/mbc-cqrs-serverless/pull/465))

### Features

- **infra:** Add CloudWatch alarms on the command-handler Step Functions state machine (`ExecutionsFailed` and degraded self-resume paths), add a 24h timeout and catch on `wait_prev_command`, and scope the `SendTaskSuccess` IAM permission to the command state machine ARN ([PR #465](https://github.com/mbc-net/mbc-cqrs-serverless/pull/465))
- **cli:** Local development tooling for `mbc new` projects — make the local infra ports configurable via `LOCAL_*_PORT` env vars (defaults unchanged), keep cognito-local's JWT issuer in sync with `LOCAL_COGNITO_PORT`, and harden Step Functions Local pre-registration (readiness wait, fail-fast on real errors, tolerate already-registered state machines); no runtime impact on deployed apps ([PR #337](https://github.com/mbc-net/mbc-cqrs-serverless/pull/337))

### Security

- Restore the blocking `npm audit --omit=dev --audit-level=high` CI gate that was temporarily disabled, and patch `brace-expansion` (top-level `brace-expansion@2` → `5.0.8`); root production audit: 0 critical/high ([PR #482](https://github.com/mbc-net/mbc-cqrs-serverless/pull/482))
  - Scope note: the "0 critical/high" figure applies to the root workspace only. The scaffolded infra template (`packages/cli/templates/infra`) is not an npm workspace member and ships `@aws/pdk` (build-time cdk-graph tooling) whose transitive tree still carries high advisories; it is now audited in CI (non-blocking) and tracked separately in [issue #486](https://github.com/mbc-net/mbc-cqrs-serverless/issues/486)

---

## [1.3.4](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.3.4) (2026-07-17) {#v134}

### Bug Fixes

- **core, cli:** ), so inline attributes above ~110 KB could trigger `States.DataLimitExceeded` ([See Details](/docs/environment-variables#dynamodb-configuration)) ([PR #466](https://github.com/mbc-net/mbc-cqrs-serverless/pull/466))
- **mcp-server:** Update skills with guidance on the new `ATTRIBUTE_LIMIT_SIZE` default ([PR #470](https://github.com/mbc-net/mbc-cqrs-serverless/pull/470))

---

## [1.3.2](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.3.2) (2026-06-27) {#v132}

### Features

- **mcp-server:** Add AP028, AP029, AP030 anti-pattern detectors ([See Details](/docs/mcp-server#anti-pattern-detection)) ([PR #460](https://github.com/mbc-net/mbc-cqrs-serverless/pull/460), [PR #461](https://github.com/mbc-net/mbc-cqrs-serverless/pull/461))
  - AP028: Duplicate `DataSyncHandler` registration across NestJS modules — detected and deduplicated with a warning log
  - AP029: Reserved `'dynamodb'` type on `@DataSyncHandler` causes the handler to be silently excluded from dispatch
  - AP030: Fully-qualified table name (ending in `'-command'`) in `@DataSyncHandler` causes silent handler skip

### Bug Fixes

- **core:** Fix `DataSyncHandler` duplicate registration — `ExplorerService` now deduplicates handlers via `Set`; `CommandService` deduplicates via `Map<constructor.name, instance>` and emits a `warn` log for each removed duplicate ([PR #459](https://github.com/mbc-net/mbc-cqrs-serverless/pull/459))
- **core:** Fix `publishSync` — versioned `sk` is now assigned to `command.sk` before handler dispatch so `IDataSyncHandler.up()` receives the correct key; `updateStatus` errors are no longer silently masked; `pk`/`sk` are now included in `checkNextToken` warn logs ([See Details](/docs/command-service#publishsync-audit-trail)) ([PR #460](https://github.com/mbc-net/mbc-cqrs-serverless/pull/460))

### Security

- Harden npm dependencies — resolve high/moderate vulnerabilities via `overrides` (`lodash`, `tmp`, `multer`, `ajv`, `picomatch`, `fast-xml-parser`) and targeted upgrades (`@nestjs/config` ^4.0.4, `@typescript-eslint` v8); root production audit: 0 critical/high ([PR #445](https://github.com/mbc-net/mbc-cqrs-serverless/pull/445)–[#453](https://github.com/mbc-net/mbc-cqrs-serverless/pull/453))
- **cli:** Upgrade `multer` to v2.2.0 in scaffolded templates to fix CVE-2026-5079 (DoS via deeply nested multipart field names) ([PR #463](https://github.com/mbc-net/mbc-cqrs-serverless/pull/463))
- Add blocking CI gates: `npm audit --omit=dev --audit-level=high` and ESLint startup check run on every PR, failing the build on any production vulnerability ([PR #448](https://github.com/mbc-net/mbc-cqrs-serverless/pull/448))

---

## [1.3.1](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.3.1) (2026-06-02) {#v131}

### Features

- **core:** Add group-based role authorization — `RolesGuard` checks direct roles from `custom:roles` first, then roles derived from the user's groups in the new `custom:groups` claim ([See Details](/docs/authentication#group-based-roles)) ([PR #440](https://github.com/mbc-net/mbc-cqrs-serverless/pull/440))
  - New `@GroupRoleResolver()` decorator and `IGroupRoleResolver` interface — implement exactly one resolver per app to map group IDs to roles (loaded from DynamoDB/RDS/config); the mapping is not stored in the JWT
  - `UserContext` gains `tenantRoles` (direct roles array) and `tenantGroupIds` (group IDs for the active tenant); `tenantRole` (singular) is kept for backward compatibility
  - Opt-in: existing `@Roles()` checks keep working with no code changes
  - A resolver failure propagates as a 5xx (not a silent 403), so a backend outage is distinguishable from a genuine access denial
- **mcp-server:** Update skills and analyzer for v1.3.1
  - AP027 anti-pattern detector added: a `@GroupRoleResolver()` class must not also be annotated with `@Injectable()`
  - `mbc-migrate` skill: v1.3.1 migration guide added
  - `mbc-generate` skill: group role resolver code generation template added
  - `mbc-review` skill: AP022 (group role resolver) added to checklist

### Bug Fixes

- **core:** Tolerate a malformed `custom:groups` claim (fail-closed to no group roles) instead of throwing, so a bad token degrades to direct-role-only checks rather than crashing the request
- See [Migration Guide v1.3.1](/docs/migration/v1.3.1) for upgrade instructions.

---

## [1.3.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.3.0) (2026-05-21) {#v130}

### Features

- **core:** Add `AppSyncEventsService` — opt-in HTTP pub/sub transport for real-time notifications via AWS AppSync Events API ([See Details](/docs/notification-module#appsync-events-service)) ([PR #433](https://github.com/mbc-net/mbc-cqrs-serverless/pull/433))
  - Transport selection via `NOTIFICATION_TRANSPORTS` env var (comma-separated); default `appsync-graphql` — existing GraphQL Subscription behavior is unchanged
  - Channel structure: `/{namespace}/{tenantCode}/{action}/{sanitizedId}` — clients subscribe at any granularity using AppSync wildcard (`/*`)
  - Authentication: IAM SigV4 for Lambda/ECS publish; API key for client subscriptions
  - Dual-publish mode: `NOTIFICATION_TRANSPORTS=appsync-graphql,appsync-event` to publish to both transports simultaneously during migration
  - New environment variables: `NOTIFICATION_TRANSPORTS`, `APPSYNC_EVENTS_ENDPOINT`, `APPSYNC_EVENTS_NAMESPACE` ([See Details](/docs/environment-variables#appsync-events-env))
  - `@NotificationTransport` decorator: pluggable transport registration — custom transports can be added without modifying framework code
- **cli:** CDK infra template: add `appsyncEvents` and `notificationTransports` to `Config` type — provisions `EventApi` + `ChannelNamespace`, injects `NOTIFICATION_TRANSPORTS`, `APPSYNC_EVENTS_ENDPOINT`, and `APPSYNC_EVENTS_NAMESPACE` into Lambda and ECS, and grants `appsync:EventPublish` IAM permission via `grantPublish()` automatically
- **mcp-server:** Update skills and analyzer for v1.3.0 ([PR #436](https://github.com/mbc-net/mbc-cqrs-serverless/pull/436))
  - AP026 anti-pattern detector added: `@NotificationTransport` implementors must not also be annotated with `@Injectable`
  - `mbc-migrate` skill: v1.3.0 migration guide and version compatibility table updated
  - `mbc-generate` skill: custom notification transport code generation template added
  - `mbc-review` skill: AP026 added to checklist
- See [Migration Guide v1.3.0](/docs/migration/v1.3.0) for upgrade instructions.

---

## [1.2.6](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.2.6) (2026-05-06) {#v126}

### Features

- **core:** Repository Read-Your-Writes (RYW) improvements — proactively purge stale RYW sessions when the data table catches up to or surpasses the session version, eliminating "stale override" reads ([See Details](/docs/command-service#ryw-session-cleanup)) ([PR #410](https://github.com/mbc-net/mbc-cqrs-serverless/pull/410))
  - `getItem`: when `existing.version >= session.version`, the session is purged in the background and persisted data is returned directly (skipping the unnecessary command-table read)
  - `listItemsByPk`: synchronized sessions are cleaned up in-place during the merge loop
  - `listItems` (RDS path): per-session checks are now parallelized via `Promise.all`, eliminating sequential N+1 latency
  - New optional `mergeOptions.getVersion` lets callers skip the extra DynamoDB GetItem when the existing RDS row already proves caught-up
  - `SessionService.delete()` and `DynamoDbService.deleteItem()` added; both safe for fire-and-forget use
  - Backward-compatible: `getVersion` is optional; projects with `RYW_SESSION_TTL_MINUTES` unset are unaffected
- **mcp-server:** Add AP021 anti-pattern detector — `Event Emit Directly After publishAsync in CommandService` (Severity: High) ([See Details](/docs/mcp-server#code-analysis-tools)) ([PR #408](https://github.com/mbc-net/mbc-cqrs-serverless/pull/408))
  - Detects `eventEmitter.emit()` calls within 200 chars after `commandService.publishAsync/publishSync`
  - Recommendation: emit events from `IDataSyncHandler.up()`/`down()` instead, since the data table is populated asynchronously via DynamoDB Streams after `publishAsync`
- **mcp-server:** Add cross-reference table mapping detector AP codes (`analyze.ts`) to skill-doc AP codes (`skills/mbc-review/SKILL.md`) — the two systems use independent numbering and only AP016–AP019 and AP021 share codes ([PR #411](https://github.com/mbc-net/mbc-cqrs-serverless/pull/411))
  - Detector output now annotates each hit with its corresponding skill-doc AP code, e.g. `AP005: Hardcoded Tenant (skill-doc: AP002)`
  - `mbc-migrate` skill: added v1.2.5 and v1.2.6 sections with migration matrix entries
  - `mbc-debug` skill: added troubleshooting entry for the (intentional) early RYW session purge in v1.2.6

### Bug Fixes

- **mcp-server:** `server.ts` was hardcoding the package version, which silently drifted on every `lerna version` bump. Now read at runtime from `package.json` ([PR #411](https://github.com/mbc-net/mbc-cqrs-serverless/pull/411))

---

## [1.2.5](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.2.5) (2026-04-10) {#v125}

### Features

- **import:** Refactor ZIP import processing — move ZIP job handling directly into `ImportService`, removing the separate `ZipImportQueueEventHandler` ([See Details](/docs/import#zip-import-architecture)) ([PR #404](https://github.com/mbc-net/mbc-cqrs-serverless/pull/404))
  - `ZipImportQueueEventHandler` has been removed; ZIP import jobs are now processed directly within `ImportService`
  - `ImportEventHandler` now skips SQS publishing for `ZIP_MASTER_JOB` events
  - Enhanced ZIP import validation in `CreateZipImportDto`
  - Improved error handling and logging for ZIP processing
- **mcp-server:** Add AP016–AP020 anti-pattern detectors to `mbc_check_anti_patterns` tool (total: 20 patterns) ([PR #403](https://github.com/mbc-net/mbc-cqrs-serverless/pull/403))
  - AP016: Missing Error Logging Before Rethrow (High)
  - AP017: Incorrect Attribute Merging on Partial Update (High)
  - AP018: Missing Swagger Documentation / `@ApiTags` (Low)
  - AP019: Missing Pagination in List Queries (High)
  - AP020: Missing `getCommandSource` for Tracing (Low)
- **mcp-server:** Update `mbc-migrate` and `mbc-debug` skills with v1.1.x and v1.2.x breaking change guidance ([PR #403](https://github.com/mbc-net/mbc-cqrs-serverless/pull/403))

### Dependencies

- **mcp-server:** Update `@modelcontextprotocol/sdk` from 1.26.0 to 1.29.0 ([PR #403](https://github.com/mbc-net/mbc-cqrs-serverless/pull/403))

---

## [1.2.4](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.2.4) (2026-04-09) {#v124}

### Features

- **task:** `TaskModule.register()` now returns a global module, eliminating the need to register it in multiple feature modules ([PR #398](https://github.com/mbc-net/mbc-cqrs-serverless/pull/398))
  - Previously, `TaskModule.register()` had to be called in each module that needed task functionality; now register it once in `AppModule`
- **mcp-server:** Add AP015 anti-pattern detector — detects duplicate `TaskModule.register()` calls (now redundant in v1.2.4+) ([PR #399](https://github.com/mbc-net/mbc-cqrs-serverless/pull/399))

---

## [1.2.3](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.2.3) (2026-04-08) {#v123}

### Bug Fixes

- **import:** Fix Head-of-Line Blocking (Poison Pill) in `CsvBatchProcessor` by implementing Smart Retry pattern ([See Details](/docs/import#csv-batch-error-handling)) ([PR #394](https://github.com/mbc-net/mbc-cqrs-serverless/pull/394))
  - Previously, a persistent validation error on the first row caused the entire batch to crash immediately
  - Now, each row is processed independently; errors are collected and a single aggregated error is thrown after the full batch is processed
  - Valid rows are saved successfully; failed rows trigger SQS retry; already-succeeded rows are skipped on retry via EQUAL comparison (idempotency maintained)
- **import:** Fix `ImportQueueEventHandler` passing raw SQS payload instead of parsed `importEvent` to `SingleImportProcessor` ([PR #394](https://github.com/mbc-net/mbc-cqrs-serverless/pull/394))
  - `singleImportProcessor.process()` now receives `event.importEvent` (parsed, rich object) instead of `event.payload` (raw SQS payload)

---

## [1.2.2](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.2.2) (2026-04-08) {#v122}

### Features

- **import:** Enhance import processing with SQS integration and parent job counter tracking ([PR #387](https://github.com/mbc-net/mbc-cqrs-serverless/pull/387))
  - `ImportQueueEventHandler` now publishes sub-job events to SQS for distributed processing
  - Parent job counter increments correctly when child jobs are enqueued
- **import:** Fix `CsvImportSfnEventHandler` to process both SUCCEEDED and FAILED Step Functions results ([PR #387](https://github.com/mbc-net/mbc-cqrs-serverless/pull/387))

### Bug Fixes

- **core:** Handle malformed JWT tokens gracefully in `extractInvokeContext` ([PR #388](https://github.com/mbc-net/mbc-cqrs-serverless/pull/388))
  - Prevents authentication failures caused by corrupted or unexpected JWT payloads

---

## [1.2.1](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.2.1) (2026-04-06) {#v121}

### Features

- **core:** Add `SqsService` and `SqsClientFactory` for SQS message operations ([See Details](/docs/queue#sqs-service)) ([PR #383](https://github.com/mbc-net/mbc-cqrs-serverless/pull/383))
  - `sendMessage()` — send a single message to an SQS queue
  - `sendMessageBatch()` — send up to 10 messages in a single API call
  - `receiveMessages()` — receive messages with configurable `MaxNumberOfMessages` (default: 10) and `WaitTimeSeconds` (default: 0)
  - `deleteMessage()` — acknowledge and delete a single processed message
  - `deleteMessageBatch()` — delete up to 10 messages in a single API call
  - `SqsService` is registered in `QueueModule` (global) and injectable across the application
  - Supports `MessageSystemAttributeNames` for receiving system attributes (deprecated `AttributeNames` not exposed)
- **core:** Refactor `SnsClientFactory` to use a singleton `SNSClient` instance ([PR #383](https://github.com/mbc-net/mbc-cqrs-serverless/pull/383))
  - Previously cached a separate client per topic ARN; now a single instance is shared across all publish calls
  - `getClient()` signature changed from `getClient(topicArn: string)` to `getClient()`

---

## [1.2.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.2.0) (2026-04-02) {#v120}

### Breaking Changes

- **core:** `publishSync()` and `publishPartialUpdateSync()` now return `null` when the command is not dirty (no-op) ([See Details](/docs/command-service#publishsync-audit-trail)) ([PR #375](https://github.com/mbc-net/mbc-cqrs-serverless/pull/375))
  - Return type changes from `Promise<CommandModel>` to `Promise<CommandModel | null>`
  - Matches the existing behavior of `publishAsync()` and `publishPartialUpdateAsync()`
  - Migration: add a null check before accessing any property on the result

### Features

- **core:** Add Read-Your-Writes (RYW) consistency via `SessionService` and `Repository` ([See Details](/docs/command-service#read-your-writes)) ([PR #375](https://github.com/mbc-net/mbc-cqrs-serverless/pull/375))
  - After `publishAsync`, subsequent reads by the same user now return pending command data before the DynamoDB Stream sync completes
  - Opt-in: set `RYW_SESSION_TTL_MINUTES` environment variable to enable (e.g. `5`)
  - New `Repository` class exported from `CommandModule` / `@mbc-cqrs-serverless/core` — wraps `DataService` with RYW merge for `getItem`, `listItemsByPk`, `listItems`
  - Session table `{NODE_ENV}-{APP_NAME}-session` must be created (see `dynamodbs/session.json`)
  - No effect when `RYW_SESSION_TTL_MINUTES` is unset — zero impact on existing projects
- **mcp-server:** Add AP013 and AP014 anti-pattern detectors for v1.2.0 breaking changes ([PR #377](https://github.com/mbc-net/mbc-cqrs-serverless/pull/377))
  - AP013: detects `publishSync`/`publishPartialUpdateSync` result used without null check
  - AP014: detects deprecated `genNewSequence()` usage
  - `migration_guide` prompt updated with v1.2.0 sections
- See [Migration Guide v1.2.0](/docs/migration/v1.2.0) for detailed upgrade instructions for both breaking changes.

### Bug Fixes

- **import:** Fix import status handling for ZIP orchestrator ([PR #370](https://github.com/mbc-net/mbc-cqrs-serverless/pull/370))
  - `ImportStatusHandler` now sends task success with `importJobStatus` when the job fails
  - `ZipImportSfnEventHandler` aggregates CSV task failure counts and adjusts final job status

---

## [1.1.6](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.1.6) (2026-03-30) {#v116}

### Bug Fixes

- **import:** Fix import status handling for ZIP orchestrator ([PR #371](https://github.com/mbc-net/mbc-cqrs-serverless/pull/371)) (backport from v1.2.0)
  - `ImportStatusHandler` now sends task success with `importJobStatus` when the job fails
  - `ZipImportSfnEventHandler` aggregates CSV task failure counts and adjusts final job status

---

## [1.1.5](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.1.5) (2026-03-28) {#v115}

### Features

- **import:** Implement v2 batch processing architecture for high-throughput CSV imports ([See Details](/docs/import-export-patterns#v2-batch-processing)) ([PR #366](https://github.com/mbc-net/mbc-cqrs-serverless/pull/366))
  - Replace per-row `import_tmp` writes with direct in-Lambda command publishing, eliminating Hot Partition bottlenecks
  - Distributed Map now configured with `MaxItemsPerBatch: 100` and `MaxConcurrency: 50` for significantly higher throughput
  - New `finalize_parent_job` state aggregates batch summaries and writes final job status in a single DynamoDB `UpdateItem` call
  - Remove per-row atomic counter updates from `CommandFinishedHandler`, eliminating DynamoDB throttling at scale
  - Add `ImportPublishMode` enum (`SYNC` / `ASYNC`) to `ImportEntityProfile` for per-entity publish mode configuration
  - Add empty `processingResults` guard: job is marked `FAILED` if no batch results are received

### Breaking Changes

- **import:** CSV import no longer provides real-time row-level progress tracking ([See Details](/docs/import-export-patterns#v2-batch-processing-breaking-changes))
  - `processedRows`, `succeededRows`, `failedRows` counters are now aggregated once when Step Functions execution completes
  - Individual CSV rows are no longer written to the `import_tmp` DynamoDB table
  - The `import-csv` state machine requires a new `finalize_parent_job` state and `resultPath: '$.processingResults'` — CDK and `serverless.yml` must be updated together with this package

### Tests

- Add SYNC/ASYNC routing tests for `ImportQueueEventHandler` (6 test cases covering EQUAL/NOT_EXIST/CHANGED × SYNC/ASYNC + fallback)
- Add empty `processingResults` guard test for `CsvImportSfnEventHandler`
- Add batch aggregation tests (1,000 + 500 rows, COMPLETED and FAILED scenarios)

---

## [1.1.4](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.1.4) (2026-03-27) {#v114}

### Features

- **core:** Restore audit trail and history parity for `publishSync` ([See Details](/docs/command-service#publishsync-audit-trail)) ([PR #363](https://github.com/mbc-net/mbc-cqrs-serverless/pull/363))
  - `publishSync` now writes an immutable event to the Command table with `status: 'publish_sync:STARTED'` and `syncMode: 'SYNC'`
  - History table is now populated by `publishSync`, matching the async Step Functions pipeline
  - Command lifecycle follows `publish_sync:STARTED` → `finish:FINISHED` (or `publish_sync:FAILED` on error)
  - Ported `isNotCommandDirty` early-return optimization from `publishAsync` — returns `null` when no changes detected
  - DynamoDB Stream filter updated to exclude `syncMode=SYNC` records, preventing Step Functions double-execution
  - `DefaultEventFactory` also filters `syncMode=SYNC` records for local development environments

### Tests

- Add comprehensive tests for `publishSync` audit trail and history parity

---

## [1.1.3](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.1.3) (2026-03-24) {#v113}

### Bug Fixes

- **import:** Fix CSV import Distributed Map state result exceeding 256KB limit ([See Details](/docs/import-export-patterns#csv-total-row-counting)) ([PR #348](https://github.com/mbc-net/mbc-cqrs-serverless/pull/348))
  - Set `resultPath: DISCARD` on Distributed Map to prevent child execution results from being aggregated into state data
  - Remove `MapResult` dependency from `CsvImportSfnEventHandler`, use `countCsvRows()` from S3 instead
  - Add error handling for cases where the S3 stream is not readable

### CI/CD

- Switch to npm OIDC trusted publishing, removing dependency on `NPM_TOKEN` secret ([PR #357](https://github.com/mbc-net/mbc-cqrs-serverless/pull/357))
  - Upgrade lerna from v8 to v9 for built-in OIDC support
  - Add `id-token: write` permission to publish job
  - Add lockfile sync step for Node 22+ compatibility

### Tests

- Add comprehensive tests for `CsvImportSfnEventHandler` finalize_parent_job logic
  - Test FAILED status when failedRows > 0
  - Test COMPLETED status when all rows succeed
  - Test no status update when processing is incomplete
  - Test error handling when S3 stream is not readable

---

## [1.1.2](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.1.2) (2026-02-25) {#v112}

### Features

- **master:** Add built-in upsert methods for master settings and data ([See Details](/docs/master#upsert-pattern))
  - `upsertTenantSetting()`, `upsertSetting()`, `upsertBulk()` for MasterSettingService
  - `upsert()`, `upsertSetting()`, `upsertBulk()` for MasterDataService
  - Automatically creates new records, updates changed records, and skips unchanged records
  - Supports recreating soft-deleted records
- **master:** Add unified bulk upsert API (`/api/master-bulk/`) ([See Details](/docs/master#unified-bulk-upsert))
  - Single endpoint that handles both settings and data items
  - Items routed by presence of `settingCode` field
  - Preserves original input order in response
  - Tenant code validation enforced
- **master:** Add `@ArrayMaxSize(100)` validation to all bulk DTOs
- **master:** Add tenant code validation to individual bulk endpoints (`/api/master-setting/bulk`, `/api/master-data/bulk`)

### Bug Fixes

- **core:** Fix `checkVersion` error message using hardcoded value instead of actual `commandVersion` ([PR #331](https://github.com/mbc-net/mbc-cqrs-serverless/pull/331))
- **master:** Fix `seq === 0` being treated as falsy in `createSetting` by changing to null check (`seq == null`)
- **master:** Fix DTO mutation in `createSetting` by cloning attributes before modifying seq

### Tests

- Add comprehensive unit tests for MasterBulkController (8 test cases)
- Add unit tests for MasterDataService upsert and upsertBulk methods
- Add unit tests for MasterSettingService upsertTenantSetting and upsertBulk methods
- Add integration tests for master data and setting upsert scenarios

---

## [1.1.1](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.1.1) (2026-02-07) {#v111}

### Bug Fixes

- **cli:** Add missing `import_tmp.json` DynamoDB table template ([See Details](/docs/dynamodb#system-table-definitions)) ([PR #323](https://github.com/mbc-net/mbc-cqrs-serverless/pull/323))
  - The `import_tmp` table definition was missing from CLI templates, causing `npm run offline:sls` to fail
  - The `serverless.yml` references `LOCAL_DDB_IMPORT_TMP_STREAM` environment variable, which requires the table to be created during migration
  - See [Common Issues](/docs/common-issues#missing-import-tmp-table) for workaround if using older versions

---

## [1.1.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.1.0) (2026-02-03) {#v110}

### Breaking Changes

- **tenant:** Change `TENANT_COMMON` enum value from `'COMMON'` to `'common'` (lowercase)
  - This change affects partition key format: `TENANT#COMMON` → `TENANT#common`
  - **Migration required:** Existing data with `TENANT#COMMON` partition keys needs to be migrated
  - See [Migration Guide](/docs/migration/v1.1.0) for detailed instructions
- **core:** Remove deprecated `CommandService.publish()` method ([See Details](/docs/migration/v1.1.0#breaking-change-3-deprecated-methods-removed))
  - Use `CommandService.publishAsync()` instead
- **core:** Remove deprecated `CommandService.publishPartialUpdate()` method
  - Use `CommandService.publishPartialUpdateAsync()` instead
- **sequence:** Remove deprecated `SequencesService.genNewSequence()` method
  - Use `SequencesService.generateSequenceItem()` instead

### Features

- **core:** Add tenant code normalization for case-insensitive matching ([See Details](/docs/data-migration-patterns#tenant-code-normalization-migration))
  - Tenant codes are now automatically normalized to lowercase
  - `getUserContext()` returns normalized tenant code
  - All DynamoDB operations use normalized tenant codes for consistency
- **core:** Add `normalizeTenantCode()` utility function for explicit normalization
- **core:** Add `isCommonTenant()` utility function for common tenant detection
- **core:** Add EmailTags support for AWS SES email categorization and filtering ([See Details](/docs/notification-module#email-tags))
  - New `emailTags` option in `EmailNotification` interface
  - Tags are passed to SES for email categorization and tracking
- **core:** Add extensible tenant verification in RolesGuard ([See Details](/docs/authentication#tenant-verification))
  - `isHeaderOverride()`: Detect header-based tenant override
  - `canOverrideTenant()`: Check permission for cross-tenant access
  - `getCommonTenantCodes()`: Configurable common tenant list
  - `getCrossTenantRoles()`: Configurable cross-tenant roles (default: 'system_admin')
- **cli:** Add npm registry version check for skill updates
  - Fetch latest version from npm registry instead of local package.json
  - 24-hour cache to reduce network requests
  - Offline fallback to cached version

### Security

- **core:** Restrict tenant code header override to system admin only
  - Previously, users without `custom:tenant` Cognito attribute could specify any tenant via header
  - Now only users with global `system_admin` role can override tenant code via `x-tenant-code` header
  - Regular users must have `custom:tenant` set in Cognito

### Bug Fixes

- **master:** Fix `TENANT_COMMON` constant usage in MasterSettingService and MasterDataService
  - Previously hardcoded `'COMMON'` strings are now using `SettingTypeEnum.TENANT_COMMON`
  - Ensures consistent partition key generation across the framework

### Tests

- **tenant:** Add comprehensive tests for TenantService methods
  - `getTenant()`: Retrieval tests
  - `updateTenant()`: Update and attribute merge tests
  - `deleteTenant()`: Soft delete tests
  - `addTenantGroup()`: Group management tests
  - `customizeSettingGroups()`: Setting customization tests
  - `createTenantGroup()`: Tenant group creation tests
- **tenant:** Add SettingTypeEnum validation tests
  - Verify `TENANT_COMMON = 'common'` (lowercase)
  - Ensure enum completeness and consistency
- **core:** Add tenant code normalization tests (70+ test cases)
- **core:** Add tenant normalization command tests (30+ test cases)
- **core:** Add comprehensive dependency integration tests (3400+ tests)
  - AWS SDK integration tests (DynamoDB, S3, SNS, SQS, Step Functions, SES)
  - NestJS behavior tests (decorators, config, DI, Swagger)
  - Third-party library tests (class-transformer, class-validator, RxJS)

### Documentation

- Add migration guide for v1.1.0 tenant code changes

---

## [1.0.26](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.26) (2026-01-26) {#v1026}

### Features

- **cli:** Add configurable local service ports via environment variables ([See Details](/docs/installation#configuring-local-ports)) ([PR #300](https://github.com/mbc-net/mbc-cqrs-serverless/pull/300))
  - Support for `LOCAL_HTTP_PORT`, `LOCAL_DYNAMODB_PORT`, `LOCAL_RDS_PORT`, and other port variables
  - Allows users to resolve port conflicts with other services
  - Configuration is automatically applied to Docker Compose, Serverless Offline, and trigger scripts

### Security

- Update `diff` package from 4.0.2 to 4.0.4 for security fix ([PR #297](https://github.com/mbc-net/mbc-cqrs-serverless/pull/297), [PR #299](https://github.com/mbc-net/mbc-cqrs-serverless/pull/299))
- Update `lodash` package from 4.17.21 to 4.17.23 for prototype pollution fix ([PR #298](https://github.com/mbc-net/mbc-cqrs-serverless/pull/298))

---

## [1.0.25](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.25) (2026-01-19) {#v1025}

### Features

- **core:** Enhanced inline template email with advanced variable substitution ([See Details](/docs/notification-module#advanced-template-features))
  - Support for nested property access in template variables (e.g., user.profile.name in double-brace placeholders)
  - Support for Unicode/Japanese keys in template variables
  - Whitespace trimming inside placeholders so spaces around the variable name are ignored
  - Improved local development fallback for template compilation

---

## [1.0.24](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.24) (2026-01-17) {#v1024}

### Features

- **mcp-server:** Add Claude Code Skills for guided development assistance ([See Details](/docs/mcp-server#claude-code-skills))
  - `/mbc-generate`: Generate boilerplate code (modules, services, controllers, DTOs, handlers)
  - `/mbc-review`: Review code for best practices and anti-patterns (20 patterns)
  - `/mbc-migrate`: Guide version migrations and breaking changes
  - `/mbc-debug`: Debug and troubleshoot common issues
  - Skills are distributed via npm package and can be installed to `~/.claude/skills/` or `.claude/skills/`
- **cli:** Add `mbc install-skills` command for easy skills installation ([See Details](/docs/cli#install-skills))
  - Install skills to personal directory (`~/.claude/skills/`) or project directory (`.claude/skills/`)
  - Options: `--project`, `--force`, `--list`

### Bug Fixes

- **core:** Fix typo in parameter name `skExpession` to `skExpression`
  - Affected packages: core, directory, master, task, ui-setting
  - This was a breaking change for TypeScript users who referenced the old parameter name

---

## [1.0.23](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.23) (2026-01-16) {#v1023}

### Features

- **core:** Add inline template email support with `sendInlineTemplateEmail()` method ([See Details](/docs/notification-module#inline-template-emails))
  - New `sendInlineTemplateEmail(msg: TemplatedEmailNotification)` method in EmailService
  - Support for inline HTML/text templates with dynamic data substitution
  - Local development fallback with manual template compilation when SES is unavailable
  - New interfaces: `InlineTemplateContent`, `TemplatedEmailNotification`

---

## [1.0.22](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.22) (2026-01-16) {#v1022}

### Features

- **mcp-server:** Add code analysis tools for AI-assisted development ([See Details](/docs/mcp-server#code-analysis-tools))
  - `mbc_check_anti_patterns`: Detect common anti-patterns in code with severity levels
  - `mbc_health_check`: Project health check (dependencies, structure, configuration)
  - `mbc_explain_code`: Analyze and explain code in MBC CQRS context

### Bug Fixes

- **mcp-server:** Improve code analysis tools robustness
  - Renumber anti-patterns sequentially (AP001-AP010)
  - Limit regex match range to prevent false positives
  - Add error handling for file reading and JSON parsing
  - Add 18 unit tests for analyze tools

### Security

- Fix security vulnerabilities in dependencies: qs, express, body-parser

### Dependencies

- Bump qs from 6.13.0 to 6.14.1
- Bump @nestjs/platform-express from 10.4.20 to 10.4.22
- Bump express from 4.21.2 to 4.22.1
- Bump body-parser from 1.20.3 to 1.20.4

---

## [1.0.21](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.21) (2026-01-15) {#v1021}

### Features

- **import:** Add ZIP finalization hooks support to ImportModule
  - New `IZipFinalizationHook` interface for custom post-import processing
  - Register hooks via `zipFinalizationHooks` option in `ImportModule.register()`
  - Hooks receive `ZipFinalizationContext` with results, status, and execution input

---

## [1.0.20](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.20) (2026-01-11) {#v1020}

### Bug Fixes

- **import:** Fix Step Functions CSV handler always setting COMPLETED status regardless of child job failures
  - Fixed `CsvImportSfnEventHandler.finalizeParentJob()` to correctly set status to FAILED when any child job fails
  - Fixed `CsvImportSfnEventHandler` in `csv_loader` state to correctly set status when early finalization occurs with failures
  - Previously, the ternary operator was incorrectly returning COMPLETED for both cases: `failedRows > 0 ? COMPLETED : COMPLETED`
  - Now correctly returns FAILED when failedRows > 0: `failedRows > 0 ? FAILED : COMPLETED`
  - This bug caused Step Functions to report SUCCESS even when child import jobs failed
  - See [CsvImportSfnEventHandler](/docs/import-export-patterns#csvimportsfneventhandler) for details

---

## [1.0.19](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.19) (2026-01-11) {#v1019}

### Bug Fixes

- **import:** Fix master job status not updating to FAILED when child import jobs fail
  - Previously, when a child import job failed with errors like `ConditionalCheckFailedException`, the master job status remained `PROCESSING` indefinitely
  - Fixed `incrementParentJobCounters` to correctly set master job status to `FAILED` when any child job fails (was always setting to `COMPLETED`)
  - Fixed `ImportQueueEventHandler.handleImport` to call `incrementParentJobCounters` on error, ensuring parent counters are updated
  - Removed `throw error` in error handler to prevent Lambda crashes and allow proper status propagation
  - This fix completes the Step Functions error handling started in v1.0.18, ensuring `SendTaskFailure` is properly triggered
  - See [ImportQueueEventHandler Error Handling](/docs/import-export-patterns#import-error-handling) for details

---

## [1.0.18](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.18) (2026-01-10) {#v1018}

### Bug Fixes

- **import:** Add `SendTaskFailure` support to `ImportStatusHandler` for proper Step Functions error handling
  - Previously, when an import job failed, the Step Function would wait indefinitely because only `SendTaskSuccess` was implemented
  - Now the handler properly sends `SendTaskFailure` when a job fails, allowing Step Functions to handle errors correctly
  - Added `sendTaskFailure()` method to send `SendTaskFailureCommand`
  - Handler now processes both `COMPLETED` and `FAILED` statuses for CSV import jobs
  - See [ImportStatusHandler API](/docs/import-export-patterns#importstatushandler-api) for details

---

## [1.0.17](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.17) (2026-01-08) {#v1017}

### Bug Fixes

- **master:** Fix `masterTypeCode` comparison in `MasterDataService.search()` - Changed from partial match (`contains`) to exact match for `settingCode` search parameter ([See Details](/docs/master#search-parameters))
- **cli:** Stabilize AbstractRunner tests by removing setTimeout to fix flaky CI failures

### Security

- Fix security vulnerabilities in dependencies: jws (HMAC signature verification issue), nodemailer (DoS vulnerability)

### Dependencies

- Bump validator from 13.15.20 to 13.15.26
- Bump @modelcontextprotocol/sdk from 1.25.1 to 1.25.2

### Documentation

- Update README files for all packages with comprehensive API references and usage examples
- Fix `createTenantGroup` parameter name in tenant package README
- Update Japanese guide links to official documentation

---

## [1.0.16](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.16) (2025-12-31) {#v1016}

### Bug Fixes

- **cli:** Add cleanup for test-generated files and update .gitignore
- **master, directory, task, cli:** Improve error messages for better clarity

### Features

- Include __s3Key in attributes for import creation
- Zip mode provide table name
- Add optional s3Key to CreateImportDto

---

## [1.0.15](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.15) (2025-12-31) {#v1015}

### Bug Fixes

- **ui-setting:** Improve error messages for better clarity
- **mcp-server:** Use MBC_PROJECT_PATH for ERROR_CATALOG.md lookup

---

## [1.0.14](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.14) (2025-12-29) {#v1014}

### Features

- **mcp-server:** Add MCP server package for AI tool integration

### Documentation

- Add comprehensive error message catalog
- Add JSDoc comments to core interfaces
- Add operational documentation (FAQ, troubleshooting, security)
- Add AI-friendly documentation files

---

## [1.0.13](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.13) (2025-12-26) {#v1013}

### Features

- Enhance CreateZipImportDto and ZipImportQueueEventHandler

---

## [1.0.12](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.12) (2025-12-23) {#v1012}

### Bug Fixes

- Merge tenant attributes in TenantService

---

## [1.0.11](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.11) (2025-12-22) {#v1011}

### Bug Fixes

- Handle unknown source IP in SequencesService

---

## [1.0.10](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.10) (2025-11-28) {#v1010}

### Bug Fixes

- Fix createTenantGroup method in TenantService

---

## [1.0.9](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.9) (2025-11-26) {#v109}

### Bug Fixes

- Remove callback parameter from Lambda handler for Node.js 24 compatibility

---

## [1.0.8](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.8) (2025-11-17) {#v108}

### Security

- Bump jws dependency for security fix

---

## [1.0.7](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.7) (2025-11-07) {#v107}

### Security

- Bump validator dependency in examples
- Bump js-yaml dependency for security fix

---

## [1.0.6](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.6) (2025-11-05) {#v106}

### Features

- **master:** Add tenantCode support to MasterDataCreateDto and update service logic

---

## [1.0.5](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.5) (2025-11-04) {#v105}

### Features

- **master:** Enhance master settings with tenantCode support in DTOs and service logic

---

## [1.0.4](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.4) (2025-10-29) {#v104}

### Features

- **core:** Add configurable request body size limit to bootstrap and environment validation
- **master:** Add bulk creation endpoints for master data and settings

### Dependencies

- Bump validator from 13.11.0/13.12.0 to 13.15.20
- Bump multer from 1.4.4-lts.1 to 2.0.2 and @nestjs/platform-express from 10.4.4 to 10.4.20
- Bump axios from 1.7.7 to 1.13.1 in CLI templates

---

## [1.0.3](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.3) (2025-10-23) {#v103}

### Features

- **master:** Add bulk creation endpoints for master data and settings, enabling batch operations for improved efficiency

---

## [1.0.2](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.2) (2025-10-16) {#v102}

### Features

- **survey:** Add survey template API for managing survey templates

### Dependencies

- Bump @nestjs/common from 10.3.0 to 10.4.16 in /examples/master
- Bump multer from 1.4.4-lts.1 to 2.0.2 and @nestjs/platform-express from 10.4.15 to 10.4.20 in /examples/seq
- Bump @nestjs/cli from 10.4.5 to 11.0.10 and inquirer from 8.2.6 to 8.2.7

---

## [1.0.1](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.1) (2025-09-19) {#v101}

### Features

- **import:** Add zip mode support for import module, enabling compressed file imports

---

## [1.0.0](https://github.com/mbc-net/mbc-cqrs-serverless/releases/tag/v1.0.0) (2025-09-18) {#v100}

### Highlights

- First stable production release
- Based on beta version 0.1.74

---

## Beta Releases (0.1.x) {#beta-releases}

## [0.1.75-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.74-beta.0...v0.1.75-beta.0)

### Bug Fixes

- **import:** Add `SendTaskFailure` support to `ImportStatusHandler` for proper Step Functions error handling
  - Previously, when an import job failed, the Step Function would wait indefinitely because only `SendTaskSuccess` was implemented
  - Now the handler properly sends `SendTaskFailure` when a job fails, allowing Step Functions to handle errors correctly
  - Added `sendTaskFailure()` method to send `SendTaskFailureCommand`
  - Handler now processes both `COMPLETED` and `FAILED` statuses for CSV import jobs
  - See [ImportStatusHandler API](/docs/import-export-patterns#importstatushandler-api) for details

---

## [0.1.74-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.73-beta.0...v0.1.74-beta.0) (2025-08-25)

### Features

- Import module implementation
- Infrastructure updates for import module
- Local infrastructure updates for import module

---

## [0.1.73-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.72-beta.0...v0.1.73-beta.0) (2025-07-31)

### Bug Fixes

- **master:** Fixed package installation issue

---

## [0.1.72-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.71-beta.0...v0.1.72-beta.0) (2025-07-24)

### Features

- Added case-insensitive search for master data and settings

---

## [0.1.71-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.70-beta.0...v0.1.71-beta.0) (2025-07-18)

### Bug Fixes

- Fixed core package test failures blocking CI
- Fixed GitHub workflow issues
- Handle Step Function name length limit
- StepFunctionService execution name length validation

### Features

- CLI package comprehensive test enhancement
- Core package service unit test enhancement
- Implemented comprehensive unit tests for controllers
- Master package service unit test enhancement
- Sequence service test enhancement
- Task service unit test enhancement
- Implemented missing service unit tests
- Implemented unit tests for high-priority packages

---

## [0.1.70-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.69-beta.0...v0.1.70-beta.0) (2025-07-14)

### Bug Fixes

- **master:** Fixed master-setting unit test
- Updated package version

### Features

- **master:** Added copy to tenant functionality

---

## [0.1.69-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.68-beta.0...v0.1.69-beta.0) (2025-07-07)

### Bug Fixes

- **master:** Updated unit test

### Features

- **master:** Added Prisma option

---

## [0.1.68-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.67-beta.0...v0.1.68-beta.0) (2025-07-01)

### Bug Fixes

- Fixed build lib CI
- Updated import template master data module

### Features

- Added template master API

---

## [0.1.67-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.66-beta.0...v0.1.67-beta.0) (2025-06-10)

### Features

- Enhanced EmailService to support attachments

---

## [0.1.65-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.64-beta.0...v0.1.65-beta.0) (2025-05-19)

### Bug Fixes

- Fixed empty AppSync URL issue
- Fixed test AppSync URL

### Features

- Added second AppSync support

---

## [0.1.58-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.57-beta.0...v0.1.58-beta.0) (2025-04-24)

### Bug Fixes

- Fixed get format sequence from master data item

---

## [0.1.55-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.54-beta.0...v0.1.55-beta.0) (2025-02-14)

### Features

- Updated template to use Node 20 runtime

---

## [0.1.53-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.52-beta.0...v0.1.53-beta.0) (2025-02-12)

### Features

- Added queue and Step Function for task processing
- Task processing by Step Function

---

## [0.1.51-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.50-beta.0...v0.1.51-beta.0) (2025-01-17)

### Bug Fixes

- Corrected description text

### Features

- Added logger
- Added schematic description
- Added schematic for generating controllers
- Added schematic for generating dto, service, entity
- Added schematic for generating module

---

## [0.1.50-beta.0](https://github.com/mbc-net/mbc-cqrs-serverless/compare/v0.1.49-beta.0...v0.1.50-beta.0) (2025-01-14)

### Bug Fixes

- Fixed serialize helper entity field processing

### Features

- Added serialize helper functions for internal/external structure conversion

---


## Related Documentation

- [Migration Guide v1.8.0](/docs/migration/v1.8.0) - Upgrade guide for v1.8.0 (master key rules, access control and copy)
- [Migration Guide v1.7.0](/docs/migration/v1.7.0) - Upgrade guide for v1.7.0 (command admission conditions)
- [Migration Guide v1.6.0](/docs/migration/v1.6.0) - Upgrade guide for v1.6.0 (Node.js 22)
- [Migration Guide v1.3.0](/docs/migration/v1.3.0) - Upgrade guide for v1.3.0 (nodemailer v8)
- [Migration Guide v1.2.0](/docs/migration/v1.2.0) - Upgrade guide for v1.2.0 (publishSync null return value)
- [Migration Guide v1.1.0](/docs/migration/v1.1.0) - Upgrade guide for v1.1.0 (TENANT_COMMON, tenant code normalization)
- [Version Conflict Guide](/docs/version-conflict-guide) - Handling version conflicts in upgrades
- [Web Changelog](/docs/web-changelog) - Release notes for master-web and survey-web frontend packages

## Related Links

- [GitHub Releases](https://github.com/mbc-net/mbc-cqrs-serverless/releases)
- [npm Package](https://www.npmjs.com/package/@mbc-cqrs-serverless/core)
