# API Overview

This page covers TMI's API design principles, authentication, rate limiting, versioning, and response conventions. After reading it, you will understand how to authenticate, structure requests, and handle responses across all TMI endpoints.

## API Design Philosophy

TMI follows RESTful API principles organized around four priorities:

### Resource-Oriented Design

- Resources are nouns (`threat_models`, `threats`, `diagrams`)
- Standard HTTP methods (GET, POST, PUT, PATCH, DELETE)
- Hierarchical resource relationships

### Consistency

- Uniform response formats across endpoints
- Consistent error handling
- Standard HTTP status codes

### Developer Experience

- Comprehensive OpenAPI specification
- Auto-generated client SDKs
- Clear error messages
- Pagination for large datasets

### Security First

- OAuth 2.0 authentication
- Role-based access control
- HMAC signature verification for webhooks
- HTTPS in production

## URL Pattern Guidelines

TMI organizes endpoints into five URL pattern categories. When you add a new API resource, apply these criteria in order:

| Pattern | Authorization Model | Example | When to Use |
|---------|-------------------|---------|-------------|
| **Resource-hierarchical** | Ownership-based (readers/writers/owners) | `/threat_models/{id}/assets/{id}` | Access controlled by parent resource ownership |
| **Domain-segregated** | Workflow-stage-based | `/admin/surveys/{id}`, `/intake/surveys/{id}` | Same resource needs different capabilities per workflow stage |
| **User-scoped** | Current authenticated user | `/me/preferences` | Personal resources for the requesting user |
| **Cross-cutting** | Mixed (ownership + admin) | `/projects/{id}`, `/addons/{id}` | Top-level resources not nested under threat models |
| **Protocol** | Per RFC specification | `/oauth2/token`, `/.well-known/jwks.json` | Auth/identity endpoints defined by external standards |

**Selection criteria (apply in order):**

1. Auth/identity protocol endpoint? → **Protocol** (follow RFC for URL structure)
2. Personal resource scoped to current user? → **User-scoped** under `/me/`
3. Resource has a parent that controls access? → **Resource-hierarchical** (nest under parent)
4. Multi-stage workflow with different role capabilities? → **Domain-segregated** (default to `/admin/`, `/intake/`, `/triage/`; new prefix only when workflow doesn't fit)
5. Top-level resource with own access control? → **Cross-cutting** at root level

**Key question:** Does authorization flow from a parent entity (resource-hierarchical) or from the workflow context (domain-segregated)?

### Naming Conventions

| Category | Convention | Example |
|----------|-----------|---------|
| TMI-defined path segments | `snake_case` | `threat_models`, `audit_trail` |
| RFC-mandated path segments | `kebab-case` | `openid-configuration` (under `/.well-known/` only) |
| Schema names | `PascalCase` | `ThreatModel`, `SurveyResponse` |
| JSON properties | `snake_case` | `created_at`, `threat_model_id` |
| Operation IDs | `camelCase` | `listThreatModels`, `createProject` |
| Path/query parameters | `snake_case` | `threat_model_id`, `member_user_id` |
| Tag names | `Title Case` | `Threat Models`, `Survey Administration` |

## API Types

TMI exposes two API types:

### REST API

Synchronous HTTP API for CRUD operations on resources.

| Property | Value |
|----------|-------|
| **Base URL (development)** | `http://localhost:8080` |
| **Base URL (production)** | Determined by deployment configuration |
| **Specification** | OpenAPI 3.0.3 |
| **Path prefix** | None -- routes are served at the root (e.g., `/threat_models`, `/addons`) |

**Key features:**

- Full CRUD operations on all resources
- Advanced filtering and pagination
- JSON Patch support for partial updates
- Webhook subscriptions
- Addon invocations

See [[REST-API-Reference]] for detailed endpoint documentation.

### WebSocket API

Real-time bidirectional communication for collaborative editing.

| Property | Value |
|----------|-------|
| **Diagram collaboration** | `ws://localhost:8080/threat_models/{threat_model_id}/diagrams/{diagram_id}/ws` |
| **Notifications** | `ws://localhost:8080/ws/notifications` |
| **Specification** | AsyncAPI 3.0.0 |

In production, use `wss://` with the deployment hostname.

**Key features:**

- Real-time diagram collaboration
- Presence detection
- Live cursor tracking
- Conflict resolution
- Presenter mode
- User notifications via dedicated WebSocket channel

See [[WebSocket-API-Reference]] for detailed protocol documentation.

## Authentication

TMI uses OAuth 2.0 (or SAML 2.0) for authentication. All authentication flows result in a **JWT token** that the client uses for subsequent API requests. For detailed flow diagrams, token internals, browser security considerations, and WebSocket authentication, see [[Authentication]].

### Two Authentication Models

| Client type | Flow | Token delivery |
|-------------|------|----------------|
| **Browser applications** (TMI-UX) | OAuth 2.0 with PKCE | JWT issued in **HttpOnly cookies** -- the SPA never handles the token directly |
| **Automation** (scripts, CI/CD, services) | Client Credentials Grant (CCG) | JWT returned in the response body, used as a **Bearer token** in subsequent requests |

### Authenticating Automation Clients

For most developers integrating with the TMI API, **Client Credentials Grant** is the recommended approach. A user or administrator creates client credentials in TMI-UX (User Preferences > Client Credentials), then uses the `client_id` and `client_secret` to obtain tokens programmatically.

```bash
# Obtain an access token (assumes TMI_CLIENT_ID and TMI_CLIENT_SECRET are set)
TOKEN=$(curl -s -X POST "$TMI_SERVER/oauth2/token" \
  -d "grant_type=client_credentials&client_id=$TMI_CLIENT_ID&client_secret=$TMI_CLIENT_SECRET" \
  | jq -r '.access_token')

# Use the token for API requests
curl -H "Authorization: Bearer $TOKEN" "$TMI_SERVER/threat_models"
```

Access tokens expire after 1 hour by default. When the token expires, request a new one with the same client credentials -- CCG does not use refresh tokens.

For the PKCE flow, token management, and complete authentication reference, see [[Authentication]].

## Rate Limiting

TMI uses a four-tier rate limiting strategy to protect the API and ensure fair resource allocation.

1. **Public Discovery** (IP-based, 10 req/min) - Unauthenticated metadata endpoints
2. **Auth Flows** (Multi-scope) - OAuth/SAML with session, IP, and user identifier tracking
3. **Resource Operations** (User-based, 1000 req/min default, configurable) - Authenticated API endpoints
4. **Webhooks** (User-based, multiple limits, configurable) - Webhook subscriptions and events

Note: The default of 1000 requests/minute for resource operations is set high for development. Production deployments should lower this via per-user quota management (`/admin/quotas/users`).

### Key Features

- **Multi-scope limiting** prevents credential stuffing and DoS attacks on auth endpoints.
- **Per-user configurable quotas** support VIP users and integrations.
- **Database-backed quota storage** for webhook and resource operation limits.
- **Standard rate limit headers** (`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `Retry-After`).
- **Graceful degradation** when Redis is unavailable.

### Rate Limit Response

When you exceed a rate limit, the API returns HTTP 429 with retry information:

```json
{
  "error": "rate_limit_exceeded",
  "error_description": "Rate limit exceeded. Please retry after the specified time."
}
```

The response includes the following headers:

| Header | Description |
|--------|-------------|
| `X-RateLimit-Limit` | Maximum requests allowed in the window |
| `X-RateLimit-Remaining` | Requests remaining in the current window |
| `X-RateLimit-Reset` | Unix timestamp when the window resets |
| `Retry-After` | Seconds until the client should retry |

### Supported Rate Limiters

The following rate limiters are available:

- IP-based rate limiting for public endpoints (10 req/min)
- Auth flow rate limiting (multi-scope)
- User-based API rate limiting (default 1000 req/min, configurable per user)
- Webhook rate limiting
- Addon invocation rate limiting
- Admin API for quota management (`/admin/quotas/users`, `/admin/quotas/webhooks`, `/admin/quotas/addons`)

All rate limiters require Redis. If Redis is unavailable, rate limiting is disabled (fail-open).

See [[API-Rate-Limiting]] for comprehensive documentation including client integration examples, multi-scope enforcement details, and database schema.

## Versioning

### Checking the Current Version

The API version and server version are returned by the health endpoint, which does not require authentication:

```bash
curl http://localhost:8080/
```

The response includes `api.version` (from the OpenAPI specification) and `service.build` (the server build). See [Health Endpoints](#health-endpoints) for the full response format.

The OpenAPI specification is available in the [TMI repository](https://github.com/ericfitz/tmi/blob/main/api-schema/tmi-openapi.json) and at the `/api-schema/tmi-openapi.json` endpoint on a running server.

### Versioning Strategy

TMI does not use URL-based version prefixes; routes are served at the root path (e.g., `/threat_models`, not `/api/v1/threat_models`). The API version is defined in the OpenAPI specification.

- Breaking changes require a major version increment.
- Deprecation warnings are provided in advance.

### Breaking vs Non-Breaking Changes

| Change Type | Version Impact | Examples |
|-------------|----------------|----------|
| **Non-breaking** | No version increment | Adding new endpoints, adding optional request parameters, adding response fields, adding new event types, documentation improvements |
| **Breaking** | Major version increment | Removing endpoints, removing request/response fields, changing field types, changing authentication methods, modifying error response formats |

### Deprecation Policy

When deprecating features, TMI follows this process:

1. **Announcement** -- Minimum 3 months notice.
2. **Documentation** -- Clear migration path provided.
3. **Headers** -- `Deprecation` and `Sunset` headers added to responses.
4. **Support** -- Old version supported during the transition period.

**Example deprecation headers:**

```http
HTTP/1.1 200 OK
Deprecation: true
Sunset: Wed, 15 Jun 2025 00:00:00 GMT
Link: <https://api.tmi.dev/docs/migration-v2>; rel="deprecation"
```

## Response Formats

### Success Responses

**Single resource:**

```json
{
  "id": "uuid",
  "name": "Resource Name",
  "created_at": "2025-01-15T10:00:00Z"
}
```

**Resource list:**

List responses use a resource-specific key (e.g., `threat_models`, `threats`, `assets`, `diagrams`) rather than a generic `items` key.

```json
{
  "threat_models": [
    {"id": "uuid-1", "name": "Item 1"},
    {"id": "uuid-2", "name": "Item 2"}
  ],
  "total": 50,
  "limit": 20,
  "offset": 0
}
```

**Empty list:**

```json
{
  "threat_models": [],
  "total": 0,
  "limit": 20,
  "offset": 0
}
```

### Error Responses

**Standard error format** (per OpenAPI specification):

```json
{
  "error": "invalid_input",
  "error_description": "Human-readable error description",
  "error_uri": "https://docs.example.com/errors/invalid_input",
  "details": {
    "code": "machine_readable_reason",
    "context": { "field": "value" },
    "suggestion": "Human-readable suggestion for resolving the error"
  }
}
```

Required fields are `error` and `error_description`. The `error_uri` and `details` fields are optional.

The `error` field is a closed vocabulary (for example `invalid_input`, `not_found`, `conflict`, `rate_limit_exceeded`, `server_error`). A domain-specific reason a client can act on is in `details.code` (lowercase snake_case). The `/oauth2/*`, `/saml/*` and `/.well-known/*` routes use RFC 6749 codes such as `invalid_request` and `invalid_grant`. See [API Error Codes](API-Error-Codes) for the full list, status mapping and migration table.

**Common HTTP status codes:**

| Status | Meaning |
|--------|---------|
| `400 Bad Request` | Invalid request format or parameters |
| `401 Unauthorized` | Missing or invalid authentication token |
| `403 Forbidden` | Insufficient permissions |
| `404 Not Found` | Resource does not exist |
| `405 Method Not Allowed` | HTTP method not supported for the endpoint |
| `406 Not Acceptable` | Requested content type not supported |
| `409 Conflict` | Resource conflict (e.g., duplicate) |
| `415 Unsupported Media Type` | Request Content-Type not supported |
| `422 Unprocessable Entity` | Well-formed request that cannot be processed in the current state |
| `429 Too Many Requests` | Rate limit exceeded |
| `500 Internal Server Error` | Unexpected server error |
| `503 Service Unavailable` | Service temporarily unavailable |

**Example validation error:**

```json
{
  "error": "invalid_input",
  "error_description": "Request validation failed",
  "details": {
    "context": {
      "name": "Name is required",
      "description": "Description must be at least 10 characters"
    },
    "suggestion": "Check required fields and field length constraints"
  }
}
```

## Pagination

### Query Parameters

| Parameter | Type | Default | Max | Description |
|-----------|------|---------|-----|-------------|
| `limit` | `integer` | 20 | 100 | Number of items to return |
| `offset` | `integer` | 0 | -- | Number of items to skip |

Some endpoints (e.g., admin user listing, audit trails) use a secondary pagination scheme with a default limit of 50 and a max of 1000.

**Example:**

```bash
GET /threat_models?limit=20&offset=40
```

**Response:**

```json
{
  "threat_models": [...],
  "total": 150,
  "limit": 20,
  "offset": 40
}
```

### Pagination Best Practices

1. **Use reasonable page sizes** -- 20 to 50 items per page.
2. **Cache responses** -- Reduce redundant API calls.
3. **Handle empty results** -- Check `total` before iterating.
4. **Plan for cursor-based pagination** -- This is a planned future feature for real-time data.

## Filtering and Sorting

### Filtering

You can filter results by passing field values as query parameters.

**Example:**

```bash
# Filter by owner
GET /threat_models?owner=user@example.com

# Filter by name
GET /threat_models?name=payment

# Multiple filters
GET /threat_models?owner=user@example.com&name=payment
```

### Sorting

Use the `sort` query parameter with the format `field:direction`, where direction is `asc` or `desc`. The default sort order is `created_at:desc`.

Some admin endpoints use separate `sort_by` and `sort_order` parameters instead.

**Example:**

```bash
# Sort by name ascending
GET /threat_models?sort=name:asc

# Sort by created date descending (default)
GET /threat_models?sort=created_at:desc

# Sort threats by severity descending
GET /threat_models/{id}/threats?sort=severity:desc
```

## Content Negotiation

### Request Headers

| Header | Value | Notes |
|--------|-------|-------|
| `Content-Type` | `application/json` | Required for POST, PUT, and PATCH requests |
| `Accept` | `application/json` | Default |
| `Accept-Encoding` | `gzip, deflate` | Compression supported |

### Response Headers

| Header | Value | Notes |
|--------|-------|-------|
| `Content-Type` | `application/json` | All responses |
| `Content-Encoding` | `gzip` | If compression is enabled |
| `ETag` | Entity tag | For caching |
| `Cache-Control` | Cache directives | Standard HTTP caching |

## CORS

CORS is enabled for browser-based clients. You configure allowed origins via the `TMI_CORS_ALLOWED_ORIGINS` environment variable.

| Setting | Value |
|---------|-------|
| **Allowed Methods** | GET, POST, PUT, PATCH, DELETE, OPTIONS |
| **Allowed Headers** | Content-Type, Content-Length, Accept-Encoding, Authorization, Accept, Origin, Cache-Control, Pragma, X-Requested-With |
| **Credentials** | Supported (cookies, authorization headers) |

**Example configuration:**

```bash
export TMI_CORS_ALLOWED_ORIGINS="https://app.example.com,https://dashboard.example.com"
```

When `TMI_LOG_IS_DEV=true` (the default; set it to `false` in production), any origin is reflected back (permissive but not wildcard). In production, only configured origins are allowed. Wildcard (`*`) is not permitted because credentials are supported.

## SDKs and Client Libraries

### Generated SDKs

Auto-generated from OpenAPI specification:

| Language | Source |
|----------|--------|
| Go | [go-client-generated](https://github.com/ericfitz/tmi/tree/master/docs/reference/apis/sdks-generated/go-client-generated) |
| Java | [java-client-generated](https://github.com/ericfitz/tmi/tree/master/docs/reference/apis/sdks-generated/java-client-generated) |
| JavaScript | [javascript-client-generated](https://github.com/ericfitz/tmi/tree/master/docs/reference/apis/sdks-generated/javascript-client-generated) |
| Python | [python-client-generated](https://github.com/ericfitz/tmi/tree/master/docs/reference/apis/sdks-generated/python-client-generated) |

All generated SDKs include:

- Type-safe models
- Authentication helpers
- Error handling
- Async/await support (where applicable)

### SDK Example (Python)

```python
import os
from tmi_client import TMIClient

# Initialize client with client credentials
client = TMIClient(
    base_url='https://api.tmi.dev',
    client_id=os.environ['TMI_CLIENT_ID'],
    client_secret=os.environ['TMI_CLIENT_SECRET'],
)

# Get threat models
threat_models = client.threat_models.list(limit=10)

# Create threat model
new_tm = client.threat_models.create({
    'name': 'My Threat Model',
    'description': 'Security analysis'
})
```

## Testing and Debugging

### API Testing Tools

| Tool | Notes |
|------|-------|
| Postman | Import the OpenAPI spec directly |
| Insomnia | REST client with GraphQL support |
| curl | Command-line testing |
| HTTPie | User-friendly curl alternative |

### Debug Headers

Each request is automatically assigned a `request_id` for tracing through the system. This ID appears in structured log output.

**Example:**

```bash
# Obtain a token via client credentials
TOKEN=$(curl -s -X POST http://localhost:8080/oauth2/token \
  -d "grant_type=client_credentials&client_id=$TMI_CLIENT_ID&client_secret=$TMI_CLIENT_SECRET" \
  | jq -r '.access_token')

curl -H "Authorization: Bearer $TOKEN" \
     http://localhost:8080/threat_models
```

Check server logs for `INCOMING_REQUEST [request-id]` entries.

### Health Endpoints

**Server info and health check:**

```bash
GET /
```

This endpoint returns service information and health status. The response includes health details only when the status is degraded.

**Response (healthy):**

```json
{
  "status": { "code": "ok", "time": "2025-01-15T10:00:00Z" },
  "service": { "name": "TMI", "build": "<server-version>" },
  "api": { "version": "<api-version>", "specification": "https://github.com/ericfitz/tmi/blob/main/api-schema/tmi-openapi.json" }
}
```

**Response (degraded):**

```json
{
  "status": { "code": "degraded", "time": "2025-01-15T10:00:00Z" },
  "service": { "name": "TMI", "build": "<server-version>" },
  "api": { "version": "<api-version>", "specification": "..." },
  "health": {
    "database": { "status": "healthy", "latency_ms": 2 },
    "redis": { "status": "unhealthy", "latency_ms": 0, "message": "connection refused" }
  }
}
```

The health check verifies database and Redis connectivity. It returns HTML when `Accept: text/html` is sent (for browser access).

**Additional info endpoint:**

```bash
GET /api/server-info
```

This endpoint returns server-specific information including WebSocket capabilities.

## Best Practices

### API Integration

1. **Use SDKs**: Prefer generated clients over raw HTTP
2. **Handle Errors**: Implement proper error handling
3. **Cache Responses**: Reduce API calls with caching
4. **Implement Retries**: Retry on transient errors (5xx)
5. **Monitor Usage**: Track API usage and errors
6. **Version Pinning**: Pin to specific API version

### Security

1. **Store Tokens Securely**: Never commit tokens to source control
2. **Use HTTPS**: Always use HTTPS in production
3. **Validate Inputs**: Sanitize all user inputs
4. **Least Privilege**: Use minimal required permissions
5. **Rotate Credentials**: Regularly rotate secrets and tokens

### Performance

1. **Pagination**: Use pagination for large datasets
2. **Filtering**: Filter on server side, not client side
3. **Compression**: Enable gzip compression
4. **Parallel Requests**: Make independent requests in parallel
5. **Connection Pooling**: Reuse HTTP connections

## Related Documentation

- [[REST-API-Reference]] -- Detailed endpoint documentation
- [[WebSocket-API-Reference]] -- WebSocket protocol details
- [[API-Rate-Limiting]] -- Rate limiting details and client integration
- [[API-Workflows]] -- Common API usage patterns
- [[API-Integration]] -- Integration guide
- [[API-Specifications]] -- OpenAPI and AsyncAPI specs
- [[Authentication]] -- Authentication flows, JWT tokens, and browser security
- [[Setting-Up-Authentication]] -- OAuth provider configuration
- [[Configuration-Reference]] -- Environment variables and server configuration
