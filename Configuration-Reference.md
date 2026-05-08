# Configuration Reference

This page documents all server and web application configuration options for TMI. For deployment guidance, see [[Deploying-TMI-Server]] and [[Deploying-TMI-Web-Application]].

## Server Configuration (Go Backend)

You can configure the TMI server through environment variables, YAML configuration files, or `.env` files.

### Quick Start

```bash
# Copy and customize the example configuration
cp config-example.yml config-development.yml

# Start the server with a custom config file
./bin/tmiserver --config=/path/to/config.yml
```

### Environment Variable Conventions

All TMI server environment variables use the `TMI_` prefix (for example, `TMI_DATABASE_URL`, `TMI_JWT_SECRET`).

### Database Configuration

For full database setup instructions, see [[Database-Setup]].

#### Database URL (Required)

TMI follows the [12-factor app](https://12factor.net/) pattern, using a single connection URL for database access.

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_DATABASE_URL` | _(none)_ | Database connection URL (required) |
| `TMI_ORACLE_WALLET_LOCATION` | _(none)_ | Path to Oracle wallet directory (Oracle Autonomous Database only) |

**Supported URL Formats:**
```
# PostgreSQL
postgres://user:pass@host:5432/db?sslmode=require

# MySQL
mysql://user:pass@host:3306/db

# SQL Server
sqlserver://user:pass@host:1433?database=db

# SQLite
sqlite:///path/to/file.db

# Oracle
oracle://user:pass@host:1521/service_name
```

#### Connection Pool Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_DB_MAX_OPEN_CONNS` | 10 | Maximum number of open connections |
| `TMI_DB_MAX_IDLE_CONNS` | 2 | Maximum number of idle connections |
| `TMI_DB_CONN_MAX_LIFETIME` | 240 | Maximum connection lifetime (seconds) |
| `TMI_DB_CONN_MAX_IDLE_TIME` | 30 | Maximum idle time before a connection is closed (seconds) |

#### Redis

If you provide `TMI_REDIS_URL`, it takes precedence over the individual host, port, password, and database fields.

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_REDIS_URL` | _(none)_ | Full Redis connection URL |
| `TMI_REDIS_HOST` | localhost | Redis server host |
| `TMI_REDIS_PORT` | 6379 | Redis server port |
| `TMI_REDIS_PASSWORD` | _(none)_ | Redis password |
| `TMI_REDIS_DB` | 0 | Redis database number |

### Server Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_SERVER_PORT` | 8080 | HTTP/HTTPS server port |
| `TMI_SERVER_INTERFACE` | 0.0.0.0 | Network interface to bind to |
| `TMI_SERVER_BASE_URL` | _(none)_ | Public base URL for callbacks (auto-inferred if not set) |
| `TMI_SERVER_READ_TIMEOUT` | 5s | HTTP read timeout |
| `TMI_SERVER_WRITE_TIMEOUT` | 10s | HTTP write timeout |
| `TMI_SERVER_IDLE_TIMEOUT` | 60s | HTTP idle timeout |

### Rate Limiting

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_TRUSTED_PROXIES` | _(none)_ | Comma-separated list of trusted proxy CIDRs or IP addresses for `X-Forwarded-For` validation (e.g., `10.0.0.0/8,172.16.0.0/12`) |
| `TMI_RATELIMIT_PUBLIC_RPM` | 10 | Maximum requests per minute per IP address for public discovery endpoints (Tier 1) |

**Trusted Proxy Behavior:**

When `TMI_TRUSTED_PROXIES` is set, TMI uses Gin's trusted proxy validation to verify the `X-Forwarded-For` header chain. Only requests forwarded through listed proxies will have their `X-Forwarded-For` headers trusted for IP extraction. This prevents IP spoofing when TMI is deployed behind a load balancer or reverse proxy.

When not set (default), TMI extracts the client IP directly from request headers without validation. This is the backward-compatible behavior and is acceptable for defense-in-depth since the Tier 1 rate limit (10 req/min) is lenient.

**Example configurations:**

```yaml
# YAML configuration
server:
  trusted_proxies:
    - "10.0.0.0/8"
    - "172.16.0.0/12"
  ratelimit_public_rpm: 20

# Environment variables
TMI_TRUSTED_PROXIES=10.0.0.0/8,172.16.0.0/12
TMI_RATELIMIT_PUBLIC_RPM=20
```

### TLS/HTTPS Configuration

For certificate automation, see [[Certificate-Automation]].

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_SERVER_TLS_ENABLED` | false | Enable HTTPS/TLS |
| `TMI_SERVER_TLS_CERT_FILE` | _(none)_ | Path to the TLS certificate file |
| `TMI_SERVER_TLS_KEY_FILE` | _(none)_ | Path to the TLS private key file |
| `TMI_SERVER_TLS_SUBJECT_NAME` | hostname | Certificate subject name |
| `TMI_SERVER_HTTP_TO_HTTPS_REDIRECT` | true | Redirect HTTP requests to HTTPS |

### JWT Authentication

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_JWT_SECRET` | _(none)_ | JWT signing secret (**required -- you must change this for production**) |
| `TMI_JWT_EXPIRATION_SECONDS` | 3600 | JWT expiration in seconds |
| `TMI_JWT_SIGNING_METHOD` | HS256 | JWT signing method |
| `TMI_REFRESH_TOKEN_DAYS` | 7 | Refresh token TTL in days |
| `TMI_SESSION_LIFETIME_DAYS` | 7 | Absolute session lifetime in days |

### Cookie Configuration

TMI uses HttpOnly session cookies to protect against XSS attacks in browser clients.

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_COOKIE_ENABLED` | true | Enable HttpOnly cookie-based authentication |
| `TMI_COOKIE_DOMAIN` | _(none)_ | Cookie domain (auto-inferred from `TMI_SERVER_BASE_URL` if not set) |
| `TMI_COOKIE_SECURE` | _(none)_ | Require HTTPS for cookies (auto-derived from `TMI_SERVER_TLS_ENABLED` if not set) |

### Auth Behavior

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_AUTH_AUTO_PROMOTE_FIRST_USER` | false | Automatically promote the first user to administrator |
| `TMI_AUTH_EVERYONE_IS_A_REVIEWER` | false | Automatically add all users to the Security Reviewers group at first login |
| `TMI_BUILD_MODE` | _(none)_ | Build mode: `dev`, `test`, or `production` |

### OAuth Configuration

For step-by-step OAuth setup, see [[Setting-Up-Authentication]].

| Variable | Description |
|----------|-------------|
| `TMI_OAUTH_CALLBACK_URL` | OAuth callback URL (default: `http://localhost:8080/oauth2/callback`) |

You configure OAuth providers through environment variables following the pattern `OAUTH_PROVIDERS_{PROVIDER_ID}_{FIELD}`. Note that these variables do **not** use the `TMI_` prefix.

TMI discovers providers dynamically: any provider with `OAUTH_PROVIDERS_{ID}_ENABLED=true` is registered automatically.

#### Per-Provider Settings

For each OAuth provider, replace `{ID}` with your provider identifier (e.g., `GITHUB`, `GOOGLE`, `MICROSOFT`):

| Variable Pattern | Description |
|------------------|-------------|
| `OAUTH_PROVIDERS_{ID}_ENABLED` | Whether provider is enabled (`true`/`false`) |
| `OAUTH_PROVIDERS_{ID}_NAME` | Display name |
| `OAUTH_PROVIDERS_{ID}_ICON` | Icon (Font Awesome class, URL, or path) |
| `OAUTH_PROVIDERS_{ID}_CLIENT_ID` | OAuth client ID |
| `OAUTH_PROVIDERS_{ID}_CLIENT_SECRET` | OAuth client secret |
| `OAUTH_PROVIDERS_{ID}_AUTHORIZATION_URL` | Authorization endpoint URL |
| `OAUTH_PROVIDERS_{ID}_TOKEN_URL` | Token endpoint URL |
| `OAUTH_PROVIDERS_{ID}_USERINFO_URL` | UserInfo endpoint URL |
| `OAUTH_PROVIDERS_{ID}_ISSUER` | Token issuer |
| `OAUTH_PROVIDERS_{ID}_JWKS_URL` | JWKS endpoint URL |
| `OAUTH_PROVIDERS_{ID}_SCOPES` | Comma-separated scopes (e.g., `openid,profile,email`) |

**YAML-only OAuth settings:** When you configure providers through YAML, the following additional fields are available (these are not exposed as environment variables):

- `additional_params` -- map of extra query parameters
- `auth_header_format` -- custom Authorization header format
- `accept_header` -- custom Accept header
- `userinfo` -- array of endpoints with per-endpoint claim mappings

### SAML Configuration

TMI supports SAML 2.0 authentication with dynamic provider discovery. You configure SAML providers through environment variables following the pattern `SAML_PROVIDERS_{PROVIDER_ID}_{FIELD}`. For general authentication setup, see [[Setting-Up-Authentication]].

#### Global SAML Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_SAML_ENABLED` | false | Enable SAML authentication globally |

#### Per-Provider Settings

For each SAML provider, replace `{ID}` with your provider identifier (e.g., `ENTRA`, `OKTA`):

| Variable Pattern | Description |
|------------------|-------------|
| `SAML_PROVIDERS_{ID}_ID` | Provider ID (e.g., "entra-saml") |
| `SAML_PROVIDERS_{ID}_NAME` | Display name |
| `SAML_PROVIDERS_{ID}_ENABLED` | Whether provider is enabled |
| `SAML_PROVIDERS_{ID}_ICON` | Icon (Font Awesome class, URL, or path) |
| `SAML_PROVIDERS_{ID}_ENTITY_ID` | Service Provider entity ID |
| `SAML_PROVIDERS_{ID}_METADATA_URL` | SP metadata URL |
| `SAML_PROVIDERS_{ID}_METADATA_XML` | SP metadata XML |
| `SAML_PROVIDERS_{ID}_ACS_URL` | Assertion Consumer Service URL |
| `SAML_PROVIDERS_{ID}_SLO_URL` | Single Logout URL |
| `SAML_PROVIDERS_{ID}_IDP_METADATA_URL` | IdP metadata URL (preferred) |
| `SAML_PROVIDERS_{ID}_IDP_METADATA_B64XML` | Base64-encoded IdP metadata XML (fallback) |
| `SAML_PROVIDERS_{ID}_SP_CERTIFICATE` | SP certificate (PEM format, inline) |
| `SAML_PROVIDERS_{ID}_SP_CERTIFICATE_PATH` | Path to SP certificate file (PEM format) |
| `SAML_PROVIDERS_{ID}_SP_PRIVATE_KEY` | SP private key (PEM format, inline) |
| `SAML_PROVIDERS_{ID}_SP_PRIVATE_KEY_PATH` | Path to SP private key file (PEM format) |
| `SAML_PROVIDERS_{ID}_ALLOW_IDP_INITIATED` | Allow IdP-initiated SSO |
| `SAML_PROVIDERS_{ID}_FORCE_AUTHN` | Force re-authentication |
| `SAML_PROVIDERS_{ID}_SIGN_REQUESTS` | Sign authentication requests |
| `SAML_PROVIDERS_{ID}_NAME_ID_ATTRIBUTE` | SAML attribute for NameID |
| `SAML_PROVIDERS_{ID}_EMAIL_ATTRIBUTE` | SAML attribute for email |
| `SAML_PROVIDERS_{ID}_NAME_ATTRIBUTE` | SAML attribute for display name |
| `SAML_PROVIDERS_{ID}_GROUPS_ATTRIBUTE` | SAML attribute for groups |

#### IdP Metadata Options

TMI supports two methods for providing IdP metadata. Use whichever suits your identity provider.

1. **Metadata URL** (recommended): Set `IDP_METADATA_URL` to your IdP's metadata endpoint. The server fetches fresh metadata at startup and automatically handles certificate rotation.

2. **Base64-encoded XML**: For IdPs that do not expose a metadata URL, base64-encode the XML to avoid shell escaping issues with XML namespace prefixes:
   ```bash
   # Linux
   IDP_METADATA_B64XML=$(base64 -w0 < idp-metadata.xml)

   # macOS
   IDP_METADATA_B64XML=$(base64 < idp-metadata.xml)
   ```

> **Note:** If you set both `IDP_METADATA_URL` and `IDP_METADATA_B64XML`, the URL takes precedence.

### Logging Configuration

For cloud-specific logging setup, see [[Cloud-Logging]]. For log-based monitoring, see [[Monitoring-and-Health]].

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_LOG_LEVEL` | info | Log level (`debug`, `info`, `warn`, or `error`) |
| `TMI_LOG_IS_DEV` | true | Enable development mode logging |
| `TMI_LOG_IS_TEST` | false | Enable test mode logging |
| `TMI_LOG_DIR` | logs | Log file directory |
| `TMI_LOG_MAX_AGE_DAYS` | 7 | Maximum log file age (days) |
| `TMI_LOG_MAX_SIZE_MB` | 100 | Maximum log file size (MB) |
| `TMI_LOG_MAX_BACKUPS` | 10 | Maximum number of rotated log file backups |
| `TMI_LOG_ALSO_LOG_TO_CONSOLE` | true | Write log output to the console in addition to log files |
| `TMI_LOG_API_REQUESTS` | false | Log incoming API requests |
| `TMI_LOG_API_RESPONSES` | false | Log outgoing API responses |
| `TMI_LOG_WEBSOCKET_MESSAGES` | false | Log WebSocket messages |
| `TMI_LOG_REDACT_AUTH_TOKENS` | false | Redact authentication tokens in log output |
| `TMI_LOG_SUPPRESS_UNAUTH_LOGS` | true | Suppress logs for unauthenticated requests |

### Operator Information

| Variable | Description |
|----------|-------------|
| `TMI_OPERATOR_NAME` | Operator/maintainer name |
| `TMI_OPERATOR_CONTACT` | Contact email or URL |

### Webhook Configuration

For webhook setup and event types, see [[Webhook-Integration]].

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_WEBHOOK_ALLOW_HTTP_TARGETS` | false | Allow non-HTTPS webhook target URLs (for example, for intra-cluster communication) |

### CORS Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_CORS_ALLOWED_ORIGINS` | _(none)_ | Comma-separated list of allowed origins for cross-origin requests. Required in production; in dev mode, any origin is allowed. |

### WebSocket Configuration

For the WebSocket protocol reference, see [[WebSocket-API-Reference]]. For collaborative editing, see [[Collaborative-Threat-Modeling]].

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_WEBSOCKET_INACTIVITY_TIMEOUT_SECONDS` | 300 | Inactivity timeout in seconds (minimum: 15) |

When TLS is enabled, clients must use secure WebSocket URLs (`wss://` instead of `ws://`). For example: `wss://your-server.com:8080/ws/diagrams/123`.

### Heroku PORT Compatibility

TMI automatically reads the Heroku-provided `PORT` environment variable as a fallback when `TMI_SERVER_PORT` is not set. This allows seamless deployment on Heroku without additional configuration.

### Timmy AI Assistant

Timmy is TMI's conversational AI assistant for threat model analysis. See [[Timmy-AI-Assistant]] for feature details.

#### Feature Toggle

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_TIMMY_ENABLED` | false | Enable the Timmy AI assistant feature |

When disabled, all Timmy chat endpoints return 404.

#### Developer Inspection Aids (dev/test builds only)

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_TIMMY_DUMP_EXTRACTED_TEXT_TO_NOTE` | false | Persist each successful content-extraction's markdown as a Note on the parent threat model. Refused at startup if `TMI_BUILD_MODE=production`. See [[Timmy-AI-Assistant#dump-extracted-text-to-a-note-dump_extracted_text_to_note]]. |

#### LLM (Inference) Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_TIMMY_LLM_PROVIDER` | _(none)_ | LLM provider (e.g., `openai`) |
| `TMI_TIMMY_LLM_MODEL` | _(none)_ | LLM model name (e.g., `gpt-4`, `gpt-3.5-turbo`) |
| `TMI_TIMMY_LLM_API_KEY` | _(none)_ | LLM provider API key |
| `TMI_TIMMY_LLM_BASE_URL` | _(none)_ | Custom base URL for self-hosted LLM endpoints |
| `TMI_TIMMY_LLM_TIMEOUT_SECONDS` | 120 | LLM request timeout in seconds |
| `TMI_TIMMY_OPERATOR_SYSTEM_PROMPT` | _(none)_ | Additional system prompt appended to Timmy's base prompt |

#### Text Embedding Configuration (Required)

Text embeddings are used for all non-code entity types: assets, threats, diagrams, documents, and notes.

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_TIMMY_TEXT_EMBEDDING_PROVIDER` | _(none)_ | Text embedding provider (e.g., `openai`) |
| `TMI_TIMMY_TEXT_EMBEDDING_MODEL` | _(none)_ | Text embedding model (e.g., `text-embedding-3-small`) |
| `TMI_TIMMY_TEXT_EMBEDDING_API_KEY` | _(none)_ | Text embedding provider API key |
| `TMI_TIMMY_TEXT_EMBEDDING_BASE_URL` | _(none)_ | Custom base URL for self-hosted text embedding endpoints |
| `TMI_TIMMY_TEXT_RETRIEVAL_TOP_K` | 10 | Number of text chunks retrieved per vector search |

#### Code Embedding Configuration (Optional)

Code embeddings are used for repository entity types. If not configured, repositories are included in Tier 1 context (entity overview) but are not vector-searchable.

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_TIMMY_CODE_EMBEDDING_PROVIDER` | _(none)_ | Code embedding provider |
| `TMI_TIMMY_CODE_EMBEDDING_MODEL` | _(none)_ | Code embedding model |
| `TMI_TIMMY_CODE_EMBEDDING_API_KEY` | _(none)_ | Code embedding provider API key |
| `TMI_TIMMY_CODE_EMBEDDING_BASE_URL` | _(none)_ | Custom base URL for self-hosted code embedding endpoints |
| `TMI_TIMMY_CODE_RETRIEVAL_TOP_K` | 10 | Number of code chunks retrieved per vector search |

#### Rate Limiting and Resource Budgets

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_TIMMY_MAX_MESSAGES_PER_USER_PER_HOUR` | 60 | Per-user message rate limit (sliding 1-hour window) |
| `TMI_TIMMY_MAX_SESSIONS_PER_THREAT_MODEL` | 50 | Maximum active chat sessions per threat model |
| `TMI_TIMMY_MAX_CONCURRENT_LLM_REQUESTS` | 10 | System-wide concurrent LLM request limit |
| `TMI_TIMMY_MAX_MEMORY_MB` | 256 | Memory budget for in-memory vector indexes (shared across all index types) |
| `TMI_TIMMY_INACTIVITY_TIMEOUT_SECONDS` | 3600 | Evict idle vector indexes after this many seconds |
| `TMI_TIMMY_MAX_CONVERSATION_HISTORY` | 50 | Maximum messages included in LLM conversation context |

#### Chunking Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_TIMMY_CHUNK_SIZE` | 512 | Maximum characters per text chunk for embedding |
| `TMI_TIMMY_CHUNK_OVERLAP` | 50 | Character overlap between adjacent chunks |

#### Query Decomposition (Optional)

When enabled, Timmy uses the inference LLM to split user queries into index-specific sub-queries before searching. This can improve retrieval quality for mixed questions that span text content and code repositories, at the cost of an additional LLM call per message.

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_TIMMY_QUERY_DECOMPOSITION_ENABLED` | false | Enable LLM-driven query decomposition for dual-index search |

#### Cross-Encoder Reranking (Optional)

Reranking uses a cross-encoder model to rescore search results after retrieval, improving precision by selecting the most relevant chunks for the LLM context. Results from both text and code indexes are merged and reranked together using the original user query.

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_TIMMY_RERANK_PROVIDER` | _(none)_ | Reranker provider name |
| `TMI_TIMMY_RERANK_MODEL` | _(none)_ | Reranker model name (e.g., `jinaai/jina-reranker-v3-mlx`) |
| `TMI_TIMMY_RERANK_API_KEY` | _(none)_ | Reranker API key |
| `TMI_TIMMY_RERANK_BASE_URL` | _(none)_ | Reranker API base URL (include version prefix, e.g., `http://localhost:1234/v1`) |
| `TMI_TIMMY_RERANK_TOP_K` | 10 | Number of results to keep after reranking |

#### Minimum Configuration

Timmy requires the LLM provider and text embedding provider to be configured. Code embedding, query decomposition, and reranking are optional.

```bash
# Required
TMI_TIMMY_ENABLED=true
TMI_TIMMY_LLM_PROVIDER=openai
TMI_TIMMY_LLM_MODEL=gpt-4
TMI_TIMMY_LLM_API_KEY=sk-...
TMI_TIMMY_TEXT_EMBEDDING_PROVIDER=openai
TMI_TIMMY_TEXT_EMBEDDING_MODEL=text-embedding-3-small
TMI_TIMMY_TEXT_EMBEDDING_API_KEY=sk-...

# Optional: enable code-aware vector search for repositories
TMI_TIMMY_CODE_EMBEDDING_PROVIDER=openai
TMI_TIMMY_CODE_EMBEDDING_MODEL=text-embedding-3-small
TMI_TIMMY_CODE_EMBEDDING_API_KEY=sk-...

# Optional: enable cross-encoder reranking
TMI_TIMMY_RERANK_PROVIDER=jina
TMI_TIMMY_RERANK_MODEL=jinaai/jina-reranker-v3-mlx
TMI_TIMMY_RERANK_BASE_URL=http://localhost:1234/v1

# Optional: enable query decomposition
TMI_TIMMY_QUERY_DECOMPOSITION_ENABLED=true
```

## Secret Management

TMI supports external secret providers for production deployments where you should not store secrets in environment variables. For related security guidance, see [[Security-Best-Practices]].

### Provider Selection

| Variable | Default | Description |
|----------|---------|-------------|
| `TMI_SECRETS_PROVIDER` | env | Secret provider to use: `env`, `aws`, `oci`, `vault`, `azure`, or `gcp` |

### HashiCorp Vault (Not Yet Implemented)

> **Note:** Vault integration fields exist in the configuration struct, but the implementation is deferred. These fields are reserved for future use.

| Variable | Description |
|----------|-------------|
| `TMI_VAULT_ADDRESS` | Vault server address |
| `TMI_VAULT_TOKEN` | Vault authentication token |
| `TMI_VAULT_PATH` | Secret path in Vault |

### AWS Secrets Manager

Store your secrets as a JSON object in AWS Secrets Manager:

```json
{
  "JWT_SECRET": "your-secret",
  "DATABASE_PASSWORD": "db-password"
}
```

| Variable | Description |
|----------|-------------|
| `TMI_AWS_REGION` | AWS region (e.g., `us-west-2`) |
| `TMI_AWS_SECRET_NAME` | Secret name in AWS Secrets Manager |

TMI uses the AWS SDK default credential chain (environment variables, IAM role, or `~/.aws/credentials`).

### OCI Vault Secrets

OCI Vault supports both a single JSON secret (like AWS) and multiple individual secrets.

| Variable | Description |
|----------|-------------|
| `TMI_OCI_COMPARTMENT_ID` | OCI compartment OCID |
| `TMI_OCI_VAULT_ID` | OCI vault OCID |
| `TMI_OCI_SECRET_NAME` | Single JSON secret name (optional) |

If `TMI_OCI_SECRET_NAME` is empty, TMI retrieves individual secrets by key name.

TMI uses the OCI SDK default configuration (`~/.oci/config` or instance principal).

### Azure Key Vault (Not Yet Implemented)

> **Note:** Azure Key Vault integration fields exist in the configuration struct, but the implementation is deferred. These fields are reserved for future use.

| Variable | Description |
|----------|-------------|
| `TMI_AZURE_VAULT_URL` | Azure Key Vault URL |

### GCP Secret Manager (Not Yet Implemented)

> **Note:** GCP Secret Manager integration fields exist in the configuration struct, but the implementation is deferred. These fields are reserved for future use.

| Variable | Description |
|----------|-------------|
| `TMI_GCP_PROJECT_ID` | GCP project ID |
| `TMI_GCP_SECRET_NAME` | Secret name in GCP Secret Manager |

## System Settings (Database-Stored)

Some configuration values are stored in the database, allowing you to modify them at runtime without restarting the server. For database schema details, see [[Database-Schema-Reference]].

### Admin Settings API

The following endpoints are available to administrators only:
- `GET /admin/settings` - List all settings
- `GET /admin/settings/{key}` - Get a specific setting
- `PUT /admin/settings/{key}` - Update a setting
- `DELETE /admin/settings/{key}` - Delete a setting

**Example:**
```bash
# List all settings
curl -H "Authorization: Bearer $TOKEN" https://api.example.com/admin/settings

# Update a setting
curl -X PUT -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"value": "true", "type": "bool"}' \
  https://api.example.com/admin/settings/features.webhooks_enabled
```

### Available Settings

| Key | Type | Description |
|-----|------|-------------|
| `features.saml_enabled` | bool | Enable SAML authentication |
| `features.webhooks_enabled` | bool | Enable webhook notifications |
| `upload.max_file_size_mb` | int | Maximum file upload size |
| `websocket.max_participants` | int | Max participants per session |
| `ui.default_theme` | string | Default UI theme (auto/light/dark) |

## Client Configuration Endpoint

The `GET /config` endpoint provides configuration for client applications. This endpoint is public and does not require authentication. For the full API reference, see [[REST-API-Reference]].

```json
{
  "features": {
    "websocket_enabled": true,
    "saml_enabled": false,
    "webhooks_enabled": true
  },
  "operator": {
    "name": "TMI Project",
    "contact": "https://github.com/ericfitz/tmi"
  },
  "limits": {
    "max_file_upload_mb": 10,
    "max_diagram_participants": 10
  },
  "ui": {
    "default_theme": "auto"
  }
}
```

## Web Application Configuration (Angular Frontend)

The TMI web application is configured through environment files located in `src/environments/`. For deployment instructions, see [[Deploying-TMI-Web-Application]].

### Environment Files

- `environment.ts` - Default development environment
- `environment.dev.ts` - Development configuration (used by `ng serve`)
- `environment.prod.ts` - Production environment
- `environment.staging.ts` - Staging environment
- `environment.test.ts` - Test environment
- `environment.local.ts` - Local development (git-ignored)
- `environment.container.ts` - Generic container deployment (production defaults)
- `environment.hosted-container.ts` - Hosted container deployment
- `environment.oci.ts` - Oracle Cloud Infrastructure container deployment
- `environment.example.ts` - Template with documentation
- `environment.interface.ts` - TypeScript interface definition

### Environment Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `production` | false | Enable production mode |
| `logLevel` | ERROR | Logging verbosity (DEBUG, INFO, WARN, ERROR) |
| `debugComponents` | [] | Component-specific debug logging |
| `apiUrl` | https://api.example.com/v1 | API server URL |
| `authTokenExpiryMinutes` | 60 | Token validity in minutes |
| `operatorName` | TMI Operator | Name of service operator |
| `operatorContact` | contact@example.com | Contact information |
| `operatorJurisdiction` | (empty) | Legal jurisdiction of the operator (e.g., "United States", "European Union") |
| `serverPort` | 4200 | Server listening port |
| `serverInterface` | 0.0.0.0 | Server listening interface |
| `enableTLS` | false | Enable HTTPS |
| `tlsKeyPath` | undefined | Path to TLS private key file (used when `enableTLS` is true) |
| `tlsCertPath` | undefined | Path to TLS certificate file (used when `enableTLS` is true) |
| `tlsSubjectName` | system hostname | TLS subject name for certificate validation |
| `defaultAuthProvider` | undefined | Default authentication provider |
| `enableConfidentialThreatModels` | false | Allow users to mark threat models as confidential (excludes Security Reviewers from automatic access) |
| `defaultThreatModelFramework` | STRIDE | Default framework for new threat models (STRIDE, CIA, LINDDUN, DIE, PLOT4ai) |
| `suppressAboutLink` | false | Hide the About link in the footer |
| `suppressPrivacyTosLinks` | false | Hide the Privacy Policy and Terms of Service links in the footer |

### Security Configuration (`securityConfig`)

| Setting | Default | Description |
|---------|---------|-------------|
| `enableHSTS` | true | Enable HTTP Strict Transport Security |
| `hstsMaxAge` | 31536000 | HSTS max-age in seconds (1 year) |
| `hstsIncludeSubDomains` | true | Include subdomains in HSTS policy |
| `hstsPreload` | false | Enable HSTS preload |
| `cspReportUri` | undefined | CSP report URI for violation reporting |
| `frameOptions` | DENY | X-Frame-Options header |
| `referrerPolicy` | strict-origin-when-cross-origin | Referrer-Policy header |
| `permissionsPolicy` | camera=(), microphone=(), geolocation=() | Permissions-Policy header |

### Component-Specific Debug Logging

The `debugComponents` setting gives you fine-grained control over debug logging on a per-component basis. For general debugging guidance, see [[Debugging-Guide]].

**Example -- debugging collaboration issues:**
```typescript
export const environment = {
  logLevel: 'DEBUG',
  debugComponents: [
    'DfdCollaborationService',
    'CollaborationSession',
    'WebSocketCollaboration',
    'websocket-api',
  ],
};
```

### Container Runtime Overrides

When you deploy the frontend in a container, its `server.js` serves a `GET /config.json` endpoint. This endpoint maps `TMI_*` environment variables to override compiled-in defaults at runtime. Only variables that you explicitly set will override the defaults. For container deployment details, see [[OCI-Container-Deployment]].

| Environment Variable | Maps to | Description |
|----------------------|---------|-------------|
| `TMI_API_URL` | `apiUrl` | API server URL |
| `TMI_LOG_LEVEL` | `logLevel` | Logging verbosity |
| `TMI_OPERATOR_NAME` | `operatorName` | Operator name |
| `TMI_OPERATOR_CONTACT` | `operatorContact` | Operator contact info |
| `TMI_OPERATOR_JURISDICTION` | `operatorJurisdiction` | Operator legal jurisdiction |
| `TMI_AUTH_TOKEN_EXPIRY_MINUTES` | `authTokenExpiryMinutes` | Token expiry (integer) |
| `TMI_DEFAULT_AUTH_PROVIDER` | `defaultAuthProvider` | Default auth provider |
| `TMI_DEFAULT_THREAT_MODEL_FRAMEWORK` | `defaultThreatModelFramework` | Default threat model framework |
| `TMI_ENABLE_CONFIDENTIAL_THREAT_MODELS` | `enableConfidentialThreatModels` | Enable confidential threat models (true/false) |
| `TMI_SUPPRESS_ABOUT_LINK` | `suppressAboutLink` | Hide About link (true/false) |
| `TMI_SUPPRESS_PRIVACY_TOS_LINKS` | `suppressPrivacyTosLinks` | Hide Privacy/ToS links (true/false) |
| `TMI_SECURITY_ENABLE_HSTS` | `securityConfig.enableHSTS` | Enable HSTS (true/false) |
| `TMI_SECURITY_HSTS_MAX_AGE` | `securityConfig.hstsMaxAge` | HSTS max-age (integer) |
| `TMI_SECURITY_FRAME_OPTIONS` | `securityConfig.frameOptions` | X-Frame-Options header |
| `TMI_SECURITY_REFERRER_POLICY` | `securityConfig.referrerPolicy` | Referrer-Policy header |
| `TMI_SECURITY_PERMISSIONS_POLICY` | `securityConfig.permissionsPolicy` | Permissions-Policy header |

### Running with Different Environments

```bash
# Default environment
pnpm run dev

# Specific environment
pnpm run dev:staging
pnpm run dev:prod
```

## Configuration Files

### Server Configuration File Format (YAML)

The server accepts YAML configuration files. The following example shows all available options with their defaults:

```yaml
server:
  port: "8080"
  interface: "0.0.0.0"
  base_url: ""  # Public base URL (auto-inferred if empty)
  read_timeout: 5s
  write_timeout: 10s
  idle_timeout: 60s
  tls_enabled: false
  tls_cert_file: ""
  tls_key_file: ""
  tls_subject_name: ""  # defaults to hostname
  http_to_https_redirect: true
  cors:
    allowed_origins: []  # Comma-separated list or YAML array

database:
  # DATABASE_URL is required (12-factor app pattern)
  url: "postgres://user:pass@localhost:5432/tmi?sslmode=disable"

  # Connection pool settings (optional)
  connection_pool:
    max_open_conns: 10
    max_idle_conns: 2
    conn_max_lifetime: 240  # seconds
    conn_max_idle_time: 30  # seconds

  redis:
    host: "localhost"
    port: "6379"

auth:
  jwt:
    secret: "CHANGE_ME"
    expiration_seconds: 3600
    signing_method: "HS256"
    refresh_token_days: 7
    session_lifetime_days: 7
  oauth:
    callback_url: "http://localhost:8080/oauth2/callback"
  cookie:
    enabled: true
    domain: ""      # Auto-inferred from base_url
    secure: false   # Auto-derived from tls_enabled
  auto_promote_first_user: false
  everyone_is_a_reviewer: false
  build_mode: ""    # dev, test, or production

websocket:
  inactivity_timeout_seconds: 300

webhooks:
  allow_http_targets: false  # Allow non-HTTPS webhook URLs

logging:
  level: "info"
  is_dev: true
  log_dir: "logs"

operator:
  name: "TMI Operator"
  contact: "contact@example.com"

# Secret management (optional)
secrets:
  provider: "env"  # env, aws, oci (vault, azure, gcp reserved for future use)
  aws:
    region: ""
    secret_name: ""
  oci:
    compartment_id: ""
    vault_id: ""
    secret_name: ""
  # Reserved for future use:
  # vault_address: ""
  # vault_token: ""
  # vault_path: ""
  # azure_vault_url: ""
  # gcp_project_id: ""
  # gcp_secret_name: ""

# Timmy AI Assistant (optional)
timmy:
  enabled: false
  llm_provider: ""           # e.g., "openai"
  llm_model: ""              # e.g., "gpt-4"
  llm_api_key: ""
  llm_base_url: ""           # For self-hosted models
  llm_timeout_seconds: 120
  text_embedding_provider: ""  # e.g., "openai"
  text_embedding_model: ""     # e.g., "text-embedding-3-small"
  text_embedding_api_key: ""
  text_embedding_base_url: ""
  text_retrieval_top_k: 10
  code_embedding_provider: ""  # Optional: for repository vector search
  code_embedding_model: ""
  code_embedding_api_key: ""
  code_embedding_base_url: ""
  code_retrieval_top_k: 10
  max_memory_mb: 256
  inactivity_timeout_seconds: 3600
  max_messages_per_user_per_hour: 60
  max_sessions_per_threat_model: 50
  max_concurrent_llm_requests: 10
  chunk_size: 512
  chunk_overlap: 50
  operator_system_prompt: ""
  query_decomposition_enabled: false  # Optional: LLM-driven query splitting
  rerank_provider: ""        # Optional: cross-encoder reranking
  rerank_model: ""           # e.g., "jinaai/jina-reranker-v3-mlx"
  rerank_api_key: ""
  rerank_base_url: ""        # e.g., "http://localhost:1234/v1"
  rerank_top_k: 10

# Administrators (optional)
administrators:
  - provider: "github"
    provider_id: "12345"
    subject_type: "user"
```

See `config-example.yml` in the [TMI repository](https://github.com/ericfitz/tmi) for complete configuration examples.

## Administrator Configuration

You can configure administrators through YAML or environment variables.

### YAML Configuration

```yaml
administrators:
  - provider: "github"           # OAuth/SAML provider ID (required)
    provider_id: "12345"         # Provider's user ID (for users)
    email: "admin@example.com"   # Fallback email (for users)
    subject_type: "user"         # "user" or "group" (required)
  - provider: "entra"
    group_name: "tmi-admins"     # Group name (for groups)
    subject_type: "group"
```

### Environment Variables (Heroku-Friendly)

You can configure a single administrator through environment variables:

| Variable | Description |
|----------|-------------|
| `TMI_ADMIN_PROVIDER` | OAuth/SAML provider ID (required) |
| `TMI_ADMIN_SUBJECT_TYPE` | "user" or "group" (default: "user") |
| `TMI_ADMIN_PROVIDER_ID` | Provider's user ID (for users) |
| `TMI_ADMIN_EMAIL` | Provider's email (for users, fallback) |
| `TMI_ADMIN_GROUP_NAME` | Group name (for groups) |

## Heroku Deployment

For Heroku deployments, the setup script automatically configures `TMI_`-prefixed variables. For the full deployment guide, see [[Deploying-TMI-Server]].

```bash
# Run the setup script
uv run scripts/setup-heroku-env.py

# The script will:
# - Detect DATABASE_URL from Heroku Postgres addon
# - Generate TMI_JWT_SECRET
# - Configure TMI_* prefixed environment variables
```

## Related Pages

- [[Database-Setup]] -- Configure PostgreSQL and Redis
- [[Setting-Up-Authentication]] -- Configure OAuth and SAML providers
- [[Deploying-TMI-Server]] -- Production server deployment guide
- [[Deploying-TMI-Web-Application]] -- Frontend deployment guide
- [[Security-Best-Practices]] -- Security hardening recommendations
- [[Monitoring-and-Health]] -- Health checks and monitoring setup
- [[Common-Issues]] -- Troubleshooting common configuration problems
- [Development Setup](https://github.com/ericfitz/tmi/blob/master/docs/developer/setup/development-setup.md) -- Local development environment
