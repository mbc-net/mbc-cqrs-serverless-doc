---
description: {{Proposed NestJS module for exposing selected CQRS queries to MCP clients, with AI Support Agent as the first integration.}}
---

# {{Embedding an MCP server in an MBC application (proposal)}}

:::info {{Design status}}
{{This proposal uses a provisional package name and API. The first use case is a support engineer looking up a published procedure for one project and citing its source in a response.}}
:::

## {{Module registration}} {#registration}

{{The proposed package `@mbc-cqrs-serverless/mcp` adds a Streamable HTTP endpoint to the running NestJS application. The application opts in by importing a dynamic module and registering the tools it wants to expose. The existing development MCP server provides framework documentation, code generation and project analysis.}}

{{In the AI Support Agent example, the application imports the following module in its root module. NestJS resolves the registered tool providers using the services exported by `KnowledgeModule`.}}

```typescript
McpModule.register({
  path: 'api/:tenantCode/projects/:projectCode/mcp',
  allowedOrigins: ['https://support.example.com'],
  imports: [KnowledgeModule],
  tools: [SearchKnowledgeTool, GetKnowledgeTool],
  accessPolicy: SupportAgentMcpAccessPolicy,
})
```

## {{Request handling}} {#request-handling}

{{The application supplies its permitted browser origins through `allowedOrigins`. The module checks every incoming request before dispatch. A present Origin must match an allowed scheme, host and port. A malformed or unlisted Origin receives HTTP 403. A CLI may omit Origin and proceeds through the same authentication and authorization checks.}}

{{On the MCP route, handle CORS before the global CORS middleware answers OPTIONS. Use the same allowed origins for preflight and POST responses. A valid preflight may proceed without a PAT and advertises POST plus Authorization, Content-Type and the headers required by the supported MCP revision. For revision 2026-07-28 these include MCP-Protocol-Version, Mcp-Method and Mcp-Name for tool calls. Authenticate and authorize the subsequent POST.}}

1. {{The framework handles the MCP transport, tool discovery, schema validation and error mapping. Each tool declares a unique name, input and output schemas, its operation type and a handler. The module rejects duplicate names at startup. Only registered handlers can be invoked.}}
2. {{For each call the application authenticates the caller. Its access policy checks the verified identity, token scope, current permissions and the tenant and project named in the URL. The handler receives the resulting context separately from the client arguments and passes it to the query service.}}
3. {{The query service applies these constraints when selecting records. The module validates the output and records the request ID, caller, project, tool, outcome and duration. Audit logs omit tokens, search terms and article bodies.}}

## {{First integration}} {#first-integration}

| {{Tool}} | {{Inputs}} | {{Result}} |
| --- | --- | --- |
| `search_knowledge` | `query`, `limit?` | {{IDs, titles, excerpts, update times and source links for published articles in the project. An empty result is a successful search.}} |
| `get_knowledge` | `id` | {{The title, body, update time and source link for a published article in the same project.}} |

{{Require a string `query` and search with `query.trim()`. If trimming leaves no characters, return an input error before calling the knowledge query service. A valid term with no matches returns a successful empty list.}}

{{For search, reuse the published, undeleted tenant and project filters in a bounded query. Accept integer limits from 1 to 20, defaulting to 10. Pass the validated limit to Prisma as `take` on the ordered query. The MCP response only needs the returned page, so this path can omit the total count. Existing callers that consume totals retain their contract.}}

{{For detail lookup, inject the exported `KnowledgeQueryService` and call `getKnowledge(id, tenantCode, context, projectCode)`. Supply the tenant and nonempty project code from the authorized request context. The query filters by both codes, article ID, publication status and deletion status in the database. Map missing and inaccessible articles to the same tool error.}}

{{Return up to 300 Unicode code points per excerpt and 102,400 per detail body. Include a boolean `truncated` on each result indicating whether the excerpt or body was shortened, and a source link to the complete article.}}

{{Both tools return the required timestamp `updatedAt` as `updatedAt ?? createdAt`. For a published article that has never been edited, this gives clients the creation time.}}

{{The internal pilot uses a bearer personal access token (PAT) with the `read` scope. In `PatScopeGuard`, identify the MCP endpoint by server-owned route metadata and delegate only the POST method decision. Continue through the tenant and project restrictions, including the token's project limit. The application checks current project access and the required scope for discovery, listing and calls before dispatch. A tool call also requires a registered read operation. Reject unknown operations and apply the existing method checks to REST requests.}}

{{On each PAT-authenticated MCP request, including on an established connection, `PatAuthMiddleware` calls `PersonalAccessTokenService.validateToken()` before replacing the Authorization header with a synthetic JWT. In that validation step, read the PAT by primary key from the same regional DynamoDB data table that stores `revokedAt`, using GetItem with `ConsistentRead: true`. Verify the token hash, expiry and revocation there. The revocation API acknowledges success after the write completes. The MCP access policy consumes the verified `req.patAuth` and current project permissions. It rejects a missing PAT identity before dispatch.}}

## {{Delivery and acceptance}} {#acceptance}

1. {{Start with the module and `search_knowledge`. Verify tool discovery and a successful search from the intended client. Deny expired credentials and revoked membership on the next call. Choose the supported protocol version and authentication flow with that client.}} {{Use a working PAT to call `tools/list` and `tools/call`. Immediately after the revocation API reports success, repeat both with the same PAT. Both requests must fail authentication before tool dispatch, without a delay or retry in the test.}} {{In the HTTP integration test, assert one PAT validation per authenticated request and verify that the access policy receives the middleware-produced `req.patAuth` after header replacement.}}
2. {{Add `get_knowledge` and test with two tenants, two projects within one tenant and a draft article. A user who belongs to both projects must only receive articles for the URL they connected to. Verify this for search and direct lookup by ID.}} {{For an unedited published article, verify that both tools pass output validation and return its creation time in `updatedAt`. After an edit, both must return the recorded update time.}}
3. {{Allow an authenticated client from a configured origin and an authenticated CLI without Origin. Return 403 for an unlisted or malformed Origin before invoking any tool. Verify that omitting Origin with an invalid token still fails authentication.}} {{From a browser on a permitted origin different from the API origin, send a search with the negotiated MCP headers. Verify that OPTIONS succeeds, the authenticated POST follows and browser JavaScript can read the search result.}}
4. {{Give a member of projects A and B a read PAT restricted to A. Listing and search succeed in A and return 403 in B, including a direct call without a prior list. Also verify that a read PAT cannot perform a REST write or call an unregistered tool.}}
5. {{With more than 20 matches, verify that omitting the limit fetches at most 10 rows and a limit of 1 fetches at most one row from the database. Reject 0, 21 and fractional limits before querying. Test exact and over-limit text lengths, including supplementary Unicode characters, and check the truncation flag and source link.}} {{For empty and whitespace-only queries, assert an input error and zero knowledge database queries. Verify that a padded term yields the same result as its trimmed form and an unmatched valid term yields an empty list.}}
6. {{After validating the integration, add an optional CLI template for new applications. Command tools that change state would require a separate design covering authorization, user approval and idempotency.}}

## {{Related Documentation}} {#related-documentation}

- [{{MCP server for development tools}}](/docs/mcp-server)
- [{{CQRS flow}}](/docs/architecture/cqrs-flow)
