---
description: {{Learn how to use CommandModule and CommandService for publishing and managing commands.}}
---

# {{CommandService}}

## {{Overview}} {#overview}

{{The `CommandService` is a core component of the framework that facilitates the management and synchronization of commands. It primarily provides methods for publishing both full commands and partial commands, allowing for their processing either synchronously or asynchronously, thereby enhancing the overall efficiency and flexibility of command handling within the system.}}

## {{CommandModule Configuration}} {#commandmodule-configuration}

![{{CommandModule structure}}](./images/CommandModule.png)

{{The `CommandModule` is a dynamic module used to register data sync handlers and provide services associated with a table name. When importing this module, you must provide a specific option for use.}}

### {{Register Options}}

| {{Property}}                  | {{Description}}                                                      |
| ----------------------------- | -------------------------------------------------------------------- |
| `tableName: string`           | {{Provide table name}}                                               |
| `skipError?: boolean`         | {{Reserved for future use. Not yet implemented.}}                    |
| `dataSyncHandlers?: Type<IDataSyncHandler>[]` | {{Register data sync handlers}}                         |
| `disableDefaultHandler?: boolean` | {{If set to `true`, disables the default DynamoDB data sync handler}}|

### {{Registration Example}}

```typescript
import { CommandModule } from '@mbc-cqrs-serverless/core';
import { Module } from '@nestjs/common';

@Module({
  imports: [
    CommandModule.register({
      tableName: 'cat',
      dataSyncHandlers: [CatDataSyncRdsHandler],
    }),
  ],
})
export class CatModule {}
```

{{Here, the `CommandModule` registers with the `cat` table name and provides the `CatDataSyncRdsHandler` to the data sync handlers.}}

## {{Using CommandService}} {#using-commandservice}

{{In the example for the method below, assume you import the `CommandModule` into your module as follows:}}

```ts
import { CommandModule } from "@mbc-cqrs-serverless/core";
import { Module } from "@nestjs/common";

import { CatDataSyncRdsHandler } from "./handler/cat-rds.handler";
import { CatController } from "./cat.controller";
import { CatService } from "./cat.service";

@Module({
  imports: [
    CommandModule.register({
      tableName: "cat",
      dataSyncHandlers: [CatDataSyncRdsHandler],
    }),
  ],
  controllers: [CatController],
  providers: [CatService],
})
export class CatModule {}
```

{{Then, the `CommandService` and `DataService` will be ready for injection into other services for your use.}}

:::tip {{For Implementation Patterns}}
{{For complete CRUD implementation patterns using CommandService, see [Service Patterns](/docs/service-patterns).}}
:::

## {{Methods}} {#methods}

### {{*async* `publishAsync(input: CommandInputModel, options: ICommandOptions): Promise<CommandModel | null>`}} {#publishasync}

{{Utilize this method to publish a full command, as it will insert the command data into the **command** table.}}

{{The method provides immediate feedback by returning the command data right away, allowing you to proceed without waiting for the command to be processed. Subsequently, the command is handled asynchronously in the background, ensuring that your application remains responsive while the processing occurs.}}

{{**Return Value:** Returns `Promise<CommandModel | null>` — the CommandModel on success, or `null` when the command is not dirty (no changes detected compared to the existing command).}}

{{For example, you can publish a new cat command as below:}}

```ts
import { basename } from 'path';
import {
  generateId,
  getCommandSource,
  VERSION_FIRST,
} from "@mbc-cqrs-serverless/core";

// class CatCommandDto extends CommandDto {}

const catCommand = new CatCommandDto({
  pk: catPk,
  sk: catSk,
  tenantCode,
  id: generateId(catPk, catSk),
  code,
  type: "CAT",
  name: attributes.name,
  version: VERSION_FIRST,
  attributes,
});

const commandSource = getCommandSource(
  basename(__dirname),
  this.constructor.name,
  "createCatCommand"
);

const item = await this.commandService.publishAsync(catCommand, {
  source: commandSource,
  invokeContext,
});
```

### {{*async* `publishPartialUpdateAsync( input: CommandPartialInputModel, options: ICommandOptions): Promise<CommandModel | null>`}} {#publishpartialupdateasync}

{{This method allows you to create new command data based on the previous command with the same `pk` and `sk` (primary key) values.}}

{{Like `publishAsync`, this method immediately returns the updated command data without waiting for the command to be processed.}}

{{**Return Value:** Returns `Promise<CommandModel | null>` — the CommandModel on success, or `null` when the command is not dirty (no changes detected compared to the existing partial command).}}

{{For example, you want to update cat's name:}}

```ts
import { basename } from 'path';
import { generateId, getCommandSource } from "@mbc-cqrs-serverless/core";

// ...

const catCommand: CommandPartialInputModel = {
  pk: catPk,
  sk: catSk,
  version: storedItem.version,
  name: attributes.name,
};

const commandSource = getCommandSource(
  basename(__dirname),
  this.constructor.name,
  "updateCatCommand"
);

const item = await this.commandService.publishPartialUpdateAsync(catCommand, {
  invokeContext,
});
```

### {{*async* `publishSync( input: CommandInputModel, options: ICommandOptions): Promise<CommandModel | null>`}} {#publishsync-audit-trail}

{{This method serves as a synchronous counterpart to the `publishAsync` method, meaning that it will halt the execution of the code until the command has been fully processed. This ensures that you receive the result of the command before proceeding with any further operations in your code.}}

:::danger {{Breaking Change (v1.2.0)}}
{{Since [v1.2.0](/docs/changelog#v120), `publishSync()` and `publishPartialUpdateSync()` return `null` when the command is not dirty (no-op). Always null-check the result before accessing properties:}}

```ts
const result = await this.commandService.publishSync(command, { invokeContext });
if (!result) return; // {{no-op: command was not dirty, nothing was written}}
console.log(result.pk); // {{safe after null check}}
```
:::

:::info {{Version Note (v1.1.4+)}}
{{Since [v1.1.4](/docs/changelog#v114), `publishSync` writes a full audit trail matching the async pipeline:}}
- {{An immutable event is written to the Command table with `syncMode: 'SYNC'` marker}}
- {{The History table is populated, providing complete Event Sourcing parity}}
- {{Command lifecycle: `publish_sync:STARTED` → `finish:FINISHED` (or `publish_sync:FAILED` on error)}}
- {{Returns `null` when the command is not dirty (no-op), matching `publishAsync` behavior}}
- {{DynamoDB Stream filter excludes `syncMode=SYNC` records to prevent Step Functions double-execution}}

{{Prior to v1.1.4, `publishSync` bypassed the Command table to avoid triggering Step Functions, resulting in a missing audit trail and no History table entries.}}
:::

:::warning {{Known Issue (Fixed in v1.3.2)}}
{{In versions prior to v1.3.2, `publishSync` had two bugs: the versioned `sk` was not assigned to `command.sk` before handler dispatch (causing `IDataSyncHandler.up()` to receive the wrong sort key), and errors from `updateStatus` were silently masked.}}

{{See also: [Changelog v1.3.2](/docs/changelog#v132)}}
:::

{{Returns `null` if no changes are detected (dirty check optimization).}}

{{For example:}}

```ts
import {
  generateId,
  getCommandSource,
  VERSION_FIRST,
} from "@mbc-cqrs-serverless/core";

// class CatCommandDto extends CommandDto {}

const catCommand = new CatCommandDto({
  pk: catPk,
  sk: catSk,
  tenantCode,
  id: generateId(catPk, catSk),
  code,
  type: "CAT",
  name: attributes.name,
  version: VERSION_FIRST,
  attributes,
});

const commandSource = getCommandSource(
  basename(__dirname),
  this.constructor.name,
  "createCatCommandSync"
);

const item = await this.commandService.publishSync(catCommand, {
  source: commandSource,
  invokeContext,
});
```

### {{*async* `publishPartialUpdateSync( input: CommandPartialInputModel, options: ICommandOptions): Promise<CommandModel | null>`}}

{{This method is a synchronous version of the `publishPartialUpdateAsync` method. It will block the execution of the code until the command is processed.}}

:::danger {{Breaking Change (v1.2.0)}}
{{Since [v1.2.0](/docs/changelog#v120), this method returns `null` when the command is not dirty (no-op). Always null-check the result. See [publishSync null return](/docs/command-service#publishsync-audit-trail) for details.}}
:::

:::warning {{Version Matching}}
{{This method requires the `version` field in the input to match the current version of the existing item. If the item is not found or the version does not match, a `BadRequestException` is thrown with the message "Invalid input: item not found or version mismatch" (prior to v1.0.25, the message was "The input is not a valid, item not found or version not match").}}
:::

{{For example, you want to update cat's name:}}

```ts
import { basename } from 'path';
import { generateId, getCommandSource } from "@mbc-cqrs-serverless/core";

// ...

const catCommand: CommandPartialInputModel = {
  pk: catPk,
  sk: catSk,
  version: storedItem.version,
  name: attributes.name,
};

const commandSource = getCommandSource(
  basename(__dirname),
  this.constructor.name,
  "updateCatCommandSync"
);

const item = await this.commandService.publishPartialUpdateSync(catCommand, {
  source: commandSource,
  invokeContext,
});
```

### {{*async* `publish(input: CommandInputModel, options: ICommandOptions): Promise<CommandModel | null>` <span class="badge badge--danger">removed</span>}}

:::danger {{Removed in v1.1.0}}

{{This method was removed in [v1.1.0](/docs/changelog#v110). Use [`publishAsync` method](#publishasync) instead.}}

:::

{{For example, you can publish a new cat command as below:}}

```ts
import { basename } from 'path';
import {
  generateId,
  getCommandSource,
  VERSION_FIRST,
} from "@mbc-cqrs-serverless/core";

// class CatCommandDto extends CommandDto {}

const catCommand = new CatCommandDto({
  pk: catPk,
  sk: catSk,
  tenantCode,
  id: generateId(catPk, catSk),
  code,
  type: "CAT",
  name: attributes.name,
  version: VERSION_FIRST,
  attributes,
});

const commandSource = getCommandSource(
  basename(__dirname),
  this.constructor.name,
  "createCatCommand"
);

const item = await this.commandService.publish(catCommand, {
  source: commandSource,
  invokeContext,
});
```

{{The method returns the command data.}}

### {{*async* `publishPartialUpdate( input: CommandPartialInputModel, options: ICommandOptions): Promise<CommandModel | null>` <span class="badge badge--danger">removed</span>}}

:::danger {{Removed in v1.1.0}}

{{This method was removed in [v1.1.0](/docs/changelog#v110). Use [`publishPartialUpdateAsync` method](#publishpartialupdateasync) instead.}}

:::

{{This method allows you to create new command data based on the previous command.}}

{{For example, you want to update cat's name:}}

```ts
import { basename } from 'path';
import { generateId, getCommandSource } from "@mbc-cqrs-serverless/core";

// ...

const catCommand: CommandPartialInputModel = {
  pk: catPk,
  sk: catSk,
  version: storedItem.version,
  name: attributes.name,
};

const commandSource = getCommandSource(
  basename(__dirname),
  this.constructor.name,
  "updateCatCommand"
);

const item = await this.commandService.publishPartialUpdate(catCommand, {
  source: commandSource,
  invokeContext,
});
```

{{The method returns the updated command data.}}

### {{*async* `reSyncData(): Promise<void>`}}

{{If you want to reapply the data sync handler, this method is designed for you to use. You only need to call the function as follows:}}

```ts
await this.commandService.reSyncData();
```

### {{*async* `getItem(key: DetailKey, options?: { consistentRead?: boolean }): Promise<CommandModel | null>`}}

{{Retrieves a command item by its primary key. If the sort key does not include the version separator (`@`, e.g. `CAT#cat001@2`), it automatically calls `getLatestItem` to get the latest version. Returns `null` when no matching item is found.}}

```ts
import { DetailKey } from "@mbc-cqrs-serverless/core";

// {{Get a specific version of a command}}
const command = await this.commandService.getItem({
  pk: "CAT#tenant1",
  sk: "CAT#cat001@2", // {{Includes version number}}
});

// {{If no version in sk, automatically gets latest version}}
const latestCommand = await this.commandService.getItem({
  pk: "CAT#tenant1",
  sk: "CAT#cat001",
});

// {{Strongly consistent read of the latest version}}
const freshCommand = await this.commandService.getItem(
  { pk: "CAT#tenant1", sk: "CAT#cat001" },
  { consistentRead: true },
);
```

#### {{Read consistency}} {#read-consistency}

{{Both `getItem` and `getLatestItem` accept `options?: { consistentRead?: boolean }`. Set `consistentRead: true` for strongly consistent reads. With a versionless sort key, the option applies to the initial data-table read and to every command-table read used to find the latest version. Omitting the option retains eventually consistent reads.}}

:::warning
{{Before [version 1.8.3](/docs/changelog#v183), `getItem` dropped `consistentRead` when the sort key had no version suffix, so the latest-version lookup used eventually consistent reads. Upgrade to 1.8.3 or later if you re-read a command right after writing it. Strongly consistent reads consume twice the read capacity (RCU) of eventually consistent reads.}}
:::

### {{*async* `getLatestItem(key: DetailKey, options?: { consistentRead?: boolean }): Promise<CommandModel | null>`}}

{{Retrieves the latest version of a command item by its primary key. This method uses a lookup algorithm that starts from the data table's version and searches up/down to find the most recent command version. Returns `null` when no matching item is found.}}

```ts
import { DetailKey } from "@mbc-cqrs-serverless/core";

const latestCommand = await this.commandService.getLatestItem({
  pk: "CAT#tenant1",
  sk: "CAT#cat001", // {{Sort key without version}}
});

if (latestCommand) {
  console.log(`Latest version: ${latestCommand.version}`);
}
```

{{Pass `{ consistentRead: true }` as the second argument to use strongly consistent reads for every lookup. See [Read consistency](#read-consistency).}}

### {{*async* `getNextCommand(currentKey: DetailKey): Promise<CommandModel | undefined>`}}

{{Retrieves the next version of a command based on the current command's key. Returns `undefined` if the next version does not exist. This is useful for processing command chains or implementing retry logic.}}

```ts
import { DetailKey } from "@mbc-cqrs-serverless/core";

const currentKey: DetailKey = {
  pk: "CAT#tenant1",
  sk: "CAT#cat001@2",
};

const nextCommand = await this.commandService.getNextCommand(currentKey);
// {{Returns command with sk: "CAT#cat001@3" if it exists, otherwise undefined}}
if (nextCommand) {
  // {{Process the next command}}
}
```

### {{*async* `updateStatus(key: DetailKey, status: string, notifyId?: string): Promise<void>`}}

{{Updates the status of a command and sends an SNS notification. This is commonly used to update task or process statuses and notify subscribers of the change.}}

```ts
import { DetailKey } from "@mbc-cqrs-serverless/core";

const key: DetailKey = {
  pk: "CAT#tenant1",
  sk: "CAT#cat001@1",
};

// {{Update status and send SNS notification}}
await this.commandService.updateStatus(key, "COMPLETED");

// {{With custom notification ID}}
await this.commandService.updateStatus(key, "FAILED", "custom-notify-id");
```

{{The SNS notification payload includes:}}
- `action`: `"command-status"`
- `pk`, `sk`: {{The command key}}
- `table`: {{The command table name}}
- `id`: {{Notification ID (custom or auto-generated)}}
- `tenantCode`: {{Extracted from pk}}
- `content`: {{Object containing `status` and `source`}}

### {{*async* `duplicate(key: DetailKey, options: ICommandOptions): Promise<CommandModel>`}}

{{Creates a duplicate of an existing command with an incremented version number. The duplicated command will have `source` set to `"duplicated"` and updated metadata (timestamp, user, IP).}}

```ts
import { DetailKey, getCommandSource } from "@mbc-cqrs-serverless/core";
import { basename } from "path";

const key: DetailKey = {
  pk: "CAT#tenant1",
  sk: "CAT#cat001@1",
};

const commandSource = getCommandSource(
  basename(__dirname),
  this.constructor.name,
  "duplicateCatCommand"
);

const duplicatedCommand = await this.commandService.duplicate(key, {
  source: commandSource,
  invokeContext,
});

// {{The duplicated command has:}}
// {{- version incremented by 1}}
// {{- source set to "duplicated"}}
// {{- updated timestamps and user info}}
```

### {{*async* `updateTaskToken(key: DetailKey, token: string): Promise<CommandModel>`}} {#updatetasktoken}

{{Stores an AWS Step Functions task token on a command item. This is used when integrating with Step Functions to enable callback patterns.}}

```ts
import { DetailKey } from "@mbc-cqrs-serverless/core";

const key: DetailKey = {
  pk: "CAT#tenant1",
  sk: "CAT#cat001@1",
};

// {{Store the Step Functions task token}}
await this.commandService.updateTaskToken(key, event.taskToken);

// {{Later, use the token to send task success/failure}}
// {{via SendTaskSuccessCommand or SendTaskFailureCommand}}
```

### {{*async* `updateTtl(key: DetailKey): Promise<any | null>`}}

{{Updates the TTL (Time To Live) of the previous version of a command. This is typically used internally to manage command history retention. Returns `null` if the version is too low or the previous command doesn't exist.}}

```ts
import { DetailKey } from "@mbc-cqrs-serverless/core";

const key: DetailKey = {
  pk: "CAT#tenant1",
  sk: "CAT#cat001@3", // {{Version 3}}
};

// {{Updates TTL of version 2 (previous version)}}
const result = await this.commandService.updateTtl(key);
```

:::note
{{This method is primarily used internally by the framework for command history management. Direct usage is rarely needed in application code.}}
:::

### {{`dataSyncHandlers` (getter): IDataSyncHandler[]}}

{{Returns the array of registered data sync handlers for this CommandService instance. This is useful when you need to inspect or iterate over the handlers programmatically.}}

```ts
// {{Get all registered data sync handlers}}
const handlers = this.commandService.dataSyncHandlers;

handlers.forEach((handler) => {
  console.log(`Handler: ${handler.constructor.name}, Type: ${handler.type}`);
});
```

### {{`getDataSyncHandler(name: string): IDataSyncHandler | undefined`}}

{{Retrieves a specific data sync handler by its class name. Returns `undefined` if no handler with the specified name is found.}}

```ts
// {{Get a specific handler by name}}
const rdsHandler = this.commandService.getDataSyncHandler('CatDataSyncRdsHandler');

if (rdsHandler) {
  // {{Use the handler directly}}
  await rdsHandler.up(commandModel);
}
```

### {{`isNotCommandDirty(item: CommandModel, input: CommandInputModel): boolean`}}

{{Compares an existing command item with a new input to determine if there are any actual changes. Returns `true` if the command is NOT dirty (no changes), returns `false` if there ARE changes.}}

{{This method is used internally by publish methods to skip unnecessary writes when no changes are detected. You can also use it directly to check if an update would result in any changes before calling publish.}}

```ts
// {{Check if an update would result in changes}}
const existingCommand = await this.commandService.getItem({ pk, sk });

if (existingCommand && this.commandService.isNotCommandDirty(existingCommand, newInput)) {
  // {{No changes detected, skip the update}}
  console.log('Command has no changes, skipping update');
  return existingCommand;
}

// {{Proceed with the update}}
const result = await this.commandService.publishAsync(newInput, options);
```

### {{`tableName` (getter/setter): string}}

{{Gets or sets the DynamoDB table name for this CommandService instance. The table name is configured when registering the `CommandModule`, but can be changed at runtime if needed.}}

```ts
// {{Get the current table name}}
const currentTable = this.commandService.tableName;
console.log(`Operating on table: ${currentTable}`);

// {{Set a different table name}}
this.commandService.tableName = 'another-table';
```

:::note
{{Changing the table name at runtime is an advanced use case. In most applications, you should configure the table name through `CommandModule.register()` and not change it afterwards.}}
:::

---

## {{Command Admission Conditions}} {#command-admission}

:::info {{Version Note}}
{{The `getCommandAdmissionConditions` hook and the command admission exceptions were added in [version 1.7.0](/docs/changelog#v170).}}
:::

{{Some operations must stop accepting certain commands for a while, for example freezing configuration updates during a maintenance window while other commands continue. Checking a maintenance gate before publishing leaves a race: the gate can close (and even reopen) after the check but before the command is written. Command version checks cannot detect this either, because the gate is a separate item.}}

{{The admission hook closes this gap. A `CommandService` subclass returns DynamoDB `ConditionCheck` entries, and the framework writes them in the same `TransactWriteItems` request as the initial command. Either the command is written and every check passes, or nothing is written.}}

### {{The Hook}} {#command-admission-hook}

```ts
protected async getCommandAdmissionConditions(
  command: Readonly<CommandModel>,
  options: ICommandOptions,
): Promise<ConditionCheck[]> // {{ConditionCheck from @aws-sdk/client-dynamodb}}
```

- {{The default implementation returns an empty array. With no checks, the command is written with the ordinary conditional `PutItem`, exactly as before.}}
- {{With checks, `DynamoDbService.putItemWithConditions` sends one `TransactWriteItems` request containing the command `Put` (which keeps its `attribute_not_exists(pk) AND attribute_not_exists(sk)` condition) followed by the checks. Serialization, S3 offload of large attributes, TTL, history and sessions behave as with an ordinary write.}}
- {{The hook runs for `publishSync`, `publishAsync`, `publishPartialUpdateSync`, `publishPartialUpdateAsync` and `duplicate`, after input and version validation and immediately before the initial command is written. It receives the command with its versioned sort key (for example `CONFIG#main@13`). An update that changes nothing returns without calling the hook.}}
- {{Status updates, TTL updates, task token updates, data sync handlers and commands that were already accepted do not call the hook. Closing a gate does not reject work that was already accepted.}}
- {{Checks use DynamoDB AttributeValue maps. At most 99 checks are allowed, all tables must be in the same account and Region, and a check must not target the command item itself.}}

### {{Example: Freeze Configuration Updates}} {#command-admission-example}

{{The following subclass protects configuration commands (`CONFIG#` sort keys) with a tenant gate. `AdmissionContext` is an application-owned provider that captured the gate generation **before** the request read and built its update. The hook only turns that captured witness into a check; it must not read the gate again.}}

```ts
import { ConditionCheck } from '@aws-sdk/client-dynamodb';
import { CommandModel, CommandService } from '@mbc-cqrs-serverless/core';
import { Inject, Injectable } from '@nestjs/common';

import { AdmissionContext } from './admission-context';

@Injectable()
export class ConfigurationCommandService extends CommandService {
  @Inject(AdmissionContext)
  private readonly admission: AdmissionContext;

  protected async getCommandAdmissionConditions(
    command: Readonly<CommandModel>,
  ): Promise<ConditionCheck[]> {
    // {{Decide from the server-owned key, never from a client-supplied flag}}
    if (!command.sk.startsWith('CONFIG#')) return [];

    // {{Witness captured before the update was read and built}}
    const witness = this.admission.witness;
    if (!witness) throw new Error('Missing admission witness');

    return [
      {
        TableName: this.admission.gateTableName,
        Key: {
          pk: { S: `TENANT#${witness.tenant}` },
          sk: { S: 'CONFIGURATION_ADMISSION' },
        },
        ConditionExpression: '#active = :active AND #generation = :generation',
        ExpressionAttributeNames: {
          '#active': 'active',
          '#generation': 'generation',
        },
        ExpressionAttributeValues: {
          ':active': { BOOL: true },
          ':generation': { N: String(witness.generation) },
        },
      },
    ];
  }
}
```

{{Closing and reopening the gate must each increment `generation`. A request that captured generation 7 is then rejected even if the gate has been closed and reopened since.}}

{{Register the subclass in the **same** dynamic module that `CommandModule.register()` returns, so that the module's event handler and `Repository` resolve the subclass too. Providing it only in an importing module would leave the original `CommandService` inside `CommandModule`.}}

```ts
import { CommandModule, CommandService } from '@mbc-cqrs-serverless/core';
import { DynamicModule } from '@nestjs/common';

import { AdmissionContext } from './admission-context';
import { ConfigurationCommandService } from './configuration-command.service';

export function configurationCommandModule(tableName: string): DynamicModule {
  const registered = CommandModule.register({ tableName });
  return {
    ...registered,
    providers: [
      ...(registered.providers ?? []),
      AdmissionContext,
      // {{Replace CommandService inside the registered CommandModule}}
      { provide: CommandService, useClass: ConfigurationCommandService },
    ],
    exports: [...(registered.exports ?? []), AdmissionContext],
  };
}
```

{{For a complete, tested implementation (witness capture with `AsyncLocalStorage`, tenant checks, a data migration behind the gate and DynamoDB Local tests), see the framework's [command admission guide](https://github.com/mbc-net/mbc-cqrs-serverless/blob/v1.7.0/docs/development/command-admission.md) and the [runnable example](https://github.com/mbc-net/mbc-cqrs-serverless/tree/v1.7.0/examples/command-admission).}}

### {{Rejections and HTTP Responses}} {#command-admission-errors}

{{When the transaction is cancelled, the framework classifies it by its cancellation reasons. The first matching row applies:}}

| {{Cancellation reasons}} | {{Exception}} | HTTP | {{What the caller should do}} |
|---|---|---|---|
| {{A check has `ConditionalCheckFailed`}} | `CommandAdmissionRejectedException` | 409 | {{Stop. A new attempt must capture the witness again, reread and rebuild the update}} |
| {{The command `Put` has `ConditionalCheckFailed`}} | `ConditionalCheckFailedException` | 409 | {{Handle as an ordinary version conflict: reread and rebuild}} |
| {{Any entry has `TransactionConflict`}} | `CommandAdmissionContentionException` | 503 | {{Retry later, still capturing the witness again and rebuilding}} |
| {{Anything else, or no reasons}} | {{Original `TransactionCanceledException`}} | 500 | {{Treat as a server error}} |

{{The framework does not retry. None of these outcomes means that the command was accepted. Both new exceptions keep the AWS error as `cause`, so an application can catch them and return a different response, such as 503 during a planned maintenance window. See the [Error Catalog](/docs/error-catalog#command-admission-rejected).}}

### {{IAM Permissions}} {#command-admission-iam}

{{The transaction needs `dynamodb:PutItem` on the command table and `dynamodb:ConditionCheckItem` on every witness table. Since v1.7.0 the CLI infrastructure template grants both on tables whose names start with the stack prefix. Projects generated from an earlier template must add `dynamodb:ConditionCheckItem` themselves (see [CDK Infrastructure](/docs/architecture/cdk-infrastructure#iam-permissions)). Without it, the request fails with an access-denied error rather than a rejection.}}

### {{Caveats}} {#command-admission-caveats}

- {{**Capture before reading**: capture the witness before reading and building the update, and keep the observed command version. Never read a fresh witness inside the hook, and never retry an old payload with a newer generation; that would authorize stale work.}}
- {{**Capacity**: every item in a transaction consumes double write capacity, even when the transaction is cancelled. Each check adds to the cost of a protected command.}}
- {{**Contention (not measured)**: according to the AWS documentation, concurrent transactions that include the same witness item can cancel each other with `TransactionConflict`, even while the gate is open. This has not been measured on the DynamoDB service, and DynamoDB Local does not reproduce it. Load test the expected concurrency in a real environment, and narrow the witness scope if conflicts are frequent. A controller that updates the gate must also retry on `TransactionConflictException`.}}
- {{**S3 objects**: large attributes are uploaded to S3 before the transaction, so a rejected command can leave an orphaned S3 object, as a failed ordinary write can.}}
- {{**Not a complete maintenance system**: the hook does not implement authentication, maintenance orchestration or draining of accepted commands. Writers that bypass `CommandService` need their own controls.}}
- {{**Unit tests**: `CommandService` now writes through `DynamoDbService.putItemWithConditions`. See [Unit Tests](/docs/unit-test#mocking-dynamodbservice).}}

---

## {{Read-Your-Writes (RYW) Consistency}} {#read-your-writes}

:::info {{Version Note}}
{{Read-Your-Writes consistency was added in [v1.2.0](/docs/changelog#v120).}}
:::

### {{The Problem: Stale Reads After publishAsync}}

{{`publishAsync` returns immediately after writing to the Command table, then the DynamoDB Stream pipeline asynchronously syncs the data to the read model (Data table). This creates a short window where a subsequent read by the same user returns stale data — for example, a "Create Order" button submits successfully, the user is redirected to the order list, but the new order does not appear yet.}}

```text
User Action                 DynamoDB Stream          User Sees
──────────────────────────────────────────────────────────────────
POST /orders ──────────► publishAsync() ─────► Command table ✓
                                                      │
GET  /orders ──────────► DataService.list() ─► Data table   ✗  ← stale!
                                                      │
                         [Stream sync ~1-3s]          │
                                          ↓           ▼
GET  /orders ──────────► DataService.list() ─► Data table   ✓  ← fresh
```

### {{The Solution: Session-Based Merge}}

{{RYW bridges this gap by temporarily caching the version number of the pending command in a short-lived session table. When reading through `Repository`, the session entry is detected and the pending command is fetched from the Command table and merged into the response — making the write immediately visible to the user who made it.}}

```text
User Action                 With RYW                 User Sees
──────────────────────────────────────────────────────────────────
POST /orders ──────────► publishAsync()
                         ├─► Command table ✓
                         └─► Session table (TTL=5m)

GET  /orders ──────────► Repository.listItemsByPk()
                         ├─► Session table ─► found! version=3
                         ├─► Command table  ─► fetch pending cmd
                         └─► merge into result     ✓  ← fresh!
```

### {{How it Works (Internals)}}

1. {{**Write path** — after a successful `publishAsync`, `CommandService` writes a session entry to `{NODE_ENV}-{APP_NAME}-session` table:}}
   - {{PK: `{userId}#{tenantCode}`}}
   - {{SK: `{moduleTableName}#{itemId}`}}
   - {{`version`: the version number of the published command}}
   - {{`ttl`: current time + `RYW_SESSION_TTL_MINUTES` seconds (DynamoDB TTL auto-deletes the entry)}}
   - {{**Note**: if `RYW_SESSION_TTL_MINUTES` is unset, this write is skipped entirely. `Repository` reads still work correctly — they simply find no session entries and fall back to `DataService`.}}

2. {{**Read path** — `Repository` checks the session table before returning data:}}
   - {{For `getItem`: if a session entry exists, fetches the exact versioned command and merges it with any existing data item}}
   - {{For `listItemsByPk`: fetches all session entries for the user/tenant/module, then applies updates, deletes, and create-new prepends to the base list result}}
   - {{For `listItems` (external sources like RDS): same merge logic, with `transformCommand` to convert the command shape to the external query shape. Unlike `listItemsByPk` (which derives `tenantCode` from the `pk` argument), `listItems` derives `tenantCode` from `getUserContext(options.invokeContext)` — so `options` with a valid `invokeContext` is required for RYW to activate}}

3. {{**Session expiry** — entries expire automatically via DynamoDB TTL. Once the Stream sync completes (typically 1–3 seconds), the session entry is redundant and will be cleaned up within the TTL window.}}

### {{Proactive Session Cleanup (v1.2.6+)}} {#ryw-session-cleanup}

:::info {{Version Note}}
{{Proactive RYW session cleanup and the `getVersion` short-circuit were added in [v1.2.6](/docs/changelog#v126).}}
:::

{{Prior to v1.2.6, RYW sessions persisted until their TTL expired, even after the data table had absorbed the corresponding write. This created a "stale override" window: if another user or external system updated the same item to a newer version, the session would still cause the originating user to see their own older command merged on top of the data table — effectively reverting visible state until the TTL elapsed.}}

{{Since v1.2.6, `Repository` actively purges sessions in the background once the data table version meets or exceeds the session version. This guarantees that:}}

- {{The originating user immediately sees the latest data once the Stream sync completes — no more stale-override window}}
- {{Subsequent reads skip the unnecessary command-table lookup, reducing latency}}
- {{The session table stays small even when the configured TTL is generous}}

{{Cleanup is **fire-and-forget** — failures are logged as warnings (`Failed to delete RYW session (non-fatal): ...`) and never block the read path. All behavior is automatic when `RYW_SESSION_TTL_MINUTES` is enabled; no application code changes are required.}}

#### {{Optional: `getVersion` short-circuit for RDS read models}}

{{`Repository.listItems()` (the RDS path) now accepts an optional `mergeOptions.getVersion` callback. If your RDS rows already carry a `version` column, supplying this callback lets the merge loop skip the extra DynamoDB GetItem when the existing RDS row already proves caught-up:}}

```ts
await repository.listItems(
  () => rdsQuery(),
  {
    latestFlg: true,
    transformCommand: (cmd) => ({
      id: cmd.id,
      version: cmd.version,
      // ...{{map other CommandModel fields to your RDS row shape}}
    }),
    getVersion: (item) => item.version, // {{new in v1.2.6}}
  },
  options,
)
```

{{**Note:** `getVersion` only short-circuits the **update path** (when the session's `itemId` matches an existing RDS row). Create-new items (session present but not yet reflected in RDS) still fetch the command as before — there is no existing row to derive a version from.}}

### {{Enabling RYW}} {#enabling-ryw}

#### {{Step 1: Set the environment variable}}

{{Set [`RYW_SESSION_TTL_MINUTES`](/docs/environment-variables#ryw-session-configuration) to a positive integer. A value of `5` (minutes) is a safe default — it covers any Stream sync delay while keeping the session table small.}}

```bash
RYW_SESSION_TTL_MINUTES=5
```

{{If unset (or set to 0 or a non-number), the feature is completely disabled: session writes are skipped and `Repository` behaves identically to `DataService`.}}

#### {{Step 2: Create the session DynamoDB table}}

{{Add `dynamodbs/session.json` to your project (same location as your other table definitions):}}

```json
{
  "TableName": "${NODE_ENV}-${APP_NAME}-session",
  "BillingMode": "PAY_PER_REQUEST",
  "KeySchema": [
    { "AttributeName": "pk", "KeyType": "HASH" },
    { "AttributeName": "sk", "KeyType": "RANGE" }
  ],
  "AttributeDefinitions": [
    { "AttributeName": "pk", "AttributeType": "S" },
    { "AttributeName": "sk", "AttributeType": "S" }
  ],
  "TimeToLiveSpecification": {
    "AttributeName": "ttl",
    "Enabled": true
  }
}
```

{{The table name is automatically computed as `{NODE_ENV}-{APP_NAME}-session` (e.g. `dev-myapp-session`).}}

### {{Using Repository}} {#repository-api}

{{`Repository` is a drop-in replacement for `DataService` for read operations that need RYW consistency. It is exported from `@mbc-cqrs-serverless/core` (via `CommandModule`). Register it in your module and inject it in your service.}}

#### {{Module registration}}

```ts
import { CommandModule } from '@mbc-cqrs-serverless/core'

@Module({
  imports: [
    CommandModule.register({
      tableName: 'order',
      dataSyncHandlers: [OrderDataSyncHandler],
    }),
  ],
  providers: [OrderService],
  exports: [OrderService],
})
export class OrderModule {}
```

{{`Repository` is automatically provided and exported by `CommandModule.register()` — no extra configuration is needed.}}

#### {{`getItem` — single item with RYW merge}}

```ts
import { DetailKey, ICommandOptions, Repository } from '@mbc-cqrs-serverless/core'
import { Injectable } from '@nestjs/common'

@Injectable()
export class OrderService {
  constructor(private readonly repository: Repository) {}

  async getOrder(key: DetailKey, options: ICommandOptions) {
    // {{If the user just published an async command for this item,}}
    // {{the pending version is merged in — the user always sees their own write.}}
    return this.repository.getItem(key, options)
  }
}
```

#### {{`listItemsByPk` — DynamoDB list with RYW merge}}

{{Pass `{ latestFlg: true }` as the third argument to enable merging. If `mergeOptions` is omitted or `latestFlg` is `false`/`undefined`, the method behaves identically to `DataService.listItemsByPk`.}}

```ts
async listOrders(pk: string, options: ICommandOptions) {
  return this.repository.listItemsByPk(
    pk,
    { limit: 20, order: 'desc' },  // {{standard DynamoDB query options}}
    { latestFlg: true },            // {{enable RYW merge}}
    options,
  )
}
```

{{Merge behaviour per operation:}}

| {{Operation}} | {{Result}} |
|---|---|
| {{create-new}} | {{Prepended to the top of the list (sorted by `updatedAt` desc among multiple pending creates)}} |
| {{update}} | {{Replaced in-place — original sort position preserved}} |
| {{delete}} | {{Removed from the result}} |

:::note {{Sort order after create-new}}
{{Newly created items are prepended to the top of the list, not integrated into the caller's sort order (e.g. by `name` or `code`). They appear at the top until the DynamoDB Stream sync completes and the next read returns fully sorted data. This is intentional — RYW guarantees *visibility*, not sort position.}}
:::

#### {{`listItems` — external source (RDS / Elasticsearch) with RYW merge}}

{{For services that query an external source (e.g. RDS via TypeORM or Prisma), use `listItems` with a `transformCommand` function to convert the pending command into the same shape as your query result.}}

```ts
import { IMergeOptions, ICommandOptions, Repository } from '@mbc-cqrs-serverless/core'
import { Injectable } from '@nestjs/common'
import { OrderDto } from './dto/order.dto'

@Injectable()
export class OrderService {
  constructor(
    private readonly repository: Repository,
    private readonly orderRepository: TypeOrmOrderRepository,
  ) {}

  async searchOrders(
    filter: OrderFilterDto,
    options: ICommandOptions,
  ): Promise<{ total: number; items: OrderDto[] }> {
    const mergeOptions: IMergeOptions<OrderDto> = {
      latestFlg: true,

      // {{Convert a pending CommandModel into an OrderDto}}
      transformCommand: (cmd, existing) => ({
        id: cmd.id,
        code: cmd.code,
        name: cmd.name,
        status: cmd.attributes?.status ?? existing?.status,
        // {{carry over join fields that don't exist in the command}}
        customerName: existing?.customerName ?? '',
        createdAt: cmd.createdAt,
        updatedAt: cmd.updatedAt,
      }),

      // {{Only prepend create-new items that match the current search filter}}
      matchesFilter: (item) =>
        !filter.status || item.status === filter.status,
    }

    return this.repository.listItems(
      // {{The base query — runs as normal}}
      () => this.orderRepository.search(filter),
      mergeOptions,
      options,
    )
  }
}
```

:::note {{Pagination with listItems}}
{{`total` is adjusted after merge (incremented for create-new, decremented for delete). However, prepended items sit outside the RDS `LIMIT`/`OFFSET` window, so on page 2+ there may be a one-item overlap or gap until the Stream sync completes. For most UX patterns (redirect-after-write, optimistic UI) this is unnoticeable.}}
:::

### {{Behaviour Summary}}

| {{Scenario}} | {{`RYW_SESSION_TTL_MINUTES` unset}} | {{`RYW_SESSION_TTL_MINUTES=5`}} |
|---|---|---|
| {{`getItem` — item just created}} | {{Returns stale (empty)}} | {{Returns pending command data}} |
| {{`getItem` — after Stream sync}} | {{Returns fresh data}} | {{Returns fresh data (session expired or not found)}} |
| {{`listItemsByPk` with `latestFlg`}} | {{Returns stale list}} | {{Returns list with pending item prepended}} |
| {{Performance overhead}} | {{None}} | {{1–2 extra DynamoDB reads per pending item}} |
| {{Impact on existing code}} | {{None}} | {{None — `DataService` is unchanged}} |

### {{Limitations and Trade-offs}}

- {{**Visibility guarantee, not ordering**: Pending create-new items appear at the top of lists, not in the caller's sort order.}}
- {{**Single-user scope**: RYW only applies to the user who published the command. Other users still see the eventual-consistent read until the Stream sync completes.}}
- {{**`listItems` pagination overlap**: On paginated external queries (RDS), a create-new item may appear on both page 1 (prepended) and page 2 (after sync). This resolves on the next full reload.}}
- {{**Session table cost**: Each `publishAsync` call writes one DynamoDB item per updated entity. With `RYW_SESSION_TTL_MINUTES=5` the items are small and short-lived. Cost is negligible for typical workloads.}}


## {{Related Documentation}}

- [{{Data Service}}](/docs/data-service) - {{Querying data with DynamoDB}}
- [{{Unit Testing}}](/docs/unit-test) - {{Unit testing CommandService with mocks}}
- [{{Service Patterns}}](/docs/service-patterns) - {{Complete CRUD service implementation patterns}}
- [{{Event Handling Patterns}}](/docs/event-handling-patterns) - {{Creating data sync handlers}}
- [{{Version Conflict Guide}}](/docs/version-conflict-guide) - {{Handling optimistic locking conflicts}}
- [{{Error Catalog}}](/docs/error-catalog#command-admission-rejected) - {{Command admission exceptions}}
- [{{Interfaces}}](/docs/interfaces) - {{TypeScript interfaces for CommandInputModel and more}}
- [{{Versioning Rules}}](/docs/version-rules) - {{VERSION_FIRST, version sequences, and optimistic locking semantics}}
- [{{Serialization}}](/docs/serialization) - {{Serialization of command data with class-transformer}}
