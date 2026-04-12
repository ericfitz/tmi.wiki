# API Rate Limiting

<!-- Migrated from: docs/reference/apis/rate-limiting-specification.md on 2025-01-24 -->

## Overview

The TMI API implements rate limiting to protect against abuse, ensure fair resource allocation, and maintain service availability. Rate limits are applied at multiple scopes depending on the endpoint category and authentication status.

This page provides details about the rate limiting strategy documented in the OpenAPI specification via `x-rate-limit` extensions.

## Table of Contents

1. [Rate Limiting Strategy](#rate-limiting-strategy)
2. [Tier Definitions](#tier-definitions)
3. [Multi-Scope Rate Limiting](#multi-scope-rate-limiting)
4. [Configurable Quotas](#configurable-quotas)
5. [Quota Caching](#quota-caching)
6. [Rate Limit Headers](#rate-limit-headers)
7. [Client Integration](#client-integration)
8. [Implementation Notes](#implementation-notes)

---

## Rate Limiting Strategy

TMI uses a **tiered rate limiting approach** with six distinct tiers:

| Tier | Name | Scope | Configurable | Endpoint Count |
|------|------|-------|--------------|----------------|
| 1 | Public Discovery | IP | Yes | 4 |
| 2 | Auth Flows | Multi-scope | Yes | 9 |
| 3 | Resource Operations | User | Yes | 112 |
| 4 | Webhooks | User | Yes | 7 |
| 5 | Addon Invocations | User | Yes | 3 |
| 6 | Timmy AI Chat | Multi-scope | Yes | 6 |

### Global Rate Limiting Toggle

All rate limiting can be disabled for development and testing by setting:

```yaml
server:
  disable_rate_limiting: true
```

Or via environment variable: `TMI_DISABLE_RATE_LIMITING=true`

When disabled, all tiers (1-6) are bypassed and all requests are allowed through without any rate limit checks.

### Loopback Address Exemption

Requests originating from loopback addresses (`127.0.0.0/8` and `::1`) are exempt from IP-based rate limiting in Tier 1 (Public Discovery) and from the IP scope in Tier 2 (Auth Flows). This prevents localhost development and testing traffic from being rate limited. Session and user identifier scopes in Tier 2 still apply to loopback traffic.

### Design Principles

1. **Unauthenticated endpoints** use IP-based rate limiting
2. **Authenticated endpoints** use user-based rate limiting (extracted from JWT subject)
3. **Auth flow endpoints** use multi-scope limiting to balance security and usability
4. **Webhook endpoints** leverage existing database-backed quota system
5. **Configurable limits** allow per-user customization for resource operations and webhooks

---

## Tier Definitions

### Tier 1: Public Discovery

**Applies to:** Unauthenticated endpoints that provide API metadata and discovery information.

**Endpoints:**
- `GET /.well-known/openid-configuration` - OpenID configuration
- `GET /.well-known/oauth-authorization-server` - OAuth metadata
- `GET /.well-known/jwks.json` - JSON Web Key Set
- `GET /.well-known/oauth-protected-resource` - Protected resource metadata

> **Note:** `GET /` (API information / health check) is intentionally excluded from IP-based rate limiting because it is hit by ALB health checks, kubelet probes, and frontend status polls, which cause spurious 429s in cloud deployments.

**Rate Limit Configuration:**
```yaml
scope: ip
tier: public-discovery
limits:
  - type: requests_per_minute
    default: 10
    configurable: true
    env_var: TMI_RATELIMIT_PUBLIC_RPM
    tracking_method: Source IP address
```

**Rationale:**
- These endpoints are cacheable and low-cost
- Low limit (10/min) prevents excessive polling
- IP-based tracking is appropriate for unauthenticated access

---

### Tier 2: Auth Flows

**Applies to:** OAuth 2.0 and SAML 2.0 authentication endpoints.

**Endpoints:**
- OAuth: `/oauth2/authorize`, `/oauth2/callback`, `/oauth2/token`, `/oauth2/refresh`, `/oauth2/introspect`
- SAML: `/saml/login`, `/saml/acs`, `/saml/slo` (GET and POST)

**Rate Limit Configuration:**
```yaml
strategy: multi-scope
tier: auth-flows
scopes:
  - name: session
    limits:
      - type: requests_per_minute
        default: 100
        configurable: false
        tracking_method: OAuth state parameter or SAML request ID
  - name: ip
    limits:
      - type: requests_per_minute
        default: 100
        configurable: false
        tracking_method: Source IP address
  - name: user_identifier
    limits:
      - type: requests_per_minute
        default: 100
        configurable: false
        tracking_method: login_hint parameter or email address
enforcement: Most restrictive limit applies
loopback_exempt: ip scope only
```

**Multi-Scope Enforcement:**

Auth flow endpoints use **three concurrent rate limit scopes**:

1. **Session Scope** (100 requests/minute)
   - Prevents individual browser sessions from hammering the endpoint
   - Tracked via OAuth `state` parameter or SAML request ID
   - Protects against misconfigured clients or tight retry loops

2. **IP Scope** (100 requests/minute)
   - Prevents DoS from single IP address
   - Loopback addresses (`127.0.0.0/8`, `::1`) are exempt from this scope
   - Addresses shared IP concern for multi-user applications

3. **User Identifier Scope** (100 requests/minute)
   - Prevents credential stuffing attacks on specific accounts
   - Tracked via `login_hint` parameter (OAuth) or `client_id` (client credentials grant)
   - Independent of session or IP for maximum protection
   - **Resets on successful login:** After a successful token exchange (HTTP 200 on `/oauth2/token`), the user identifier counter is cleared so that prior failed or exploratory attempts don't lock out a legitimately authenticated user

**Example Scenarios:**

| Scenario | Session Limit | IP Limit | User Limit | Result |
|----------|---------------|----------|------------|--------|
| Single user, normal login | 1/min | 1/min | 1/min | Allowed |
| User refreshing page rapidly | 101/min | 101/min | 101/min | Blocked (all scopes) |
| Corporate office (100 users) | 1/min each | 100/min total | 1/min each | Allowed |
| Attacker trying alice@example.com | 100/min | 100/min | 101/min | Blocked (user limit) |
| Localhost dev traffic | 100/min | Exempt | 100/min | IP scope skipped |

**Rationale:**
- Single IP limit alone would block legitimate users in shared environments
- Session tracking prevents tight retry loops
- User identifier tracking prevents account takeover attempts
- **Most restrictive limit applies** - any scope hitting its limit blocks the request
- **User limit reset on success** prevents development/testing lockouts from accumulated attempts

---

### Tier 3: Resource Operations

**Applies to:** All authenticated endpoints for threat models, diagrams, users, and collaboration.

**Endpoints:**
- User management: `/me`, `/oauth2/userinfo`
- Threat models: `/threat_models/*`
- Diagrams: `/threat_models/{id}/diagrams/*`
- Sub-resources: Assets, threats, documents, notes, repositories, metadata
- Collaboration: `/me/sessions`

**Rate Limit Configuration:**
```yaml
scope: user
tier: resource-operations
limits:
  - type: requests_per_minute
    default: 1000
    configurable: true
    quota_source: user_api_quotas
```

**User-Based Tracking:**
- Rate limit applied per JWT subject (user ID)
- Default: 1000 requests/minute per user
- **Configurable:** Administrators can customize limits per user via the admin API (see [Configurable Quotas](#configurable-quotas))

**Rationale:**
- 1000 req/min supports interactive UI usage and reasonable automation
- User-based tracking ensures fair allocation across all users
- Configurability allows VIP users, integrations, or CI/CD to have higher limits
- Existing pattern from webhook quotas ensures consistency

---

### Tier 4: Webhooks

**Applies to:** Webhook subscription management and delivery history.

**Endpoints:**
- `/webhooks/subscriptions` (GET, POST)
- `/webhooks/subscriptions/{id}` (GET, DELETE)
- `/webhooks/subscriptions/{id}/test` (POST)
- `/webhooks/deliveries` (GET)
- `/webhooks/deliveries/{id}` (GET)

**Rate Limit Configuration:**
```yaml
scope: user
tier: webhooks
limits:
  - type: subscription_requests_per_minute
    default: 10
    configurable: true
    quota_source: webhook_quotas.max_subscription_requests_per_minute
  - type: subscription_requests_per_day
    default: 20
    configurable: true
    quota_source: webhook_quotas.max_subscription_requests_per_day
  - type: events_per_minute
    default: 12
    configurable: true
    quota_source: webhook_quotas.max_events_per_minute
  - type: max_subscriptions
    default: 10
    configurable: true
    quota_source: webhook_quotas.max_subscriptions
```

**Multiple Rate Limits:**

Webhook endpoints enforce **four distinct limits**:

1. **Subscription Requests Per Minute** (10/min)
   - Applies to: POST, DELETE on `/webhooks/subscriptions`
   - Prevents rapid subscription churn

2. **Subscription Requests Per Day** (20/day)
   - Applies to: POST, DELETE on `/webhooks/subscriptions`
   - Prevents subscription quota farming

3. **Events Per Minute** (12/min)
   - Applies to: Webhook event publications (not HTTP API calls)
   - Limits rate of events sent to user's subscriptions

4. **Max Subscriptions** (10 total)
   - Static limit on number of active subscriptions per user
   - Prevents resource exhaustion

**Rationale:**
- Multiple limits provide granular control over webhook usage
- Database-backed quotas proven effective in implementation
- Configurable limits support different subscription tiers
- Event publication limit prevents webhook spam

---

### Tier 5: Addon Invocations

**Applies to:** Add-on invocation endpoints for executing custom code against threat models.

**Endpoints:**
- `/addons/{addon_id}/invoke` (POST)
- `/webhook-deliveries/{delivery_id}` (GET)
- `/webhook-deliveries/{delivery_id}` (DELETE)

**Rate Limit Configuration:**
```yaml
scope: user
tier: addon-invocations
limits:
  - type: max_active_invocations
    default: 3
    configurable: true
    quota_source: addon_invocation_quotas.max_active_invocations
  - type: invocations_per_hour
    default: 10
    configurable: true
    quota_source: addon_invocation_quotas.max_invocations_per_hour
tracking_method: Sliding window with Redis sorted sets
```

**Enforcement Details:**

1. **Active Invocation Limit** (3 concurrent)
   - Prevents users from running too many addons simultaneously
   - Checked before creating new invocation
   - Releases when invocation completes or times out

2. **Hourly Rate Limit** (10/hour)
   - Sliding window using Redis sorted sets
   - Prevents addon abuse and resource exhaustion
   - Old entries automatically cleaned up

**Rationale:**
- Addons execute custom code and consume significant resources
- Concurrent invocation limit (default 3) prevents resource exhaustion
- Hourly limit prevents abuse while allowing reasonable automation
- Database-backed quotas allow per-user customization for power users

---

### Tier 6: Timmy AI Chat

**Applies to:** Timmy conversational AI assistant endpoints. Timmy allows users to chat with an LLM about their threat models. For details on the Timmy feature, see [[Timmy-AI-Assistant]].

**Endpoints:**
- `/threat_models/{id}/timmy/sessions` (GET, POST)
- `/threat_models/{id}/timmy/sessions/{session_id}` (GET, DELETE)
- `/threat_models/{id}/timmy/sessions/{session_id}/messages` (GET, POST)

**Rate Limit Configuration:**
```yaml
strategy: multi-scope
tier: timmy-chat
scopes:
  - name: user_messages
    limits:
      - type: messages_per_hour
        default: 60
        configurable: true
        tracking_method: Per authenticated user
  - name: threat_model_sessions
    limits:
      - type: active_sessions
        default: 50
        configurable: true
        tracking_method: Per threat model (across all users)
  - name: server_llm
    limits:
      - type: concurrent_requests
        default: 10
        configurable: true
        tracking_method: Server-wide semaphore
```

**Multi-Scope Enforcement:**

Timmy uses **three concurrent rate limit scopes** to balance user experience, per-model resource allocation, and server-wide LLM capacity:

1. **User Message Scope** (60 messages/hour per user)
   - Prevents individual users from monopolizing LLM capacity
   - Sliding window counter per user
   - Returns `429` with `Retry-After` header when exceeded
   - Configurable via `timmy.max_messages_per_user_per_hour`

2. **Threat Model Session Scope** (50 active sessions per threat model)
   - Prevents a single threat model from accumulating excessive active sessions
   - Checked on session creation only
   - Returns `429` when exceeded
   - Configurable via `timmy.max_sessions_per_threat_model`

3. **Server-Wide LLM Scope** (10 concurrent LLM requests)
   - Prevents server overload from too many simultaneous LLM calls
   - Implemented as a semaphore -- requests queue briefly before rejection
   - Returns `503 Service Unavailable` with `Retry-After` when no slots are available
   - Configurable via `timmy.max_concurrent_llm_requests`

**Usage Tracking:**

Every LLM interaction is recorded to the `timmy_usage` table, tracking prompt tokens, completion tokens, and embedding tokens. Administrators can query usage via admin endpoints with filters for user, threat model, and date range.

**Graceful Degradation:**

Rate limit state is tracked in Redis when available for multi-instance consistency, falling back to in-memory counters for single-instance deployments.

**Rationale:**
- LLM calls are expensive -- concurrent and per-user limits prevent runaway costs
- Per-threat-model session limits prevent resource exhaustion from inactive sessions
- Server-wide LLM concurrency limit protects backend LLM provider capacity
- Usage tracking enables cost monitoring and per-user accountability

---

## Multi-Scope Rate Limiting

### Overview

Multi-scope rate limiting applies **multiple independent rate limits** to a single request, enforcing the **most restrictive limit**. This approach balances security with usability.

### How It Works

For each request to an auth flow endpoint:

1. **Extract identifiers** from request:
   - Session ID (OAuth `state` or SAML request ID)
   - Source IP address
   - User identifier (`login_hint`, email, or username)

2. **Check all scopes** against their respective limits:
   - Session: 100 requests/minute
   - IP: 100 requests/minute (loopback addresses exempt)
   - User: 100 requests/minute (resets on successful login)

3. **Enforce most restrictive limit**:
   - If ANY scope exceeds its limit -> Return 429
   - If ALL scopes are under limit -> Allow request

4. **Record request** in all applicable scopes

5. **Post-authentication cleanup**: On successful token exchange, the user identifier counter is reset

### Tracking Mechanisms

**Session Tracking:**
- OAuth: Extract from `state` query parameter
- SAML: Extract from `SAMLRequest` or `RelayState`
- Lifespan: Typically 5-15 minutes (OAuth spec)
- Storage: Redis sorted set per session ID

**IP Tracking:**
- Source IP from `X-Forwarded-For` (if trusted proxy) or direct connection
- Storage: Redis sorted set per IP address

**User Identifier Tracking:**
- OAuth: `login_hint` query parameter (optional)
- Form login: Username or email field
- Only tracked when identifier is provided
- Storage: Redis sorted set per normalized identifier (lowercase email)

### Redis Key Patterns

**Auth flow scopes:**
```
# Session scope (100 requests/minute)
auth:ratelimit:session:60s:{state_or_request_id}

# IP scope (100 requests/minute)
auth:ratelimit:ip:60s:{ip_address}

# User identifier scope (100 requests/minute, reset on successful login)
auth:ratelimit:user:60s:{normalized_email}
```

**API rate limiting (Tier 3):**
```
# Per-minute limit
api:ratelimit:minute:{user_id}

# Per-hour limit (if configured)
api:ratelimit:hour:{user_id}
```

**IP rate limiting (Tier 1):**
```
ip:ratelimit:60s:{ip_address}
```

**Webhook rate limiting (Tier 4):**
```
webhook:ratelimit:sub:minute:{owner_id}
webhook:ratelimit:sub:day:{owner_id}
webhook:ratelimit:events:minute:{owner_id}
```

**Addon rate limiting (Tier 5):**
```
addon:ratelimit:hour:{user_id}
```

### Graceful Degradation

If Redis is unavailable:
- **All rate limit scopes**: Disabled (logs warning, allows requests through)
- **Service continues**: Rate limiting disabled to maintain availability (fail-open behavior)

---

## Configurable Quotas

### Overview

Tiers 3 (Resource Operations), 4 (Webhooks), 5 (Addon Invocations), and 6 (Timmy) support **per-user configurable quotas**. This allows operators to:
- Increase limits for VIP users or integrations
- Implement tiered subscription plans
- Grant higher quotas to CI/CD systems
- Throttle specific users if needed

### Default Values

| Quota Type | Field | Default Value |
|------------|-------|---------------|
| User API | `max_requests_per_minute` | 1000 |
| User API | `max_requests_per_hour` | 60000 (optional) |
| Webhook | `max_subscriptions` | 10 |
| Webhook | `max_events_per_minute` | 12 |
| Webhook | `max_subscription_requests_per_minute` | 10 |
| Webhook | `max_subscription_requests_per_day` | 20 |
| Addon Invocation | `max_active_invocations` | 3 |
| Addon Invocation | `max_invocations_per_hour` | 10 |

### Admin API Endpoints

TMI provides comprehensive quota management for administrators to control resource limits per user. All quota endpoints require administrator privileges.

#### User API Quota Endpoints

```
GET    /admin/quotas/users              # List all custom user API quotas
GET    /admin/quotas/users/{user_id}    # Get user's API quota
PUT    /admin/quotas/users/{user_id}    # Create/update user's API quota
DELETE /admin/quotas/users/{user_id}    # Delete quota (revert to defaults)
```

**Example: Set higher quota for power user**
```bash
curl -X PUT \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"max_requests_per_minute": 5000, "max_requests_per_hour": 300000}' \
  "https://api.example.com/admin/quotas/users/550e8400-e29b-41d4-a716-446655440000"
```

#### Webhook Quota Endpoints

```
GET    /admin/quotas/webhooks              # List all custom webhook quotas
GET    /admin/quotas/webhooks/{user_id}    # Get user's webhook quota
PUT    /admin/quotas/webhooks/{user_id}    # Create/update webhook quota
DELETE /admin/quotas/webhooks/{user_id}    # Delete quota (revert to defaults)
```

**Example: Set webhook quota**
```bash
curl -X PUT \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "max_subscriptions": 20,
    "max_events_per_minute": 24,
    "max_subscription_requests_per_minute": 20,
    "max_subscription_requests_per_day": 40
  }' \
  "https://api.example.com/admin/quotas/webhooks/550e8400-e29b-41d4-a716-446655440000"
```

#### Addon Invocation Quota Endpoints

```
GET    /admin/quotas/addons              # List all custom addon invocation quotas
GET    /admin/quotas/addons/{user_id}    # Get user's addon invocation quota
PUT    /admin/quotas/addons/{user_id}    # Create/update addon invocation quota
DELETE /admin/quotas/addons/{user_id}    # Delete quota (revert to defaults)
```

**Example: Set addon invocation quota**
```bash
curl -X PUT \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"max_active_invocations": 5, "max_invocations_per_hour": 100}' \
  "https://api.example.com/admin/quotas/addons/550e8400-e29b-41d4-a716-446655440000"
```

#### Common Response Codes

| Code | Description |
|------|-------------|
| `200 OK` | Request successful, returns quota data |
| `201 Created` | Quota created successfully |
| `204 No Content` | Quota deleted successfully |
| `400 Bad Request` | Invalid request body or user ID |
| `401 Unauthorized` | Missing or invalid authentication |
| `403 Forbidden` | User is not an administrator |
| `404 Not Found` | Quota or user not found |

#### Best Practices

1. **List Before Modifying**: Use list endpoints to discover which users have custom quotas
2. **Pagination**: Always use `limit` and `offset` parameters for large result sets
3. **Default Values**: Only set custom quotas when needed; defaults work for most users
4. **Documentation**: Document why specific users have custom quotas

---

## Quota Caching

To avoid database queries on every API request, TMI implements an in-memory quota cache with automatic expiration and invalidation.

**Behavior:**
- **Cache TTL:** 60 seconds -- quotas are fetched from the database at most once per minute per user
- **Automatic invalidation:** When an administrator updates or deletes a quota via the admin API, the cache entry for that user is invalidated immediately
- **Performance:** Cache hits add ~0.1ms latency vs ~5-10ms for database queries, resulting in 99%+ reduction in database load for quota checks

**Trade-off:** Quota changes propagate within 60 seconds under normal operation, or immediately when changed via the admin API (which triggers cache invalidation)

---

## Rate Limit Headers

When a rate limit is enforced, the API returns HTTP 429 with informative headers:

### Response Headers

| Header | Type | Description | Example |
|--------|------|-------------|---------|
| `X-RateLimit-Limit` | Integer | Maximum requests allowed in window | `100` |
| `X-RateLimit-Remaining` | Integer | Requests remaining in current window | `0` |
| `X-RateLimit-Reset` | Integer | Unix timestamp when window resets | `1640000000` |
| `Retry-After` | Integer | Seconds to wait before retrying | `60` |

### Example 429 Response

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1732233600
Retry-After: 45

{
  "error": "rate_limit_exceeded",
  "error_description": "Rate limit exceeded. Please retry after the specified time."
}
```

### Multi-Scope Headers

For auth flow endpoints with multi-scope limits, headers reflect the **most restrictive scope**:

```http
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 5
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1732233660
Retry-After: 30
X-RateLimit-Scope: session

{
  "error": "rate_limit_exceeded",
  "error_description": "Auth flow rate limit exceeded (session scope). Please retry after the specified time."
}
```

---

## Client Integration

### Best Practices

1. **Always check rate limit headers** in responses (even 200 OK)
2. **Implement exponential backoff** when receiving 429
3. **Respect Retry-After header** before retrying
4. **Pre-emptively throttle** when `X-RateLimit-Remaining` is low

### Sample Client Code

#### Python

```python
import requests
import time

def make_request_with_retry(url, headers, max_retries=3):
    for attempt in range(max_retries):
        response = requests.get(url, headers=headers)

        if response.status_code == 429:
            retry_after = int(response.headers.get('Retry-After', 60))
            print(f"Rate limited. Waiting {retry_after} seconds...")
            time.sleep(retry_after)
            continue

        # Check remaining quota
        remaining = int(response.headers.get('X-RateLimit-Remaining', 100))
        if remaining < 10:
            print(f"Warning: Only {remaining} requests remaining")

        return response

    raise Exception("Max retries exceeded")
```

#### Go

```go
func makeRequestWithRetry(url string, token string, maxRetries int) (*http.Response, error) {
    client := &http.Client{}

    for attempt := 0; attempt < maxRetries; attempt++ {
        req, _ := http.NewRequest("GET", url, nil)
        req.Header.Set("Authorization", "Bearer " + token)

        resp, err := client.Do(req)
        if err != nil {
            return nil, err
        }

        if resp.StatusCode == 429 {
            retryAfter, _ := strconv.Atoi(resp.Header.Get("Retry-After"))
            if retryAfter == 0 {
                retryAfter = 60
            }
            log.Printf("Rate limited. Waiting %d seconds...", retryAfter)
            time.Sleep(time.Duration(retryAfter) * time.Second)
            continue
        }

        // Check remaining quota
        remaining, _ := strconv.Atoi(resp.Header.Get("X-RateLimit-Remaining"))
        if remaining < 10 {
            log.Printf("Warning: Only %d requests remaining", remaining)
        }

        return resp, nil
    }

    return nil, fmt.Errorf("max retries exceeded")
}
```

#### JavaScript/TypeScript

```typescript
async function makeRequestWithRetry(
    url: string,
    token: string,
    maxRetries: number = 3
): Promise<Response> {
    for (let attempt = 0; attempt < maxRetries; attempt++) {
        const response = await fetch(url, {
            headers: { 'Authorization': `Bearer ${token}` }
        });

        if (response.status === 429) {
            const retryAfter = parseInt(response.headers.get('Retry-After') || '60');
            console.log(`Rate limited. Waiting ${retryAfter} seconds...`);
            await new Promise(resolve => setTimeout(resolve, retryAfter * 1000));
            continue;
        }

        // Check remaining quota
        const remaining = parseInt(response.headers.get('X-RateLimit-Remaining') || '100');
        if (remaining < 10) {
            console.warn(`Warning: Only ${remaining} requests remaining`);
        }

        return response;
    }

    throw new Error('Max retries exceeded');
}
```

---

## Implementation Notes

### Middleware Integration

**Rate Limit Middleware** (`api/rate_limit_middleware.go`):
- Registered globally in router: `r.Use(api.RateLimitMiddleware(apiServer))`
- Applied to all authenticated endpoints
- Skips public discovery endpoints (`/.well-known/*`)
- Skips auth flow endpoints (OAuth, SAML)
- Skips unauthenticated requests with no `user_id` in context (e.g., `GET /` health check)
- Extracts user ID from JWT context
- Checks per-minute and per-hour limits
- Returns HTTP 429 with retry-after on limit exceeded
- Adds rate limit headers to all responses
- Fails open on errors (allows request, logs warning)

**IP Rate Limit Middleware** (`api/ip_and_auth_rate_limit_middleware.go`):
- Registered: `r.Use(api.IPRateLimitMiddleware(apiServer))`
- Protects public endpoints from IP-based abuse
- 10 requests/minute per IP address (configurable via `TMI_RATELIMIT_PUBLIC_RPM`)
- Loopback addresses (`127.0.0.0/8`, `::1`) are exempt
- Uses Redis sorted sets for distributed tracking
- Can be fully disabled via `TMI_DISABLE_RATE_LIMITING=true`
- Needs completion: see ericfitz/tmi#235

**Auth Flow Rate Limit Middleware** (`api/ip_and_auth_rate_limit_middleware.go`):
- Registered: `r.Use(api.AuthFlowRateLimitMiddleware(apiServer))`
- Applies to OAuth and SAML endpoints
- Multi-scope tracking (session, IP, user identifier)
- Loopback addresses (`127.0.0.0/8`, `::1`) are exempt from IP scope
- Resets user identifier counter on successful token exchange (HTTP 200 on `/oauth2/token`)
- Prevents credential stuffing and auth flow abuse
- Disabled when `TMI_BUILD_MODE=test` to avoid false failures during integration tests
- Can be fully disabled via `TMI_DISABLE_RATE_LIMITING=true`
- Needs completion: see ericfitz/tmi#234

### Trusted Proxy Configuration

TMI supports configurable trusted proxies for accurate client IP extraction when deployed behind load balancers or reverse proxies.

**Configuration:** `TMI_TRUSTED_PROXIES` (comma-separated CIDRs/IPs)

**Behavior:**
- **When set:** Gin validates the `X-Forwarded-For` header chain against the trusted proxy list. Only the rightmost untrusted IP is used for rate limiting, preventing clients from spoofing their IP via the header.
- **When not set (default):** The first IP in `X-Forwarded-For` is used directly, falling back to `X-Real-IP`, then `RemoteAddr`. This is backward-compatible but allows IP spoofing.

**Common configurations:**

| Environment | Trusted Proxies |
|------------|-----------------|
| AWS ALB | ALB subnet CIDRs (e.g., `10.0.0.0/16`) |
| Kubernetes | Pod network CIDR (e.g., `10.244.0.0/16`) |
| Cloudflare | [Cloudflare IP ranges](https://www.cloudflare.com/ips/) |
| Local dev | Not needed (direct connections) |

**Security note:** If your deployment uses a reverse proxy and you do not configure `TMI_TRUSTED_PROXIES`, clients can bypass IP-based rate limiting by setting a fake `X-Forwarded-For` header. For production deployments behind a proxy, always configure this setting.

### Technology Stack

**Rate Limiting:**
- **Algorithm:** Sliding window using Redis sorted sets
- **Storage:** Redis sorted sets (ZSET)
- **Key Pattern:** `{domain}:ratelimit:{scope}:{identifier}` (see Redis Key Patterns above)
- **TTL:** Window duration + 60 seconds buffer

**Quota Storage:**
- Configurable quotas stored in the database, accessed via the admin API
- Cached in-memory with 60-second TTL (see [Quota Caching](#quota-caching))

**Graceful Degradation:**
- Redis unavailable -> Rate limiting disabled, logs warning
- Database unavailable -> Falls back to default quotas
- Maintains service availability over strict enforcement

### Performance Considerations

**Redis Operations:**
- Rate limit checks: 4-5 Redis commands per check (ZREMRANGEBYSCORE, ZCOUNT, ZRANGEWITHSCORES, EXPIRE pipelined; then ZADD if allowed)
- First four commands pipelined for atomicity and performance
- ZADD issued separately only when the request is under the limit
- Expected latency: <5ms per check

**Database Queries:**
- Quota lookups cached in-memory (TTL: 60 seconds)
- No database query on every request
- Quota changes take effect within 60 seconds

**Sliding Window Cleanup:**
- Automatic via ZREMRANGEBYSCORE before each check
- TTL ensures old keys are eventually cleaned up
- No separate cleanup job needed

### Security Considerations

**Distributed Attacks:**
- Multi-scope limiting prevents single-vector attacks
- User identifier tracking stops credential stuffing
- IP limiting prevents single-IP DoS

**Quota Bypass:**
- JWT validation ensures user identity
- Redis atomic operations prevent race conditions
- Database foreign key constraints prevent orphaned quotas

**Information Disclosure:**
- Rate limit headers reveal system limits (acceptable for public API)
- Error messages don't expose internal implementation details
- Quota configuration not exposed via user-facing APIs

---

## References

### Related Documentation

- [[API-Specifications]] - Full API specification with rate limit extensions
- [[Webhook-Integration]] - Webhook configuration and rate limiting
- [[Addon-System]] - Addon invocation rate limiting
- [[Timmy-AI-Assistant]] - Timmy AI chat feature and rate limiting

### Standards and RFCs

- [RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749) - OAuth 2.0 Authorization Framework
- [RFC 6585](https://datatracker.ietf.org/doc/html/rfc6585) - HTTP Status Code 429 (Too Many Requests)
- [IETF Draft: RateLimit Headers](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/) - Standard rate limit headers

### Tools and Libraries

- [Redis](https://redis.io/) - In-memory data store for rate limiting
- [go-redis](https://github.com/go-redis/redis) - Go Redis client
- [oapi-codegen](https://github.com/oapi-codegen/oapi-codegen) - OpenAPI code generation

