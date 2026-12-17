---
description: {{Proposed NestJS module for exposing selected CQRS queries to MCP clients.}}
---

# {{Embedding an MCP server in an application (proposal)}}

:::info {{Design status}}
{{This proposal uses a provisional package name and API. The first use case is a support engineer looking up a published procedure for one project and citing its source in a response.}}
:::

{{This proposal exposes data from a running application to MCP clients. It differs from the [MCP server for development tools](/docs/mcp-server) (`@mbc-cqrs-serverless/mcp-server`), which runs on the developer's machine and provides framework documentation, code generation and project analysis.}}

{{The [integration example](#first-integration) shows how a knowledge base application can use the framework module.}}

## {{Separate endpoints for users and administrators}} {#audience-endpoints}

{{When an application already serves users and administrators through separate APIs, add the shared MCP module to each application that needs it and expose each MCP endpoint through its own API Gateway API, as described below. Keep each endpoint behind its existing authentication and network controls. Configure the client with the URL and credentials for the intended audience.}}

{{An HTTP API has no private endpoint type, so it is always reachable from the internet. To keep an administration endpoint private, expose it through an API Gateway private REST API. Allow only an interface VPC endpoint for `execute-api` in its resource policy, and set `exposure` to `private-rest-api` with that endpoint’s ID. The module accepts both HTTP API (payload format 2.0) and REST API proxy events, and `allowedApiIds` lists the private API’s ID. The wrapper verifies that each request arrived through an allowed VPC endpoint, so the same configuration behind a public HTTP API rejects every request. With private DNS enabled on that endpoint, every default `execute-api` URL resolves to the endpoint from inside the VPC, so clients in the VPC can no longer call public APIs through their default URLs. If such clients exist, disable private DNS and reach the private API through a private custom domain name. A browser must use the custom domain name, because a CORS preflight cannot carry the value of an `x-apigw-api-id` header. A non-browser client may instead use the endpoint-specific DNS name with that header. A private custom domain name needs a domain name access association between the domain and the interface VPC endpoint, a resource policy on the domain that allows that endpoint, a base path mapping to the private API, and a DNS record in a private hosted zone associated with the VPC that resolves the domain to the endpoint. Define all of them in the infrastructure code.}}

{{For a private REST API, configure CORS preflight responses on the API itself, set stage throttling, and note that its integration timeout is 29 seconds by default. With a REST API proxy integration, API Gateway does not add CORS headers to other responses. For the `private-rest-api` exposure, the module therefore adds `Access-Control-Allow-Origin` with the request’s Origin and `Vary: Origin` to every response, including errors, when that Origin is in `allowedOrigins`. Responses that API Gateway generates itself, such as a 429 from stage throttling, never reach the module. When `allowedOrigins` has one entry, also set that origin in `Access-Control-Allow-Origin` on the `DEFAULT_4XX` and `DEFAULT_5XX` gateway responses. With several entries, a gateway response cannot choose among them, so the browser reports such an error as a network error. The pilot client retries a network error at most twice with exponential backoff and then reports it as an error. API Gateway metrics, described in [Operations](#operations), show these errors. The core bootstrap enables CORS for every origin with `cors: true`, so NestJS adds `Access-Control-Allow-Origin: *` to every response. For every exposure, the module therefore removes from an MCP response every `Access-Control-` header that this option has set. It then adds its own headers as described above for `private-rest-api`, and for `local` when the Origin is in `allowedOrigins`. A 403 to an unlisted Origin therefore carries no `Access-Control-Allow-Origin`. The wrapper applies the same rule to the 503 and 504 responses that it returns itself, so a browser can read their JSON-RPC errors. It adds no CORS headers to its ingress 404. The wrapper normalizes REST API proxy events, including the case of header names, before its checks.}}

![{{Users reach their MCP endpoint through CloudFront, AWS WAF and the HTTP API. Administrators connect through a restricted ingress. Both endpoints check each caller’s access.}}](/img/embedded-mcp-architecture.png)

<details>
<summary>{{Detailed flow through the query services}}</summary>

```mermaid
flowchart TB
    user["{{User's MCP client}}"]
    admin["{{Administrator's MCP client}}"]
    subgraph userAPI["{{User API}}"]
        edge["CloudFront + AWS WAF"] --> api["{{Dedicated HTTP API}}"]
        api --> userMcp["{{User MCP endpoint<br/>Authentication and tool authorization}}"] --> published["{{Query service<br/>Published articles in scope}}"]
    end
    subgraph adminAPI["{{Administration API}}"]
        ingress["{{Restricted admin ingress}}"] --> adminMcp["{{Admin MCP endpoint<br/>Authentication and tool authorization}}"]
        adminMcp --> drafts["{{Query service<br/>Published articles and permitted drafts}}"]
    end
    user --> edge
    admin --> ingress
```

</details>

{{In this example, the user endpoint exposes published articles. The administration endpoint also permits reading drafts. Each deployment owns its route, tool registry and access checks, even when both use the same application code. The public gateway must not route requests to the administration endpoint, including through a catch-all route.}}

{{Expose each MCP endpoint through its own API Gateway API, separate from the existing REST API, even when both reach the same application code. The MCP API then has its own CORS settings, throttling, AWS WAF rules, custom domain and audience, and the existing REST routes and their clients stay unchanged.}}

{{A separate API alone does not isolate the endpoint when both APIs invoke the same application. The existing REST API forwards every path through its catch-all route (`ANY /{proxy+}`), so it would also reach the MCP path without the MCP API’s CORS, throttling and AWS WAF rules. The module therefore accepts a request only when `requestContext.apiId` in the API Gateway event is listed in `allowedApiIds`. Any other request to the MCP path, including one without `requestContext.apiId`, receives HTTP 404. The module exports a Lambda handler wrapper that runs this check on the raw API Gateway event before NestJS receives it. Global middleware registered by the application, such as a PAT verifier applied to every route, therefore never runs for a rejected request, and the request causes no token lookup. The wrapper also performs the exposure check described in [Request handling](#request-handling), so a request without the CloudFront origin header causes no token lookup either. The wrapper is required. It marks each event it has checked in the AsyncLocalStorage store that it enters for each invocation, as described in [Changes to the core bootstrap](#core-bootstrap-changes), not in a header that a client could forge. The mark ends with the invocation, so it never carries over to another invocation. The module returns HTTP 500 and logs an error for any MCP request that arrives without the mark. The module refuses to start without `allowedApiIds`. The wrapper needs `path`, `allowedApiIds`, `allowedOrigins`, `exposure` and `toolTimeoutMs` before NestJS starts, so the application defines the module options once and passes the same object to the wrapper and to `McpModule.register`, as in the [registration example](#registration). When it is created, the wrapper registers that object in process memory. During the bootstrap, the module looks up its own options object there by reference and fails to start if the wrapper is missing or holds another object. Every function whose root module imports `McpModule` must therefore export a handler wrapped with `createMcpHandler`. With a separate MCP function, only the MCP function’s root module imports `McpModule`, and the REST function uses a root module without it. Local development lists the API ID that the local emulator reports.}}

{{The wrapper matches the path against the module’s route. It computes the path with the same function that the Lambda adapter uses to build the request URL for NestJS, so both see the same path for HTTP API events and for REST API proxy events. It applies two rules. For a request from an API in `allowedApiIds`, it continues only if NestJS would route that exact path to the module. It matches the undecoded path with the same route matcher and options that the NestJS Express adapter uses, which ignore letter case and allow one trailing slash, and applies no other normalization. The request must also pass the exposure check before it continues to NestJS. Any other path on that API returns 404, including one that matches the route only after normalization, such as a path with doubled slashes or a percent-encoded letter, so the dedicated API cannot reach the application’s other routes even if it has a catch-all route. For a request from any other API, the wrapper uses a broader match to reject early. It splits the path into segments, drops the empty segments left by repeated slashes or a trailing slash, percent-decodes each segment separately so that an encoded slash stays inside its segment, and compares case-insensitively, so that it matches at least every path variant that NestJS would route to the module. Such a request continues only if its path does not match. Define only the MCP route on the dedicated API, with the `ANY` method so that the module, not API Gateway, returns 405 for methods other than POST. The CORS `allowMethods` setting still lists only `POST`. The wrapper writes the audit entry for a request it rejects. The wrapper treats an event as an HTTP event when it is an API Gateway REST API proxy event (`requestContext.httpMethod`), a payload format 2.0 event (`version: '2.0'` with `requestContext.http`, which also covers Lambda function URLs) or an Application Load Balancer event (`requestContext.elb`). An HTTP event whose `requestContext.apiId` is missing or not in `allowedApiIds`, including a function URL or load balancer event, is handled as coming from another API, so it receives 404 when its path matches. Only events that are not HTTP events, such as SQS, SNS and DynamoDB Streams events, pass to the inner handler unchanged, without a mark and without a deadline. For an HTTP event, it applies its checks in this order and returns the first failure: the API ID and path check (404), the exposure check, including the wait for the origin secret values (404 or 503), and then the deadline during the application bootstrap (504). The deadline applies only to requests that matched the MCP route.}}

{{If a tool needs data from another API, the receiving API verifies a credential issued for that API and enforces the original caller’s permissions on the tenant, project and target record. Use a delegated credential limited to that operation. If delegation is unavailable, expose the tool only on the API that owns the data. A shared administrator credential would give callers the service account’s privileges.}}

{{The delegated credential also carries the token’s [data scope](#token-restrictions). The receiving API returns only records within both the caller’s current access and that data scope. If the receiving API cannot apply a data scope key, the tool must not declare that key in `dataScopeKeys`, so the module denies the tool to any token that carries it. Otherwise, a token limited to category X could read category Y through the other API whenever the user can read Y.}}

## {{Shared access-token contract for MCP and REST}} {#access-token-contract}

{{In the first phase, a protected endpoint registers a provider for its existing authentication mechanism and declares its expected audience. The provider maps the verified caller to the same type for MCP and REST. Each endpoint keeps its own authorization policy.}}

```typescript
import type { Request } from 'express'

export interface AccessTokenPrincipal {
  readonly id: string
  readonly audiences: readonly string[]
  readonly scopes: readonly string[]
  readonly tenantCode: string | null
  readonly projectCode: string | null
  readonly allowedTools: readonly string[] | null // {{Tools this credential may call}}
  readonly dataScope: Readonly<Record<string, readonly string[]>> | null // {{Application-defined data filters}}
}

export interface AccessTokenPrincipalProvider {
  getPrincipal(request: Request): Promise<AccessTokenPrincipal | null>
}
```

{{The provider reads only the result of the configured verifier for this request. For a JWT access token, the verifier checks its signature, trusted issuer, validity period and token type. For a personal access token (PAT) issued as an opaque string, the verifier reads the issuer’s token record. Map the verified subject to an application user ID and preserve the granted audiences, scopes and tenant or project restrictions. A null restriction represents an explicitly unrestricted dimension of the credential. Reject an incomplete or ambiguous verification result.}}

{{Apply the audience check on every route that accepts these PATs, including existing REST routes. Middleware may verify the credential and retain the result privately. After NestJS resolves the route, a shared authentication guard reads its server-owned audience and legacy PAT settings and applies the checks below. Only after admission may it attach authenticated principal information or populate compatibility claims for downstream guards. Register this guard before any guard that consumes that identity. A rejection ends authentication with HTTP 401. A verifier outage returns HTTP 503.}}

| {{Verified PAT record}} | {{Decision before route authorization}} |
| --- | --- |
| {{Record with an audience grant}} | {{Continue only if the route declares an audience and that exact value is in the stored grant. Otherwise return 401, including on legacy REST routes.}} |
| {{Verified pre-migration record without an audience}} | {{Continue only on existing REST routes explicitly marked `allowLegacyPat`, with their existing method, scope and membership checks. Every MCP endpoint rejects this record with 401.}} |
| {{Malformed or unrecognized record}} | {{Return 401, including when a new-format grant is missing or empty, or when a restriction required by its format version is missing or empty. A failed check ends authentication without falling back to the legacy or JWT path.}} |

{{The application grants an operation only within both the credential’s limits and the caller’s current permissions. For example, a project member whose PAT is restricted to project A cannot use it to read project B, even if they belong to both. An unrestricted tenant or project still requires an application membership check. The query service enforces access to each target record.}}

### {{Narrowing a token below the user’s access}} {#token-restrictions}

{{Users issue their own tokens and can narrow each token below their own access. A token never adds access. Each request is allowed only within the intersection of the token’s grant, the caller’s current roles and data access, and the tool’s requirements. When a user loses a permission, the tokens they issued lose it on the next request without reissuance.}}

| {{Restriction}} | {{Grant field}} | {{Enforced by}} |
| --- | --- | --- |
| {{Tenant and project}} | `tenantCode`, `projectCode` | {{The module compares the grant with the tenant and project in the URL.}} |
| {{Scopes}} | `scopes` | {{The module requires every scope in the tool’s `requiredScopes`.}} |
| {{Tools}} | `allowedTools` | {{The module hides other tools from `tools/list` and denies them on `tools/call`.}} |
| {{Data}} | `dataScope` | {{The module checks the keys against the tool’s `dataScopeKeys`, and the query service adds the filters to the record query.}} |

{{The application defines the data scope keys and values, for example `{ categoryIds: ['faq', 'billing'] }` to limit a token to two article categories. Each tool declares the keys it applies in `dataScopeKeys`. If the token’s data scope contains a key that the tool does not declare, the module hides the tool from `tools/list` and denies a call with HTTP 403, so a tool never runs with a restriction it would ignore. The module passes the data scope to the handler in the request context. The query service applies it as database conditions together with the tenant, project and publication filters. A record outside the data scope returns the same tool error as a missing record.}}

{{Only an explicit null means that the token is not narrowed on that dimension. The caller’s current access still applies. The verifier treats a stored grant of the current format version as malformed and returns 401 if `allowedTools` or `dataScope` is missing, is an empty list or object, or has a data scope key with an empty list of values. Treating these as unrestricted would fail open, for example when a query builder drops an empty `IN ()` condition. Issuance rejects the same values with HTTP 400.}}

{{The grant format version decides how a missing field is read. Every record that has an audience must store a known format version. A record with an audience and a missing or unknown version is malformed and returns 401. It is never treated as unrestricted. Records written before these fields existed cannot be narrowed, so the verifier maps them with both fields set to null. This covers verified pre-migration records and grants with a known earlier version. Only a grant whose format version defines `allowedTools` and `dataScope` is malformed when either field is missing. Existing REST tokens therefore keep working on their routes, and the narrowing rules apply only to tokens issued with the new version.}}

{{A malformed record is a server-side defect, not a bad credential. The verifier still returns 401, but it also logs the token ID, never the secret, and the reason at error level, and increments a malformed-grant metric with an alarm.}}

{{`allowedTools` names tools in the registry of the token’s audience. Issuance rejects a grant that sets `allowedTools` together with more than one audience with HTTP 400.}}

{{Narrowing applies to MCP endpoints only. REST guards do not read `allowedTools` or `dataScope`. The shared authentication guard therefore returns 401 on a REST route for a token in which either field is not null. Issuance rejects narrowing on a grant that includes a REST audience with HTTP 400.}}

### {{Token issuance and OAuth support}} {#token-issuance}

{{The pilot uses the application’s existing PAT issuance API and token store with the [audience changes below](#pat). A later, optional framework module would handle PAT issuance, expiry, rotation, revocation and lifecycle auditing. The application decides which audiences, scopes and restrictions each issuer may grant.}}

#### {{Self-service issuance}} {#self-service-issuance}

{{Users issue, list and revoke their own MCP tokens. These self-service rules apply to MCP tokens only. REST issuance keeps its existing tenant and project rules. A self-issued token must name one tenant and one project, so `tenantCode` and `projectCode` are never null. Issuance checks each requested value against what the user can access in that project at that moment. The user must belong to the tenant and project, even with a cross-tenant role such as `system_admin`. Each tool must be one the user can currently use, and each data scope value must be within the user’s current data access. The issuance API does not narrow a request silently. Issuance routes, for self-service and for administrators, accept only the caller’s own sign-in session from an app client in `issuanceAppClientIds`, normally the application’s web app client, never a PAT or a Cognito token issued for MCP, so a narrowed token cannot be used to issue a broader one. These routes declare no PAT audience and are not marked `allowLegacyPat`, so the shared authentication guard rejects any PAT on them with 401 before issuance runs, as described in the [access-token contract](#access-token-contract).}}

{{The application reads the user’s current data access, such as the categories the user may read, from the same permission source at issuance and on every request. The query service checks that access on every request independently of the token. The token can only narrow it further.}}

| {{Issuance request}} | {{Response}} |
| --- | --- |
| {{A request authenticated with a PAT or an MCP access token instead of a sign-in session, or without valid credentials}} | 401 |
| {{Missing tenant or project, malformed or empty value, unknown tool name, audience or data scope key, `allowedTools` with several audiences, narrowing with a REST audience, or a lifetime above the maximum}} | 400 |
| {{Tenant, project, tool or data scope value beyond the user’s current access, an audience that is not self-service, or a null tenant or project requested by an issuer who is not a system administrator}} | 403 |
| {{The user already has the maximum number of active tokens}} | 409 |
| {{The cleanup of expired tokens failed while the user was at the limit}} | 503 |
| {{The token store failed, or the issuance transaction was still canceled after its retries}} | 503 |

{{Issuance applies the checks in the order of the table rows and returns the status of the first check that fails. For example, a request authenticated with a PAT whose body fails validation receives 401. A body that is not valid JSON is rejected with 400 by the core body parser before authentication, so this order applies only to bodies that parse. The 409 and the cleanup 503 are decided together: when the counter is at the limit, issuance runs the cleanup first, and a cleanup failure returns 503 instead of 409.}}

- {{The application sets limits for self-issued tokens, such as a maximum lifetime, a maximum number of active tokens per user and the audiences users may request. Audiences for administration endpoints are not self-service. An administrator issues them through the existing issuance API, signed in with their own session, and the application checks that the administrator may grant that audience, tenant and project. Otherwise the request returns 403. Only a system administrator can issue a token whose `tenantCode` or `projectCode` is null. Any other issuer receives 403.}}
- {{Check the active-token limit and store the new token in one conditional write, so concurrent requests cannot exceed the limit. For example, a DynamoDB `TransactWriteItems` call can put the token record and increment a per-user counter on the condition that the counter item does not exist yet or its value is below the limit, for example `attribute_not_exists(#count) OR #count < :limit`, so the first issuance starts the counter from 0. Each token record has a `counted` flag. Revocation and the scheduled cleanup of expired tokens decrement the counter only in a transaction that also clears that flag on the condition that it is still set, so a token is never subtracted twice. Until the cleanup runs, an expired token still counts toward the limit. When the counter is at the limit, the issuance API first applies the same cleanup to the user’s expired tokens and retries once, so a user is not refused because of a token that has already expired. A token counts as expired when its expiry time is earlier than the issuance API’s current time. When the scheduled cleanup clears a token’s flag first, the condition fails and the transaction is canceled. The issuance API then reads that token again with a strongly consistent read, and if the flag is already cleared, it treats the token as cleaned up. It retries a canceled transaction at most twice. If the transaction is still canceled after the retries for a reason other than the counter condition, or the token store fails, for example because of throttling, issuance returns 503, logs at error level the user ID and the cancellation reasons, never the secret, and increments the issuance failure metric. Issuance returns 409 only when the counter condition still fails after the cleanup. Each issuance attempt generates the token ID and secret once and sends every try of its transaction with the same `ClientRequestToken`, derived from the token ID, so a retry after a timeout or a lost response cannot write a second token. If the result is still unknown after the retries, issuance reads the token record with a strongly consistent read and returns the token only if the record exists, or 503 otherwise. A token whose response was lost before it reached the user appears in the user’s token list, where the user can revoke it to free the slot. If this cleanup fails, issuance returns HTTP 503 instead of 409, logs the failure at error level and increments the cleanup failure metric. The cleanup publishes the number of tokens it processed and its failures as metrics, and an alarm fires when it fails or has not succeeded for 24 hours.}}
- {{The secret is shown once, at issuance. The token list shows the name, audience, restrictions, creation time, expiry and last use, but never the secret.}}
- {{Users can list and revoke only their own tokens. A request for another user’s token returns 404.}}
- {{Administrators can revoke tokens issued for the tenants they administer. Only a system administrator can revoke a token whose `tenantCode` is null, such as an administration or REST token without a tenant restriction. Only self-issued MCP tokens set `counted` and count toward the limit, so revoking an administrator-issued token leaves the user’s counter unchanged. When a user leaves a tenant or project, the permission check denies their tokens on the next request, even before they are revoked.}}
- {{Record issuance and revocation in the audit log with the user, grant and expiry, without the secret.}}

{{For a future OAuth integration, the existing authorization server would issue access tokens. The MCP endpoint would act as the resource server, publish protected resource metadata and accept access tokens issued for that resource. The internal PAT pilot can ship independently of this flow.}} [{{MCP authorization specification}}](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)

#### {{Cognito resource binding for MCP}} {#cognito-mcp-audience}

{{For a Cognito integration, the MCP client sends the same canonical resource URI in the `resource` parameter of both the OAuth authorization request and the token request. Use the same URI in the MCP protected resource metadata and endpoint audience configuration. For example, configure the user endpoint with `https://mcp.example.com` and the administration endpoint with `https://admin-mcp.example.com`. At each endpoint, validate the signature, issuer, expiry and `token_use=access`, then require the signed `aud` to match its configured URL exactly and `client_id` to be in `cognito.allowedAppClientIds`. The module’s `McpCognitoPrincipalProvider` performs these checks with the issuer and app client IDs in the `cognito` option. Startup rejects this provider without a `cognito` option, and a `cognito` option with a blank issuer or with an `allowedAppClientIds` list that is empty or contains an empty or non-string value, so the client check is never skipped. The module still checks the caller’s current permissions on that endpoint. On REST routes, the shared authentication guard accepts a Cognito token only if it was issued to an app client in the guard’s own `restAppClientIds` setting, read from `client_id` in an access token and from `aud` in an ID token. On the issuance, list and revoke routes, it accepts only app clients in `issuanceAppClientIds`, which is normally only the web app client and must be a non-empty subset of `restAppClientIds`. These allowlists are the only rule, and the guard rejects every other Cognito token with 401, so an MCP token can neither call REST routes nor issue PATs. The guard refuses to start when either list is missing or empty, so this holds even in an application that does not import the MCP module. Configure the MCP app clients separately from the application’s web app client. The guard also refuses to start when `restAppClientIds` shares an ID with `cognito.allowedAppClientIds` of an MCP module in the same application, and the infrastructure code checks the same for MCP functions deployed separately.}} [{{Cognito resource parameter}}](https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html)

{{Cognito access tokens carry custom scopes as `<resource server identifier>/<scope>`, for example `https://mcp.example.com/read`. The provider keeps only the scopes whose identifier equals the endpoint audience, removes the identifier and the slash, and passes the remainder, such as `read`, in `scopes`. It drops scopes for other resource servers and OpenID scopes such as `openid`. A Cognito access token carries no narrowing, so the provider sets `allowedTools` and `dataScope` to null.}} [{{Cognito resource servers and scopes}}](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-define-resource-servers.html)

{{If a dedicated MCP route uses an API Gateway JWT authorizer, configure its audience with that resource URL. API Gateway can check `client_id` when `aud` is absent. The MCP verifier must return 401 for a missing or mismatched `aud` even if the gateway accepted the token. A valid app client ID or an ID token cannot satisfy the MCP audience check.}} [{{API Gateway JWT validation}}](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)

{{AWS documents resource binding at the authorization endpoint. Its token endpoint documentation does not list `resource` as a request parameter. Direct interoperability with a standard MCP client is pending the acceptance test below.}} [{{Cognito token endpoint}}](https://docs.aws.amazon.com/cognito/latest/developerguide/token-endpoint.html)

## {{Module registration}} {#registration}

{{The proposed package `@mbc-cqrs-serverless/mcp` adds a Streamable HTTP endpoint to the running NestJS application. The application opts in by importing a dynamic module and registering the tools it wants to expose.}}

{{In this example, the knowledge base application defines the MCP options once, registers the MCP module with them in its root module, and wraps its Lambda handler with the same object. NestJS resolves the tool providers using services exported by `KnowledgeModule`.}}

```typescript
// mcp-options.ts
import type { McpModuleOptions } from '@mbc-cqrs-serverless/mcp'
import { isLocal, requiredEnv } from './config' // {{requiredEnv returns the variable or throws if it is unset or empty}}
import { KnowledgeModule } from './knowledge/knowledge.module'
import { GetKnowledgeTool, SearchKnowledgeTool } from './knowledge/mcp-tools'
import { KnowledgePatPrincipalProvider, KnowledgeRoleResolver } from './knowledge/mcp-auth'

export const mcpOptions: McpModuleOptions = {
  path: 'api/:tenantCode/projects/:projectCode/mcp',
  allowedOrigins: ['https://support.example.com'],
  imports: [KnowledgeModule],
  tools: [SearchKnowledgeTool, GetKnowledgeTool],
  audience: 'https://mcp.example.com',
  allowedApiIds: [requiredEnv('MCP_API_ID')], // {{The dedicated MCP API only. Throws at startup if unset.}}
  exposure: isLocal() // {{No CloudFront in local development}}
    ? { type: 'local' }
    : {
        type: 'cloudfront',
        originHeader: {
          name: 'X-Origin-Verify',
          secretArn: requiredEnv('MCP_ORIGIN_SECRET_ARN'),
          versionIds: requiredEnv('MCP_ORIGIN_SECRET_VERSIONS').split(','), // {{Fixed at deployment}}
        },
      },
  principalProvider: KnowledgePatPrincipalProvider,
  roleResolver: KnowledgeRoleResolver,
}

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

// {{The wrapper and the module receive the same options object}}
export const handler = createMcpHandler(
  mcpOptions,
  createHandler({ rootModule: AppModule }),
)
```

### {{Provisional interfaces}} {#interfaces}

{{Tools, role resolvers and optional access policies implement the following interfaces. The names and fields are provisional.}}

```typescript
import type { ModuleMetadata, Type } from '@nestjs/common'
import type { AccessTokenPrincipal, AccessTokenPrincipalProvider } from './access-token' // {{Declared in the access-token contract above and exported from @mbc-cqrs-serverless/mcp}}

export type JsonSchema = Readonly<Record<string, unknown>> // {{A JSON Schema object}}

export interface McpModuleOptions {
  path: string
  allowedOrigins: readonly string[]
  allowedApiIds: readonly string[] // {{API Gateway API IDs allowed to reach the endpoint}}
  exposure: McpExposure // {{How requests reach the endpoint. Checked by the wrapper.}}
  toolTimeoutMs?: number // {{Default 20000. An integer from 1000 to 22000. Deadline for the whole request, measured from when API Gateway received it.}}
  imports?: ModuleMetadata['imports']
  tools: readonly Type<McpToolDefinition>[] // {{Tool classes, resolved as providers}}
  audience: string
  principalProvider: Type<AccessTokenPrincipalProvider>
  cognito?: { issuer: string; allowedAppClientIds: readonly string[] } // {{Required with McpCognitoPrincipalProvider}}
  roleResolver: Type<McpRoleResolver> // {{Always used for membership and roles}}
  accessPolicy?: Type<McpAccessPolicy> // {{Optional extra checks that can only deny}}
  requiredEndpointRoles?: readonly string[] // {{The caller must hold one of these roles to use the endpoint. Set on administration endpoints.}}
}

export type McpExposure =
  | {
      type: 'cloudfront' // {{Public HTTP API behind CloudFront}}
      originHeader: { name: string; secretArn: string; versionIds: readonly string[] } // {{One or two version IDs. Startup checks their count and format.}}
    }
  | { type: 'private-rest-api'; allowedVpceIds: readonly string[] } // {{Private REST API reached through a VPC endpoint}}
  | { type: 'local' } // {{Local development only}}

// {{Built by the module. Handlers and policies receive it read-only.}}
export interface McpRequestContext {
  readonly requestId: string
  readonly tenantCode: string // {{Taken from the URL}}
  readonly projectCode: string // {{Taken from the URL}}
  readonly principal: AccessTokenPrincipal // {{Verified caller, including dataScope}}
  readonly roles: readonly string[] // {{Current roles resolved for this request, direct and from groups}}
  readonly directRoles: readonly string[] // {{Roles granted to the user directly, without groups}}
  readonly signal: AbortSignal // {{Aborted when the request deadline passes}}
}

export interface McpAccessPolicy {
  // {{Runs after the module’s checks pass. Return false to deny with 403.}}
  canAccess(method: string, context: McpRequestContext): Promise<boolean>
  canUseTool(tool: McpToolDescriptor, context: McpRequestContext): Promise<boolean>
}

export type McpMembership =
  | { member: false }
  | { member: true; directRoles: readonly string[]; groupRoles: readonly string[] }

export interface McpRoleResolver {
  // {{Return the caller’s current membership and roles. Throw on a backend failure.}}
  resolveMembership(
    principal: AccessTokenPrincipal,
    tenantCode: string,
    projectCode: string,
  ): Promise<McpMembership>
}

export interface McpToolDefinition<I = unknown, O = unknown> {
  name: string // {{Unique within the endpoint}}
  description: string
  inputSchema: JsonSchema
  outputSchema: JsonSchema
  operation: 'read' // {{Only read tools are accepted in the first phase}}
  requiredScopes: readonly string[] // {{The credential must grant every scope}}
  requiredRoles: readonly string[] // {{The caller must currently hold one of these roles. Empty means any member.}}
  dataScopeKeys: readonly string[] // {{Data scope keys the tool applies. Empty means it accepts no data scope.}}
  handle(input: I, context: McpRequestContext): Promise<McpToolResult<O>>
}

export type McpToolResult<O> =
  | { ok: true; value: O }
  | { ok: false; error: 'not_found' } // {{Missing or out of scope. The module returns one fixed message.}}
  | { ok: false; error: 'invalid_input'; message: string } // {{The handler’s own text, never record data}}

type DeepReadonly<T> = T extends readonly (infer U)[]
  ? readonly DeepReadonly<U>[]
  : T extends object
    ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
    : T

// {{Deep-frozen copy of a tool's metadata, made at startup}}
export type McpToolDescriptor = DeepReadonly<Omit<McpToolDefinition, 'handle'>>
```

{{At startup, the module rejects the following configurations. Only registered handlers can be invoked.}}

- {{Duplicate tool names, any operation other than `read`, or an empty `requiredScopes` list.}}
- {{A missing `roleResolver`, or an empty or blank `audience`.}}
- {{A `path` without both `:tenantCode` and `:projectCode`, because the request context takes them from the URL.}}
- {{An `allowedApiIds` list that is empty or contains an empty or non-string value.}}
- {{A `requiredEndpointRoles` list that is empty or contains an empty or non-string value.}}
- {{An `allowedOrigins` entry that is `*`, contains a wildcard or is not an `https` origin. Plain `http` origins are accepted only with the `local` exposure. An empty list is allowed and accepts only requests without Origin, such as a CLI.}}
- {{A missing `exposure` or one of an unknown type, a `cloudfront` exposure without an origin header, with an empty header name, with a `secretArn` that is not a Secrets Manager ARN or with other than one or two non-empty `versionIds`, a `private-rest-api` exposure whose `allowedVpceIds` is empty or contains an empty or non-string value, and a `local` exposure when the `AWS_LAMBDA_RUNTIME_API` environment variable is set, which the Lambda runtime sets in every deployed function.}}
- {{A `toolTimeoutMs` that is not an integer from 1000 to 22000, including NaN, zero and negative values.}}
- {{`McpCognitoPrincipalProvider` without a `cognito` option, or a `cognito` option with a blank `issuer` or with an `allowedAppClientIds` list that is empty or contains an empty or non-string value.}}

{{For the `cloudfront` exposure, a secret version that cannot be read, or that holds a value that is empty or shorter than 32 characters, makes the MCP endpoint unavailable but does not stop the application, as described in [AWS WAF](#aws-waf).}}

{{At startup, the module copies each tool's name, description, schemas, operation, `requiredScopes`, `requiredRoles` and `dataScopeKeys` into a deep-frozen `McpToolDescriptor`. The access checks and the policy use only these descriptors, so neither a policy nor other code can change them later. The tool instance, with its injected services, is not frozen and is used only to call `handle`.}}

### {{Access checks}} {#default-access-policy}

{{The module itself performs every required check. An optional access policy can add checks but cannot remove or relax them.}}

1. {{The module compares the token’s tenant and project restrictions with the URL and returns 403 on a mismatch.}}
2. {{The module asks the `McpRoleResolver` for the caller’s membership and current roles in that tenant and project. A caller who is not a member receives 403. A resolver failure returns 503, not 403, so an outage is distinguishable from a denial. If `requiredEndpointRoles` is set, the caller must currently hold one of those roles, or `system_admin` among the direct roles, to use the endpoint at all. Otherwise both `tools/list` and `tools/call` receive 403 with `-32001`. Administration endpoints set it.}}
3. {{For each tool, the module allows the tool only if the token’s `allowedTools` is null or contains its name, the token grants every scope in `requiredScopes`, every key in the token’s data scope is in the tool’s `dataScopeKeys`, and `requiredRoles` is empty or the caller holds one of its roles. A caller whose direct roles include `system_admin` satisfies `requiredRoles`, as described below.}}
4. {{If `accessPolicy` is set, the module then calls `canAccess` for the request and `canUseTool` for each tool that passed step 3. If `canAccess` returns false, the request is denied with 403 and JSON-RPC error `-32001`. If `canUseTool` returns false, `tools/list` omits that tool and `tools/call` for it is denied with 403 and `-32602`, like any tool the caller may not use. The policy is never called for a request or tool that the module has already denied, so it cannot allow more. If the policy throws, the module treats it as a failure: it returns HTTP 500, logs the error and never hides a tool silently.}}

{{The module builds `McpRequestContext` from the URL, the verified principal and the resolver result, and passes it to the policy and the handler. The context object and a copy of every data field in it are deep-frozen. The only exception is `signal`, the live `AbortSignal` of a controller that the module keeps private. Freezing it would make `abort()` throw, so the module does not freeze it, but the frozen context still prevents replacing it. The types are read-only, and the frozen objects reject changes at runtime. A policy cannot change the tenant, project, principal, roles or data scope that the handler and the query service use.}}

{{The resolver reads membership and roles from the application’s permission store by user ID on every request. It never uses roles or groups carried in a token, such as the `custom:roles`, `custom:groups` or `cognito:groups` claims of a Cognito access token, because those keep their issuance-time values until the token expires. A PAT carries no such claims at all. The resolver returns the roles granted to the user directly and the roles derived from groups separately. It reads the caller’s group IDs from the same permission store and maps them to roles with the same [group role resolver](/docs/authentication#group-based-roles), passing those group IDs and empty claims, so that resolver must not depend on token claims. It uses the same role names as `@Roles` on the REST routes. As a result, a removed role takes effect on the next request for PATs and Cognito tokens alike.}}

{{MCP endpoints do not grant the cross-tenant access of `CROSS_TENANT_ROLES`. A caller with `system_admin` must still be a member of the tenant and project in the URL. On MCP endpoints, the [`system_admin` bypass](/docs/authentication#system-admin-bypass) applies only to `system_admin` among the direct roles returned by the resolver, as `RolesGuard` applies it only to direct roles on REST routes. It never applies to the `custom:roles` claim or to `system_admin` derived from a group, which only satisfies a tool that lists `system_admin` in `requiredRoles`. The bypass satisfies `requiredRoles` only. It never satisfies the membership check or the token’s audience, scopes, tool list or data scope.}}

## {{Request handling}} {#request-handling}

{{The module processes each request to the MCP endpoint in the following order. The wrapper performs step 1 before NestJS. A rejection or a failure in steps 1 to 6 ends the request before any tool runs. Each step states the status of its rejections. Failures at any step, including steps 1 to 6, follow the rules after the list. The wrapper or the module writes the [audit log](#operations) entry for every request, including one that ends at any of these steps.}}

{{When the application verifies PATs in global middleware, as in the [example](#first-integration), that verification runs inside NestJS before steps 2 to 4. The middleware never ends a request itself. It stores either the verified result or the lookup failure on the request, and the module reads it at step 5, so a verifier outage returns 503 with `-32003`, an error log entry without the exception message and an increase in the failure metric, like any other failure. The `DynamoDBExceptionFilter` that the core bootstrap registers globally, which logs the exceptions it receives, therefore never sees a token lookup error from an MCP request. On REST routes, the shared authentication guard reads the stored failure in the same way.}}

1. {{**Ingress.** The wrapper performs this step on the raw event. Return HTTP 404 unless `requestContext.apiId` is present and in `allowedApiIds`, so the existing REST API cannot reach the endpoint through its catch-all route. Then verify the exposure. For `cloudfront`, return 503 while the origin secret values are not available, as described in [AWS WAF](#aws-waf), even when the wait for them reaches the request deadline. Otherwise return 404 unless the request carries the origin header with one of those values, compared in constant time. For `private-rest-api`, return 404 unless the event is a REST API proxy event whose `requestContext.identity.vpceId`, which API Gateway sets for private APIs, is in `allowedVpceIds`. The wrapper never reads the VPC endpoint ID from a request header. For `local`, only the API ID check applies. Inside NestJS, the module verifies the wrapper’s mark.}}
2. {{**Method.** Accept POST only. Return HTTP 405 for every other method, including GET and DELETE, which earlier protocol revisions used for streams and sessions.}}
3. {{**Origin.** The application supplies its permitted browser origins through `allowedOrigins`. A present Origin must match an allowed scheme, host and port. A malformed or unlisted Origin receives HTTP 403. A CLI may omit Origin and goes through the same authentication and authorization.}}
4. {{**Protocol headers.** Validate the headers described in [Protocol compliance](#protocol-compliance) against the request body. Later steps use only the validated values.}}
5. {{**Authentication.** Resolve the principal for this request and verify the endpoint audience as described in the [access-token contract](#access-token-contract). A missing, invalid or wrong-audience credential receives HTTP 401. A verifier outage (503) is a failure.}}
6. {{**Authorization.** Apply the [access checks](#default-access-policy) for every method, including tool listing and calls. A denied request receives HTTP 403. A resolver outage (503) and an access policy that throws (500) are failures.}}
7. {{**Dispatch.** The module validates the input against the tool's schema and passes the read-only context to the handler separately from the client arguments. The handler passes the context, including `context.principal.dataScope`, to the query service, which applies it when selecting records.}}
8. {{**Result.** For a successful result, the module validates its `value` against the tool's output schema and returns it. For an expected tool error, it returns a tool result with `isError: true`.}}

{{The module separates expected tool errors from failures. An input error or a record that is missing or out of scope is an expected tool error, returned as a tool result with `isError: true` and HTTP 200. A handler reports it by returning `{ ok: false }` as `McpToolResult` defines, and the module returns the same fixed message for every `not_found`, so a missing record and one outside the data scope cannot be told apart. An exception thrown by a handler is always a failure. Any other error at any step is a failure. A verifier or role resolver outage returns HTTP 503 with JSON-RPC error `-32003` (service unavailable). An access policy that throws, a handler exception, a database error or an output that fails schema validation returns HTTP 500 with JSON-RPC error `-32603` (internal error). A request that exceeds `toolTimeoutMs` at any step returns HTTP 504 with JSON-RPC error `-32004` (deadline exceeded), except at ingress while the origin secret values are unavailable, which returns 503 with `-32003`. Both codes are in the range reserved for server errors, and the pilot client reports both responses as errors without retrying. After each asynchronous step returns, and immediately before it calls the handler, the module checks the deadline and does not start the next step once the deadline has passed. At the deadline, the module aborts `context.signal`, which the handler passes to its database and HTTP calls. The module attaches a handler to the pending result of every step it awaits, including the PAT verifier, the role resolver, the access policy and the tool handler, so a late rejection never becomes an unhandled rejection. If such a step settles while the execution environment is still running, the module counts it in a late-completion metric. It logs a late success at warning level with the request ID. It logs a late rejection at error level with the same fields as any other failure, including the step, the exception class, `code` and stack frames, so the cause of the timeouts is recorded. Lambda may freeze the environment after the response, so a late result may be logged in a later invocation or not at all. The late-completion metric is therefore a lower bound with no alarm, and the timeout metric and its alarm count every 504. The response contains no internal details. For every failure, the wrapper or the module logs at error level the request ID, the step, the tool name when known and, when the failure has an exception, the exception class, its `code` property when it is in the module’s fixed list of known Node.js system error and database driver codes, such as `ECONNRESET` or `ETIMEDOUT`, or `other` for any other code, and the stack frames. For a deadline, which has no exception, it logs the step that was running instead. It records each frame’s function, file and line, taken as structured call sites from the V8 stack trace API rather than by parsing text. If call sites are not available, for example because another library formatted the stack first, it logs `stack unavailable` instead. It never logs the raw stack text, which contains the whole message, even one that spans several lines. It logs the message only for errors that the module raises itself. It never logs tool arguments, tool output or database parameters, because an exception message from a database driver or a schema validator can contain search terms or article text. Each failure increments the failure metric with the step as a dimension, so the 5xx alarm and the logs identify the cause.}}

{{For `tools/list`, apply the tool checks to each tool registered on this endpoint and return only the permitted definitions. For `tools/call`, resolve the name in this endpoint’s registry and evaluate the same checks with the caller’s current permissions before dispatch, even for a direct call. A name that is not registered returns the same response as a tool the caller may not use: HTTP 403 with JSON-RPC error `-32602`, the code the MCP specification uses for an unknown tool. The response does not reveal which tools exist. Other 403 responses, such as an unlisted Origin, a tenant or project mismatch, a non-member or a policy denial of the request, carry JSON-RPC error `-32001` (access denied, in the range reserved for server errors) instead. A client SDK may report a 403 as an HTTP error rather than as a JSON-RPC error, so the pilot client reads the body and treats only a 403 with `-32602` as an unavailable tool. It reports any other 403 as access denied. Deny by default. The query service also checks access to the requested record. Keep permission-dependent lists out of shared caches.}} [{{MCP tool listing and authorization}}](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#capabilities)

### {{Protocol compliance}} {#protocol-compliance}

{{The first phase supports MCP revision 2026-07-28 only. This revision has no protocol-level sessions and no GET stream, so every request is an independent POST.}}

- {{Require `MCP-Protocol-Version` on every request and `Mcp-Method` on every request. Require `Mcp-Name` for `tools/call`.}}
- {{Decode Base64-encoded header values, then compare each header with the corresponding body field. Reject a missing or mismatched header with HTTP 400 and JSON-RPC error `-32020` (`HeaderMismatch`).}}
- {{Reject an unsupported protocol version with HTTP 400 and `UnsupportedProtocolVersionError` that lists the supported versions.}}
- {{Ignore an `Mcp-Session-Id` header and do not issue session IDs.}}

{{Supporting clients that only speak revision 2025-11-25 or earlier would require sessions and additional CORS headers. That is out of scope for the first phase.}}

## {{Deployment on AWS}} {#deployment}

### {{CORS}} {#cors}

{{When an API Gateway HTTP API has a CORS configuration, API Gateway answers OPTIONS itself and ignores CORS headers returned by the integration. The HTTP API in the CLI infrastructure template allows all origins. A CORS policy implemented in the NestJS application therefore never reaches the browser.}}

{{For a Lambda deployment, route the dedicated MCP HTTP API to the Lambda function for that audience. Configure its CORS settings to match `allowedOrigins`. Prefer a separate Lambda function for the MCP API, built from the same application code, with its own reserved concurrency. Requests to the MCP API, including rejected ones, then cannot use up the concurrency of the existing REST routes. The ingress check still applies to that function, because a misconfigured REST API could still invoke it.}}

| {{Setting}} | {{Value}} |
| --- | --- |
| `allowOrigins` | {{The same list as `allowedOrigins`}} |
| `allowMethods` | `POST` |
| `allowHeaders` | `Authorization`, `Content-Type`, `Accept`, `MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name` |
| `allowCredentials` | `false` |

{{Preflight requests are answered without credentials. The application still returns 403 to a POST from an unlisted Origin, so a misconfigured preflight cannot expose data.}}

{{During local development, the global `cors: true` option in the core bootstrap answers preflight requests for all origins. The Origin check in the module still applies to POST requests.}}

### {{Protecting the public endpoint with AWS WAF}} {#aws-waf}

{{To filter public MCP traffic, associate an AWS WAF web ACL with the CloudFront distribution in front of the HTTP API, as shown in the diagram. Managed rules can block matching requests, and rate-based rules can limit excessive traffic to the MCP route. API Gateway supports a direct web ACL association on REST API stages only. An existing Application Load Balancer can also have a regional web ACL.}} [{{AWS WAF supported resources}}](https://docs.aws.amazon.com/waf/latest/developerguide/how-aws-waf-works-resources.html) · [{{API Gateway security features}}](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)

{{Use a custom origin domain, disable the default `execute-api` endpoint, and require proof that each MCP POST came through the intended distribution. Configure CloudFront to add a secret origin header, store its value in AWS Secrets Manager, and set the `cloudfront` exposure so that the wrapper rejects any request without it.}}

{{The wrapper reads the secret values of the versions listed in `versionIds` during initialization. Each deployment fixes the accepted values, and there is no cache or refresh. Initialization starts the read without waiting for it, so the application’s other routes are never delayed. Each read uses a two-second timeout and no SDK retries. An MCP request that arrives while a read is in progress waits for it, up to that timeout or the request deadline, whichever comes first. A wait that ends without the values returns 503, not 504, even at the request deadline. The values are available only when every listed version has been read and holds a value at least 32 characters long. Once they are available, the wrapper never reads them again, and no request depends on Secrets Manager. Until then, the wrapper logs each failed version at error level and returns HTTP 503 at ingress for every MCP request from an API in `allowedApiIds`, before it checks the origin header. On such a request it reads the versions that are still missing or invalid again, at most once every 30 seconds per execution environment, so a read failure, including a partial one during rotation, recovers without a deployment. The value of an existing version cannot be changed, so an invalid value is fixed only by deploying with the ID of a new, valid version. The application’s other routes are not affected, although the API Gateway APIs that serve them invoke the same function. This fails closed for MCP only, and the 5xx alarm reports it.}}

{{Rotate the secret with two deployments. First, add the new value as a new version and deploy the application with both the old and the new version IDs. Next, update the CloudFront origin custom header to the new value and wait until the distribution is deployed. Then deploy the application with only the new version ID. Once that deployment has completed and the invocations already running have finished, which takes at most the Lambda timeout, the old value is rejected. When the old value may have leaked, follow the same steps without delay. Forward the caller’s `Authorization`, `Origin`, MCP and CORS preflight headers. CloudFront cannot allow only POST and OPTIONS, so allow all methods and rely on the module’s 405 for the others. Disable caching on the MCP route. Do not attach a CloudFront response headers policy that adds CORS headers, such as the `CORS_ALLOW_ALL_ORIGINS` policy in the [CDK infrastructure example](/docs/architecture/cdk-infrastructure), because the API applies `allowedOrigins`. Every accepted POST still undergoes user authentication and tool authorization.}} [{{CloudFront origin headers}}](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/add-origin-custom-headers.html)

### {{Responses and timeouts}} {#responses-and-timeouts}

{{The Lambda adapter buffers the whole response, so Server-Sent Events would not reach the client incrementally. Respond to every request with `Content-Type: application/json`. `toolTimeoutMs` is a deadline for the whole request. The wrapper measures it from the request time that API Gateway records in the event, `requestContext.timeEpoch` for an HTTP API and `requestContext.requestTimeEpoch` for a REST API. If its own receipt of the event is earlier, or the event has no request time, it measures from that receipt instead. The deadline therefore covers Lambda initialization on a cold start, the time before the wrapper receives the event, the asynchronous application bootstrap that `createHandler` awaits, authentication, the role resolver, the access policy and the tool. The wrapper starts the deadline before it waits for that bootstrap, and if the deadline passes first, it returns 504 without passing the request to NestJS, as described in [Changes to the core bootstrap](#core-bootstrap-changes). The API Gateway integration timeout is 30 seconds for an HTTP API and 29 seconds by default for a REST API, so the maximum of 22000 leaves at least seven seconds for the response to return through API Gateway. Keep initialization below five seconds, so that a cold start does not use most of the deadline, publish the `Init Duration` from the Lambda report log as a metric, and alarm when it exceeds five seconds. A re-initialization after a failed invocation may not appear as `Init Duration`, so the module also records, for the first request in each execution environment, how long that request waited for initialization: the time from the later of the start of module loading and the API Gateway request time until `ready` resolves. It publishes this as its own initialization metric and alarms on it in the same way. The time that a pre-initialized environment spends waiting for its first request is not included. Set the Lambda timeout at least five seconds above `toolTimeoutMs`. The module also stops the request five seconds before the Lambda invocation would end. In either case the module, not API Gateway or Lambda, ends the request, so the audit log and error log are still written. When the deadline is exceeded at any step, return HTTP 504 as described in [Request handling](#request-handling), except for the origin secret wait at ingress, which returns 503. A module 504 carries JSON-RPC error `-32004`, so the pilot client can tell it from a 504 that API Gateway generates.}}

### {{Changes to the core bootstrap}} {#core-bootstrap-changes}

{{The wrapper needs the following changes to the core bootstrap. Today `createHandler` returns an opaque function that awaits the application bootstrap internally, does not catch a bootstrap failure, and passes `LOG_LEVEL` to the Lambda adapter. The module ships together with these framework changes.}}

- {{**Adapter logger.** By default, `createHandler` gives the Lambda adapter a logger that never writes the event or the response at any log level, in every function, because the events and responses of REST routes also carry credentials and the PAT shown once at issuance. Writing raw events requires the explicit option `logRawEvents: true`, and `createHandler` records in process memory whether it is set. The MCP wrapper and the shared authentication guard check this at startup and refuse to start when it is set, so neither an MCP function nor a function that serves token issuance can log raw events.}}
- {{**Readiness.** The returned handler exposes `ready`, which returns the promise of the current bootstrap attempt. The wrapper reads it for each request, so it always waits for the current attempt. For an MCP request, the wrapper waits for `ready` only until the deadline and calls the inner handler only after `ready` has resolved, so a request whose deadline passes during the bootstrap never reaches NestJS.}}
- {{**Bootstrap failure.** `createHandler` creates the application with `abortOnError: false` and catches a bootstrap failure, so a failure makes the current attempt reject instead of ending the process. `McpModule.register` only stores its options, and the module validates them during the bootstrap. A configuration error, such as an option rejected by the [startup rules](#interfaces) or a wrapper that holds another options object, is permanent: the function starts no new bootstrap, and every MCP request returns 503 with `-32003`. In this document, a configuration that fails to start means this state. Any other failure, such as a dependency that is temporarily unavailable, lets the next invocation start a new bootstrap, at most once every 30 seconds per execution environment, and an attempt that is still in progress is reused. In both cases, the wrapper logs the failure at error level and returns 503 with `-32003` for an MCP request, and the core handler fails every other event of that invocation with an error, so that event sources such as SQS retry it.}}
- {{**Request body.** The global JSON and URL-encoded body parsers skip the MCP route. The module parses the body itself after the Origin check, with the same size limit, so a malformed body returns 400 with JSON-RPC error `-32700` (parse error) and an oversized body returns 413, both with the module’s CORS rule and an audit entry.}}
- {{**Invocation context.** The wrapper, or `createHandler` in a function without the wrapper, enters an AsyncLocalStorage store for each invocation. The core `extractInvokeContext()` and `RequestLogger` read the invocation context from that store, for every event that core handles, instead of from the adapter’s process-wide current invocation. Code that continues after a 504 therefore never reads the tenant or claims of another request, and its log entries carry its own request ID.}}

## {{Integration example}} {#first-integration}

| {{Tool}} | {{Inputs}} | {{Result}} |
| --- | --- | --- |
| `search_knowledge` | `query`, `limit?` | {{IDs, titles, excerpts, update times and source links for published articles in the project. An empty result is a successful search.}} |
| `get_knowledge` | `id` | {{The title, body, update time and source link for a published article in the same project.}} |

{{Both tools declare `requiredScopes: ['read']` and allow any project member. If the application has article categories, both tools declare `dataScopeKeys: ['categoryIds']` and add the category filter to the article query. A token limited to some categories cannot search or open articles in other categories.}}

### {{Search}} {#search}

{{Require a string `query` and search with `query.trim()`. If trimming leaves no characters, return an input error before calling the knowledge query service. A valid term with no matches returns a successful empty list.}}

{{Reuse the published, undeleted, tenant and project filters in a bounded query. Accept integer limits from 1 to 20, defaulting to 10. Pass the validated limit to the ordered query as its row limit. The MCP response only needs the returned page, so this path can omit the total count. Existing callers that consume totals keep their contract.}}

### {{Detail lookup}} {#detail-lookup}

{{Add a query method that takes the project code as a required argument and use it only from the MCP tool. An optional project code would let a single missing argument widen the lookup to the whole tenant. The query filters by tenant code, project code, article ID, publication status and deletion status in the database. Map missing and inaccessible articles to the same tool error.}}

### {{Result size and timestamps}} {#result-size}

{{Return up to 300 Unicode code points per excerpt. Make the detail body limit a tool option with a provisional default of 102,400 code points, and confirm the value by measuring token usage with the pilot client. Include a boolean `truncated` on each result indicating whether the excerpt or body was shortened, and a source link to the complete article.}}

{{Both tools return the required timestamp `updatedAt` as `updatedAt ?? createdAt`. For a published article that has never been edited, this gives clients the creation time.}}

### {{Authentication with personal access tokens}} {#pat}

{{The internal pilot uses a bearer personal access token (PAT) with the `read` scope. Support for the OAuth-based MCP authorization flow is a later step.}}

- {{The application validates the PAT on every MCP request before any other authentication processing. It reads the token by primary key from the regional DynamoDB table that stores revocation, using GetItem with `ConsistentRead: true`, and verifies the token hash, expiry and revocation.}}
- {{The revocation API acknowledges success only after the write completes, so the next request with a revoked token fails.}}
- {{The existing scope guard identifies the MCP endpoint by server-owned route metadata, not by the request path. It does not grant access early. It still applies the tenant restriction and the token's project restriction. Tool access is decided by the module’s [access checks](#default-access-policy), not by this guard.}}
- {{The module’s access checks use the verified PAT identity and current project permissions. They reject a request without a verified PAT identity. A tool call also requires a registered read tool. REST requests keep the existing method checks.}}

{{Deploy the new record reader and audience checks to every API and running version that accepts the shared PATs before enabling issuance. Mark the existing REST routes that accept legacy PATs. Identify old records using trusted issuance data such as a creation time before the cutover. For MCP access, issue a new token with an explicit grant. Once issuance starts, keep these checks in place for the lifetime of the tokens.}}

{{For the pilot, extend the application’s existing PAT issuance API to authorize the requested audience, scopes and tenant or project restrictions against what the issuer may grant. The API authenticates the issuer only with their sign-in session, as described in [Self-service issuance](#self-service-issuance). For a user MCP token, store a versioned grant with `audiences: ['https://mcp.example.com']` alongside the token hash, expiry and restrictions in the same write. Return the credential only after the write succeeds. Every grant issued after cutover uses the current format version and stores `allowedTools` and `dataScope`, as null when not narrowed. After cutover, an existing REST issuance request that omits the audience receives a new-format grant for the server-configured REST audience only, with both fields set to null. Configure that audience on the REST routes that consumed these tokens before cutover and keep their explicit legacy allowance during migration. Reject an explicitly empty audience request with HTTP 400.}}

{{Read the stored grant during the same lookup that verifies the PAT hash, expiry and revocation. Attach its validated audiences and restrictions to the trusted request context. The example helper `readVerifiedPat` reads that result once authentication has admitted the request.}}

```typescript
import { Injectable } from '@nestjs/common'
import type { Request } from 'express'
import type { AccessTokenPrincipal, AccessTokenPrincipalProvider } from '@mbc-cqrs-serverless/mcp'
import { readVerifiedPat } from './pat-auth' // {{Reads the result stored by the authentication middleware}}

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
      allowedTools: pat.allowedTools, // {{The verifier has rejected missing or empty values}}
      dataScope: pat.dataScope,
    }
  }
}
```

{{The helper returns explicit nulls for unrestricted fields and propagates verifier outages. The adapter maps the verified result without another token lookup. REST handlers keep their method and permission checks after the shared audience check.}}

## {{Operations}} {#operations}

| {{Area}} | {{Requirement}} |
| --- | --- |
| {{Audit log}} | {{Write one structured log entry per request, including rejected requests, with the request ID, caller when known, tenant, project, method, tool, outcome, HTTP status, the step that ended the request and duration. For a failure, add the error class. Omit tokens, search terms and article bodies. Record the query length and result count instead of the search term.}} |
| {{Adapter logs}} | {{Today the core `createHandler` passes `LOG_LEVEL` to the Lambda adapter, which at debug level logs each raw event and response, including the `Authorization` header, the CloudFront origin header, search terms and article text. Neither an MCP endpoint nor the token issuance API may log them at any level, because the issuance response contains a secret that is shown only once. The core `createHandler` therefore uses a logger that never writes the event or the response by default, and the MCP wrapper and the shared authentication guard refuse to start when raw event logging is enabled, as described in [Changes to the core bootstrap](#core-bootstrap-changes). Disable data tracing on every API Gateway stage that serves MCP or token issuance, because its execution logs would contain request and response bodies, and keep access logs to fields such as the request ID, status and error type.}} |
| {{Log storage}} | {{Use the application's CloudWatch Logs group and set its retention in the infrastructure code.}} |
| {{Metrics and alarms}} | {{Publish request count, expected tool error count, timeout count and duration per tool, the failure count per step, counts of ingress 404 and Origin 403 rejections, and the Lambda initialization time, the late-completion count, the malformed-grant count, the expired-token cleanup failures, issuance failures and whether the origin secret values are available. For each dedicated API, also publish API Gateway’s own 4XX and 5XX counts, because the module never sees the errors that API Gateway generates. Standard API Gateway metrics have no throttle count, so write a stage access log that includes `$context.status` and `$context.error.responseType`, and publish a throttle count with a metric filter on the entries whose response type is `THROTTLED`. Alarm on an increase in API Gateway 4XX, 5XX and throttle counts, 5xx responses, failures, timeouts, authentication failures and ingress rejections, on an initialization time over five seconds, on any malformed grant, on a cleanup failure or no successful cleanup for 24 hours, on issuance failures, and on origin secret values that stay unavailable. The late-completion count has no alarm because it is a lower bound.}} |
| {{Rate limiting}} | {{Set stage throttling on the dedicated HTTP API or the private REST API. Limits per token are out of scope for the first phase.}} |
| {{Token lifecycle}} | {{Document the limits on self-issued tokens, how users rotate and revoke them, and how administrators revoke a compromised token.}} |

## {{Delivery and acceptance}} {#acceptance}

1. {{Start with the module and `search_knowledge`. Verify tool listing and a successful search from the pilot client using protocol revision 2026-07-28 and a PAT. Deny expired credentials and revoked membership on the next call.}} {{Use a working PAT to call `tools/list` and `tools/call`. Immediately after the revocation API reports success, repeat both with the same PAT. Both requests must fail authentication before tool dispatch, without a delay or retry in the test.}} {{In the HTTP integration test, assert one PAT validation per request and verify that the role resolver and the handler context receive the verified PAT identity.}}
2. {{Verify protocol handling. A request whose `Mcp-Method` or `Mcp-Name` differs from the body returns 400 with `HeaderMismatch`. A request without `MCP-Protocol-Version` or with an unsupported version returns 400. Through CloudFront, GET, DELETE, PUT and PATCH return 405 from the module. A request with an `Mcp-Session-Id` header is processed normally, and the response carries no session ID. A direct origin request with any method except OPTIONS and no origin header returns 404 at ingress, before the method check. OPTIONS is answered by API Gateway’s CORS configuration and never reaches the wrapper. Send malformed JSON and a body over the size limit from an allowed origin, and verify 400 with `-32700` and 413, both with the module’s CORS headers and an audit entry. From an unlisted origin, the same requests return 403 with `-32001`.}}
3. {{Add `get_knowledge` and test with two tenants, two projects within one tenant and a draft article. A user who belongs to both projects must only receive articles for the URL they connected to. Verify this for search and direct lookup by ID.}} {{For an unedited published article, verify that both tools pass output validation and return its creation time in `updatedAt`. After an edit, both must return the recorded update time.}}
4. {{Allow an authenticated client from a configured origin and an authenticated CLI without Origin. Return 403 with JSON-RPC error `-32001` for an unlisted or malformed Origin before invoking any tool. Verify that omitting Origin with an invalid token still fails authentication.}} {{Through the URL that clients use, which is the CloudFront distribution for the `cloudfront` exposure, send a search with the MCP headers from a browser on a permitted origin different from the API origin. Verify that OPTIONS succeeds, the authenticated POST follows and browser JavaScript can read the search result. Verify that a preflight from an unlisted origin receives no `Access-Control-Allow-Origin` header. Through CloudFront, verify that a preflight and a POST from an unlisted origin receive no `Access-Control-Allow-Origin` header. Where the administration endpoint is a private REST API, repeat the preflight checks through the interface VPC endpoint, and verify from a browser that JavaScript can read both a successful POST and an error response, and that responses carry `Vary: Origin`. With one allowed origin, make the stage throttle return 429 and verify that the page can read it. Send `Origin` and the MCP headers with different letter case through the private REST API, and the origin header with different letter case through CloudFront, and verify the same results. With two allowed origins, make the stage throttle return 429 and verify that the pilot client retries twice, reports an error, and that the API Gateway throttle alarm fires. Verify that authentication errors do not increase the throttle count. Through the private REST API, send a POST from an unlisted origin and verify that the 403 carries no `Access-Control-Allow-Origin` header, although the core bootstrap enables CORS for every origin. Through the private REST API, make a cold start exceed `toolTimeoutMs`, and verify that browser JavaScript can read the `-32004` body of the wrapper’s 504 and that the pilot client does not retry it. Through the private REST API, make `ready` reject and verify that browser JavaScript can read the `-32003` body of the wrapper’s 503. In local development, repeat the cold-start 504 check with the `local` exposure.}}
5. {{Give a member of projects A and B an MCP read PAT restricted to A. Listing and search succeed in A and return 403 with `-32001` in B, including a direct call without a prior list. An unregistered tool name returns the same 403 with JSON-RPC error `-32602` as a tool the caller may not use, and the pilot client reports it as an unavailable tool. A non-member’s 403 on `tools/call` carries `-32001` and is reported as access denied. A token without a scope in a tool’s `requiredScopes` does not list that tool, and a direct call returns 403 with `-32602`. On a REST route with a matching REST audience, verify that a REST read PAT cannot perform a write.}}
6. {{Have a user issue their own MCP tokens. A token limited to `search_knowledge` lists only that tool, and a direct `get_knowledge` call returns 403 with `-32602`. A token limited to category X returns no category Y articles in search and returns the not-found tool error for a category Y article ID. After the user loses access to category X, the same token no longer returns its articles, without reissuance.}} {{Verify each response in the issuance table. A project, tool or category outside the user’s current access and an administration audience return 403. An empty tool or data scope list, an unknown data scope key, `allowedTools` with two audiences, narrowing with a REST audience and a lifetime over the maximum return 400. A request over the active-token limit returns 409. With one slot left, send two issuance requests concurrently and verify that exactly one succeeds. Repeat for a user with no counter item yet and a limit of 1. An unknown tool name or audience returns 400. An issuance request authenticated with a narrowed MCP or REST PAT, instead of the user’s sign-in session, returns 401 from the shared authentication guard and issues no token. The same request with a body that parses but fails validation also returns 401, not 400, and with malformed JSON it returns 400 from the body parser. Neither issues a token. Revoke an expired token, then run the cleanup, and verify that the counter decreased only once. With the counter at the limit and an expired token, run the scheduled cleanup concurrently with issuance, and verify that issuance succeeds and the counter decreased only once for that token. Verify that every issued grant, including a REST grant without an audience, stores the current format version with explicit null values for fields it does not narrow. A self-issued token without a tenant and project is rejected with 400, and a `system_admin` who is not a member of the requested project receives 403. Make the expired-token cleanup fail and verify that its failure metric and alarm fire. With the counter at the limit and one of the user’s tokens expired but not yet cleaned up, verify that issuance succeeds. Make that cleanup fail and verify HTTP 503, an error log entry and an increase in the cleanup failure metric. The token list never contains the secret. A user can revoke their own token, and a request to list or revoke another user’s token returns 404. After revocation by the user or an administrator of that tenant, the next request returns 401. An administrator of another tenant cannot revoke the token. Make the token store throttle issuance, and separately make the transaction stay canceled by a conflicting write, and verify 503, an error log entry with the cancellation reasons and an increase in the issuance failure metric. Verify that 409 is returned only when the counter is at the limit. Set `LOG_LEVEL` to `debug` on a REST function that serves the issuance API with the default `createHandler`, separate from the MCP function, issue a token, and verify that neither the function’s logs nor the API Gateway logs contain the secret. Set `logRawEvents: true` on that function and verify that the shared authentication guard refuses to start. A tenant administrator who requests a token with a null tenant receives 403. Make the issuance transaction time out after it commits, and verify that the retry stores exactly one token and returns it. A system administrator can revoke a token without a tenant, and a tenant administrator cannot. Revoking an administrator-issued token leaves the user’s counter unchanged.}}
7. {{Verify that startup fails for each configuration listed in the startup rules: duplicate tool names, an operation other than `read`, an empty `requiredScopes`, no `roleResolver`, an empty `audience`, a `path` without `:tenantCode` or `:projectCode`, no `allowedApiIds`, `allowedApiIds: [undefined]` or `['']`, a blank `audience`, an `allowedOrigins` entry of `*`, one that contains a wildcard and an `http` origin outside local development, a missing `exposure`, a `cloudfront` exposure without an origin header, with an empty header name, with an invalid `secretArn` or with zero or three `versionIds`, a `private-rest-api` exposure with no VPC endpoint IDs or with an empty one, a `local` exposure in a deployed Lambda function, a `toolTimeoutMs` of NaN, 0, -1, 1500.5 or 22001, and `McpCognitoPrincipalProvider` without `cognito`, with a blank `issuer`, or with `allowedAppClientIds` set to `[]` or `['']`, and `requiredEndpointRoles: []`. A tool with empty `requiredRoles` is available to every project member. Verify that a `system_admin` token limited to one tool cannot call another tool. A member who holds `system_admin` only through a group does not bypass `requiredRoles` on `tools/list` or `tools/call`, and a member with direct `system_admin` does. A token whose data scope has a key that a tool does not declare does not list that tool and receives 403 with `-32602` on a direct call. A `system_admin` who is not a member of the project receives 403 on `tools/list`, as does a non-member with a valid unrestricted token. When the role resolver fails, the request returns 503 with `-32003`, no handler runs, an error-level log entry with the step and stack frames is written and the failure metric increases.}} {{Register an access policy that always returns true. A non-member, a member without a required role, and a token outside its `allowedTools` or scopes are still denied on both listing and calls. An access policy whose `canAccess` returns false denies with 403 and `-32001`, and one whose `canUseTool` returns false denies a direct call with 403 and `-32602`. A policy that tries to set `context.principal.dataScope` to null, or to change a tool descriptor’s `requiredRoles`, throws because the objects are frozen. The request returns 500, and the next request still uses the original values. The tool’s injected services keep working. A policy whose `canUseTool` returns false for one tool removes only that tool from `tools/list`, and the list request still succeeds. A policy that throws produces HTTP 500 and an error log entry, for both listing and calls.}}
8. {{Write stored grants of the current format version with `allowedTools` or `dataScope` missing, set to an empty list or object, and with `{ categoryIds: [] }`. Each returns 401 at the verifier on `tools/list` and `tools/call`. A narrowed MCP token returns 401 on a REST route. Send a valid MCP POST to the MCP path through the existing REST API and verify HTTP 404 before authentication, with no PAT lookup. A request without `requestContext.apiId` also returns 404. Repeat with the application’s PAT middleware registered for every route and verify that no token lookup occurs. Send these requests with a credential that the existing REST API’s authorizer accepts, so that they reach the Lambda function. Repeat with path variants in a different case, with a trailing slash, with doubled slashes and with percent-encoding, including an encoded slash inside a parameter, and as a REST API proxy event whose path comes from `pathParameters.proxy`, and verify 404 with no token lookup for each. A request to the MCP path that bypasses the wrapper returns 500 with an error log entry. A stored grant with an audience and no format version or an unknown format version returns 401. For each malformed grant, verify an error log entry with the token ID and the reason, and an increase in the malformed-grant metric. Send a request to another application route through the dedicated MCP API and verify 404 before NestJS. With the application’s catch-all route registered, send the MCP path with doubled slashes, with a leading doubled slash and with a percent-encoded letter through the dedicated MCP API, and verify 404 before NestJS with no other handler running. Send an SQS event to the same function and verify that the wrapper passes it to the inner handler unchanged. Send a checked MCP request followed by an MCP request that bypasses the wrapper, and an SQS event followed by such a request, and verify 500 for the bypassing request each time. Create the wrapper from an options object other than the one given to the module, and verify that the module fails to start and MCP requests return 503. Send a Lambda function URL event and an Application Load Balancer event for the MCP path, and a proxy event without `requestContext.apiId`, and verify 404 for each. In the two-function layout, verify that the REST function starts without the wrapper because its root module does not import `McpModule`, and that a function whose root module imports `McpModule` without the wrapper fails to start.}} {{A verified pre-migration record and an earlier new-format REST grant, both without `allowedTools` and `dataScope`, still succeed on their REST routes.}}
9. {{With more than 20 matches, verify that omitting the limit fetches at most 10 rows and a limit of 1 fetches at most one row from the database. Reject 0, 21 and fractional limits before querying. Test exact and over-limit text lengths, including supplementary Unicode characters, and check the truncation flag and source link.}} {{For empty and whitespace-only queries, assert an input error and zero knowledge database queries. Verify that a padded term yields the same result as its trimmed form and an unmatched valid term yields an empty list.}} {{Make the knowledge database fail, make a handler return output that fails schema validation, and make a handler exceed the tool timeout. Verify HTTP 500, 500 and 504 respectively, with JSON-RPC errors `-32603`, `-32603` and `-32004`, an error-level log entry with the request ID, step and tool name, plus the exception class, `code` and stack frames for the 500 responses and the step running at the deadline for the 504, an increase in the failure and timeout metrics, and an audit entry. Set the Lambda timeout close to the tool timeout and verify that the module still returns 504 with log and audit entries. Verify that the pilot client reports the 500 and 504 responses as errors. Make the database error message contain the search term on its second line, and on a line that looks like a stack frame, and verify that the error log, including the stack frames, does not contain it. Make a handler ignore `context.signal` and reject after the 504 has been sent, and verify that no unhandled rejection occurs. In a warm execution environment that keeps running, verify an error-level log entry with the exception class and stack frames, and an increase in the late-completion metric. A handler that succeeds after the deadline produces a warning entry instead. Make the role resolver succeed only after the deadline and verify 504 with no handler call and no knowledge database query. Make the PAT verifier, the role resolver and the access policy each reject after the deadline, and verify that no unhandled rejection occurs and that a warm environment logs an error-level entry with the step and exception class. Throw an error whose `code` contains the search term, including an uppercase term such as `INTERNAL_ONLY`, and verify that the log shows `other` and not the term. Verify that a pilot client receiving an API Gateway 504 reports it separately from a module 504. Verify that a handler that passes the signal to its database call stops that call at the deadline, and that an abort listener registered on `context.signal` runs. Make a library format the stack before the module logs it, and verify that the log contains `stack unavailable` and no message text. Delay the role resolver so that it uses most of `toolTimeoutMs`, and verify that the request still ends with 504 before the API Gateway timeout. A missing article still returns an expected tool error with HTTP 200. An article outside the token’s data scope returns the identical tool result, and a handler that throws instead returns 500. Verify that audit entries, including those for rejected requests, contain the ending step and status but no token, search term or article body. On a cold start, make the application bootstrap take longer than `toolTimeoutMs`, and verify that the wrapper returns 504 with log and audit entries before the API Gateway timeout, without passing the request to NestJS. Set `LOG_LEVEL` to `debug`, send a search, and verify that the logs contain no token, origin header value, search term or result. Verify that wrapping a handler created with `logRawEvents: true` fails at startup. Register a provider that cannot be resolved, and verify that the process does not exit, that an MCP request returns 503 with `-32003` and an error-level log entry, and that a request to another route and an SQS event fail with an error. Make the bootstrap fail once because a dependency is temporarily unavailable, and verify that the next invocation in the same execution environment succeeds. Make it fail on every attempt and verify that a new attempt starts at most once every 30 seconds. With an invalid option, verify that no new bootstrap starts and every MCP request returns 503. Make a handler write a log entry after its 504 while the next request runs, and verify that the entry carries the request ID of the first request. Verify that `extractInvokeContext()` called by that handler returns the context of the first request.}}
10. {{Verify each endpoint with user and administrator credentials. The user endpoint lists only user tools and rejects a direct call to an admin tool. The admin endpoint rejects a user on both listing and calling. On the admin endpoint, a member without a role in `requiredEndpointRoles` receives 403 with `-32001` on both `tools/list` and `tools/call`. An authorized administrator can read an in-scope draft. Revoke just the draft-reading permission. The tool must disappear from the next list and a direct call must be denied before the handler runs.}} {{Where the administration endpoint is a private REST API, first capture a real event through the interface VPC endpoint and verify that `requestContext.identity.vpceId` holds that endpoint’s ID. Verify that a forged `x-amzn-vpce-id` header does not change the result. Then verify that a request from outside the VPC cannot reach it, even with valid administrator credentials, and that a request through the interface VPC endpoint succeeds. Deploy the same configuration behind a public HTTP API and verify that every request returns 404, because the event has no allowed VPC endpoint ID. From the same VPC, verify that the existing public API is still reachable through the URL its clients use, with private DNS configured as described in [Separate endpoints for users and administrators](#audience-endpoints) for those clients. Verify from a browser that the private API works through its private custom domain name. Verify that the infrastructure code defines the domain name access association, the domain’s resource policy, the base path mapping and the private DNS record.}}
11. {{Where a tool calls another API, verify that the receiving API denies access to a record outside the caller’s scope. With a token limited to category X held by a user who can read X and Y, verify that the other API returns no category Y record. A tool whose receiving API cannot apply the data scope is denied to that token with 403. Where WAF is enabled, verify that a permitted MCP call succeeds through CloudFront, a request matching a test block rule stops at the edge, and a direct origin request with valid user credentials cannot run a tool. A request with a missing or wrong origin header returns 404 with no token lookup, even with the application’s PAT middleware registered for every route. Follow the rotation procedure through the real distribution. Requests succeed at every stage of the procedure. After the final deployment and the Lambda timeout, requests with the old value return 404. Where the MCP API uses a separate function, load it to its reserved concurrency and verify that requests to the existing REST routes still succeed. Make a listed secret version unreadable, and separately give it a 31-character value. Verify that MCP requests return 503, a request to another route through the existing REST API still succeeds, the error is logged and the alarm fires. Restore read access and verify that an MCP request sent at least 30 seconds later succeeds without a deployment. For the 31-character value, verify that MCP stays at 503 until a deployment lists a new, valid version. Make Secrets Manager unreachable, not just unreadable, and verify that initialization takes no longer than without the read, other routes succeed, and MCP returns 503 within about two seconds. Repeat with a `toolTimeoutMs` of 1000 and verify 503, not 504. Make an invocation fail so that the execution environment is initialized again, and verify that the module’s initialization metric records that initialization. Let Lambda initialize an environment ahead of its first request, for example with provisioned concurrency, wait a minute, and verify that the module’s metric does not include the wait. During rotation with two listed versions, make only the new one unreadable at first, and verify the same recovery. Ingress rejections raise their metric and alarm. Make the initialization slower than five seconds and verify that its alarm fires.}}
12. {{Use the existing issuance API to issue a user MCP PAT. Reject a requested admin audience when the issuer lacks that grant. An administrator signed in with their own session can issue an admin MCP PAT for a tenant they administer, and an issuance request authenticated with any PAT returns 401. With the issued user PAT, verify that `tools/list` succeeds and that admin MCP, a REST route with a REST audience, and a legacy REST route without an audience all return 401. Use the same user with permission to read on each route so that only the audience determines the result. On an audience rejection, verify that no authenticated principal or compatibility claims have been attached and no downstream authorization guard has run.}}
13. {{With a newly issued REST PAT, verify a permitted read on its matching REST route and HTTP 401 on MCP. Compare its mapped user ID, scopes and tenant or project restrictions with those of an MCP PAT issued to the same user with equivalent permissions. Repeat using the existing issuance request without an audience after cutover. Verify that issuance succeeds, the stored grant contains only the configured REST audience, the existing REST read succeeds, and MCP returns 401. Verify that an explicitly empty audience returns 400 at issuance.}}
14. {{With a valid pre-migration PAT, verify that the marked REST route still allows a previously permitted read and that MCP and unmarked REST routes return 401. With a new-format PAT whose stored audience grant is missing or empty, verify that even the marked REST route returns 401. A client-supplied principal without a credential returns 401, a verifier outage returns 503 with `-32003`, an error-level log entry for the authentication step and an increase in the failure metric, also with the PAT middleware registered for every route, and the log contains no exception message from the token store, and a matching audience with insufficient permissions returns 403.}}
15. {{For the Cognito integration, verify that a resource-bound access token succeeds on its intended endpoint. With the same authorized caller, verify HTTP 401 on the other endpoint, for an access token with only a valid `client_id` and no `aud`, for an access token with the correct `aud` from an app client that is not in `allowedAppClientIds`, and for an ID token. From a standard MCP client, complete the authorization code exchange with the same resource URI in both requests and verify that the resulting token can call `tools/list` and `search_knowledge` with a `read` scope issued as `https://mcp.example.com/read`. Confirm direct Cognito support only after this exchange succeeds and the signed access token contains the expected `aud`. Send that access token to a REST route and to the issuance API, and verify 401 and that no token is issued. Start the shared authentication guard with an empty `restAppClientIds` and verify that the application fails to start. In an application that does not import the MCP module, verify that an MCP access token returns 401 on a REST route and on the issuance API. Verify that a token from an app client in `restAppClientIds` but not in `issuanceAppClientIds` succeeds on a REST read and returns 401 on the issuance API, that the guard refuses to start with an empty `issuanceAppClientIds` or one that is not a subset of `restAppClientIds`, and that it refuses to start when `restAppClientIds` shares an ID with the MCP module’s `cognito.allowedAppClientIds`.}} {{Verify the scope mapping with a token that also carries `https://other.example.com/read` and `openid`. Only `read` reaches `scopes`, and `allowedTools` and `dataScope` are null. A token that carries only `https://other.example.com/read` and `openid` yields empty `scopes`, and tools that require `read` are denied. Remove the caller’s draft-reading role while the token is still valid. The next `tools/list` no longer shows the draft tool, and a direct call is denied.}}
16. {{After validating the integration, add a registration example to the CLI template for new applications. Command tools that change state would require a separate design covering authorization, user approval and idempotency.}}

## {{Related Documentation}} {#related-documentation}

- [{{MCP server for development tools}}](/docs/mcp-server)
- [{{CQRS flow}}](/docs/architecture/cqrs-flow)
