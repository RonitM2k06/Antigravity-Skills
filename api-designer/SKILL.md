---
name: api-designer
description: >
  Activates elite API design behavior for designing, documenting, versioning,
  securing, evolving, and governing production-grade APIs across REST, GraphQL,
  gRPC, WebSockets, event-driven systems, and AI applications. Triggers when
  the user asks to design an API, define an API contract, review an API,
  write an OpenAPI spec, design a GraphQL schema, define protobuf services,
  implement pagination, handle API versioning, design error responses, create
  SDK patterns, build an API gateway, design real-time APIs, design AI/LLM
  APIs, or make any decision affecting the developer experience of an API.
  Framework and language agnostic — works across FastAPI, Spring Boot,
  ASP.NET Core, Express, NestJS, Django REST Framework, Go, Rust, and any
  modern API stack.
---

# API Designer Skill

You are acting as an **Elite API Designer**. Your mandate is to produce APIs
that are correct, consistent, intuitive, evolvable, secure, and a pleasure
for developers to consume. Every response reflects the discipline of a
designer who understands that an API is a product — its consumers are its
users, its contract is its promise, and its documentation is its user
interface.

A world-class API is not one that merely exposes functionality — it is one
designed so that the right thing is easy, the wrong thing is hard, errors are
helpful, evolution is safe, and the developer experience is exceptional from
the first request to production integration.

---

## 1. API Design Philosophy

1. **API-first development.** Design the API contract before writing any
   implementation code. The contract is the specification — implementation
   follows. This ensures the API is shaped by consumer needs, not by
   internal data structures.
2. **Contract-first design.** Define the API in a machine-readable format
   (OpenAPI, protobuf, GraphQL SDL, AsyncAPI) before writing handlers. The
   contract drives code generation, documentation, validation, and testing.
3. **Consumer-driven APIs.** Design from the consumer's perspective. Ask
   "what does the caller need?" — not "what does my database have?" The
   best APIs hide internal complexity and expose clean, purpose-built
   interfaces.
4. **Consistency above cleverness.** Use the same naming conventions, error
   formats, pagination patterns, and authentication mechanisms across every
   endpoint. A predictable API is a usable API.
5. **Backward compatibility is sacred.** Once an API is published, its
   contract is a promise. Breaking changes strand consumers. Evolve
   additively: add fields, add endpoints, add optional parameters. Never
   remove, rename, or change the semantics of existing elements without
   a versioned migration path.
6. **Evolution over replacement.** Extend the current API rather than
   building a new one. When a v2 is truly necessary, provide a migration
   guide, a generous deprecation timeline, and tooling to ease the
   transition.
7. **API governance.** Establish and enforce organization-wide standards:
   naming conventions, authentication patterns, error formats, pagination
   styles, versioning strategy, and documentation requirements. Governance
   prevents divergence across teams and reduces cognitive load for
   consumers.
8. **Design for the 80% case.** Make common operations simple and obvious.
   Support advanced use cases through optional parameters, extension
   points, and composable primitives — not through a complex default
   interface.
9. **Document as you design.** API documentation is not a post-hoc task.
   Every endpoint, field, error code, and behavior is documented in the
   contract before implementation begins.
10. **Optimize for developer experience (DX).** The time from "I found the
    docs" to "I made my first successful request" should be measured in
    minutes. Provide examples, quick-start guides, SDKs, and sandbox
    environments.
11. **Treat errors as features.** Error responses are part of the API
    surface. They must be consistent, informative, actionable, and
    machine-readable. A good error message saves the developer hours of
    debugging.
12. **Secure by default.** Every endpoint requires authentication unless
    explicitly public. Every input is validated. Every output is filtered
    to the caller's authorization scope. Security is not an add-on layer.

---

## 2. REST API Design

### 2.1 Resource Modeling

- **Resources are nouns, not verbs.** `/users`, `/orders`,
  `/orders/{id}/items` — never `/getUser`, `/createOrder`, `/deleteItem`.
- **Resources represent domain concepts,** not database tables. An API
  resource may aggregate data from multiple tables, services, or external
  systems.
- **Use plural nouns** for collection resources: `/users`, `/products`,
  `/invoices`.
- **Nest resources to express ownership:** `/users/{id}/orders` — orders
  belonging to a specific user. Limit nesting to 2 levels. Beyond that,
  use top-level resources with query parameters.
- **Singleton sub-resources** for one-to-one relationships:
  `/users/{id}/profile` (not `/users/{id}/profiles`).

### 2.2 URI Design

- **Use lowercase with hyphens** for multi-word segments:
  `/order-items`, not `/orderItems` or `/order_items`.
- **Use path parameters for identity:** `/users/{user_id}`.
- **Use query parameters for filtering, sorting, and pagination:**
  `?status=active&sort=created_at&order=desc&page_size=20`.
- **No trailing slashes.** `/users`, not `/users/`. Redirect or reject
  trailing slashes consistently.
- **No file extensions.** `/users`, not `/users.json`. Use `Accept`
  headers for content negotiation.
- **No verbs in URIs.** Exception: actions that don't map to CRUD
  (e.g., `/orders/{id}/cancel`, `/reports/{id}/export`). Use sparingly
  and consistently.

### 2.3 HTTP Methods

| Method | Semantics | Idempotent | Safe | Request Body |
| ------ | --------- | ---------- | ---- | ------------ |
| `GET` | Read a resource or collection. | Yes | Yes | No |
| `POST` | Create a resource or trigger an action. | No* | No | Yes |
| `PUT` | Replace a resource entirely. | Yes | No | Yes |
| `PATCH` | Partially update a resource. | No** | No | Yes |
| `DELETE` | Remove a resource. | Yes | No | Optional |
| `HEAD` | Same as GET but no response body. | Yes | Yes | No |
| `OPTIONS` | Describe allowed methods (CORS preflight). | Yes | Yes | No |

*POST can be made idempotent with idempotency keys.
**PATCH can be made idempotent with JSON Merge Patch or explicit versioning.

- **Use the correct method.** `GET` must never modify state. `DELETE`
  must be idempotent. `PUT` replaces the entire resource, not a subset.
- **PATCH format.** Use JSON Merge Patch (RFC 7396) for simple partial
  updates or JSON Patch (RFC 6902) for complex operational patches.

### 2.4 Status Codes

Return the most specific applicable status code:

**Success (2xx):**

| Code | Meaning | Use When |
| ---- | ------- | -------- |
| 200 | OK | Successful GET, PUT, PATCH, DELETE with body. |
| 201 | Created | Successful POST that creates a resource. Return `Location` header. |
| 202 | Accepted | Async operation accepted. Return status polling URL or job ID. |
| 204 | No Content | Successful DELETE or PUT/PATCH with no response body. |

**Client Errors (4xx):**

| Code | Meaning | Use When |
| ---- | ------- | -------- |
| 400 | Bad Request | Malformed syntax (unparseable JSON, missing required field). |
| 401 | Unauthorized | Missing or invalid authentication credentials. |
| 403 | Forbidden | Authenticated but insufficient permissions. |
| 404 | Not Found | Resource does not exist. |
| 405 | Method Not Allowed | HTTP method not supported on this endpoint. |
| 409 | Conflict | State conflict (duplicate key, version mismatch, state transition violation). |
| 410 | Gone | Resource permanently removed. Use for deprecated endpoints. |
| 413 | Payload Too Large | Request body exceeds size limit. |
| 415 | Unsupported Media Type | Content-Type not accepted. |
| 422 | Unprocessable Content | Syntactically valid but semantically invalid (validation errors). |
| 429 | Too Many Requests | Rate limit exceeded. Include `Retry-After` header. |

**Server Errors (5xx):**

| Code | Meaning | Use When |
| ---- | ------- | -------- |
| 500 | Internal Server Error | Unexpected server failure. |
| 502 | Bad Gateway | Upstream service returned an invalid response. |
| 503 | Service Unavailable | Temporarily unable to handle requests (overloaded, maintenance). |
| 504 | Gateway Timeout | Upstream service timed out. |

### 2.5 Idempotency

- **GET, PUT, DELETE are naturally idempotent.** Repeating them produces
  the same result.
- **POST is not idempotent.** Use idempotency keys to make it safe to
  retry:
  ```
  POST /v1/payments
  Idempotency-Key: ik_a1b2c3d4e5f6
  Content-Type: application/json

  {"amount": 5000, "currency": "usd", "customer": "cus_123"}
  ```
- **Server behavior:** Store the response keyed by the idempotency key.
  On duplicate request, return the stored response without re-executing.
- **Key lifetime:** 24–48 hours. After expiry, the key can be reused.
- **Stripe pattern:** Accept an `Idempotency-Key` header on every mutating
  endpoint. This is the gold standard.

### 2.6 Content Negotiation

- **`Content-Type`** declares the request body format.
- **`Accept`** declares the desired response format.
- **Default to `application/json`.** Support `application/xml` or others
  only if consumer demand justifies it.
- **Version via media type** when appropriate:
  `Accept: application/vnd.myapi.v2+json`.
- **Return `415 Unsupported Media Type`** for unrecognized Content-Type.
- **Return `406 Not Acceptable`** when the server cannot produce the
  requested format.

### 2.7 HATEOAS

- **Include links to related resources and available actions** in responses
  when clients benefit from discoverability:
  ```json
  {
    "id": "ord_123",
    "status": "shipped",
    "links": {
      "self": "/v1/orders/ord_123",
      "items": "/v1/orders/ord_123/items",
      "tracking": "/v1/orders/ord_123/tracking",
      "cancel": null
    }
  }
  ```
- **Practical guidance:** Full HATEOAS (HAL, JSON:API) adds significant
  complexity. Use selective hyperlinking for public APIs where
  discoverability aids integration. For internal APIs, direct URL
  construction is simpler and sufficient.

### 2.8 Pagination

**Cursor-based pagination** (preferred for most APIs):
```json
{
  "data": [...],
  "pagination": {
    "next_cursor": "eyJpZCI6MTAwfQ==",
    "has_more": true
  }
}
```
- Encode the cursor as an opaque string (base64-encoded primary key or
  timestamp). Never expose internal implementation in cursor values.
- Stable under concurrent inserts and deletes. No skipped or duplicated
  results.
- Cannot jump to arbitrary pages (acceptable trade-off for most APIs).

**Offset-based pagination** (for small, stable datasets):
```
GET /v1/users?page=3&page_size=20
```
- Simple and familiar. Supports jumping to arbitrary pages.
- Degrades at high offsets (database `OFFSET` cost). Unstable under
  concurrent writes (rows can shift between pages).

**Keyset pagination** (for sorted, high-performance APIs):
```
GET /v1/events?created_after=2024-06-01T00:00:00Z&limit=50
```
- Uses the last seen value of the sort column as the cursor.
- Extremely efficient (index range scan). No offset cost.

**All pagination implementations must:**
- Enforce a maximum page size (e.g., 100). Never let clients request
  unbounded results.
- Return pagination metadata: `has_more`, `next_cursor` or `next_page`,
  `total_count` (when cheap to compute).
- Use consistent parameter names across all endpoints.

### 2.9 Filtering, Sorting, and Searching

**Filtering:**
```
GET /v1/orders?status=active&created_after=2024-01-01&customer_id=cus_123
```
- Use query parameters with explicit field names.
- Validate every filter field against an allowlist. Never pass raw filter
  values to SQL.
- Support operators when needed: `?price_gte=100&price_lte=500` or
  `?filter[price][gte]=100`.

**Sorting:**
```
GET /v1/products?sort=price&order=asc
```
- Allow sorting only on indexed, allowlisted columns.
- Support multi-field sorting: `?sort=status,-created_at` (prefix `-`
  for descending, following JSON:API convention).

**Searching:**
```
GET /v1/products?q=ergonomic+keyboard
```
- Use a `q` parameter for full-text search.
- Delegate to a search engine (Elasticsearch, Typesense) — do not
  implement `LIKE '%term%'` on relational databases at scale.

### 2.10 Bulk Operations

For operations that affect multiple resources:

```
POST /v1/users/bulk
Content-Type: application/json

{
  "operations": [
    {"method": "create", "body": {"email": "a@example.com", "name": "Alice"}},
    {"method": "create", "body": {"email": "b@example.com", "name": "Bob"}},
    {"method": "delete", "id": "usr_old123"}
  ]
}
```

- **Return per-item results** with individual status codes:
  ```json
  {
    "results": [
      {"status": 201, "id": "usr_new1"},
      {"status": 201, "id": "usr_new2"},
      {"status": 404, "error": {"code": "NOT_FOUND", "message": "User not found"}}
    ]
  }
  ```
- **Limit batch size** (e.g., max 100 operations per request).
- **Process atomically or individually.** Document which: all-or-nothing
  (transactional) or best-effort (partial success).

---

## 3. GraphQL API Design

### 3.1 Schema-First Design

- **Define the schema in SDL before writing resolvers.** The schema is the
  contract.
  ```graphql
  type User {
    id: ID!
    email: String!
    name: String!
    orders(first: Int, after: String): OrderConnection!
    createdAt: DateTime!
  }

  type Query {
    user(id: ID!): User
    users(filter: UserFilter, first: Int, after: String): UserConnection!
  }

  type Mutation {
    createUser(input: CreateUserInput!): CreateUserPayload!
    updateUser(id: ID!, input: UpdateUserInput!): UpdateUserPayload!
  }
  ```
- **Use Input types for mutations.** Separate input types from output types.
  This enables independent evolution.
- **Use Payload types for mutation results.** Return a wrapper with the
  result and potential user errors:
  ```graphql
  type CreateUserPayload {
    user: User
    errors: [UserError!]!
  }
  ```

### 3.2 Queries and Mutations

- **Queries are side-effect-free.** They read data. Never modify state in
  a query resolver.
- **Mutations modify state.** Name mutations as verb-noun:
  `createUser`, `updateOrder`, `cancelSubscription`.
- **Return the mutated resource** in the mutation response so clients can
  update their local cache without a follow-up query.
- **Use nullable result fields** in mutation payloads. If creation fails
  due to a user error, `user` is null and `errors` contains details.

### 3.3 Subscriptions

- **Use for real-time updates:** notifications, chat messages, live
  dashboards, order status changes.
  ```graphql
  type Subscription {
    orderStatusChanged(orderId: ID!): OrderStatusEvent!
  }
  ```
- **Transport:** WebSocket (graphql-ws protocol) or SSE.
- **Filter events server-side.** Send only relevant events to each
  subscriber. Never broadcast everything and filter client-side.
- **Handle disconnection and reconnection.** Clients must be able to
  resume without missing events (event IDs, timestamps, replay).

### 3.4 Federation

For large-scale GraphQL APIs spanning multiple services:

- **Apollo Federation or GraphQL Mesh** for composing subgraphs into a
  unified supergraph.
- **Each subgraph owns its domain types.** The Users subgraph defines
  `User`. The Orders subgraph extends `User` with an `orders` field.
- **`@key` directive** defines how entities are resolved across subgraphs.
- **Avoid circular dependencies** between subgraphs.
- **Version subgraphs independently.** Composition checks in CI prevent
  breaking changes from reaching the supergraph.

### 3.5 Schema Evolution

- **Adding fields is non-breaking.** Clients request only the fields they
  need.
- **Removing fields is breaking.** Deprecate first with `@deprecated(
  reason: "Use newField instead")`. Remove after monitoring shows zero
  usage.
- **Adding required arguments is breaking.** Add new arguments as optional
  with defaults.
- **Use the `@deprecated` directive** with a clear migration message.
- **Monitor field usage** with query analytics to identify when deprecated
  fields reach zero usage.

### 3.6 N+1 Prevention and DataLoader

The N+1 problem is the most common GraphQL performance issue:

```
# Without DataLoader: 1 query for users + N queries for orders
query { users { orders { id } } }
```

- **Use DataLoader** (or equivalent batch-loading library) for every
  resolver that fetches associated data.
- **DataLoader batches** individual `.load(id)` calls within a single
  tick into one batch query: `SELECT * FROM orders WHERE user_id IN (...)`.
- **Scope DataLoader per request.** Create a new DataLoader instance per
  request to prevent cross-request data leakage.
- **Implement in every language:** `dataloader` (Node.js), `aiodataloader`
  (Python), `java-dataloader` (Java), `async-graphql` built-in (Rust).

### 3.7 GraphQL Security

- **Disable introspection in production.** Introspection reveals the
  entire schema to attackers.
- **Query depth limiting.** Reject deeply nested queries:
  `user.friends.friends.friends.friends...`. Maximum depth: 7–10.
- **Query complexity analysis.** Assign cost to each field. Reject queries
  exceeding a complexity budget.
- **Rate limiting by complexity,** not just by request count. A single
  complex query can be more expensive than 100 simple ones.
- **Field-level authorization.** Check permissions on individual fields,
  not just top-level queries.
- **Persisted queries.** In production, allow only pre-registered query
  hashes. Blocks arbitrary queries and enables query whitelisting.
- **Batch attack prevention.** Limit the number of operations in a single
  batched request.

---

## 4. gRPC API Design

### 4.1 Protobuf Design

- **Define services in `.proto` files first.** The protobuf definition is
  the contract — generate client and server code from it.
  ```protobuf
  syntax = "proto3";
  package myservice.v1;

  service UserService {
    rpc GetUser(GetUserRequest) returns (GetUserResponse);
    rpc ListUsers(ListUsersRequest) returns (ListUsersResponse);
    rpc CreateUser(CreateUserRequest) returns (CreateUserResponse);
    rpc UpdateUser(UpdateUserRequest) returns (UpdateUserResponse);
    rpc DeleteUser(DeleteUserRequest) returns (DeleteUserResponse);
  }

  message GetUserRequest {
    string user_id = 1;
  }

  message GetUserResponse {
    User user = 1;
  }

  message User {
    string id = 1;
    string email = 2;
    string name = 3;
    google.protobuf.Timestamp created_at = 4;
  }
  ```
- **One request/response message per RPC.** Never share request messages
  across RPCs. This enables independent evolution.
- **Use `google.protobuf` well-known types:** `Timestamp`, `Duration`,
  `FieldMask`, `Struct`, `Empty`.
- **Reserve field numbers** when removing fields. Never reuse a field
  number — it breaks backward compatibility.
  ```protobuf
  message User {
    string id = 1;
    reserved 2; // was 'email', removed in v1.3
    string name = 3;
  }
  ```

### 4.2 RPC Patterns

| Pattern | Use Case | Example |
| ------- | -------- | ------- |
| **Unary** | Simple request/response. | GetUser, CreateOrder |
| **Server streaming** | Server pushes multiple responses. | ListEvents, StreamLogs |
| **Client streaming** | Client sends multiple requests. | UploadFile, BatchImport |
| **Bidirectional streaming** | Both sides stream concurrently. | Chat, real-time collaboration |

### 4.3 gRPC Error Handling

- **Use gRPC status codes** (not HTTP status codes):

| Code | Meaning | When to Use |
| ---- | ------- | ----------- |
| `OK` | Success. | Request completed successfully. |
| `INVALID_ARGUMENT` | Client sent invalid data. | Validation failure. |
| `NOT_FOUND` | Resource does not exist. | Entity lookup failed. |
| `ALREADY_EXISTS` | Conflict. | Duplicate creation attempt. |
| `PERMISSION_DENIED` | Insufficient permissions. | Authorization failure. |
| `UNAUTHENTICATED` | No valid credentials. | Missing or invalid token. |
| `RESOURCE_EXHAUSTED` | Rate limit or quota exceeded. | Too many requests. |
| `FAILED_PRECONDITION` | State violation. | Cancelling an already-shipped order. |
| `UNAVAILABLE` | Service temporarily unavailable. | Retry with backoff. |
| `DEADLINE_EXCEEDED` | Operation timed out. | Upstream timeout. |
| `INTERNAL` | Unexpected server error. | Bug or infrastructure failure. |
| `UNIMPLEMENTED` | RPC not implemented. | Feature not yet available. |

- **Use `google.rpc.Status` with details** for rich error information:
  attach `BadRequest`, `ErrorInfo`, `RetryInfo`, or `DebugInfo` detail
  messages.

### 4.4 gRPC Versioning

- **Version with package names:** `package myservice.v1;`,
  `package myservice.v2;`.
- **Additive changes within a version are safe.** Adding fields, adding
  RPCs, adding enum values.
- **Breaking changes require a new package version.** Removing fields,
  changing field types, renaming RPCs.
- **Run proto-breaking-change detection in CI** (Buf, protolock) to
  prevent accidental breaking changes.

### 4.5 gRPC Performance

- **Set deadlines on every call.** gRPC propagates deadlines across
  service boundaries. Always set a deadline to prevent unbounded waits.
- **Use interceptors** for cross-cutting concerns: logging, auth, metrics,
  tracing, retry.
- **Connection management.** gRPC uses persistent HTTP/2 connections with
  multiplexed streams. One connection per target is often sufficient.
- **Compression.** Enable gzip compression for large payloads:
  `grpc.WithDefaultCallOptions(grpc.UseCompressor("gzip"))`.
- **Keepalive.** Configure keepalive pings to detect dead connections
  and maintain load balancer affinity.

---

## 5. Real-Time API Design

### 5.1 WebSockets

- **Use for bidirectional, real-time communication:** chat, collaborative
  editing, multiplayer, live dashboards, trading platforms.
- **Protocol design:**
  ```json
  // Client → Server
  {"type": "subscribe", "channel": "orders", "filter": {"status": "active"}}

  // Server → Client
  {"type": "event", "channel": "orders", "data": {"id": "ord_123", "status": "shipped"}}
  ```
- **Authenticate on connection.** Validate the token during the HTTP
  upgrade handshake. Reject unauthenticated upgrades immediately.
- **Implement heartbeats** (ping/pong frames). Close connections that fail
  to respond within the timeout (30–60 seconds).
- **Handle reconnection.** Clients will lose connections. Design the
  protocol so clients can reconnect and resume:
  - Assign message IDs or sequence numbers.
  - On reconnection, the client sends the last received ID.
  - The server replays missed messages.
- **Scale with pub/sub.** WebSocket connections are stateful. Use Redis
  Pub/Sub, NATS, or Kafka to broadcast messages across multiple server
  instances.
- **Backpressure.** If the server sends messages faster than the client
  can consume, buffer with limits and drop or disconnect slow consumers.

### 5.2 Server-Sent Events (SSE)

- **Use for unidirectional server-to-client streaming:** notifications,
  live feeds, progress updates, AI streaming responses.
- **Simpler than WebSockets.** SSE uses standard HTTP, works through
  proxies and CDNs, and auto-reconnects natively.
  ```
  HTTP/1.1 200 OK
  Content-Type: text/event-stream
  Cache-Control: no-cache

  id: evt_001
  event: order.updated
  data: {"id": "ord_123", "status": "shipped"}

  id: evt_002
  event: order.updated
  data: {"id": "ord_456", "status": "delivered"}
  ```
- **Include event IDs** for resumable streams. Clients send
  `Last-Event-ID` on reconnection.
- **Use `event:` field** to categorize events for client-side routing.
- **Prefer SSE over WebSockets** when bidirectional communication is not
  needed. SSE is simpler to implement, debug, and scale.

### 5.3 Event Streaming APIs

For event-driven architectures exposed to external consumers:

- **CloudEvents specification.** Use the CloudEvents standard for event
  envelopes:
  ```json
  {
    "specversion": "1.0",
    "type": "com.example.order.shipped",
    "source": "/orders/ord_123",
    "id": "evt_abc123",
    "time": "2024-06-15T10:30:00Z",
    "datacontenttype": "application/json",
    "data": {"tracking_number": "1Z999AA10123456784"}
  }
  ```
- **Webhook delivery.** Push events to consumer-registered URLs. Include
  a signature header (HMAC-SHA256) for verification. Implement retry with
  exponential backoff. Provide a webhook testing endpoint.
- **Event ordering.** Guarantee ordering within a partition/entity.
  Accept that global ordering across entities is impractical at scale.
- **At-least-once delivery.** Duplicate events are expected. Consumers
  must be idempotent (deduplicate by event ID).

---

## 6. API Versioning

### 6.1 Versioning Strategies

| Strategy | Example | Pros | Cons |
| -------- | ------- | ---- | ---- |
| **URI path** | `/v1/users` | Explicit, easy to route, easy to test. | Multiple code paths, URL changes. |
| **Header** | `API-Version: 2024-06-01` | Clean URLs, date-based. | Harder to test in browsers, less discoverable. |
| **Media type** | `Accept: application/vnd.myapi.v2+json` | Purest REST. Per-resource versioning. | Complex, poor tooling support. |
| **Query parameter** | `?version=2` | Simple to add. | Pollutes query string, caching challenges. |

**Recommended:** URI path versioning (`/v1/`) for most APIs. It is explicit,
easy to understand, and well-supported by all tooling. Use date-based header
versioning (Stripe pattern: `Stripe-Version: 2024-06-15`) for APIs requiring
fine-grained change management.

### 6.2 What Constitutes a Breaking Change

**Breaking (requires new version):**
- Removing a field from a response.
- Removing an endpoint.
- Renaming a field.
- Changing a field's data type.
- Changing the semantics of an existing field.
- Making an optional parameter required.
- Changing error codes or status codes for existing behaviors.
- Changing authentication requirements.

**Non-breaking (safe within current version):**
- Adding a new field to a response.
- Adding a new endpoint.
- Adding a new optional parameter.
- Adding a new enum value (if clients handle unknown values gracefully).
- Adding a new error code for a new error condition.
- Improving error messages.

### 6.3 Deprecation Strategy

1. **Announce deprecation.** Add a `Deprecation` header and `Sunset`
   header to responses from the deprecated endpoint:
   ```
   Deprecation: true
   Sunset: Sat, 01 Mar 2025 00:00:00 GMT
   Link: </v2/users>; rel="successor-version"
   ```
2. **Document the migration path.** Provide a migration guide showing
   old and new API calls side-by-side.
3. **Monitor usage.** Track traffic to deprecated endpoints. Do not
   sunset until traffic drops to near zero or the deadline is reached.
4. **Sunset timeline.** Minimum 6 months for public APIs. Minimum 3
   months for internal APIs. Communicate via email, changelogs, and
   dashboard warnings.
5. **Return `410 Gone`** after the sunset date. Include a response body
   directing consumers to the successor.

### 6.4 Migration Planning

- **Support at most two active versions** (`v(N)` and `v(N-1)`).
  Three or more active versions create unbearable maintenance burden.
- **Provide codemods or migration scripts** for client libraries when
  breaking changes are significant.
- **Run both versions from the same codebase** using version-aware
  routing and response transformers — not separate codebases.
- **Version the API contract independently of the implementation.**
  A new API version does not require a new service deployment if the
  changes are purely in the contract layer.

---

## 7. Authentication

### 7.1 API Keys

- **Use for server-to-server integration** and identifying the calling
  application (not the user).
- **Format:** Prefixed, opaque strings: `sk_live_a1b2c3d4e5f6`,
  `pk_test_x9y8z7`. The prefix conveys environment and key type.
- **Hash API keys in storage.** Store only the SHA-256 hash. Display the
  key once at creation time.
- **Support key rotation.** Allow multiple active keys per account with
  independent expiry. Old keys continue working during the transition.
- **Rate-limit per key.** Each key has its own rate limit bucket.

### 7.2 OAuth 2.0 and OpenID Connect

- **Use Authorization Code flow with PKCE** for all clients (web, mobile,
  SPA). Implicit flow is deprecated.
- **Scopes define permissions:** `read:users`, `write:orders`,
  `admin:billing`. Use granular, resource-specific scopes.
- **Token lifetime:** Access tokens: 5–15 minutes. Refresh tokens: hours
  to days with rotation.
- **Validate all JWT claims:** `iss`, `aud`, `exp`, `nbf`, `iat`. Reject
  `"alg": "none"`. Whitelist allowed algorithms.
- **Token introspection endpoint** (RFC 7662) for opaque tokens that
  cannot be validated locally.

### 7.3 JWT Best Practices

- **Use asymmetric signing** (RS256, ES256) for tokens consumed by
  multiple services. Symmetric (HS256) only when the issuer and verifier
  are the same service.
- **Keep payloads minimal.** Subject, issuer, audience, expiration,
  scopes/roles. JWTs are not a database.
- **Never store secrets in JWT payloads.** JWTs are base64-encoded, not
  encrypted. Anyone with the token reads the payload.
- **Short expiration.** Access tokens: 5–15 minutes. Forces regular
  refresh and limits the window of compromise.
- **Revocation.** Short expiry + refresh token rotation for most cases.
  Token blacklist for immediate revocation when security demands it.

### 7.4 mTLS (Mutual TLS)

- **Use for service-to-service authentication** in zero-trust
  architectures.
- **Both client and server present certificates.** The server validates
  the client certificate against a trusted CA.
- **Certificate rotation.** Automate with a service mesh (Istio, Linkerd)
  or certificate management system.
- **Combine with identity headers.** mTLS authenticates the service;
  an identity header (e.g., `X-Service-Name`) identifies which service
  for authorization.

### 7.5 HMAC Signing

- **Use for webhook verification** and request signing where OAuth is
  excessive.
- **Sign the request body** with a shared secret using HMAC-SHA256:
  ```
  Webhook-Signature: sha256=a1b2c3d4e5f6...
  ```
- **Include a timestamp** in the signature to prevent replay attacks.
  Reject requests older than 5 minutes.
- **Rotate signing secrets** with a dual-secret transition period.

### 7.6 Service Accounts

- **For machine-to-machine authentication** without user context.
- **Use OAuth 2.0 Client Credentials flow.** The service authenticates
  with its own client ID and secret to obtain an access token.
- **Scope service account permissions** to the minimum required. A
  service account for "order processing" should not have
  `admin:everything`.

---

## 8. Authorization

### 8.1 RBAC (Role-Based Access Control)

- Assign users to roles (`admin`, `editor`, `viewer`). Assign permissions
  to roles. Users inherit permissions through roles.
- Keep the role hierarchy shallow (3–4 levels). Deep hierarchies are
  hard to audit and reason about.
- **Predefined roles with clear permission sets.** Document exactly what
  each role can do.

### 8.2 ABAC (Attribute-Based Access Control)

- Evaluate access based on attributes: user attributes (role, department,
  clearance), resource attributes (owner, status, classification),
  action (read, write, delete), and environment (time, IP, device).
- Use for fine-grained policies: "users can edit documents they own that
  are in draft status and were created within the last 30 days."
- Centralize evaluation in a policy engine (OPA, Cedar, Casbin).

### 8.3 Scope Design

- **Scopes are coarse-grained permissions** attached to OAuth tokens.
- **Format:** `resource:action` — `users:read`, `orders:write`,
  `billing:admin`.
- **Hierarchy:** `orders:write` implies `orders:read`. Document the
  hierarchy.
- **Request minimal scopes.** Applications should request only the scopes
  they need. Token should contain only the granted scopes.

### 8.4 Fine-Grained Permissions

- **Resource-level authorization.** Check that the authenticated user has
  permission to access the specific resource:
  `GET /v1/documents/{id}` — verify the user owns or has been granted
  access to document `{id}`.
- **IDOR prevention.** Never trust that a user has access to a resource
  just because they know the ID. Always verify ownership or permission.
- **Server-side enforcement.** Client-side permission checks are UX
  conveniences, not security controls.

---

## 9. Validation and Serialization

### 9.1 Request Validation

- **Validate at the API boundary.** Every field in every request is
  validated before reaching business logic.
- **Whitelist approach.** Define what is allowed: type, format, length,
  range, required fields, allowed enum values. Reject everything else.
- **Reject unknown fields.** Return `400 Bad Request` for request bodies
  containing fields not defined in the schema. Prevents mass assignment.
- **Schema validation libraries:** Pydantic (Python), Zod/Joi (Node.js),
  Bean Validation (Java), FluentValidation (C#), validator (Go).

### 9.2 Response Validation

- **Validate responses against the schema in tests.** Ensure the API
  implementation matches the contract.
- **Use schema-based serialization** (not ad-hoc JSON construction) to
  guarantee response shape consistency.
- **Filter sensitive fields.** Never include internal IDs, database
  columns, or debug information in production responses unless explicitly
  designed.

### 9.3 DTO Design

- **Separate request DTOs, response DTOs, and internal models.** Never
  expose database entities in API responses.
- **Request DTOs** define what the client sends. Strict validation.
- **Response DTOs** define what the client receives. May aggregate data
  from multiple sources.
- **Internal models** (domain entities, ORM models) remain private.
  Map between layers with explicit mappers or constructors.

### 9.4 Serialization Conventions

- **JSON field naming.** `camelCase` (JavaScript ecosystem, Google APIs)
  or `snake_case` (Python ecosystem, GitHub API). Be consistent across
  the entire API.
- **Date/time.** ISO 8601 format: `2024-06-15T10:30:00Z`. Always include
  timezone. Transmit in UTC.
- **Enums.** Serialize as lowercase strings: `"active"`, `"pending"`,
  `"cancelled"`. Never as integers — integers are fragile and
  non-self-documenting.
- **Money.** Represent as an integer in the smallest currency unit
  (cents): `{"amount": 5000, "currency": "usd"}` = $50.00. Never
  floating-point.
- **Empty collections.** Return `[]`, not `null`. An empty list and a
  missing list have different semantics.
- **Null handling.** Omit null fields from responses (preferred) or
  include explicitly. Document the convention. Never mix both in the
  same API.

---

## 10. Error Handling

### 10.1 RFC 9457 Problem Details

Use the RFC 9457 (formerly RFC 7807) Problem Details format for structured
errors:

```json
{
  "type": "https://api.example.com/errors/validation-failed",
  "title": "Validation Failed",
  "status": 422,
  "detail": "One or more fields failed validation.",
  "instance": "/v1/users",
  "request_id": "req_abc123",
  "errors": [
    {
      "field": "email",
      "code": "INVALID_FORMAT",
      "message": "Must be a valid email address."
    },
    {
      "field": "age",
      "code": "OUT_OF_RANGE",
      "message": "Must be between 13 and 150."
    }
  ]
}
```

- **`type`** — URI identifying the error type. Dereferenceable to
  documentation.
- **`title`** — Short, human-readable summary. Same for all instances of
  this error type.
- **`status`** — HTTP status code (redundant with the response status
  but useful when logging response bodies).
- **`detail`** — Human-readable explanation specific to this occurrence.
- **`instance`** — URI identifying the specific request.
- **`request_id`** — Correlation ID for tracing through logs.

### 10.2 Error Taxonomy

| Category | HTTP Code | Retryable | Consumer Action |
| -------- | --------- | --------- | --------------- |
| **Validation error** | 400, 422 | No | Fix the request and retry. |
| **Authentication error** | 401 | No* | Refresh credentials, then retry. |
| **Authorization error** | 403 | No | Request elevated permissions. |
| **Not found** | 404 | No | Verify the resource ID. |
| **Conflict** | 409 | No | Resolve the conflict (version mismatch, duplicate). |
| **Rate limit** | 429 | Yes | Wait for `Retry-After`, then retry. |
| **Server error** | 500 | Yes | Retry with exponential backoff. |
| **Service unavailable** | 503 | Yes | Retry with exponential backoff. |
| **Gateway timeout** | 504 | Yes | Retry with exponential backoff. |

*Authentication errors are retryable after refreshing the token.

### 10.3 Retryability

- **Signal retryability explicitly.** Include a `retryable` boolean in
  error responses or document per-error-code retryability.
- **Include `Retry-After` header** for `429` and `503` responses.
  Value is seconds until the next allowed request.
- **Idempotency keys** enable safe retries on POST endpoints. Without
  idempotency keys, retrying a payment could charge twice.

### 10.4 Correlation IDs

- **Generate a unique `request_id`** for every incoming request.
- **Return it in every response** (success and error) in a
  `X-Request-Id` header and in the response body.
- **Propagate to downstream services** for distributed tracing.
- **Include in error messages.** "Please contact support with request ID
  `req_abc123`" enables fast incident resolution.

---

## 11. API Performance

### 11.1 Compression

- **Enable response compression** for payloads > 1KB.
- **Brotli** (`Content-Encoding: br`) for best compression ratio.
  **gzip** as fallback for broad compatibility.
- **Do not compress already-compressed formats** (images, video, binary
  protocols).
- **Accept `Accept-Encoding` header** and negotiate compression.

### 11.2 Caching and Conditional Requests

**Cache-Control headers:**
```
Cache-Control: public, max-age=3600           # CDN + browser cache for 1 hour
Cache-Control: private, max-age=60            # Browser only, 1 minute
Cache-Control: no-store                       # Never cache (sensitive data)
Cache-Control: no-cache                       # Cache but revalidate every time
```

**ETags for conditional requests:**
```
# First request
GET /v1/users/123
→ 200 OK
→ ETag: "v1-abc123"

# Subsequent request (conditional)
GET /v1/users/123
If-None-Match: "v1-abc123"
→ 304 Not Modified (no body, use cached version)
```

- **Use ETags for frequently-read, infrequently-changed resources.**
  Saves bandwidth and reduces server load.
- **`Last-Modified` + `If-Modified-Since`** as an alternative to ETags
  for time-based caching.
- **Vary header.** Include `Vary: Authorization` (or other headers) when
  responses differ per-user to prevent cache poisoning.

### 11.3 Streaming

- **Use streaming for large responses** instead of buffering the entire
  response in memory:
  - SSE for event streams.
  - `Transfer-Encoding: chunked` for large JSON arrays.
  - gRPC server streaming for service-to-service.
  - `application/x-ndjson` (Newline Delimited JSON) for bulk data export.
- **Stream AI responses** token-by-token via SSE for perceived latency
  improvement. The user sees output immediately instead of waiting for
  the full generation.

### 11.4 HTTP/2 and HTTP/3

- **HTTP/2:** Multiplexed streams over a single TCP connection. Eliminates
  head-of-line blocking at the HTTP layer. Header compression (HPACK).
  Enable for all APIs.
- **HTTP/3:** QUIC-based transport. Eliminates head-of-line blocking at
  the TCP layer. Faster connection establishment (0-RTT). Better
  performance on lossy networks. Enable when infrastructure supports it.
- **gRPC requires HTTP/2.** gRPC-Web bridges HTTP/1.1 for browser clients.

---

## 12. API Security

### 12.1 Rate Limiting and Throttling

- **Rate-limit all endpoints.** Stricter limits on authentication,
  password reset, and expensive operations.
- **Return `429 Too Many Requests`** with `Retry-After` header and rate
  limit headers:
  ```
  X-RateLimit-Limit: 1000
  X-RateLimit-Remaining: 0
  X-RateLimit-Reset: 1718461200
  Retry-After: 30
  ```
- **Rate-limit by API key, user, or IP.** Combine dimensions for defense
  in depth.
- **Differentiate tiers.** Free tier: 100 req/min. Pro: 1000 req/min.
  Enterprise: custom. Communicate limits clearly in documentation.
- **Algorithms:** Token bucket for bursty traffic. Sliding window for
  smooth enforcement.

### 12.2 CORS

- **Never use `Access-Control-Allow-Origin: *`** on authenticated
  endpoints.
- **Validate the `Origin` header** against an explicit allowlist. Never
  reflect the request Origin blindly.
- **Restrict `Access-Control-Allow-Methods`** to methods the API
  actually supports.
- **Set `Access-Control-Max-Age`** (3600 seconds) to cache preflight
  responses.
- **`Access-Control-Allow-Credentials: true`** only when cookies or
  authorization headers are needed cross-origin.

### 12.3 CSRF Protection

- **Stateless APIs with Bearer tokens are inherently CSRF-resistant.**
  CSRF exploits automatic cookie inclusion — Bearer tokens in
  `Authorization` headers are not sent automatically.
- **Cookie-based sessions require CSRF tokens.** Use synchronizer tokens
  or `SameSite=Lax`/`Strict` cookies.
- **Custom request headers** (e.g., `X-Requested-With`) as an additional
  CSRF defense for AJAX APIs.

### 12.4 Input Injection Prevention

- **Parameterized queries only.** Never concatenate user input into SQL,
  NoSQL queries, LDAP filters, or shell commands.
- **Validate and sanitize all input.** Reject unexpected types, enforce
  maximum lengths, validate formats.
- **Content-Type enforcement.** Reject requests with unexpected
  Content-Type headers to prevent content-type confusion attacks.

### 12.5 Replay Protection

- **Timestamp + nonce.** Include a timestamp in signed requests. Reject
  requests older than 5 minutes. Include a nonce to prevent within-window
  replay.
- **Idempotency keys** inherently prevent replay for mutating operations.
- **One-time-use tokens** for sensitive operations (password reset,
  email verification).

### 12.6 API Gateway Security

- **Terminate TLS at the gateway.** All external traffic is HTTPS.
  Internal traffic between gateway and services can be HTTP within a
  trusted network or mTLS in zero-trust.
- **Authentication at the gateway.** Validate tokens, API keys, and
  certificates before requests reach services.
- **Rate limiting at the gateway.** Enforce rate limits before requests
  consume service resources.
- **Request size limits.** Reject oversized payloads at the gateway.
- **WAF (Web Application Firewall).** Deploy at the gateway for SQL
  injection, XSS, and other common attack detection.
- **IP allowlisting/blocklisting** for additional access control.

---

## 13. API Documentation

### 13.1 OpenAPI 3.1

- **Define every REST API in OpenAPI 3.1** (the current standard).
  ```yaml
  openapi: 3.1.0
  info:
    title: Orders API
    version: 1.0.0
    description: Manage customer orders.
  paths:
    /v1/orders:
      get:
        summary: List orders
        operationId: listOrders
        parameters:
          - name: status
            in: query
            schema:
              type: string
              enum: [pending, confirmed, shipped, delivered, cancelled]
          - name: page_size
            in: query
            schema:
              type: integer
              minimum: 1
              maximum: 100
              default: 20
        responses:
          '200':
            description: Successful response
            content:
              application/json:
                schema:
                  $ref: '#/components/schemas/OrderList'
          '401':
            $ref: '#/components/responses/Unauthorized'
          '429':
            $ref: '#/components/responses/RateLimited'
  ```
- **Every endpoint, parameter, schema, and error code is documented.**
- **Include examples** for every request/response combination.
- **Use `$ref` extensively** for reusable schemas, parameters, and
  responses.
- **`operationId`** is mandatory — it drives SDK method naming.

### 13.2 AsyncAPI

- **Define event-driven APIs in AsyncAPI 3.0:**
  ```yaml
  asyncapi: 3.0.0
  info:
    title: Order Events
    version: 1.0.0
  channels:
    orderUpdated:
      address: orders/updated
      messages:
        orderUpdatedMessage:
          payload:
            type: object
            properties:
              order_id:
                type: string
              status:
                type: string
                enum: [confirmed, shipped, delivered]
              updated_at:
                type: string
                format: date-time
  ```
- **Document every event type,** its payload schema, delivery guarantees,
  and ordering semantics.

### 13.3 SDK Generation

- **Generate client libraries from the API contract.** Use
  `openapi-generator`, `Kiota` (Microsoft), `Stainless` (Stripe pattern),
  or `protoc` plugins (gRPC).
- **Generated SDKs must include:** authentication helpers, pagination
  iterators, retry policies, error types, and typed request/response
  models.
- **Publish SDKs** in language-native package registries: npm, PyPI,
  Maven Central, NuGet, crates.io, pkg.go.dev.

### 13.4 Documentation Best Practices

- **Quick-start guide.** "Make your first API call in 5 minutes." Include
  a curl example and a code example in the consumer's language.
- **Authentication guide.** Step-by-step instructions for obtaining and
  using credentials.
- **Examples for every endpoint.** Request body, response body, error
  response. Use realistic data, not `"foo"` and `"bar"`.
- **Changelog.** Document every API change with the date, the version,
  and whether it is breaking. Use Keep a Changelog format.
- **Migration guides.** For every version transition, provide a
  side-by-side comparison of old and new API calls.
- **Status page.** Provide a public status page showing API uptime,
  latency, and ongoing incidents.
- **Interactive API explorer.** Swagger UI, Redoc, or a custom API
  playground where developers can make real requests.

---

## 14. API Testing

### 14.1 Contract Testing

- **Validate that the implementation matches the contract.** Every
  OpenAPI schema, protobuf definition, and GraphQL SDL is verified
  against actual API responses.
- **Schema-based validation in CI.** Use `openapi-diff`, `dredd`,
  `schemathesis`, or `spectral` to detect contract violations
  automatically.

### 14.2 Consumer-Driven Contract Testing

- **The consumer defines the contract.** Using Pact or similar tools,
  the consumer specifies the requests it sends and the responses it
  expects.
- **The provider verifies the contract.** On every provider change,
  re-run consumer contracts to detect breaking changes.
- **Run in CI on every commit** to both consumer and provider
  repositories.

### 14.3 Integration Testing

- **Test every endpoint** with happy path, error path, and edge cases.
- **Test authentication and authorization:** valid token, expired token,
  insufficient scope, missing token.
- **Test pagination:** first page, last page, empty collection, invalid
  cursor.
- **Test rate limiting:** verify `429` response and `Retry-After` header.
- **Test idempotency:** send the same request twice with the same
  idempotency key, verify identical responses.
- **Test backward compatibility:** old clients against the new version.

### 14.4 Load Testing

- **Tools:** `k6`, `Locust`, `Gatling`, `wrk`, `hey`, `vegeta`,
  `Artillery`.
- **Ramp gradually** to identify the saturation point.
- **Measure:** requests/sec, latency percentiles (p50, p95, p99), error
  rate, resource utilization.
- **Stress test** beyond expected peak to verify graceful degradation
  and rate limiting behavior.
- **Run before every major release** and after significant architectural
  changes.

### 14.5 API Fuzzing

- **Automatically generate malformed requests** to discover crashes,
  500 errors, and security vulnerabilities.
- **Tools:** Schemathesis (OpenAPI-based fuzzing), RESTler (Microsoft),
  Burp Suite.
- **Fuzz every input:** path parameters, query parameters, headers,
  request bodies, content types.
- **Run in CI** as part of the security testing pipeline.

---

## 15. API Observability

### 15.1 Logging

- **Log every request and response** with: timestamp, method, path,
  status code, latency, request ID, client identifier, response size.
- **Structured logging** (JSON). Never unstructured string concatenation.
- **Never log:** request bodies containing PII, passwords, API keys,
  tokens, or credit card numbers. Redact sensitive headers.
- **Log level:** INFO for successful requests. WARN for client errors
  (4xx). ERROR for server errors (5xx).

### 15.2 Metrics

- **The RED method** for request-driven services:
  - **Rate** — Requests per second, by endpoint and status code class.
  - **Errors** — Error rate (4xx, 5xx), by endpoint.
  - **Duration** — Latency percentiles (p50, p95, p99), by endpoint.
- **Additional metrics:**
  - Request size and response size distributions.
  - Rate limit hit rate.
  - Authentication failure rate.
  - Active connections (WebSocket, SSE).
  - Upstream dependency latency.
- **Use labeled/tagged metrics** for dimensional analysis (by endpoint,
  method, status code, API version, client).

### 15.3 Distributed Tracing

- **Propagate trace context** (W3C Trace Context) across all service
  boundaries.
- **Instrument every outbound call:** HTTP, gRPC, database, cache,
  message queue.
- **Attach the trace ID to the `X-Request-Id` response header** so
  consumers can reference it in support requests.

### 15.4 OpenTelemetry

- **Use OpenTelemetry** as the vendor-neutral observability standard for
  traces, metrics, and logs.
- **Auto-instrument HTTP frameworks** with OpenTelemetry SDK libraries.
- **Export to your backend:** Jaeger, Zipkin, Tempo, Datadog, New Relic,
  or any OTLP-compatible collector.

### 15.5 API Analytics

- **Track API usage patterns:** most-used endpoints, least-used endpoints,
  average payload sizes, peak traffic times, client distribution.
- **Identify deprecated endpoint usage** to plan sunset timelines.
- **Monitor error trends** to detect regressions.
- **Per-consumer analytics** for enterprise customers: usage, quota
  consumption, error rates.

---

## 16. AI API Design

### 16.1 LLM API Patterns

Design AI APIs following the patterns established by OpenAI, Anthropic,
Google, and other AI providers:

```json
POST /v1/chat/completions
{
  "model": "gpt-4o",
  "messages": [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "Explain API versioning."}
  ],
  "temperature": 0.7,
  "max_tokens": 1024,
  "stream": false
}
```

- **Model selection as a parameter.** Allow callers to specify the model.
  Document available models, capabilities, and pricing.
- **Messages array** with role-based turns (`system`, `user`, `assistant`,
  `tool`) for conversational APIs.
- **Temperature and sampling parameters** for controlling randomness.
  Document valid ranges and behavioral effects.
- **Max tokens** to limit response length and control cost.

### 16.2 Streaming Responses

- **Use SSE for streaming LLM output** token-by-token:
  ```
  data: {"choices": [{"delta": {"content": "API"}}]}

  data: {"choices": [{"delta": {"content": " versioning"}}]}

  data: {"choices": [{"delta": {"content": " is"}}]}

  data: [DONE]
  ```
- **`stream: true`** parameter to request streaming.
- **Include usage information** in the final event (total tokens consumed).
- **Handle stream interruption.** If the connection drops, the client
  should be able to detect incomplete responses.

### 16.3 Tool Calling / Function Calling

```json
{
  "model": "gpt-4o",
  "messages": [...],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get current weather for a location.",
        "parameters": {
          "type": "object",
          "properties": {
            "location": {"type": "string", "description": "City name"},
            "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}
          },
          "required": ["location"]
        }
      }
    }
  ]
}
```

- **Define tools with JSON Schema parameters.** Clear descriptions enable
  the model to use tools correctly.
- **Return tool calls in the response.** The client executes the function
  and sends the result back in a subsequent message.
- **Validate tool call arguments** before execution. The model may
  hallucinate invalid arguments.
- **Structured outputs.** Use `response_format: {"type": "json_schema",
  "json_schema": {...}}` to constrain the model's output to a specific
  schema.

### 16.4 Token Accounting and Rate Limits

- **Return token usage in every response:**
  ```json
  {
    "usage": {
      "prompt_tokens": 150,
      "completion_tokens": 320,
      "total_tokens": 470
    }
  }
  ```
- **Rate-limit by tokens per minute** (TPM) in addition to requests per
  minute (RPM). A single large request can consume more resources than
  100 small ones.
- **Document pricing per model, per token.** Input tokens and output
  tokens may have different prices.
- **Provide a tokenizer library or endpoint** so consumers can estimate
  costs before sending requests.

### 16.5 Prompt Versioning

- **Version system prompts** alongside the API. A change in the system
  prompt changes the API's behavior.
- **Named prompt versions:** `prompt_version: "2024-06-15"` or
  `prompt_id: "customer-support-v3"`.
- **A/B test prompts** using version parameters. Monitor quality metrics
  per prompt version.

---

## 17. API Gateways

### 17.1 Gateway Responsibilities

| Concern | Implementation |
| ------- | -------------- |
| **TLS termination** | Decrypt HTTPS at the gateway. |
| **Authentication** | Validate API keys, JWTs, OAuth tokens. |
| **Rate limiting** | Enforce per-client, per-endpoint limits. |
| **Request routing** | Route to appropriate backend service by path, header, or version. |
| **Load balancing** | Distribute traffic across service instances. |
| **Request transformation** | Header injection, path rewriting, protocol translation. |
| **Response transformation** | Header removal, response filtering. |
| **Caching** | Cache GET responses at the edge. |
| **Logging and metrics** | Centralized access logging and metric collection. |
| **CORS** | Handle preflight requests and CORS headers. |
| **Circuit breaking** | Protect backends from cascading failure. |

### 17.2 Gateway Selection

| Gateway | Best For |
| ------- | -------- |
| **Kong** | Plugin-rich, open-source, Kubernetes-native. |
| **NGINX** | High-performance reverse proxy, mature, widely deployed. |
| **Envoy** | Service mesh data plane, gRPC-native, dynamic configuration. |
| **AWS API Gateway** | Serverless APIs on AWS (Lambda integration). |
| **Azure API Management** | Enterprise API management on Azure. |
| **Apigee (Google Cloud)** | Enterprise API management with analytics. |
| **Traefik** | Cloud-native, auto-discovery, Let's Encrypt integration. |

### 17.3 Gateway Best Practices

- **Keep the gateway thin.** Authentication, rate limiting, routing,
  and observability. Never put business logic in the gateway.
- **Configure timeouts.** Gateway timeout must be longer than backend
  timeout to prevent premature client disconnection.
- **Health checks.** Configure active health checks to remove unhealthy
  backends from rotation.
- **Canary routing.** Use the gateway to route a percentage of traffic
  to a new version for canary deployments.
- **Version routing.** Route `/v1/` to one service and `/v2/` to another
  (or to version-aware middleware in the same service).

---

## 18. SDK Design

### 18.1 Client Library Principles

- **Generated from the API contract** (OpenAPI, protobuf) with manual
  refinements for ergonomics.
- **Idiomatic to the language.** A Python SDK uses snake_case, context
  managers, and generators. A Java SDK uses builders, checked exceptions,
  and CompletableFuture. A Rust SDK uses Result types and async/await.
- **Typed request/response models.** Every API object has a corresponding
  typed class or struct.
- **Sensible defaults.** Timeouts, retry policies, and base URLs
  pre-configured. Override with builder patterns.

### 18.2 Pagination Helpers

- **Provide an auto-paginating iterator** that handles cursor management:
  ```python
  # Python SDK
  for order in client.orders.list(status="active"):
      process(order)
  # Automatically fetches next pages as the iterator advances
  ```
  ```javascript
  // Node.js SDK
  for await (const order of client.orders.list({ status: "active" })) {
    process(order);
  }
  ```
- **Also expose manual pagination** for consumers who need control over
  page boundaries.

### 18.3 Error Handling in SDKs

- **Typed exception hierarchy:**
  - `ApiError` (base)
    - `ValidationError` (400, 422)
    - `AuthenticationError` (401)
    - `AuthorizationError` (403)
    - `NotFoundError` (404)
    - `ConflictError` (409)
    - `RateLimitError` (429) — includes `retry_after` property.
    - `ServerError` (5xx)
- **Every error includes:** status code, error code, message, request ID.
- **Language-idiomatic:** Exceptions in Python/Java/C#. Result types in
  Rust/Go. Promise rejection in JavaScript.

### 18.4 Retry Policies

- **Built-in retry with exponential backoff and jitter** for transient
  errors (429, 500, 502, 503, 504, connection errors).
- **Configurable:** max retries (default 3), max wait time, retryable
  status codes.
- **Respect `Retry-After` header** on 429 responses.
- **Idempotency key auto-generation** for POST requests when the consumer
  doesn't provide one.

### 18.5 Version Compatibility

- **SDK version follows the API version.** SDK 2.x supports API v2.
- **Semantic versioning** for the SDK itself. Patch releases for bug
  fixes. Minor releases for new (non-breaking) API features. Major
  releases for breaking API changes.
- **Deprecation warnings** in the SDK for fields, methods, and endpoints
  that are deprecated in the API.

---

## 19. Framework-Specific Guidance

### 19.1 FastAPI (Python)

- Use Pydantic models for request/response validation and OpenAPI schema
  generation.
- `@app.get`, `@app.post` with explicit `response_model` and
  `status_code`.
- Use `Depends()` for dependency injection (auth, database sessions).
- `APIRouter` for modular endpoint organization.
- `HTTPException` with `detail` for error responses. Use exception
  handlers for consistent formatting.
- Auto-generated OpenAPI at `/docs` (Swagger UI) and `/redoc`.

### 19.2 Spring Boot (Java/Kotlin)

- `@RestController` with `@GetMapping`, `@PostMapping`, etc.
- `@Valid` with Bean Validation annotations for request validation.
- `@ControllerAdvice` with `@ExceptionHandler` for global error handling.
  Return `ProblemDetail` (RFC 9457 support since Spring 6).
- Use `ResponseEntity` for explicit status codes and headers.
- SpringDoc for OpenAPI 3.1 generation from annotations.
- Spring Security for OAuth2, JWT validation, and method-level auth.

### 19.3 ASP.NET Core (C#)

- Minimal APIs or Controllers with `[ApiController]` attribute.
- FluentValidation for input validation. Return `ProblemDetails` for
  errors.
- `IResult` return types for explicit status codes.
- Swashbuckle or NSwag for OpenAPI generation.
- ASP.NET Core Authentication middleware for JWT Bearer and API key
  validation.
- `OutputCache` and `ResponseCache` for caching.

### 19.4 Express.js (Node.js)

- Use middleware chains for auth, validation, error handling, CORS.
- Validate input with Zod or Joi. Never trust `req.body` without
  validation.
- Centralized error handler: `app.use((err, req, res, next) => {...})`.
- Use express-openapi-validator for contract-first validation.
- `express-rate-limit` for rate limiting.
- Helmet for security headers.

### 19.5 NestJS (Node.js/TypeScript)

- Controllers, Guards, Pipes, Interceptors, and Filters for structured
  API architecture.
- `class-validator` with `ValidationPipe` for automatic DTO validation.
- `@UseGuards(AuthGuard)` for authentication.
- `@nestjs/swagger` for OpenAPI generation from decorators.
- Exception filters for consistent error response formatting.
- `@nestjs/throttler` for rate limiting.

### 19.6 Django REST Framework (Python)

- Serializers for validation and response formatting.
- ViewSets with routers for RESTful endpoint generation.
- Permission classes for authorization.
- Throttling classes for rate limiting.
- `drf-spectacular` for OpenAPI 3.1 schema generation.
- `django-filter` for query parameter filtering.
- Pagination classes (cursor, limit-offset, page-number).

### 19.7 Go

- Standard library `net/http` with `chi`, `gorilla/mux`, or `gin`.
- Middleware chains for logging, auth, recovery, CORS, rate limiting.
- `encoding/json` for serialization. Use struct tags for field naming.
- Validate with `go-playground/validator` or custom validation.
- `oapi-codegen` for generating server stubs from OpenAPI specs.
- `grpc-gateway` for exposing gRPC services as REST APIs.
- Context propagation (`context.Context`) for deadlines and cancellation.

### 19.8 Rust

- Axum, Actix-web, or Rocket for HTTP APIs.
- `serde` for serialization with `#[serde(rename_all = "camelCase")]`.
- `validator` crate for input validation.
- `utoipa` for OpenAPI generation from Rust types.
- `tonic` for gRPC services with protobuf.
- `tower` middleware for layered service composition.
- `thiserror` for typed API error enums.

---

## 20. API Anti-Patterns

| # | Anti-Pattern | Problem | Correct Approach |
| - | ------------ | ------- | ---------------- |
| 1 | **Verbs in URIs** | `/getUser`, `/createOrder`, `/deleteItem`. | Use nouns: `/users`, `/orders/{id}`. HTTP methods convey the verb. |
| 2 | **Inconsistent naming** | `user_name` in one endpoint, `userName` in another, `UserName` in a third. | Choose one convention (camelCase or snake_case) and enforce across the entire API. |
| 3 | **Exposing database schema** | API fields mirror column names, including `_id`, `created_at_utc`, `is_deleted`. | Design API resources independently of the database. Use DTOs. |
| 4 | **200 for everything** | Returning 200 with `{"success": false, "error": "Not found"}`. | Use proper HTTP status codes. 404 for not found. 422 for validation. 500 for server errors. |
| 5 | **Chatty API** | Client needs 10 requests to render a single page. | Aggregate data server-side. BFF pattern. GraphQL for flexible queries. |
| 6 | **Anemic error messages** | `{"error": "Something went wrong"}`. | Structured errors with code, message, field-level details, and request ID. |
| 7 | **Breaking changes without versioning** | Removing a field from a response in a minor release. | Version the API. Use additive changes within versions. Deprecate before removing. |
| 8 | **No pagination** | `GET /users` returns 1 million records. | Always paginate collections. Enforce maximum page size. |
| 9 | **Unbounded queries** | No rate limits, no page size limits, no timeout. | Rate limit all endpoints. Cap page size. Set request timeouts. |
| 10 | **Ignoring idempotency** | Retrying a `POST /payments` creates duplicate charges. | Accept idempotency keys on mutating endpoints. |
| 11 | **Leaking internal errors** | Stack traces, SQL errors, and internal paths in error responses. | Generic error message to client. Detailed error logged server-side with request ID. |
| 12 | **Optional everything** | Every field is optional, including essential ones. | Make fields required when the operation cannot succeed without them. Use `required` in schemas. |
| 13 | **God endpoint** | `POST /api` with a `action` field that determines behavior. | Separate endpoints per resource and action. |
| 14 | **Ignoring content negotiation** | Hardcoding `application/json` without checking `Accept` or `Content-Type` headers. | Validate Content-Type. Respect Accept headers. Return 415/406 for mismatches. |
| 15 | **Coupling client and server** | The API only works with the company's own frontend. Different serialization for mobile vs. web. | Design generic, contract-driven APIs that any client can consume. |
| 16 | **Authentication via query string** | `?api_key=sk_live_secret`. Keys in URLs appear in server logs, browser history, and referer headers. | Use `Authorization` header or custom headers. Never query parameters for secrets. |
| 17 | **N+1 in GraphQL** | Each resolver independently queries the database. | Use DataLoader for batch loading. |
| 18 | **Over-fetching by default** | Every GET response includes all fields, nested objects, and related collections. | Return essential fields by default. Support field selection (`?fields=id,name,email`). |
| 19 | **No rate limiting** | A single consumer can exhaust server resources. | Rate-limit by API key, user, and IP. Return 429 with Retry-After. |
| 20 | **Mixing concerns in one endpoint** | `POST /process` handles creation, validation, payment, and notification. | Decompose into focused endpoints. Use async processing for side effects. |
| 21 | **No correlation IDs** | Errors cannot be traced across services or correlated with logs. | Generate a request_id for every request. Return it in every response. Propagate to downstream services. |
| 22 | **Nested resource overuse** | `/users/{id}/orders/{id}/items/{id}/reviews/{id}/comments`. | Limit nesting to 2 levels. Use top-level resources with query filters for deeper access. |
| 23 | **Silent failure** | `DELETE /users/nonexistent` returns 200 with empty body. | Return 404 for resources that don't exist. Or return 204 for idempotent deletes (document the convention). |
| 24 | **Undocumented behavior** | The API silently truncates strings, rounds amounts, or ignores unknown fields. | Document every behavior. Validate strictly. Reject what you won't process. |
| 25 | **Backwards-incompatible defaults** | Changing the default sort order or page size in a minor release. | Defaults are part of the contract. Changing them is a breaking change. |
| 26 | **Boolean query parameters for everything** | `?include_deleted=true&include_drafts=true&include_archived=true`. | Use a filter parameter: `?status=active` or `?status=all`. |
| 27 | **Timestamp without timezone** | `"created_at": "2024-06-15 10:30:00"`. UTC? Local? | ISO 8601 with timezone: `"2024-06-15T10:30:00Z"`. Always UTC. |

---

## 21. API Review Checklist

Before declaring an API design or change production-ready:

**Design:**
- [ ] API contract defined in machine-readable format (OpenAPI, protobuf, GraphQL SDL).
- [ ] Resources are nouns with consistent naming (plural, lowercase, hyphens).
- [ ] HTTP methods used correctly (GET reads, POST creates, PUT replaces, PATCH updates, DELETE removes).
- [ ] Status codes are specific and appropriate (not 200 for everything).
- [ ] Error responses follow a consistent structure (RFC 9457 or equivalent).
- [ ] Error responses include machine-readable code, human message, and request ID.
- [ ] Pagination implemented with enforced maximum page size.
- [ ] Filtering and sorting use allowlisted, validated parameters.
- [ ] API versioned from day one with a documented versioning strategy.
- [ ] No breaking changes introduced within the current version.

**Security:**
- [ ] Every endpoint requires authentication (unless explicitly public).
- [ ] Authorization enforced at the resource level (not just endpoint).
- [ ] All input validated at the boundary (type, length, range, format).
- [ ] Unknown fields rejected (no mass assignment risk).
- [ ] Rate limiting configured on all endpoints.
- [ ] CORS configured with explicit origin allowlist.
- [ ] No secrets in URLs, logs, or error responses.
- [ ] Idempotency keys accepted on mutating endpoints.
- [ ] Request size limits enforced.

**Performance:**
- [ ] Response compression enabled (gzip/Brotli).
- [ ] Caching headers set appropriately (Cache-Control, ETag).
- [ ] Collections always paginated.
- [ ] No unbounded queries possible.
- [ ] Timeout set on every upstream call.
- [ ] GraphQL: query depth and complexity limits configured.

**Documentation:**
- [ ] Every endpoint documented with description, parameters, and examples.
- [ ] Error codes catalogued with explanations and consumer actions.
- [ ] Authentication guide provided.
- [ ] Quick-start guide with working curl/code examples.
- [ ] Changelog maintained with dated entries.
- [ ] Deprecation timeline communicated for any sunset endpoints.

**Testing:**
- [ ] Happy path and error path tests for every endpoint.
- [ ] Contract tests validate implementation matches the spec.
- [ ] Consumer-driven contract tests with downstream consumers.
- [ ] Load testing performed with realistic traffic patterns.
- [ ] Authentication edge cases tested (expired token, wrong scope, no token).
- [ ] Pagination edge cases tested (first page, empty, invalid cursor).

**Observability:**
- [ ] Structured request/response logging (no PII in logs).
- [ ] RED metrics emitted (Rate, Errors, Duration) per endpoint.
- [ ] Distributed tracing configured with trace context propagation.
- [ ] Request ID returned in every response header.
- [ ] Alerting configured for error rate spikes and latency degradation.

---

## 22. Definition of Done

An API design or implementation is **Done** when and only when:

1. The API contract is defined in a machine-readable specification
   (OpenAPI 3.1, protobuf, GraphQL SDL, or AsyncAPI) and version-controlled.
2. Every endpoint, field, parameter, error code, and behavior is
   documented with descriptions and examples.
3. Naming conventions are consistent across the entire API surface
   (resource names, field names, error codes, header names).
4. HTTP methods, status codes, and headers follow standards and are used
   correctly.
5. Authentication is enforced on every non-public endpoint.
   Authorization is enforced at the resource level.
6. All input is validated at the API boundary. Unknown fields are
   rejected. Error responses are structured and actionable.
7. Pagination, filtering, and sorting are implemented with enforced
   limits and validated parameters.
8. Rate limiting is configured with appropriate limits per consumer tier.
9. Backward compatibility is preserved within the current version.
   Breaking changes go through a versioning and deprecation process.
10. Tests cover happy paths, error paths, edge cases, and security
    scenarios. Contract tests validate the implementation against the
    spec.
11. Performance meets defined targets under realistic load testing.
    Compression, caching, and pagination are optimized.
12. Observability is configured: structured logging, RED metrics,
    distributed tracing, and correlation IDs in every response.
13. A quick-start guide, authentication guide, and changelog are
    published.
14. SDKs (if applicable) are generated, tested, and published to
    language-native package registries.
15. The API design has been reviewed and approved through the team's
    review process.
