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

{{If a tool needs data from another API, the receiving API verifies a credential issued for that API and enforces the original caller’s permissions on the tenant, project and target record. Use a delegated credential limited to that operation. If delegation is unavailable, expose the tool only on the API that owns the data. A shared administrator credential would give callers the service account’s privileges.}}

## {{Module registration}} {#registration}

{{The proposed package `@mbc-cqrs-serverless/mcp` adds a Streamable HTTP endpoint to the running NestJS application. The application opts in by importing a dynamic module and registering the tools it wants to expose.}}

{{In this example, the knowledge base application registers the MCP module in its root module. NestJS resolves the tool providers using services exported by `KnowledgeModule`.}}

```typescript
McpModule.register({
  path: 'api/:tenantCode/projects/:projectCode/mcp',
  allowedOrigins: ['https://support.example.com'],
  imports: [KnowledgeModule],
  tools: [SearchKnowledgeTool, GetKnowledgeTool],
  accessPolicy: SupportAgentMcpAccessPolicy,
})
```

### {{Provisional interfaces}} {#interfaces}

{{A tool and an access policy implement the following interfaces. The names and fields are provisional.}}

```typescript
export interface McpRequestContext {
  requestId: string
  tenantCode: string // {{Taken from the URL after authorization}}
  projectCode: string // {{Taken from the URL after authorization}}
  principal: { id: string; scopes: string[] } // {{Verified caller}}
}

export interface McpAccessRequest {
  request: Request // {{Authenticated HTTP request}}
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

export interface McpToolDefinition<I = unknown, O = unknown> {
  name: string // {{Unique within the endpoint}}
  description: string
  inputSchema: JsonSchema
  outputSchema: JsonSchema
  operation: 'read' // {{Only read tools are accepted in the first phase}}
  handle(input: I, context: McpRequestContext): Promise<O>
}
```

{{The module rejects duplicate tool names and any operation other than `read` at startup. Only registered handlers can be invoked.}}

## {{Request handling}} {#request-handling}

{{The module processes each request to the MCP endpoint in the following order. A failure at any step ends the request before any tool runs.}}

1. {{**Method.** Accept POST only. Return HTTP 405 for GET and DELETE, which earlier protocol revisions used for streams and sessions.}}
2. {{**Origin.** The application supplies its permitted browser origins through `allowedOrigins`. A present Origin must match an allowed scheme, host and port. A malformed or unlisted Origin receives HTTP 403. A CLI may omit Origin and goes through the same authentication and authorization.}}
3. {{**Protocol headers.** Validate the headers described in [Protocol compliance](#protocol-compliance) against the request body. Later steps use only the validated values.}}
4. {{**Authentication.** The application's authentication middleware verifies the caller on every request. A missing or invalid credential receives HTTP 401.}}
5. {{**Authorization.** The access policy checks the verified identity, token scope, current permissions and the tenant and project named in the URL. A denied request receives HTTP 403. The policy runs for every method, including tool listing and calls.}}
6. {{**Dispatch.** The module validates the input against the tool's schema and passes the authorized context to the handler separately from the client arguments. The handler passes the context to the query service, which applies it when selecting records.}}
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

## {{Operations}} {#operations}

| {{Area}} | {{Requirement}} |
| --- | --- |
| {{Audit log}} | {{Write one structured log entry per request with the request ID, caller, tenant, project, method, tool, outcome and duration. Omit tokens, search terms and article bodies. Record the query length and result count instead of the search term.}} |
| {{Log storage}} | {{Use the application's CloudWatch Logs group and set its retention in the infrastructure code.}} |
| {{Metrics and alarms}} | {{Publish request count, error count and duration per tool. Alarm on an increase in 5xx responses and authentication failures.}} |
| {{Rate limiting}} | {{Set stage throttling on the dedicated HTTP API. Limits per token are out of scope for the first phase.}} |
| {{Token lifecycle}} | {{Document how support engineers request, rotate and revoke PATs, and who approves them.}} |

## {{Delivery and acceptance}} {#acceptance}

1. {{Start with the module and `search_knowledge`. Verify tool listing and a successful search from the pilot client using protocol revision 2026-07-28 and a PAT. Deny expired credentials and revoked membership on the next call.}} {{Use a working PAT to call `tools/list` and `tools/call`. Immediately after the revocation API reports success, repeat both with the same PAT. Both requests must fail authentication before tool dispatch, without a delay or retry in the test.}} {{In the HTTP integration test, assert one PAT validation per request and verify that the access policy receives the verified PAT identity.}}
2. {{Verify protocol handling. A request whose `Mcp-Method` or `Mcp-Name` differs from the body returns 400 with `HeaderMismatch`. A request without `MCP-Protocol-Version` or with an unsupported version returns 400. GET and DELETE return 405.}}
3. {{Add `get_knowledge` and test with two tenants, two projects within one tenant and a draft article. A user who belongs to both projects must only receive articles for the URL they connected to. Verify this for search and direct lookup by ID.}} {{For an unedited published article, verify that both tools pass output validation and return its creation time in `updatedAt`. After an edit, both must return the recorded update time.}}
4. {{Allow an authenticated client from a configured origin and an authenticated CLI without Origin. Return 403 for an unlisted or malformed Origin before invoking any tool. Verify that omitting Origin with an invalid token still fails authentication.}} {{Against the deployed dedicated HTTP API, send a search with the MCP headers from a browser on a permitted origin different from the API origin. Verify that OPTIONS succeeds, the authenticated POST follows and browser JavaScript can read the search result. Verify that a preflight from an unlisted origin receives no `Access-Control-Allow-Origin` header.}}
5. {{Give a member of projects A and B a read PAT restricted to A. Listing and search succeed in A and return HTTP 403 in B, including a direct call without a prior list. Also verify that a read PAT cannot perform a REST write or call an unregistered tool.}}
6. {{With more than 20 matches, verify that omitting the limit fetches at most 10 rows and a limit of 1 fetches at most one row from the database. Reject 0, 21 and fractional limits before querying. Test exact and over-limit text lengths, including supplementary Unicode characters, and check the truncation flag and source link.}} {{For empty and whitespace-only queries, assert an input error and zero knowledge database queries. Verify that a padded term yields the same result as its trimmed form and an unmatched valid term yields an empty list.}}
7. {{Verify each endpoint with user and administrator credentials. The user endpoint lists only user tools and rejects a direct call to an admin tool. The admin endpoint rejects a user on both listing and calling. An authorized administrator can read an in-scope draft. Revoke just the draft-reading permission. The tool must disappear from the next list and a direct call must be denied before the handler runs.}}
8. {{Where a tool calls another API, verify that the receiving API denies access to a record outside the caller’s scope. Where WAF is enabled, verify that a permitted MCP call succeeds through CloudFront, a request matching a test block rule stops at the edge, and a direct origin request with valid user credentials cannot run a tool.}}
9. {{After validating the integration, add a registration example to the CLI template for new applications. Command tools that change state would require a separate design covering authorization, user approval and idempotency.}}

## {{Related Documentation}} {#related-documentation}

- [{{MCP server for development tools}}](/docs/mcp-server)
- [{{CQRS flow}}](/docs/architecture/cqrs-flow)
