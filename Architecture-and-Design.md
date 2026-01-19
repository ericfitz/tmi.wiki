# Architecture and Design

This document describes the system architecture, component design, data models, and authentication flows for TMI (Threat Modeling Improved).

## Table of Contents

- [System Overview](#system-overview)
- [Architecture Patterns](#architecture-patterns)
- [Component Architecture](#component-architecture)
- [Data Architecture](#data-architecture)
- [Authentication and Authorization](#authentication-and-authorization)
- [Collaboration Architecture](#collaboration-architecture)
- [Security Design](#security-design)

## System Overview

### High-Level Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Web Clients   │◄──►│   Load Balancer  │◄──►│  TMI Server(s)  │
│  (React/Vue/etc)│    │   (Nginx/HAProxy)│    │   (Go/Echo)     │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                                        │
                                                        ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│  OAuth Providers│◄──►│  Authentication  │◄──►│   PostgreSQL    │
│ (Google/GitHub) │    │   & JWT Layer    │    │   Primary DB    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                                        │
                                                        ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│  WebSocket Hub  │◄──►│   Redis Cache    │◄──►│   Monitoring    │
│ (Collaboration) │    │  (Sessions/RT)   │    │   & Logging     │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

### Core Components

#### TMI Server (Go Application)
- **HTTP API**: RESTful endpoints for CRUD operations
- **WebSocket Hub**: Real-time collaboration coordination
- **Authentication**: OAuth integration with JWT tokens
- **Authorization**: Role-based access control (RBAC)
- **Business Logic**: Threat modeling and diagram management

#### Data Layer
- **PostgreSQL**: Primary data storage for persistent entities
- **Redis**: Session storage and real-time coordination
- **File Storage**: Static assets and uploaded content

#### External Integrations
- **OAuth Providers**: Google, GitHub, Microsoft authentication
- **Monitoring Stack**: Observability and alerting systems
- **Client Applications**: Web and mobile client integrations

## Architecture Patterns

### 1. Domain-Driven Design (DDD)

TMI follows DDD principles to organize business logic:

**Entities**: Core business objects with unique identity
- `ThreatModel` - Container for security analysis
- `Diagram` - Data flow diagrams
- `Threat` - Identified security risks
- `User` - Authenticated user accounts

**Value Objects**: Immutable data containers
- `Position` - Cell position (x, y coordinates)
- `Size` - Dimensions (width, height)
- `Authorization` - Access control rules

**Aggregates**: Consistency boundaries
- ThreatModel aggregate contains Diagrams, Threats, Documents, Sources
- Diagram aggregate contains Cells and cell metadata

**Repositories**: Data access abstraction
- `ThreatModelRepository` - Threat model persistence
- `DiagramRepository` - Diagram persistence
- `UserRepository` - User account management

**Services**: Business logic coordination
- `AuthenticationService` - OAuth and JWT management
- `AuthorizationService` - Permission checking
- `CollaborationService` - WebSocket coordination

### 2. Hexagonal Architecture (Ports & Adapters)

**Core Domain**: Business logic independent of external concerns
- Located in `/api` and `/internal` packages
- No dependencies on frameworks or external systems

**Ports**: Interfaces for external communication
- `AuthProvider` interface for OAuth providers
- `DatabaseStore` interface for persistence
- `CacheStore` interface for Redis

**Adapters**: Implementations of external integrations
- `GoogleAuthAdapter` - Google OAuth implementation
- `PostgresAdapter` - PostgreSQL persistence
- `RedisAdapter` - Redis caching

**Dependency Inversion**: Core depends on abstractions, not implementations

### 3. Event-Driven Architecture

**Command-Query Separation**: Clear separation of reads and writes
- Commands: POST, PUT, PATCH, DELETE operations
- Queries: GET operations

**Domain Events**: Business event notifications
- `ThreatModelCreated`
- `DiagramUpdated`
- `UserJoinedCollaboration`

**Real-time Events**: WebSocket-based real-time updates
- `diagram_operation` - Diagram changes
- `presenter_cursor` - Cursor position in presenter mode
- `join`/`leave` - Collaboration session events

## Component Architecture

### Server Components (Go)

#### 1. API Layer (`/api`)

**Handler Pattern**:
```go
// api/threat_model_handlers.go
func CreateThreatModel(c echo.Context) error {
    // 1. Parse request
    // 2. Validate input
    // 3. Apply business logic
    // 4. Persist to database
    // 5. Return response
}
```

**Key Handlers**:
- `threat_model_handlers.go` - Threat model CRUD
- `diagram_handlers.go` - Diagram operations
- `auth_handlers.go` - Authentication endpoints
- `collaboration_handlers.go` - WebSocket management

#### 2. Authentication Layer (`/auth`)

**OAuth Flow**:
```go
// auth/oauth.go
type OAuthProvider interface {
    GetAuthURL(state string) string
    ExchangeCode(code string) (*TokenResponse, error)
    GetUserInfo(token string) (*UserInfo, error)
}
```

**Providers**:
- Google OAuth
- GitHub OAuth
- Test provider (development only)

**JWT Management**:
```go
// auth/jwt.go
type Claims struct {
    Subject string `json:"sub"`
    Email   string `json:"email"`
    Name    string `json:"name"`
    Role    string `json:"role"`
    jwt.StandardClaims
}
```

#### 3. Database Layer

**Store Pattern**:
```go
// Store provides thread-safe storage for entities
type Store[T any] struct {
    data  map[string]T
    mutex sync.RWMutex
}

// ThreatModelStore stores threat models by UUID
var ThreatModelStore = NewStore[api.ThreatModel]()
```

Benefits:
- Type safety with generics
- Concurrency protection with mutexes
- Clear separation between different entity stores
- Easy to replace with database implementation

### Web Application Components (Angular)

#### 1. Core Services

**API Service** (`core/services/api.service.ts`):
```typescript
@Injectable({providedIn: 'root'})
export class ApiService {
  private apiUrl = environment.apiUrl;

  getThreatModels(): Observable<ThreatModel[]> {
    return this.http.get<ThreatModel[]>(`${this.apiUrl}/threat_models`);
  }
}
```

**Logger Service** (`core/services/logger.service.ts`):
```typescript
export class LoggerService {
  private logLevel: LogLevel;

  debug(message: string, ...args: any[]): void {
    if (this.shouldLog(LogLevel.DEBUG)) {
      console.log(`[DEBUG] ${this.timestamp()} ${message}`, ...args);
    }
  }
}
```

**Authentication Service** (`core/services/auth.service.ts`):
- OAuth flow management
- JWT token storage
- Session management
- User profile retrieval

#### 2. Page Components

**Threat Model Page** (`pages/tm/`):
- List view of threat models
- Create/edit threat models
- Access control management

**Diagram Editor** (`pages/dfd/`):
- AntV/X6-based diagram editor
- WebSocket-based collaboration
- Real-time synchronization

**Threat Management** (`pages/threats/`):
- STRIDE-based threat analysis
- Threat categorization
- Mitigation tracking

## Data Architecture

### Entity Relationship Diagram

```
ThreatModel (1) ──< (N) Diagram
    │                    │
    │                    └──< (N) Cell
    │                            │
    │                            └──< (N) CellMetadata
    │
    ├──< (N) Threat
    │        │
    │        └──< (N) ThreatMetadata
    │
    ├──< (N) Document
    │        │
    │        └──< (N) DocumentMetadata
    │
    ├──< (N) Source
    │        │
    │        └──< (N) SourceMetadata
    │
    └──< (N) ThreatModelMetadata
```

### Key Entities

#### ThreatModel

Primary container for security analysis work.

**Fields**:
- `id` (UUID) - Unique identifier
- `name` (string) - Display name
- `description` (string) - Detailed description
- `owner` (string) - Email of owner
- `authorization` (array) - Access control list
- `created_at` (timestamp) - Creation time
- `modified_at` (timestamp) - Last modification
- `diagram_count` (int) - Number of diagrams (calculated)
- `threat_count` (int) - Number of threats (calculated)
- `document_count` (int) - Number of documents (calculated)

**Authorization Structure**:
```json
{
  "owner": "alice@example.com",
  "authorization": [
    {
      "subject": "bob@example.com",
      "subject_type": "user",
      "role": "writer"
    },
    {
      "subject": "security-team",
      "subject_type": "group",
      "idp": "google",
      "role": "reader"
    },
    {
      "subject": "everyone",
      "subject_type": "group",
      "role": "reader"
    }
  ]
}
```

#### Diagram

Visual representation of system data flows.

**Fields**:
- `id` (UUID) - Unique identifier
- `threat_model_id` (UUID) - Parent threat model
- `name` (string) - Diagram name
- `description` (string) - Purpose/scope
- `cells` (array) - Diagram elements
- `update_vector` (int) - Version for conflict resolution

**Cell Types**:
- `actor` - External entity
- `process` - Processing component
- `store` - Data storage
- `security-boundary` - Trust boundary
- `text-box` - Annotations

**Cell Structure**:
```json
{
  "id": "uuid",
  "shape": "process",
  "x": 100,
  "y": 200,
  "width": 120,
  "height": 80,
  "label": "Authentication Service",
  "metadata": {}
}
```

#### Threat

Identified security risk or vulnerability.

**Fields**:
- `id` (UUID)
- `threat_model_id` (UUID)
- `name` (string) - Threat name
- `description` (string) - Detailed description
- `stride` (string) - STRIDE category
- `severity` (string) - Critical/High/Medium/Low
- `status` (string) - Open/Mitigated/Accepted/Fixed
- `mitigation` (string) - Mitigation strategy

### Data Storage Strategy

```
┌─── Application Layer ───┐
│  Go Structs & Interfaces │
├─── Business Logic ──────┤
│   Domain Models & Rules  │
├─── Data Access Layer ───┤
│    Repository Pattern    │
├─── Storage Layer ───────┤
│ PostgreSQL │   Redis     │
│ (Persistent)│ (Temporary) │
└─────────────────────────┘
```

#### PostgreSQL (Primary Storage)
- **ACID Compliance**: Strong consistency for business data
- **Relational Integrity**: Foreign key constraints
- **Schema Migrations**: Versioned schema evolution
- **Performance**: Optimized indexes

#### Redis (Cache & Sessions)
- **Session Storage**: JWT session validation
- **Real-time Coordination**: WebSocket connection tracking
- **Caching**: Frequently accessed data
- **Rate Limiting**: Request throttling

## Authentication and Authorization

### OAuth 2.0 Flow

```
[Client] → [OAuth Provider] → [TMI Auth] → [JWT Token] → [Protected Resources]
    ↑           ↑                ↑            ↑              ↑
  Login    Provider Auth    Token Exchange  Bearer Auth   Resource Access
```

#### Flow Steps

1. **Client Initiation**: Client redirects to TMI OAuth endpoint
   ```
   GET /oauth2/authorize?idp=google
   ```

2. **Provider Selection**: User selects OAuth provider

3. **Provider Authentication**: User authenticates with provider

4. **Authorization Grant**: Provider returns authorization to TMI

5. **Token Exchange**: TMI exchanges authorization for user info and generates JWT

6. **Client Access**: Client receives JWT token for API access
   ```json
   {
     "access_token": "eyJhbGc...",
     "token_type": "Bearer",
     "expires_in": 86400
   }
   ```

### Role-Based Access Control (RBAC)

#### Roles

**Owner**:
- Full control over resource
- Can read, write, and delete
- Can change owner and authorization
- Can delete the resource

**Writer**:
- Can read and modify resource
- Cannot change owner or authorization
- Cannot delete the resource

**Reader**:
- Read-only access
- Cannot modify anything

#### Authorization Rules

1. **Authorized User Create**: Any authenticated user may create new objects

2. **Owner Field Precedence**: User in "owner" field gets owner permissions regardless of authorization list

3. **Role Precedence**: owner > writer > reader

4. **Owner Transfer Protection**: When owner changes, original owner automatically added to authorization with owner role

5. **Pseudo-Group "everyone"**: Special group granting access to all authenticated users

#### Permission Examples

**Public Read, Restricted Write**:
```json
{
  "owner": "admin@example.com",
  "authorization": [
    {
      "subject": "everyone",
      "subject_type": "group",
      "role": "reader"
    },
    {
      "subject": "security-team",
      "subject_type": "group",
      "idp": "google",
      "role": "writer"
    }
  ]
}
```

**Team Collaboration**:
```json
{
  "owner": "alice@example.com",
  "authorization": [
    {
      "subject": "bob@example.com",
      "subject_type": "user",
      "role": "owner"
    },
    {
      "subject": "charlie@example.com",
      "subject_type": "user",
      "role": "writer"
    }
  ]
}
```

### User-Immutable Properties

Certain fields are server-controlled and cannot be modified by users:

1. **ID** (UUID) - Generated at creation, never changes
2. **created_at** - Set at creation time
3. **modified_at** - Updated on each modification
4. **created_by** - Set at creation (from JWT)
5. **Count fields** - Calculated from database (diagram_count, threat_count, etc.)

## Collaboration Architecture

### Real-time Collaboration System

```
[User A] ──WebSocket──┐
                       ├── [TMI WebSocket Hub] ──Redis── [Session State]
[User B] ──WebSocket──┘           │
                                  ├── [Operation Log] ──PostgreSQL
                                  └── [Conflict Resolution]
```

### WebSocket Protocol

#### Connection Management

**Connection URL**:
```
ws://localhost:8080/threat_models/{tm_id}/diagrams/{diagram_id}/ws?token={jwt}
```

**Authenticated WebSocket connections**:
- JWT token required in query parameter
- Token validated on connection
- User added to collaboration session

#### Message Types

**Diagram Operations**:
```json
{
  "message_type": "diagram_operation",
  "user_id": "alice@example.com",
  "operation_id": "uuid",
  "operation": {
    "type": "patch",
    "cells": [
      {
        "id": "cell-uuid",
        "operation": "add",
        "data": { "shape": "process", "x": 100, "y": 200 }
      }
    ]
  }
}
```

**Presenter Mode**:
```json
{
  "message_type": "presenter_request",
  "user_id": "alice@example.com"
}
```

**Cursor Sharing**:
```json
{
  "message_type": "presenter_cursor",
  "user_id": "alice@example.com",
  "cursor_position": { "x": 150, "y": 300 }
}
```

### Collaboration Features

**Multi-user Editing**: Simultaneous diagram editing with conflict resolution

**Presenter Mode**: Designated presenter with cursor sharing for meetings

**State Synchronization**: Automatic state correction and resync when conflicts detected

**Undo/Redo**: Collaborative undo/redo with history management

### Conflict Resolution

**Update Vector**: Each diagram has an `update_vector` (version number)

**State Sync Message**: On connection, client receives current state:
```json
{
  "message_type": "diagram_state_sync",
  "diagram_id": "uuid",
  "update_vector": 42,
  "cells": [ /* current state */ ]
}
```

**Conflict Detection**: Server detects conflicts when client's version doesn't match

**State Correction**: Server sends correction message to resync client:
```json
{
  "message_type": "state_correction",
  "update_vector": 45
}
```

## Security Design

### Data Security

**Encryption in Transit**: TLS 1.3 for all communications

**Encryption at Rest**: Database and file storage encryption

**Data Validation**: Input sanitization and validation
- JSON schema validation
- SQL injection prevention
- XSS prevention in web app

**Audit Logging**: Comprehensive audit trail for all operations
- Who accessed what
- When modifications occurred
- What changes were made

### Authentication Security

**JWT Security**:
- Signed with HS256 algorithm
- Configurable expiration (default 24 hours)
- Secret key management via environment variables

**OAuth Security**:
- CSRF protection with state parameter
- Authorization code flow (not implicit flow)
- Token validation on every request

**Session Management**:
- Redis-based session storage
- Automatic cleanup of expired sessions
- Logout invalidates tokens

### Authorization Security

**Middleware-based Authorization**: Every request checked before reaching handler

**Resource-level Permissions**: Permissions checked for specific resources, not just endpoints

**Principle of Least Privilege**: Default to reader role, explicit grants for higher permissions

### Container Security

**Chainguard Base Images**: TMI uses [Chainguard](https://chainguard.dev/) images for minimal attack surface with daily security updates

**Non-root Execution**: All containers run as `nonroot:nonroot` by default

**Security Scanning**: Regular vulnerability scanning with Docker Scout

**Static Binaries**: Built with `CGO_ENABLED=0` for no runtime dependencies

**Minimal Attack Surface**: No shell, package manager, or unnecessary tools in runtime images (~57MB total)

## Scalability Architecture

### Horizontal Scaling

**Stateless Servers**: TMI servers designed for horizontal scaling

**Load Balancing**: Round-robin or least-connections load balancing

**Session Affinity**: Redis-based session storage for multi-server deployment

**Database Scaling**: Read replicas and connection pooling

### Performance Optimization

**Caching Strategy**: Multi-layer caching with Redis and application cache

**Connection Pooling**: Database and Redis connection pooling

**Lazy Loading**: On-demand resource loading and pagination

**CDN Integration**: Static asset delivery through CDN

### Resource Management

**Memory Management**: Efficient Go garbage collection tuning

**Connection Limits**: Appropriate limits for concurrent connections

**Rate Limiting**: API and WebSocket rate limiting

**Resource Quotas**: Per-user and per-organization resource limits

## Deployment Architecture

### Container Strategy

**Docker Images**: Multi-stage builds with Chainguard base images
- Builder: `cgr.dev/chainguard/go:latest` for secure Go compilation
- Runtime: `cgr.dev/chainguard/static:latest` for minimal attack surface (~57MB)

**Static Binaries**: Built with `CGO_ENABLED=0` for maximum portability

**Security Hardening**: Non-root execution (`nonroot:nonroot`), no shell in runtime

**Configuration Management**: Environment-based configuration

**Health Checks**: Comprehensive health check endpoints

**Database Support**: Container builds support PostgreSQL, MySQL, SQLServer, SQLite (Oracle excluded due to CGO requirement)

### Orchestration

**Kubernetes Deployment**: Cloud-native orchestration option

**Service Mesh**: Advanced networking and security

**GitOps**: Infrastructure and application deployment automation

**Blue-Green Deployment**: Zero-downtime deployment strategy

## Next Steps

- [API Integration](API-Integration.md) - Learn to integrate with TMI APIs
- [Testing](Testing.md) - Testing strategies and patterns
- [Extending TMI](Extending-TMI.md) - Addon development and webhooks
- [Security Best Practices](Security-Best-Practices.md) - Security guidelines
