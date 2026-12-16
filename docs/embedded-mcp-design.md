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

{{When an application already serves users and administrators through separate APIs, register the shared MCP module separately in each API that needs it. Keep each endpoint behind its existing authentication and network controls. Configure the client with the URL and credentials for the intended audience. A private administration API can remain private.}}

![{{Users reach their MCP endpoint through CloudFront, AWS WAF and the HTTP API. Administrators connect through a restricted ingress. Both endpoints enforce access policies.}}](/img/embedded-mcp-architecture.png)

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

{{In this example, the user endpoint exposes published articles. The administration endpoint also permits reading drafts. Each deployment owns its route, tool registry and access policy, even when both use the same application code. The public gateway must not route requests to the administration endpoint, including through a catch-all route.}}

{{Expose each MCP endpoint through its own API Gateway API, separate from the existing REST API, even when both reach the same application code. The MCP API then has its own CORS settings, throttling, AWS WAF rules, custom domain and audience, and the existing REST routes and their clients stay unchanged.}}

{{If a tool needs data from another API, the receiving API verifies a credential issued for that API and enforces the original caller’s permissions on the tenant, project and target record. Use a delegated credential limited to that operation. If delegation is unavailable, expose the tool only on the API that owns the data. A shared administrator credential would give callers the service account’s privileges.}}

## {{Shared access-token contract for MCP and REST}} {#access-token-contract}

{{In the first phase, a protected endpoint registers a provider for its existing authentication mechanism and declares its expected audience. The provider maps the verified caller to the same type for MCP and REST. Each endpoint keeps its own authorization policy.}}

```typescript
export interface AccessTokenPrincipal {
  id: string
  audiences: readonly string[]
  scopes: readonly string[]
  tenantCode: string | null
  projectCode: string | null
  allowedTools: readonly string[] | null // {{Tools this credential may call}}
  dataScope: Readonly<Record<string, readonly string[]>> | null // {{Application-defined data filters}}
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
| {{Malformed or unrecognized record}} | {{Return 401, including when a new-format grant is missing or empty. A failed check ends authentication without falling back to the legacy or JWT path.}} |

{{The application grants an operation only within both the credential’s limits and the caller’s current permissions. For example, a project member whose PAT is restricted to project A cannot use it to read project B, even if they belong to both. An unrestricted tenant or project still requires an application membership check. The query service enforces access to each target record.}}

### {{Narrowing a token below the user’s access}} {#token-restrictions}

{{Users issue their own tokens and can narrow each token below their own access. A token never adds access. Each request is allowed only within the intersection of the token’s grant, the caller’s current roles and data access, and the tool’s requirements. When a user loses a permission, the tokens they issued lose it on the next request without reissuance.}}

| {{Restriction}} | {{Grant field}} | {{Enforced by}} |
| --- | --- | --- |
| {{Tenant and project}} | `tenantCode`, `projectCode` | {{The access policy compares the grant with the tenant and project in the URL.}} |
| {{Scopes}} | `scopes` | {{`canUseTool` requires every scope in the tool’s `requiredScopes`.}} |
| {{Tools}} | `allowedTools` | {{`canUseTool` hides other tools from `tools/list` and denies them on `tools/call`.}} |
| {{Data}} | `dataScope` | {{The query service adds the filters to the record query.}} |

{{The application defines the data scope keys and values for each tool, for example `{ categoryIds: ['faq', 'billing'] }` to limit a token to two article categories. The module passes the data scope to the handler in the request context. The query service applies it as database conditions together with the tenant, project and publication filters. A record outside the data scope returns the same tool error as a missing record. A tool that receives a data scope key it does not support denies the request instead of ignoring the key.}}

{{A null `allowedTools` or `dataScope` means that the token is not narrowed on that dimension. The caller’s current access still applies. Issuance rejects an explicitly empty list with HTTP 400, because an empty list could be read as either no restriction or no access.}}

### {{Token issuance and OAuth support}} {#token-issuance}

{{The pilot uses the application’s existing PAT issuance API and token store with the [audience changes below](#pat). A later, optional framework module would handle PAT issuance, expiry, rotation, revocation and lifecycle auditing. The application decides which audiences, scopes and restrictions each issuer may grant.}}

#### {{Self-service issuance}} {#self-service-issuance}

{{Users issue, list and revoke their own tokens. Issuance checks each requested value against what the user can access at that moment. The tenant and project must be ones the user belongs to. Each tool must be one the user can currently use, and each data scope value must be within the user’s current data access. A request that exceeds the user’s access receives HTTP 403. The issuance API does not narrow it silently.}}

- {{The application sets limits for self-issued tokens, such as a maximum lifetime, a maximum number of active tokens per user and the audiences users may request. Audiences for administration endpoints are not self-service. An administrator grants them.}}
- {{The secret is shown once, at issuance. The token list shows the name, audience, restrictions, creation time, expiry and last use, but never the secret.}}
- {{Administrators can revoke any user’s tokens. When a user leaves a tenant or project, the permission check denies their tokens on the next request, even before they are revoked.}}
- {{Record issuance and revocation in the audit log with the user, grant and expiry, without the secret.}}

{{For a future OAuth integration, the existing authorization server would issue access tokens. The MCP endpoint would act as the resource server, publish protected resource metadata and accept access tokens issued for that resource. The internal PAT pilot can ship independently of this flow.}} [{{MCP authorization specification}}](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)

#### {{Cognito resource binding for MCP}} {#cognito-mcp-audience}

{{For a Cognito integration, the MCP client sends the same canonical resource URI in the `resource` parameter of both the OAuth authorization request and the token request. Use the same URI in the MCP protected resource metadata and endpoint audience configuration. For example, configure the user endpoint with `https://mcp.example.com` and the administration endpoint with `https://admin-mcp.example.com`. At each endpoint, validate the signature, issuer, expiry and `token_use=access`, then require the signed `aud` to match its configured URL exactly. The access policy still checks the caller’s current permissions on that endpoint.}} [{{Cognito resource parameter}}](https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html)

{{If a dedicated MCP route uses an API Gateway JWT authorizer, configure its audience with that resource URL. API Gateway can check `client_id` when `aud` is absent. The MCP verifier must return 401 for a missing or mismatched `aud` even if the gateway accepted the token. A valid app client ID or an ID token cannot satisfy the MCP audience check.}} [{{API Gateway JWT validation}}](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)

{{AWS documents resource binding at the authorization endpoint. Its token endpoint documentation does not list `resource` as a request parameter. Direct interoperability with a standard MCP client is pending the acceptance test below.}} [{{Cognito token endpoint}}](https://docs.aws.amazon.com/cognito/latest/developerguide/token-endpoint.html)

## {{Module registration}} {#registration}

{{The proposed package `@mbc-cqrs-serverless/mcp` adds a Streamable HTTP endpoint to the running NestJS application. The application opts in by importing a dynamic module and registering the tools it wants to expose.}}

{{In this example, the knowledge base application registers the MCP module in its root module. NestJS resolves the tool providers using services exported by `KnowledgeModule`.}}

```typescript
McpModule.register({
  path: 'api/:tenantCode/projects/:projectCode/mcp',
  allowedOrigins: ['https://support.example.com'],
  imports: [KnowledgeModule],
  tools: [SearchKnowledgeTool, GetKnowledgeTool],
  audience: 'https://mcp.example.com',
  principalProvider: KnowledgePatPrincipalProvider,
  roleResolver: KnowledgeRoleResolver, // {{Used by the default access policy}}
})
```

### {{Provisional interfaces}} {#interfaces}

{{A tool and an access policy implement the following interfaces. The names and fields are provisional.}}

```typescript
export interface McpRequestContext {
  requestId: string
  tenantCode: string // {{Taken from the URL after authorization}}
  projectCode: string // {{Taken from the URL after authorization}}
  principal: AccessTokenPrincipal // {{Verified caller}}
  roles: readonly string[] // {{Current roles resolved for this request}}
}

export interface McpAccessRequest {
  requestId: string
  principal: AccessTokenPrincipal // {{Verified caller}}
  tenantCode: string
  projectCode: string
  method: string // {{Validated JSON-RPC method, for example tools/call}}
  tool?: McpToolDefinition // {{Registered tool, for tools/call only}}
}

export interface McpAccessPolicy {
  // {{Return the context, or throw UnauthorizedException or ForbiddenException}}
  authorize(access: McpAccessRequest): Promise<McpRequestContext>
  canUseTool(tool: McpToolDefinition, context: McpRequestContext): Promise<boolean>
}

export interface McpRoleResolver {
  // {{Return the caller’s current roles, or null if the caller is not a member. Throw on a backend failure.}}
  resolveRoles(
    principal: AccessTokenPrincipal,
    tenantCode: string,
    projectCode: string,
  ): Promise<readonly string[] | null>
}

export interface McpToolDefinition<I = unknown, O = unknown> {
  name: string // {{Unique within the endpoint}}
  description: string
  inputSchema: JsonSchema
  outputSchema: JsonSchema
  operation: 'read' // {{Only read tools are accepted in the first phase}}
  requiredScopes: readonly string[] // {{The credential must grant every scope}}
  requiredRoles: readonly string[] // {{The caller must currently hold one of these roles. Empty means any member.}}
  handle(input: I, context: McpRequestContext): Promise<O>
}
```

{{The module rejects duplicate tool names, any operation other than `read` and an empty `requiredScopes` list at startup. Only registered handlers can be invoked.}}

### {{Default access policy}} {#default-access-policy}

{{The module provides `DefaultMcpAccessPolicy`, so an application does not need to write its own authorization code. It is used when `accessPolicy` is omitted. A custom policy must apply at least the same checks.}}

1. {{`authorize` compares the token’s tenant and project restrictions with the URL and returns 403 on a mismatch.}}
2. {{`authorize` asks the `McpRoleResolver` for the caller’s current roles in that tenant and project. A caller who is not a member receives 403. A resolver failure returns 5xx, not 403, so an outage is distinguishable from a denial.}}
3. {{`canUseTool` allows a tool only if it is in `allowedTools` when that list is set, the token grants every scope in `requiredScopes`, and the caller holds one of the `requiredRoles`.}}

{{The resolver reads roles at request time and does not trust roles copied into the token at issuance. Use the same role names as `@Roles` on the REST routes and the same group mapping as the [group role resolver](/docs/authentication#group-based-roles). The [`system_admin` bypass](/docs/authentication#system-admin-bypass) satisfies `requiredRoles` only. It never satisfies the token’s audience, scopes, tool list or data scope.}}

## {{Request handling}} {#request-handling}

{{The module processes each request to the MCP endpoint in the following order. A failure at any step ends the request before any tool runs.}}

1. {{**Method.** Accept POST only. Return HTTP 405 for GET and DELETE, which earlier protocol revisions used for streams and sessions.}}
2. {{**Origin.** The application supplies its permitted browser origins through `allowedOrigins`. A present Origin must match an allowed scheme, host and port. A malformed or unlisted Origin receives HTTP 403. A CLI may omit Origin and goes through the same authentication and authorization.}}
3. {{**Protocol headers.** Validate the headers described in [Protocol compliance](#protocol-compliance) against the request body. Later steps use only the validated values.}}
4. {{**Authentication.** Resolve the principal for this request and verify the endpoint audience as described in the [access-token contract](#access-token-contract). Pass the verified principal to the access policy.}}
5. {{**Authorization.** The access policy checks the verified identity, token scope, current permissions and the tenant and project named in the URL. A denied request receives HTTP 403. The policy runs for every method, including tool listing and calls.}}
6. {{**Dispatch.** The module validates the input against the tool's schema and passes the authorized context to the handler separately from the client arguments. The handler passes the context, including the token’s data scope, to the query service, which applies it when selecting records.}}
7. {{**Result.** The module validates the output against the tool's schema, maps handler errors to tool errors and writes the [audit log](#operations).}}

{{For `tools/list`, apply `canUseTool` to each tool registered on this endpoint and return only the permitted definitions. For `tools/call`, resolve the name in this endpoint’s registry and evaluate the same policy with the caller’s current permissions before dispatch, even for a direct call. Deny by default. The query service also checks access to the requested record. Keep permission-dependent lists out of shared caches.}} [{{MCP tool listing and authorization}}](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#capabilities)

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

{{For a Lambda deployment, route the dedicated MCP HTTP API to the Lambda function for that audience. Configure its CORS settings to match `allowedOrigins`.}}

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

{{Use a custom origin domain, disable the default `execute-api` endpoint, and require proof that each MCP POST came through the intended distribution. For example, CloudFront can set a secret origin header that the application verifies before dispatch. Forward the caller’s `Authorization`, `Origin`, MCP and CORS preflight headers. Allow POST and OPTIONS and disable caching on the MCP route. Every accepted POST still undergoes user authentication and tool authorization.}} [{{CloudFront origin headers}}](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/add-origin-custom-headers.html)

### {{Responses and timeouts}} {#responses-and-timeouts}

{{The Lambda adapter buffers the whole response, so Server-Sent Events would not reach the client incrementally. Respond to every request with `Content-Type: application/json`. Set the tool timeout below the 30-second API Gateway integration timeout and return a tool error when it is exceeded.}}

## {{Integration example}} {#first-integration}

| {{Tool}} | {{Inputs}} | {{Result}} |
| --- | --- | --- |
| `search_knowledge` | `query`, `limit?` | {{IDs, titles, excerpts, update times and source links for published articles in the project. An empty result is a successful search.}} |
| `get_knowledge` | `id` | {{The title, body, update time and source link for a published article in the same project.}} |

{{Both tools declare `requiredScopes: ['read']` and allow any project member. If the application has article categories, both tools accept a `categoryIds` data scope and add it to the article query. A token limited to some categories cannot search or open articles in other categories.}}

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
- {{The scope guard identifies the MCP endpoint by server-owned route metadata, not by the request path. It does not grant access early. It still applies the tenant restriction and the token's project restriction.}}
- {{The access policy uses the verified PAT identity and current project permissions. It rejects a request without a verified PAT identity. A tool call also requires a registered read tool. REST requests keep the existing method checks.}}

{{Deploy the new record reader and audience checks to every API and running version that accepts the shared PATs before enabling issuance. Mark the existing REST routes that accept legacy PATs. Identify old records using trusted issuance data such as a creation time before the cutover. For MCP access, issue a new token with an explicit grant. Once issuance starts, keep these checks in place for the lifetime of the tokens.}}

{{For the pilot, extend the application’s existing PAT issuance API to authorize the requested audience, scopes and tenant or project restrictions against what the issuer may grant. For a user MCP token, store a versioned grant with `audiences: ['https://mcp.example.com']` alongside the token hash, expiry and restrictions in the same write. Return the credential only after the write succeeds. After cutover, an existing REST issuance request that omits the audience receives a new-format grant for the server-configured REST audience only. Configure that audience on the REST routes that consumed these tokens before cutover and keep their explicit legacy allowance during migration. Reject an explicitly empty audience request with HTTP 400.}}

{{Read the stored grant during the same lookup that verifies the PAT hash, expiry and revocation. Attach its validated audiences and restrictions to the trusted request context. The example helper `readVerifiedPat` reads that result once authentication has admitted the request.}}

```typescript
class KnowledgePatPrincipalProvider implements AccessTokenPrincipalProvider {
  async getPrincipal(request: Request): Promise<AccessTokenPrincipal | null> {
    const pat = readVerifiedPat(request)
    if (!pat?.audiences?.length) return null

    return {
      id: pat.userId,
      audiences: pat.audiences,
      scopes: pat.scopes,
      tenantCode: pat.tenantCode,
      projectCode: pat.projectCode,
      allowedTools: pat.allowedTools,
      dataScope: pat.dataScope,
    }
  }
}
```

{{The helper returns explicit nulls for unrestricted fields and propagates verifier outages. The adapter maps the verified result without another token lookup. REST handlers keep their method and permission checks after the shared audience check.}}

## {{Operations}} {#operations}

| {{Area}} | {{Requirement}} |
| --- | --- |
| {{Audit log}} | {{Write one structured log entry per request with the request ID, caller, tenant, project, method, tool, outcome and duration. Omit tokens, search terms and article bodies. Record the query length and result count instead of the search term.}} |
| {{Log storage}} | {{Use the application's CloudWatch Logs group and set its retention in the infrastructure code.}} |
| {{Metrics and alarms}} | {{Publish request count, error count and duration per tool. Alarm on an increase in 5xx responses and authentication failures.}} |
| {{Rate limiting}} | {{Set stage throttling on the dedicated HTTP API. Limits per token are out of scope for the first phase.}} |
| {{Token lifecycle}} | {{Document the limits on self-issued tokens, how users rotate and revoke them, and how administrators revoke a compromised token.}} |

## {{Delivery and acceptance}} {#acceptance}

1. {{Start with the module and `search_knowledge`. Verify tool listing and a successful search from the pilot client using protocol revision 2026-07-28 and a PAT. Deny expired credentials and revoked membership on the next call.}} {{Use a working PAT to call `tools/list` and `tools/call`. Immediately after the revocation API reports success, repeat both with the same PAT. Both requests must fail authentication before tool dispatch, without a delay or retry in the test.}} {{In the HTTP integration test, assert one PAT validation per request and verify that the access policy receives the verified PAT identity.}}
2. {{Verify protocol handling. A request whose `Mcp-Method` or `Mcp-Name` differs from the body returns 400 with `HeaderMismatch`. A request without `MCP-Protocol-Version` or with an unsupported version returns 400. GET and DELETE return 405.}}
3. {{Add `get_knowledge` and test with two tenants, two projects within one tenant and a draft article. A user who belongs to both projects must only receive articles for the URL they connected to. Verify this for search and direct lookup by ID.}} {{For an unedited published article, verify that both tools pass output validation and return its creation time in `updatedAt`. After an edit, both must return the recorded update time.}}
4. {{Allow an authenticated client from a configured origin and an authenticated CLI without Origin. Return 403 for an unlisted or malformed Origin before invoking any tool. Verify that omitting Origin with an invalid token still fails authentication.}} {{Against the deployed dedicated HTTP API, send a search with the MCP headers from a browser on a permitted origin different from the API origin. Verify that OPTIONS succeeds, the authenticated POST follows and browser JavaScript can read the search result. Verify that a preflight from an unlisted origin receives no `Access-Control-Allow-Origin` header.}}
5. {{Give a member of projects A and B an MCP read PAT restricted to A. Listing and search succeed in A and return 403 in B, including a direct call without a prior list. Reject an unregistered tool. On a REST route with a matching REST audience, verify that a REST read PAT cannot perform a write.}}
6. {{Have a user issue their own MCP tokens. A token limited to `search_knowledge` lists only that tool, and a direct `get_knowledge` call returns 403. A token limited to category X returns no category Y articles in search and returns the not-found tool error for a category Y article ID. After the user loses access to category X, the same token no longer returns its articles, without reissuance.}} {{Issuance that requests a project, tool or category outside the user’s current access returns 403. An empty tool or data scope list returns 400, as do a lifetime over the maximum and a request over the active-token limit. The token list never contains the secret. After an administrator revokes the token, the next request returns 401.}}
7. {{Verify that startup fails for a tool without `requiredScopes`. With `DefaultMcpAccessPolicy`, verify that a `system_admin` token limited to one tool cannot call another tool and that a token with an unsupported data scope key is denied. When the role resolver fails, the request returns 5xx and no handler runs.}}
8. {{With more than 20 matches, verify that omitting the limit fetches at most 10 rows and a limit of 1 fetches at most one row from the database. Reject 0, 21 and fractional limits before querying. Test exact and over-limit text lengths, including supplementary Unicode characters, and check the truncation flag and source link.}} {{For empty and whitespace-only queries, assert an input error and zero knowledge database queries. Verify that a padded term yields the same result as its trimmed form and an unmatched valid term yields an empty list.}}
9. {{Verify each endpoint with user and administrator credentials. The user endpoint lists only user tools and rejects a direct call to an admin tool. The admin endpoint rejects a user on both listing and calling. An authorized administrator can read an in-scope draft. Revoke just the draft-reading permission. The tool must disappear from the next list and a direct call must be denied before the handler runs.}}
10. {{Where a tool calls another API, verify that the receiving API denies access to a record outside the caller’s scope. Where WAF is enabled, verify that a permitted MCP call succeeds through CloudFront, a request matching a test block rule stops at the edge, and a direct origin request with valid user credentials cannot run a tool.}}
11. {{Use the existing issuance API to issue a user MCP PAT. Reject a requested admin audience when the issuer lacks that grant. With the issued user PAT, verify that `tools/list` succeeds and that admin MCP, a REST route with a REST audience, and a legacy REST route without an audience all return 401. Use the same user with permission to read on each route so that only the audience determines the result. On an audience rejection, verify that no authenticated principal or compatibility claims have been attached and no downstream authorization guard has run.}}
12. {{With a newly issued REST PAT, verify a permitted read on its matching REST route and HTTP 401 on MCP. Compare its mapped user ID, scopes and tenant or project restrictions with those of an MCP PAT issued to the same user with equivalent permissions. Repeat using the existing issuance request without an audience after cutover. Verify that issuance succeeds, the stored grant contains only the configured REST audience, the existing REST read succeeds, and MCP returns 401. Verify that an explicitly empty audience returns 400 at issuance.}}
13. {{With a valid pre-migration PAT, verify that the marked REST route still allows a previously permitted read and that MCP and unmarked REST routes return 401. With a new-format PAT whose stored audience grant is missing or empty, verify that even the marked REST route returns 401. A client-supplied principal without a credential returns 401, a verifier outage returns 503, and a matching audience with insufficient permissions returns 403.}}
14. {{For the Cognito integration, verify that a resource-bound access token succeeds on its intended endpoint. With the same authorized caller, verify HTTP 401 on the other endpoint, for an access token with only a valid `client_id` and no `aud`, and for an ID token. From a standard MCP client, complete the authorization code exchange with the same resource URI in both requests and verify that the resulting token can call `tools/list`. Confirm direct Cognito support only after this exchange succeeds and the signed access token contains the expected `aud`.}}
15. {{After validating the integration, add a registration example to the CLI template for new applications. Command tools that change state would require a separate design covering authorization, user approval and idempotency.}}

## {{Related Documentation}} {#related-documentation}

- [{{MCP server for development tools}}](/docs/mcp-server)
- [{{CQRS flow}}](/docs/architecture/cqrs-flow)
