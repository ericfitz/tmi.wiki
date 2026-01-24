# REST API Reference

This page provides a comprehensive reference to TMI's REST API endpoints organized by resource category.

## API Specifications

### OpenAPI Documentation

The complete API specification is available in OpenAPI 3.0.3 format:

**Source Specification**:
- **File**: [tmi-openapi.json](https://github.com/ericfitz/tmi/blob/master/docs/reference/apis/tmi-openapi.json)
- **Version**: 1.0.0
- **Format**: JSON with $ref references

**Processed Specifications** (all references resolved):
- [Resolved JSON](https://github.com/ericfitz/tmi/blob/master/docs/reference/apis/openapi-specifications-generated/tmi-openapi-specification-1.0.0-resolved.json)
- [Resolved YAML](https://github.com/ericfitz/tmi/blob/master/docs/reference/apis/openapi-specifications-generated/tmi-openapi-specification-1.0.0-resolved.yaml)

**Interactive Documentation**:
- [HTML Documentation](https://github.com/ericfitz/tmi/tree/master/docs/reference/apis/html-documentation-generated)
- [Swagger Editor](https://editor.swagger.io/) - Import tmi-openapi.json

### Base URL

**Development**: `http://localhost:8080`

**Production**: `https://api.tmi.dev`

**API Prefix**: `/api/v1` (coming soon, currently endpoints at root)

## Rate Limiting

All API endpoints are subject to rate limiting to ensure fair usage and system stability. TMI implements a four-tier rate limiting strategy:

- **Public Discovery**: 10 requests/minute (IP-based)
- **Auth Flows**: Multi-scope limits (session, IP, user identifier)
- **Resource Operations**: 100 requests/minute per user (configurable)
- **Webhooks**: Multiple limits including subscriptions and events (configurable)

When rate limited, the API returns **429 Too Many Requests** with `X-RateLimit-*` and `Retry-After` headers.

**See**: [[API-Rate-Limiting]] for complete rate limiting documentation including client integration examples.

## Endpoint Categories

### Core Resources

1. **[Threat Models](#threat-models)** - Threat modeling workspaces
2. **[Diagrams](#diagrams)** - Data flow diagrams
3. **[Threats](#threats)** - Security threats
4. **[Assets](#assets)** - System assets
5. **[Documents](#documents)** - Reference documents
6. **[Notes](#notes)** - Markdown notes
7. **[Repositories](#repositories)** - Source code repositories
8. **[Metadata](#metadata)** - Custom metadata

### Integration Resources

9. **[Webhooks](#webhooks)** - Webhook subscriptions and deliveries
10. **[Addons](#addons)** - Addon registrations and invocations
11. **[Authorization](#authorization)** - Access control

### System Resources

12. **[Users](#users)** - User management
13. **[Health](#health)** - System health and readiness
14. **[Authentication](#authentication)** - OAuth endpoints

## Threat Models

Threat models are the primary workspace for security analysis.

### List Threat Models

```http
GET /threat_models
Authorization: Bearer {token}
```

**Query Parameters**:
- `limit` (integer): Number of results (default: 50, max: 500)
- `offset` (integer): Pagination offset (default: 0)
- `owner` (string): Filter by owner email
- `created_after` (RFC3339): Filter by creation date
- `sort` (string): Sort field (e.g., `-created_at`)

**Response** (200 OK):
```json
{
  "items": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "name": "Production API Security",
      "description": "Threat model for production API",
      "owner": "security@example.com",
      "created_at": "2025-01-15T10:00:00Z",
      "modified_at": "2025-01-15T15:30:00Z",
      "diagram_count": 3,
      "threat_count": 12,
      "document_count": 2
    }
  ],
  "total": 25,
  "limit": 50,
  "offset": 0
}
```

### Get Threat Model

```http
GET /threat_models/{id}
Authorization: Bearer {token}
```

**Response** (200 OK):
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "Production API Security",
  "description": "Comprehensive threat model for production API services",
  "owner": "security@example.com",
  "created_by": "alice@example.com",
  "created_at": "2025-01-15T10:00:00Z",
  "modified_at": "2025-01-15T15:30:00Z",
  "authorization": [
    {
      "subject": "security-team",
      "subject_type": "group",
      "role": "writer"
    }
  ],
  "metadata": {
    "project": "API-Gateway",
    "compliance": "GDPR"
  }
}
```

### Create Threat Model

```http
POST /threat_models
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "My Threat Model",
  "description": "Security analysis for new feature",
  "authorization": [
    {
      "subject": "security-team",
      "subject_type": "group",
      "role": "writer"
    }
  ],
  "metadata": {
    "project": "MyProject"
  }
}
```

**Response** (201 Created):
```json
{
  "id": "7d8f6e5c-4b3a-2190-8765-fedcba987654",
  "name": "My Threat Model",
  "owner": "alice@example.com",
  "created_at": "2025-01-15T16:00:00Z"
}
```

**Important**: Do NOT include server-generated fields:
- `id` - Server generates UUID
- `owner` - Extracted from JWT token
- `created_at`, `modified_at` - Set by server
- Calculated counts (`diagram_count`, etc.)

### Update Threat Model

**Full Update** (PUT):
```http
PUT /threat_models/{id}
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "Updated Name",
  "description": "Updated description",
  "authorization": [...]
}
```

**Partial Update** (PATCH):
```http
PATCH /threat_models/{id}
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "New Name Only"
}
```

**Response** (200 OK): Returns updated resource

### Delete Threat Model

```http
DELETE /threat_models/{id}
Authorization: Bearer {token}
```

**Response** (204 No Content)

**Note**: Requires owner role. Cascades to all related resources.

## Diagrams

Data flow diagrams visualize system architecture.

### List Diagrams

```http
GET /threat_models/{threat_model_id}/diagrams
Authorization: Bearer {token}
```

**Query Parameters**: Same as threat models (limit, offset, sort)

**Response** (200 OK):
```json
{
  "items": [
    {
      "id": "diagram-uuid",
      "threat_model_id": "tm-uuid",
      "title": "System Architecture",
      "diagram_type": "data_flow",
      "version": 3,
      "created_at": "2025-01-15T10:00:00Z"
    }
  ]
}
```

### Get Diagram

```http
GET /diagrams/{id}
Authorization: Bearer {token}
```

**Response** (200 OK):
```json
{
  "id": "diagram-uuid",
  "threat_model_id": "tm-uuid",
  "title": "System Architecture",
  "diagram_type": "data_flow",
  "diagram_json": {
    "cells": [...],
    "assets": [...]
  },
  "version": 3,
  "created_at": "2025-01-15T10:00:00Z",
  "modified_at": "2025-01-15T14:30:00Z"
}
```

### Create Diagram

```http
POST /threat_models/{threat_model_id}/diagrams
Authorization: Bearer {token}
Content-Type: application/json

{
  "title": "System Architecture",
  "diagram_type": "data_flow",
  "diagram_json": {
    "cells": [],
    "assets": []
  }
}
```

### Update/Delete Diagram

Similar patterns to threat models.

**Real-time editing**: Use WebSocket API for collaborative diagram editing (see [[WebSocket-API-Reference]]).

## Threats

Security threats identified in threat models.

### List Threats

```http
GET /threats
Authorization: Bearer {token}
```

**Query Parameters**:
- `threat_model_id` (UUID): Filter by threat model
- `severity` (string): Filter by severity (critical, high, medium, low)
- `status` (string): Filter by status
- `category` (string): Filter by category

**Response** (200 OK):
```json
{
  "items": [
    {
      "id": "threat-uuid",
      "threat_model_id": "tm-uuid",
      "title": "SQL Injection Vulnerability",
      "description": "User input not sanitized",
      "category": "injection",
      "severity": "high",
      "likelihood": "medium",
      "status": "open",
      "mitigation": "Use parameterized queries",
      "created_at": "2025-01-15T11:00:00Z"
    }
  ]
}
```

### Create Threat

```http
POST /threats
Authorization: Bearer {token}
Content-Type: application/json

{
  "threat_model_id": "tm-uuid",
  "title": "SQL Injection Vulnerability",
  "description": "Detailed description",
  "category": "injection",
  "severity": "high",
  "likelihood": "medium",
  "mitigation": "Use parameterized queries"
}
```

## Webhooks

Webhook subscriptions for real-time event notifications.

### Create Webhook Subscription

```http
POST /webhook/subscriptions
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "My Integration",
  "url": "https://your-domain.com/webhooks/tmi",
  "events": ["threat_model.created", "threat_model.updated"],
  "secret": "your-hmac-secret",
  "threat_model_id": "tm-uuid"
}
```

**Response** (201 Created):
```json
{
  "id": "webhook-uuid",
  "status": "pending_verification",
  "name": "My Integration",
  "url": "https://your-domain.com/webhooks/tmi",
  "events": ["threat_model.created", "threat_model.updated"],
  "created_at": "2025-01-15T10:00:00Z"
}
```

**Challenge-Response**: TMI sends challenge to verify endpoint before activating subscription.

### List Webhook Subscriptions

```http
GET /webhook/subscriptions
Authorization: Bearer {token}
```

### Get Webhook Subscription

```http
GET /webhook/subscriptions/{id}
Authorization: Bearer {token}
```

### Delete Webhook Subscription

```http
DELETE /webhook/subscriptions/{id}
Authorization: Bearer {token}
```

### List Webhook Deliveries

```http
GET /webhook/deliveries
Authorization: Bearer {token}
```

**Query Parameters**:
- `subscription_id` (UUID): Filter by subscription
- `status` (string): Filter by status (pending, delivered, failed)

**Response** (200 OK):
```json
{
  "items": [
    {
      "id": "delivery-uuid",
      "subscription_id": "webhook-uuid",
      "event_type": "threat_model.created",
      "status": "delivered",
      "attempts": 1,
      "created_at": "2025-01-15T12:00:00Z",
      "delivered_at": "2025-01-15T12:00:01Z"
    }
  ]
}
```

See [[Webhook-Integration]] for complete webhook documentation.

## Addons

Addon registrations and invocations.

### List Addons

```http
GET /addons
Authorization: Bearer {token}
```

**Query Parameters**:
- `threat_model_id` (UUID): Filter by threat model

**Response** (200 OK):
```json
{
  "addons": [
    {
      "id": "addon-uuid",
      "name": "STRIDE Analysis",
      "description": "Automated STRIDE analysis",
      "icon": "material-symbols:security",
      "objects": ["threat_model", "asset"],
      "created_at": "2025-01-15T10:00:00Z"
    }
  ]
}
```

### Create Addon (Admin Only)

```http
POST /addons
Authorization: Bearer {admin-token}
Content-Type: application/json

{
  "name": "STRIDE Analysis",
  "webhook_id": "webhook-uuid",
  "description": "Automated STRIDE analysis",
  "icon": "material-symbols:security",
  "objects": ["threat_model", "asset"]
}
```

### Invoke Addon

```http
POST /addons/{addon_id}/invoke
Authorization: Bearer {token}
Content-Type: application/json

{
  "threat_model_id": "tm-uuid",
  "object_type": "asset",
  "object_id": "asset-uuid",
  "payload": {
    "analysis_type": "full"
  }
}
```

**Response** (202 Accepted):
```json
{
  "invocation_id": "invocation-uuid",
  "status": "pending",
  "created_at": "2025-01-15T12:00:00Z"
}
```

### Get Invocation Status

```http
GET /invocations/{invocation_id}
Authorization: Bearer {token}
```

**Response** (200 OK):
```json
{
  "id": "invocation-uuid",
  "addon_id": "addon-uuid",
  "status": "in_progress",
  "status_percent": 75,
  "status_message": "Analyzing assets...",
  "created_at": "2025-01-15T12:00:00Z",
  "status_updated_at": "2025-01-15T12:02:30Z"
}
```

See [[Addon-System]] for complete addon documentation.

## Authorization

Manage access control for resources.

### Get Authorization

```http
GET /threat_models/{id}/authorization
Authorization: Bearer {token}
```

**Response** (200 OK):
```json
{
  "owner": "alice@example.com",
  "authorization": [
    {
      "subject": "security-team",
      "subject_type": "group",
      "role": "writer"
    },
    {
      "subject": "bob@example.com",
      "subject_type": "user",
      "role": "reader"
    }
  ]
}
```

### Update Authorization (Owner Only)

```http
PUT /threat_models/{id}/authorization
Authorization: Bearer {token}
Content-Type: application/json

{
  "authorization": [
    {
      "subject": "security-team",
      "subject_type": "group",
      "role": "writer"
    }
  ]
}
```

**Roles**:
- `owner` - Full permissions (set via owner field, not authorization array)
- `writer` - Read and write, cannot delete or change permissions
- `reader` - Read-only access

**Subject Types**:
- `user` - Individual user (by email)
- `group` - Group of users

**Special Groups**:
- `everyone` - All authenticated users

## Users

<!-- Migrated from: docs/developer/planning/user-group-management-implementation-status.md on 2025-01-24 -->

User management and profile information. Includes self-service endpoints (`/me`) and administrator endpoints (`/admin`).

### Get Current User

```http
GET /me
Authorization: Bearer {token}
```

**Response** (200 OK):
```json
{
  "internal_uuid": "550e8400-e29b-41d4-a716-446655440000",
  "email": "alice@example.com",
  "name": "Alice Smith",
  "provider": "google",
  "created_at": "2025-01-01T00:00:00Z",
  "last_login": "2025-01-24T10:30:00Z"
}
```

### Admin User Management

These endpoints require administrator privileges.

#### List All Users (Admin)

```http
GET /admin/users
Authorization: Bearer {admin-token}
```

**Query Parameters**:
- `provider` (string): Filter by identity provider (e.g., `google`, `saml_okta`)
- `email` (string): Filter by email (case-insensitive substring match)
- `created_after` (RFC3339): Filter by creation date
- `created_before` (RFC3339): Filter by creation date
- `last_login_after` (RFC3339): Filter by last login date
- `last_login_before` (RFC3339): Filter by last login date
- `limit` (integer): Number of results (default: 50, max: 500)
- `offset` (integer): Pagination offset (default: 0)
- `sort_by` (string): Sort field (`created_at`, `last_login`, `email`)
- `sort_order` (string): Sort direction (`asc`, `desc`)

**Response** (200 OK):
```json
{
  "users": [
    {
      "internal_uuid": "550e8400-e29b-41d4-a716-446655440000",
      "provider": "google",
      "provider_user_id": "alice@example.com",
      "email": "alice@example.com",
      "name": "Alice Smith",
      "email_verified": true,
      "created_at": "2025-01-01T00:00:00Z",
      "last_login": "2025-01-24T10:30:00Z",
      "is_admin": false,
      "active_threat_models": 5
    }
  ],
  "total": 150,
  "limit": 50,
  "offset": 0
}
```

#### Get User (Admin)

```http
GET /admin/users/{internal_uuid}
Authorization: Bearer {admin-token}
```

**Response** (200 OK): Same structure as list item with enriched fields.

#### Update User (Admin)

```http
PATCH /admin/users/{internal_uuid}
Authorization: Bearer {admin-token}
Content-Type: application/json

{
  "email": "newemail@example.com",
  "name": "Updated Name",
  "email_verified": true
}
```

**Response** (200 OK): Updated user object.

#### Delete User (Admin)

```http
DELETE /admin/users/{internal_uuid}
Authorization: Bearer {admin-token}
```

**Behavior**:
- Transfers ownership of threat models to alternate owners if available
- Deletes threat models with no alternate owners
- Removes all user permissions and sessions
- Audit logs deletion with statistics

**Response**: 204 No Content

### Admin Group Management

Groups can be identity provider groups (from SAML/OAuth) or TMI-managed groups.

#### List All Groups (Admin)

```http
GET /admin/groups
Authorization: Bearer {admin-token}
```

**Query Parameters**:
- `provider` (string): Filter by provider (`*` for TMI-managed groups)
- `group_name` (string): Filter by name (case-insensitive substring match)
- `used_in_authorizations` (boolean): Filter by authorization usage
- `limit` (integer): Number of results (default: 50, max: 500)
- `offset` (integer): Pagination offset (default: 0)
- `sort_by` (string): Sort field (`group_name`, `first_used`, `last_used`, `usage_count`)
- `sort_order` (string): Sort direction (`asc`, `desc`)

**Response** (200 OK):
```json
{
  "groups": [
    {
      "internal_uuid": "550e8400-e29b-41d4-a716-446655440001",
      "provider": "saml_okta",
      "group_name": "security-team",
      "name": "Security Team",
      "description": "Corporate security team",
      "first_used": "2025-01-01T00:00:00Z",
      "last_used": "2025-01-24T10:30:00Z",
      "usage_count": 15,
      "used_in_authorizations": true,
      "used_in_admin_grants": false
    }
  ],
  "total": 25,
  "limit": 50,
  "offset": 0
}
```

#### Create Group (Admin)

```http
POST /admin/groups
Authorization: Bearer {admin-token}
Content-Type: application/json

{
  "group_name": "custom-reviewers",
  "name": "Custom Reviewers",
  "description": "TMI-managed reviewer group"
}
```

**Note**: Creates a TMI-managed group (provider="*"). IdP groups are created automatically when referenced.

**Response** (201 Created): Created group object.

#### Update Group (Admin)

```http
PATCH /admin/groups/{internal_uuid}
Authorization: Bearer {admin-token}
Content-Type: application/json

{
  "name": "Updated Group Name",
  "description": "Updated description"
}
```

**Response** (200 OK): Updated group object.

#### Delete Group (Admin)

```http
DELETE /admin/groups/{internal_uuid}
Authorization: Bearer {admin-token}
```

**Note**: Cannot delete protected groups (e.g., `everyone`).

**Response**: 204 No Content

#### Group Membership (Admin)

```http
GET /admin/groups/{internal_uuid}/members
POST /admin/groups/{internal_uuid}/members
DELETE /admin/groups/{internal_uuid}/members/{user_uuid}
```

Manage members for TMI-managed groups. IdP group membership is managed by the identity provider.

### SAML User Listing

For SAML integrations, users can list other users from their same provider (for UI autocomplete).

```http
GET /saml/providers/{idp}/users
Authorization: Bearer {token}
```

**Security**: Requires authenticated user from the same SAML provider.

**Query Parameters**:
- `email` (string): Filter by email (case-insensitive substring match)
- `limit` (integer): Number of results (default: 100, max: 500)
- `offset` (integer): Pagination offset (default: 0)

**Response** (200 OK):
```json
{
  "idp": "saml_okta",
  "users": [
    {
      "internal_uuid": "550e8400-e29b-41d4-a716-446655440000",
      "email": "alice@example.com",
      "name": "Alice Smith",
      "last_login": "2025-01-24T10:30:00Z"
    }
  ],
  "total": 50
}
```

## Health

System health and readiness endpoints.

### Health Check

```http
GET /health
```

**Response** (200 OK):
```json
{
  "status": "healthy",
  "version": "1.0.0",
  "timestamp": "2025-01-15T12:00:00Z"
}
```

### Readiness Check

```http
GET /ready
```

**Response**:
- **200 OK**: System ready (database and Redis connected)
- **503 Service Unavailable**: System not ready

## Authentication

OAuth authentication endpoints.

### Initiate OAuth Login

```http
GET /auth/{provider}/login
```

**Providers**: `github`, `google`, `microsoft`, `saml`

**Response**: Redirects to OAuth provider

### OAuth Callback

```http
GET /auth/{provider}/callback?code={code}
```

**Response**: Returns JWT token or redirects to application

## Common Patterns

### Error Handling

All errors follow standard format:

```json
{
  "error": "error_code",
  "message": "Human-readable error message",
  "details": {
    "field": "Additional context"
  }
}
```

**Example Usage**:
```javascript
try {
  const response = await fetch('/api/v1/threat-models', {
    headers: { 'Authorization': `Bearer ${token}` }
  });

  if (!response.ok) {
    const error = await response.json();
    console.error(`Error: ${error.message}`);
    // Handle specific error codes
    if (error.error === 'unauthorized') {
      // Re-authenticate
    }
  }

  const data = await response.json();
  // Process data
} catch (e) {
  console.error('Network error:', e);
}
```

### Pagination

```javascript
async function fetchAllThreatModels() {
  const allModels = [];
  let offset = 0;
  const limit = 50;

  while (true) {
    const response = await fetch(
      `/api/v1/threat-models?limit=${limit}&offset=${offset}`,
      { headers: { 'Authorization': `Bearer ${token}` }}
    );

    const data = await response.json();
    allModels.push(...data.items);

    if (allModels.length >= data.total) {
      break;
    }

    offset += limit;
  }

  return allModels;
}
```

### Filtering and Sorting

```bash
# Combine filters and sorting
GET /api/v1/threat-models?owner=alice@example.com&created_after=2025-01-01&sort=-created_at&limit=20
```

## SDK Examples

### Python

```python
from tmi_client import TMIClient

client = TMIClient(
    base_url='https://api.tmi.dev',
    token='your-jwt-token'
)

# List threat models
threat_models = client.threat_models.list(
    owner='alice@example.com',
    limit=10
)

# Create threat model
new_tm = client.threat_models.create({
    'name': 'My Threat Model',
    'description': 'Security analysis'
})

# Get threat model
tm = client.threat_models.get(new_tm['id'])

# Update threat model
client.threat_models.update(tm['id'], {
    'description': 'Updated description'
})
```

### JavaScript

```javascript
import { TMIClient } from '@tmi/client';

const client = new TMIClient({
  baseUrl: 'https://api.tmi.dev',
  token: 'your-jwt-token'
});

// List threat models
const threatModels = await client.threatModels.list({
  owner: 'alice@example.com',
  limit: 10
});

// Create threat model
const newTm = await client.threatModels.create({
  name: 'My Threat Model',
  description: 'Security analysis'
});
```

## Related Documentation

- [[API-Overview]] - API design and authentication
- [[WebSocket-API-Reference]] - WebSocket API details
- [[API-Workflows]] - Common usage patterns
- [[API-Integration]] - Integration guide
- [[API-Specifications]] - Complete OpenAPI spec
- [[Webhook-Integration]] - Webhook documentation
- [[Addon-System]] - Addon documentation
