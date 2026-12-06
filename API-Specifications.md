# API Specifications

TMI provides comprehensive API specifications in multiple formats to support integration with various tools and clients.

## OpenAPI 3.0 Specification

The primary REST API is fully documented using OpenAPI 3.0.3.

### Source Specification

- **File**: `tmi-openapi.json` (v1.4.0)
- **Location**: [tmi/api-schema/tmi-openapi.json](https://github.com/ericfitz/tmi/blob/dev/1.4.0/api-schema/tmi-openapi.json)
- **Format**: JSON with internal `$ref` references (all references point within the same file)
- **Includes**: Complete request/response schemas, authentication, and examples
- **153 endpoints** across 28 resource categories

### Code Generation

Server stubs and typed models are generated from the OpenAPI spec using [oapi-codegen](https://github.com/oapi-codegen/oapi-codegen):

```bash
make generate-api
```

This runs `oapi-codegen` with the config in `oapi-codegen-config.yml`, producing `api/api.go` with Gin server bindings and embedded spec.

## REST API Endpoints

The OpenAPI specification documents all REST endpoints across the following resource categories:

- **Threat Models** - CRUD operations and management
- **Threat Model Sub-Resources** - Diagrams, threats, assets, documents, notes, and repositories
- **Threats** - Threat entity management within threat models
- **Assets** - Asset entity management within threat models
- **Documents** - Document entity management within threat models
- **Repositories** - Source code repository linking within threat models
- **Notes** - Note entity management within threat models
- **Diagrams** - Diagram management including collaborative editing
- **Audit Trail** - Audit trail and version history for threat model entities
- **Addons** - Add-on registration and invocation for extending threat modeling
- **Projects** - Project management
- **Teams** - Team management
- **Authentication** - OAuth 2.0 authorization, token exchange, and provider management
- **SAML** - SAML 2.0 SSO and SLO endpoints
- **OAuth Discovery / OIDC Discovery** - Authorization server metadata per RFC 8414
- **User Account** - Current user operations including preferences and logout
- **Administration** - User management, groups, and quota configuration
- **Collaboration** - Real-time collaboration session management via WebSocket
- **Configuration** - Client configuration endpoints
- **Survey Administration / Intake / Triage** - Survey lifecycle endpoints
- **Webhooks / Webhook Deliveries** - Webhook subscription and delivery management
- **WebSocket** - WebSocket authentication and ticket management
- **General** - API information and health check

For detailed endpoint documentation:

1. Open `tmi-openapi.json` in [Swagger Editor](https://editor.swagger.io/)
2. Import the specification into tools like Postman, Insomnia, or Redocly

## AsyncAPI Specification

The WebSocket collaboration protocol is documented using AsyncAPI.

- **File**: `tmi-asyncapi.yml`
- **Location**: [tmi/api-schema/tmi-asyncapi.yml](https://github.com/ericfitz/tmi/blob/dev/1.4.0/api-schema/tmi-asyncapi.yml)
- **Describes**: Real-time diagram updates and collaborative editing via WebSocket
- **Validation**: Run `make validate-asyncapi` (uses Spectral with `asyncapi-spectral.yaml` ruleset)

## API Workflows

Pre-defined workflow patterns for common integration scenarios.

- **File**: `api-workflows.json`
- **Location**: [tmi/api-schema/api-workflows.json](https://github.com/ericfitz/tmi/blob/dev/1.4.0/api-schema/api-workflows.json)
- **Includes**: Workflows for threat model creation, diagram editing, threat identification, and more

## Arazzo Workflow Specifications

TMI describes its user journeys as hand-written [Arazzo v1.0.1](https://spec.openapis.org/arazzo/latest.html) workflows in `api-schema/`:

- **[`tmi-journeys.arazzo.yaml`](https://github.com/ericfitz/tmi/blob/main/api-schema/tmi-journeys.arazzo.yaml)**: the main journeys (70 workflows).
- **[`tmi-additional-journeys.arazzo.yaml`](https://github.com/ericfitz/tmi/blob/main/api-schema/tmi-additional-journeys.arazzo.yaml)**: additional journeys (5 workflows).
- **[`arazzo-coverage-exempt.yaml`](https://github.com/ericfitz/tmi/blob/main/api-schema/arazzo-coverage-exempt.yaml)**: the operations no journey can drive over plain HTTP (browser redirects, real SAML IdPs, and similar), each with a reason.

The earlier scripted `tmi.arazzo.yaml` / `tmi.arazzo.json` and their generators were retired in 1.23 (issue #1310); the generators are archived under `scripts/archive/arazzo/`. The decision is recorded in [`docs/superpowers/specs/2026-12-04-adr-user-journeys-artifacts.md`](https://github.com/ericfitz/tmi/blob/main/docs/superpowers/specs/2026-12-04-adr-user-journeys-artifacts.md).

### Arazzo Validation and Coverage

Run `pnpm run arazzo:lint:journeys` (`scripts/lint-arazzo-journeys.sh`). For each journeys file it:

1. Checks that the committed `*.arazzo.vacuum-ignore.yaml` file is current (regenerate it with `uv run scripts/gen-arazzo-journeys-ignore.py <arazzo> <ignore>` when the check says it is stale).
2. Lints the file with Vacuum using the `arazzo-journeys-spectral.yaml` ruleset; any error fails the run.
3. Runs `scripts/check-arazzo-journeys.py`, which requires every operation in `tmi-openapi.json` to have at least one success-path step in some journey, or an entry in `arazzo-coverage-exempt.yaml`. Stale exemptions (an exempt operation that is missing from the spec or has a success-path step) also fail.

**ID and expression rules** (per Arazzo v1.0.1):

- `workflowId` and `stepId` must match `[A-Za-z0-9_-]+` and be unique within their scope.
- Runtime expressions use `$steps.stepId.outputs.field` (no curly braces).

## Client Integration

The OpenAPI specification can be used with standard code generation tools to produce client libraries in any language. Import `api-schema/tmi-openapi.json` into tools like:

- [openapi-generator](https://openapi-generator.tech/) - supports Go, Java, Python, JavaScript/TypeScript, and many more
- [oapi-codegen](https://github.com/oapi-codegen/oapi-codegen) - Go-specific generator (used by TMI itself for server stubs)
- [Swagger Editor](https://editor.swagger.io/) - interactive exploration and code generation

## Authentication

All API endpoints require OAuth 2.0 authentication with JWT tokens.

See [[Setting-Up-Authentication]] and the [Authorization Reference](https://github.com/ericfitz/tmi/blob/dev/1.4.0/docs/migrated/reference/architecture/AUTHORIZATION.md) for details on:

- OAuth flow and token acquisition
- Role-based access control (owner, writer, reader)
- Permission resolution logic
- Pseudo-groups (e.g., "everyone")

## Rate Limiting

TMI implements a comprehensive tiered rate limiting strategy with five tiers:

1. **Public Discovery** - IP-based limits for metadata endpoints
2. **Auth Flows** - Multi-scope limits (session, IP, user identifier) for OAuth/SAML
3. **Resource Operations** - User-based configurable limits for API endpoints
4. **Webhooks** - Database-backed quotas for webhook subscriptions
5. **Addon Invocations** - Database-backed quotas for addon execution

The OpenAPI specification includes `x-rate-limit` extensions documenting rate limits for all endpoints. See [[API-Rate-Limiting]] for:

- Detailed tier definitions and limits
- Multi-scope enforcement mechanisms
- Client integration best practices with code examples
- Database schema for configurable quotas
- Implementation status

## API Integration Guides

For practical guidance on using the APIs:

- [[API-Integration]] - Getting started with the API
- [Client Integration Guide](https://github.com/ericfitz/tmi/blob/dev/1.4.0/docs/migrated/developer/integration/client-integration-guide.md) - Detailed integration patterns
- [WebSocket Testing](https://github.com/ericfitz/tmi/blob/dev/1.4.0/docs/migrated/developer/testing/websocket-testing.md) - Real-time collaboration testing

## Using the Specifications

### For API Consumers

1. **Quick Reference**: Open `api-schema/tmi-openapi.json` in [Swagger Editor](https://editor.swagger.io/) or [Redocly](https://redocly.com/)
2. **Client Development**: Generate a client library from the OpenAPI spec using your preferred tool
3. **Tool Integration**: Import the specification into tools like Postman, Insomnia, or API management platforms
4. **Validation**: Validate requests/responses against the source specification

### For API Developers

1. **Source of Truth**: Edit `api-schema/tmi-openapi.json` - never modify generated artifacts
2. **Validation**: Run `make validate-openapi` before committing changes (uses [Vacuum](https://quobix.com/vacuum/) with OWASP rules via `vacuum-ruleset.yaml`)
3. **Code Generation**: After updates, run `make generate-api` to regenerate server stubs via `oapi-codegen`
4. **Version Control**: Commit both source specification and generated `api/api.go` to track evolution

## Versioning

The current API version is **1.4.0** (pre-release `rc.0`). Breaking changes will increment the major version number.

## Related Documentation

- [[API-Workflows]] - Pre-built workflow patterns
- [[Configuration-Reference]] - API configuration options
- [[Security-Best-Practices]] - API security guidance
- [Testing Guide](https://github.com/ericfitz/tmi/blob/dev/1.4.0/docs/migrated/developer/testing/integration-test-plan.md)
