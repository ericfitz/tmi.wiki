# Configuration Reference

This page documents all server and web application configuration options for TMI.

## Server Configuration (Go Backend)

The TMI server can be configured via environment variables, YAML configuration files, or `.env` files.

### Quick Start

```bash
# Copy and customize the example configuration
cp config-example.yml config-development.yml

# Start the server with custom config
./bin/tmiserver --env=/path/to/config.yml
```

### Server Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `SERVER_PORT` | 8080 | HTTP/HTTPS server port |
| `SERVER_INTERFACE` | 0.0.0.0 | Network interface to listen on |
| `SERVER_READ_TIMEOUT` | 5s | HTTP read timeout |
| `SERVER_WRITE_TIMEOUT` | 10s | HTTP write timeout |
| `SERVER_IDLE_TIMEOUT` | 60s | HTTP idle timeout |
| `LOG_LEVEL` | info | Logging level (debug, info, warn, error) |

### TLS/HTTPS Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `TLS_ENABLED` | false | Enable HTTPS/TLS |
| `TLS_CERT_FILE` | | Path to TLS certificate file |
| `TLS_KEY_FILE` | | Path to TLS private key file |
| `TLS_SUBJECT_NAME` | [hostname] | Subject name for certificate validation |
| `TLS_HTTP_REDIRECT` | true | Redirect HTTP to HTTPS when TLS enabled |

### JWT Authentication

| Variable | Default | Description |
|----------|---------|-------------|
| `JWT_SECRET` | secret | JWT signing secret (change for production!) |
| `JWT_EXPIRES_IN` | 24h | JWT token expiration |
| `JWT_SIGNING_METHOD` | HS256 | JWT signing method (HS256/RS256) |

### OAuth Configuration

| Variable | Example | Description |
|----------|---------|-------------|
| `OAUTH_CALLBACK_URL` | http://localhost:8080/oauth2/callback | OAuth callback URL |
| `OAUTH_PROVIDERS_GITHUB_CLIENT_ID` | | GitHub OAuth client ID |
| `OAUTH_PROVIDERS_GITHUB_CLIENT_SECRET` | | GitHub OAuth client secret |
| `OAUTH_PROVIDERS_GOOGLE_CLIENT_ID` | | Google OAuth client ID |
| `OAUTH_PROVIDERS_GOOGLE_CLIENT_SECRET` | | Google OAuth client secret |
| `OAUTH_PROVIDERS_MICROSOFT_CLIENT_ID` | | Microsoft/Azure OAuth client ID |
| `OAUTH_PROVIDERS_MICROSOFT_CLIENT_SECRET` | | Microsoft/Azure OAuth client secret |

See [Setting Up Authentication](Setting-Up-Authentication) for detailed OAuth setup instructions.

### Database Configuration

#### PostgreSQL

| Variable | Default | Description |
|----------|---------|-------------|
| `DB_HOST` | localhost | PostgreSQL server host |
| `DB_PORT` | 5432 | PostgreSQL server port |
| `DB_USERNAME` | postgres | Database username |
| `DB_PASSWORD` | | Database password |
| `DB_NAME` | tmi | Database name |
| `DB_SSLMODE` | disable | SSL mode (disable/require/prefer) |

#### Redis

| Variable | Default | Description |
|----------|---------|-------------|
| `REDIS_HOST` | localhost | Redis server host |
| `REDIS_PORT` | 6379 | Redis server port |
| `REDIS_PASSWORD` | | Redis password (if required) |
| `REDIS_DB` | 0 | Redis database number |

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `ENV` | development | Environment mode (development/production) |

## Web Application Configuration (Angular Frontend)

<!-- Migrated from: docs/developer/setup/environment-configuration.md on 2025-01-25 -->

The TMI UX web application is configured through environment files located in `src/environments/`.

### Environment Files

- `environment.ts` - Default development environment
- `environment.dev.ts` - Development configuration (used by `ng serve`)
- `environment.prod.ts` - Production environment
- `environment.staging.ts` - Staging environment
- `environment.test.ts` - Test environment
- `environment.local.ts` - Local development (git-ignored)
- `environment.hosted-container.ts` - Containerized deployment
- `environment.example.ts` - Template with documentation
- `environment.interface.ts` - TypeScript interface definition

### Environment Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `production` | false | Enable production mode |
| `logLevel` | ERROR | Logging verbosity (DEBUG, INFO, WARN, ERROR) |
| `debugComponents` | [] | Component-specific debug logging (e.g., ['DFD', 'AUTH']) |
| `apiUrl` | https://api.example.com/v1 | API server URL |
| `authTokenExpiryMinutes` | 60 | Authentication token validity in minutes |
| `operatorName` | TMI Operator | Name of service operator |
| `operatorContact` | contact@example.com | Contact information |
| `operatorJurisdiction` | (empty) | Jurisdiction information for the operator |
| `serverPort` | 4200 | Server listening port |
| `serverInterface` | 0.0.0.0 | Server listening interface |
| `enableTLS` | false | Enable HTTPS |
| `tlsKeyPath` | undefined | Path to TLS private key |
| `tlsCertPath` | undefined | Path to TLS certificate |
| `tlsSubjectName` | System hostname | TLS subject name |
| `defaultAuthProvider` | undefined | Default authentication provider |
| `securityConfig` | (object) | Security configuration for HTTP headers |

#### Security Configuration (`securityConfig`)

| Setting | Default | Description |
|---------|---------|-------------|
| `enableHSTS` | true | Enable HTTP Strict Transport Security |
| `hstsMaxAge` | 31536000 | HSTS max-age in seconds (1 year) |
| `hstsIncludeSubDomains` | true | Include subdomains in HSTS policy |
| `hstsPreload` | false | Enable HSTS preload (use with caution) |
| `cspReportUri` | undefined | CSP violation reporting endpoint |
| `frameOptions` | DENY | X-Frame-Options header (DENY or SAMEORIGIN) |
| `referrerPolicy` | strict-origin-when-cross-origin | Referrer-Policy header |
| `permissionsPolicy` | camera=(), microphone=(), geolocation=() | Permissions-Policy header |

### Component-Specific Debug Logging

<!-- Migrated from: docs/developer/setup/core-services.md on 2025-01-25 -->

The `debugComponents` configuration allows fine-grained control over debug logging by component. When `debugComponents` is defined, only debug logs from listed components appear (if log level permits). When undefined or empty, all debug logs appear.

**Configuration Example:**
```typescript
export const environment = {
  logLevel: 'DEBUG',
  debugComponents: ['DfdCollaborationService', 'websocket-api', 'AppDiagramService'],
};
```

**Available Debug Component Names:**

| Category | Components |
|----------|------------|
| Application Layer (DFD) | AppDfdFacade, AppDfdOrchestrator, AppDiagramLoadingService, AppDiagramOperationBroadcaster, AppDiagramResyncService, AppDiagramService, AppEdgeService, AppExportService, AppGraphOperationManager, AppHistoryService, AppNotificationService, AppOperationRejectionHandler, AppPersistenceCoordinator, AppRemoteOperationHandler, AppStateService |
| Executors (DFD) | BaseOperationExecutor, BatchOperationExecutor, EdgeOperationExecutor, LoadDiagramExecutor, NodeOperationExecutor |
| Validators (DFD) | BaseOperationValidator |
| Infrastructure Layer (DFD) | InfraDfdWebsocketAdapter, InfraEdgeService, InfraLocalStorageAdapter, InfraNodeService, InfraRestPersistenceStrategy, InfraX6GraphAdapter, InfraX6SelectionAdapter, WebSocketPersistenceStrategy |
| X6 Adapters (DFD) | X6CoreOperations, X6Embedding, X6EventHandlers, X6EventLogger, X6Graph, X6Keyboard, X6Tooltip, ZOrderService |
| Presentation Layer (DFD) | DfdComponent, DfdDiagram, DfdEdge, DfdEdgeQuery, DfdEventHandlers, DfdExport, DfdPortStateManager, DfdState, DfdStateStore, DfdTooltip, DfdVisualEffects, Embedding, UiPresenterCoordinator, UiPresenterCursorDisplayService |
| Core Services | Api, api, DfdCollaborationService, SecurityConfigService, ServerConnection, SessionManager, websocket-api |
| Collaboration | CollaborationComponent, CollaborationDialog, CollaborationSession, GraphHistoryCoordinator, WebSocketCollaboration |
| Threat Modeling | TM, TmEdit, TmEditComponent, ThreatEditorDialog, ThreatModelAuthorizationService, ThreatModelReportService, ThreatModelResolver, ThreatModelService, ThreatModelValidator, SvgCacheService, SvgOptimizationService |
| Authentication | Auth, AuthGuard, HomeGuard, RoleGuard |
| Utilities | CellDataExtractionService, CellRelationshipValidation, Notification |
| Other | App, Dashboard, DFD |

**Example: Debugging Collaboration Issues:**
```typescript
export const environment = {
  logLevel: 'DEBUG',
  debugComponents: [
    'DfdCollaborationService',
    'CollaborationSession',
    'WebSocketCollaboration',
    'websocket-api',
    'AppDiagramOperationBroadcaster',
    'AppRemoteOperationHandler',
  ],
};
```

This configuration shows only debug logs related to collaboration, filtering out noise from other components.

### Running with Different Environments

```bash
# Default environment
pnpm run dev

# Specific environment
pnpm run dev:staging
pnpm run dev:prod

# Custom configuration via environment variables
export TMI_API_URL=http://localhost:8080
pnpm run dev
```

### Creating Custom Environments

1. Copy `src/environments/environment.example.ts` to `src/environments/environment.custom.ts`
2. Configure values as needed (at minimum set `apiUrl` to your TMI server)
3. Update `angular.json` with configuration if creating persistent build target

```json
{
  "configurations": {
    "custom": {
      "fileReplacements": [
        {
          "replace": "src/environments/environment.ts",
          "with": "src/environments/environment.custom.ts"
        }
      ]
    }
  }
}
```

## WebSocket Configuration

When TLS is enabled (`TLS_ENABLED=true`), clients must use secure WebSocket URLs:

- Use `wss://` instead of `ws://` for WebSocket connections
- Example: `wss://your-server.com:8080/ws/diagrams/123`

When TLS is disabled, use standard WebSocket URLs:

- Example: `ws://your-server.com:8080/ws/diagrams/123`

Use the `/api/server-info` endpoint to get the correct WebSocket base URL automatically.

## Configuration Files

### Server Configuration File Format

The server uses YAML configuration files:

```yaml
server:
  port: "8080"
  interface: "0.0.0.0"
  tls_enabled: false

database:
  postgres:
    host: "localhost"
    port: "5432"
    user: "postgres"
    password: ""
    database: "tmi"
  redis:
    host: "localhost"
    port: "6379"

auth:
  jwt:
    secret: "CHANGE_ME"
    expiration_seconds: 86400
  oauth:
    callback_url: "http://localhost:8080/oauth2/callback"
```

See `config-example.yml` in the tmi repository for complete configuration examples.

## Related Documentation

- [[Database-Setup]] - Configure PostgreSQL and Redis
- [[Setting-Up-Authentication]] - Configure OAuth providers
- [Deployment Guide](https://github.com/ericfitz/tmi/blob/master/docs/operator/deployment/deployment-guide.md) - Production configuration
- [Development Setup](https://github.com/ericfitz/tmi/blob/master/docs/developer/setup/development-setup.md) - Development environment

