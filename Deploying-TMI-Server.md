# Deploying TMI Server

This guide covers all methods for deploying the TMI API server in production and development environments.

## Overview

The TMI server is a Go-based HTTP server that provides:
- RESTful API with OpenAPI 3.0 specification
- WebSocket support for real-time collaborative editing
- OAuth authentication with JWT tokens
- Role-based access control
- PostgreSQL and Redis integration

## Quick Start

Choose your deployment method:
- [Heroku Deployment](#heroku-deployment) - Fastest, managed platform
- [Docker Compose](#docker-compose-deployment) - Containerized, portable
- [Traditional Server](#traditional-server-deployment) - Full control, VPS/bare metal
- [Kubernetes](#kubernetes-deployment) - Cloud-native, scalable

## Building the Server

### Prerequisites
- Go 1.25.6 or later (verified in go.mod)
- Git
- Make

### Development Build

```bash
# Clone repository
git clone https://github.com/ericfitz/tmi.git
cd tmi

# Build server
make build-server

# Binary location: ./bin/tmiserver
```

### Production Build

```bash
# Build with optimizations
go build -ldflags="-w -s" -o tmiserver cmd/server/main.go

# Cross-compile for different platforms
GOOS=linux GOARCH=amd64 go build -ldflags="-w -s" -o tmiserver-linux-amd64 cmd/server/main.go
GOOS=windows GOARCH=amd64 go build -ldflags="-w -s" -o tmiserver-windows-amd64.exe cmd/server/main.go
```

### Docker Build

TMI uses [Chainguard](https://chainguard.dev/) container images for enhanced security with minimal attack surface.

```dockerfile
# Dockerfile.server (Chainguard-based secure build)
# Builder stage: Chainguard Go image
FROM cgr.dev/chainguard/go:latest AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download && go mod verify
COPY . .
# Static binary build (excludes Oracle support which requires CGO)
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-w -s" -o tmiserver ./cmd/server

# Runtime stage: Chainguard static image (~57MB total)
FROM cgr.dev/chainguard/static:latest
COPY --from=builder /app/tmiserver /tmiserver
COPY --from=builder /app/auth/migrations /auth/migrations
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/tmiserver"]
```

```bash
# Build individual containers (faster for iterative development)
make build-container-tmi     # TMI server only
make build-container-db      # PostgreSQL only
make build-container-redis   # Redis only

# Build all containers
make build-containers

# Run locally
docker run -p 8080:8080 \
  -e POSTGRES_HOST=host.docker.internal \
  -e REDIS_HOST=host.docker.internal \
  -e JWT_SECRET=your-secret \
  tmi/tmi-server:latest
```

**Note**: Container builds use `CGO_ENABLED=0` for static binaries, which excludes Oracle database support. Container builds support PostgreSQL, MySQL, SQLServer, and SQLite. For Oracle support, build locally with `go build -tags oracle`.

## Heroku Deployment

Heroku provides the fastest path to production with managed PostgreSQL and Redis.

### Quick Deployment

```bash
# Create Heroku app
heroku create my-tmi-server

# Provision addons
heroku addons:create heroku-postgresql:essential-0
heroku addons:create heroku-redis:mini

# Deploy
git push heroku main
```

### Automated Configuration

TMI includes a setup script to automate Heroku configuration:

```bash
# Interactive configuration
make setup-heroku

# Or run directly
uv run scripts/setup-heroku-env.py
```

The script automatically:
- Detects PostgreSQL and Redis credentials
- Generates secure JWT secret
- Configures OAuth callback URLs
- Sets up WebSocket CORS origins
- Prompts for OAuth provider credentials

### Manual Configuration

If you prefer manual setup:

```bash
# Get database credentials
heroku pg:credentials:url DATABASE --app my-tmi-server

# Set environment variables
heroku config:set \
  POSTGRES_HOST=<host> \
  POSTGRES_PORT=5432 \
  POSTGRES_USER=<user> \
  POSTGRES_PASSWORD=<password> \
  POSTGRES_DATABASE=<database> \
  POSTGRES_SSL_MODE=require \
  JWT_SECRET=$(openssl rand -base64 32) \
  --app my-tmi-server

# Configure OAuth (example with Google)
heroku config:set \
  OAUTH_PROVIDERS_GOOGLE_CLIENT_ID=your-client-id \
  OAUTH_PROVIDERS_GOOGLE_CLIENT_SECRET=your-client-secret \
  --app my-tmi-server
```

### WebSocket Configuration for Heroku

**Critical**: Heroku requires specific configuration for WebSocket support:

1. **Port Binding**: The `Procfile` binds to Heroku's dynamically assigned port:
```
web: SERVER_PORT=$PORT bin/server
```

2. **CORS Origins**: Configure allowed WebSocket origins:
```bash
heroku config:set WEBSOCKET_ALLOWED_ORIGINS="https://your-frontend.com,https://www.your-frontend.com" --app my-tmi-server
```

3. **Session Affinity** (optional, for multi-dyno):
```bash
heroku features:enable http-session-affinity --app my-tmi-server
```
Note: Session affinity uses HTTP cookies to route reconnection attempts to the same dyno.

### Scaling on Heroku

```bash
# Vertical scaling (dyno size)
heroku ps:resize web=standard-1x --app my-tmi-server

# Horizontal scaling (more dynos)
heroku ps:scale web=2 --app my-tmi-server
```

### Monitoring Heroku Deployment

```bash
# View logs
heroku logs --tail --app my-tmi-server

# Check dyno status
heroku ps --app my-tmi-server

# Database info
heroku pg:info --app my-tmi-server

# Redis info
heroku redis:info --app my-tmi-server
```

### Heroku Build Details

TMI uses the following files for Heroku deployment:
- **Procfile**: `web: SERVER_PORT=$PORT bin/server`
- **app.json**: Defines addons (PostgreSQL essential-0, Redis mini), environment variables, and `GO_INSTALL_PACKAGE_SPEC`

Database migrations run automatically on startup via GORM AutoMigrate.

### Heroku Troubleshooting

**Application Error (H10)**: Server failed to bind to $PORT
```bash
# Verify Procfile uses SERVER_PORT=$PORT
cat Procfile
```

**WebSocket CORS Error**: Add frontend origin to allowed origins
```bash
heroku config:set WEBSOCKET_ALLOWED_ORIGINS="https://your-frontend.com" --app my-tmi-server
```

For detailed Heroku deployment documentation including cost estimation, security considerations, and CI/CD integration, see the [Heroku Deployment Guide](https://github.com/ericfitz/tmi/blob/main/docs/migrated/operator/deployment/heroku-deployment.md).

<!-- Migrated from: docs/operator/deployment/heroku-deployment.md on 2025-01-24 -->

## Docker Compose Deployment

Best for development and small production deployments.

### Docker Compose Configuration

Create `docker-compose.yml`:

```yaml
version: "3.8"

services:
  tmi:
    image: tmi-server:latest
    ports:
      - "8080:8080"
    environment:
      - POSTGRES_HOST=postgres
      - POSTGRES_PORT=5432
      - POSTGRES_USER=tmi_user
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_DATABASE=tmi
      - POSTGRES_SSL_MODE=disable
      - REDIS_HOST=redis
      - REDIS_PORT=6379
      - JWT_SECRET=${JWT_SECRET}
      - OAUTH_CALLBACK_URL=https://tmi.example.com/oauth2/callback
      - OAUTH_PROVIDERS_GOOGLE_CLIENT_ID=${GOOGLE_CLIENT_ID}
      - OAUTH_PROVIDERS_GOOGLE_CLIENT_SECRET=${GOOGLE_CLIENT_SECRET}
    depends_on:
      - postgres
      - redis
    restart: unless-stopped
    volumes:
      - ./logs:/var/log/tmi

  postgres:
    image: postgres:15
    environment:
      - POSTGRES_USER=tmi_user
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_DB=tmi
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped
    ports:
      - "5432:5432"

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes --requirepass ${REDIS_PASSWORD}
    volumes:
      - redis_data:/data
    restart: unless-stopped
    ports:
      - "6379:6379"

volumes:
  postgres_data:
  redis_data:
```

### Environment Variables (.env file)

```bash
POSTGRES_PASSWORD=secure_db_password
REDIS_PASSWORD=secure_redis_password
JWT_SECRET=your-very-secure-jwt-secret-key-minimum-32-characters
GOOGLE_CLIENT_ID=your-google-oauth-client-id
GOOGLE_CLIENT_SECRET=your-google-oauth-client-secret
```

### Deployment Commands

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f tmi

# Stop services
docker-compose down

# Update and restart
docker-compose pull
docker-compose up -d
```

## Traditional Server Deployment

For VPS, bare metal, or existing infrastructure.

### System Setup

```bash
# Create dedicated user
sudo useradd -r -s /bin/false tmi

# Create directories
sudo mkdir -p /opt/tmi /etc/tmi /var/log/tmi
sudo chown tmi:tmi /var/log/tmi
```

### Install Dependencies

**PostgreSQL**:
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install postgresql postgresql-contrib

# CentOS/RHEL
sudo yum install postgresql-server postgresql-contrib
sudo postgresql-setup initdb
```

**Redis**:
```bash
# Ubuntu/Debian
sudo apt install redis-server

# CentOS/RHEL
sudo yum install epel-release
sudo yum install redis
```

### Deploy TMI Server

```bash
# Copy binary and files
sudo cp tmiserver /opt/tmi/
sudo cp config-production.yml /etc/tmi/
sudo cp -r auth/migrations /opt/tmi/

# Set permissions
sudo chown -R tmi:tmi /opt/tmi
sudo chmod +x /opt/tmi/tmiserver
```

### Systemd Service

Create `/etc/systemd/system/tmi.service`:

```ini
[Unit]
Description=TMI Threat Modeling Server
After=network.target postgresql.service redis.service

[Service]
Type=simple
User=tmi
Group=tmi
WorkingDirectory=/opt/tmi
ExecStart=/opt/tmi/tmiserver --config=/etc/tmi/config-production.yml
Restart=always
RestartSec=5

# Environment variables
Environment=JWT_SECRET=your-secure-jwt-secret
Environment=POSTGRES_PASSWORD=your-db-password
Environment=OAUTH_PROVIDERS_GOOGLE_CLIENT_ID=your-google-client-id
Environment=OAUTH_PROVIDERS_GOOGLE_CLIENT_SECRET=your-google-secret

# Security settings
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/log/tmi
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

### Start Service

```bash
# Reload systemd
sudo systemctl daemon-reload

# Enable and start
sudo systemctl enable tmi
sudo systemctl start tmi

# Check status
sudo systemctl status tmi

# View logs
sudo journalctl -u tmi -f
```

### Nginx Reverse Proxy

Create `/etc/nginx/sites-available/tmi`:

```nginx
server {
    listen 443 ssl http2;
    server_name api.tmi.example.com;

    ssl_certificate /etc/ssl/certs/tmi.crt;
    ssl_private_key /etc/ssl/private/tmi.key;

    # Rate limiting
    limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;
    limit_req zone=api burst=20 nodelay;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket support
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
}

# HTTP to HTTPS redirect
server {
    listen 80;
    server_name api.tmi.example.com;
    return 301 https://$server_name$request_uri;
}
```

Enable and restart:

```bash
sudo ln -s /etc/nginx/sites-available/tmi /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

## Kubernetes Deployment

For large-scale, cloud-native deployments.

### Namespace

```yaml
# namespace.yml
apiVersion: v1
kind: Namespace
metadata:
  name: tmi
```

### ConfigMap

```yaml
# configmap.yml
apiVersion: v1
kind: ConfigMap
metadata:
  name: tmi-config
  namespace: tmi
data:
  POSTGRES_HOST: "postgres"
  POSTGRES_PORT: "5432"
  POSTGRES_DATABASE: "tmi"
  POSTGRES_SSL_MODE: "require"
  REDIS_HOST: "redis"
  REDIS_PORT: "6379"
  OAUTH_CALLBACK_URL: "https://tmi.example.com/oauth2/callback"
  LOGGING_LEVEL: "info"
```

### Secrets

```yaml
# secrets.yml
apiVersion: v1
kind: Secret
metadata:
  name: tmi-secrets
  namespace: tmi
type: Opaque
data:
  JWT_SECRET: <base64-encoded-jwt-secret>
  POSTGRES_PASSWORD: <base64-encoded-db-password>
  REDIS_PASSWORD: <base64-encoded-redis-password>
  OAUTH_PROVIDERS_GOOGLE_CLIENT_ID: <base64-encoded-client-id>
  OAUTH_PROVIDERS_GOOGLE_CLIENT_SECRET: <base64-encoded-client-secret>
```

### Deployment

```yaml
# deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: tmi-server
  namespace: tmi
spec:
  replicas: 3
  selector:
    matchLabels:
      app: tmi-server
  template:
    metadata:
      labels:
        app: tmi-server
    spec:
      containers:
        - name: tmi-server
          image: tmi-server:latest
          ports:
            - containerPort: 8080
          envFrom:
            - configMapRef:
                name: tmi-config
            - secretRef:
                name: tmi-secrets
          livenessProbe:
            httpGet:
              path: /version
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /version
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
          resources:
            requests:
              memory: "256Mi"
              cpu: "100m"
            limits:
              memory: "512Mi"
              cpu: "500m"
```

### Service

```yaml
# service.yml
apiVersion: v1
kind: Service
metadata:
  name: tmi-service
  namespace: tmi
spec:
  selector:
    app: tmi-server
  ports:
    - port: 80
      targetPort: 8080
  type: ClusterIP
```

### Ingress

```yaml
# ingress.yml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: tmi-ingress
  namespace: tmi
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
    nginx.ingress.kubernetes.io/websocket-services: "tmi-service"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - api.tmi.example.com
      secretName: tmi-tls
  rules:
    - host: api.tmi.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: tmi-service
                port:
                  number: 80
```

### Deploy to Kubernetes

```bash
# Apply all manifests
kubectl apply -f namespace.yml
kubectl apply -f configmap.yml
kubectl apply -f secrets.yml
kubectl apply -f deployment.yml
kubectl apply -f service.yml
kubectl apply -f ingress.yml

# Check deployment
kubectl get pods -n tmi
kubectl logs -f deployment/tmi-server -n tmi

# Scale deployment
kubectl scale deployment/tmi-server --replicas=5 -n tmi
```

## Configuration

### Environment Variables

All configuration can be set via environment variables:

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `SERVER_PORT` | No | 8080 | HTTP server port |
| `SERVER_INTERFACE` | No | 0.0.0.0 | Interface to bind |
| `SERVER_TLS_ENABLED` | No | false | Enable HTTPS |
| `SERVER_TLS_CERT_FILE` | No | - | TLS certificate path |
| `SERVER_TLS_KEY_FILE` | No | - | TLS key path |
| `POSTGRES_HOST` | Yes | - | PostgreSQL host |
| `POSTGRES_PORT` | No | 5432 | PostgreSQL port |
| `POSTGRES_USER` | Yes | - | Database user |
| `POSTGRES_PASSWORD` | Yes | - | Database password |
| `POSTGRES_DATABASE` | Yes | tmi | Database name |
| `POSTGRES_SSL_MODE` | No | disable | SSL mode |
| `REDIS_HOST` | Yes | - | Redis host |
| `REDIS_PORT` | No | 6379 | Redis port |
| `REDIS_PASSWORD` | No | - | Redis password |
| `REDIS_DB` | No | 0 | Redis database |
| `JWT_SECRET` | Yes | - | JWT signing secret |
| `JWT_EXPIRATION_SECONDS` | No | 3600 | JWT expiration |
| `OAUTH_CALLBACK_URL` | Yes | - | OAuth callback URL |
| `OAUTH_PROVIDERS_GOOGLE_CLIENT_ID` | No | - | Google OAuth client ID |
| `OAUTH_PROVIDERS_GOOGLE_CLIENT_SECRET` | No | - | Google OAuth secret |
| `OAUTH_PROVIDERS_GITHUB_CLIENT_ID` | No | - | GitHub OAuth client ID |
| `OAUTH_PROVIDERS_GITHUB_CLIENT_SECRET` | No | - | GitHub OAuth secret |
| `WEBSOCKET_ALLOWED_ORIGINS` | No | - | Allowed WebSocket origins |
| `LOGGING_LEVEL` | No | info | Log level |

### Configuration File

Alternatively, use a YAML configuration file:

```yaml
# config-production.yml
server:
  port: "8080"
  interface: "0.0.0.0"
  tls_enabled: true
  tls_cert_file: "/etc/tls/server.crt"
  tls_key_file: "/etc/tls/server.key"

database:
  postgres:
    host: "postgres.example.com"
    port: "5432"
    user: "tmi_user"
    password: "${POSTGRES_PASSWORD}"
    database: "tmi"
    sslmode: "require"
  redis:
    host: "redis.example.com"
    port: "6379"
    password: "${REDIS_PASSWORD}"
    db: 0

auth:
  jwt:
    secret: "${JWT_SECRET}"
    expiration_seconds: 3600
  oauth:
    callback_url: "https://tmi.example.com/oauth2/callback"
    providers:
      google:
        enabled: true
        client_id: "${OAUTH_PROVIDERS_GOOGLE_CLIENT_ID}"
        client_secret: "${OAUTH_PROVIDERS_GOOGLE_CLIENT_SECRET}"

logging:
  level: "info"
  is_dev: false
  log_dir: "/var/log/tmi"
```

Run with config file:
```bash
./tmiserver --config=/etc/tmi/config-production.yml
```

## Health Checks

TMI provides health check endpoints:

```bash
# API version
curl http://localhost:8080/version

# OAuth providers
curl http://localhost:8080/oauth2/providers
```

Expected responses:
```json
// /version
{
  "version": "1.0.0",
  "build": "2025-11-12",
  "go_version": "1.24"
}

// /oauth2/providers
{
  "providers": [
    {"id": "google", "name": "Google", "icon": "google"},
    {"id": "github", "name": "GitHub", "icon": "github"}
  ]
}
```

## Troubleshooting

### Server Won't Start

**Check configuration**:
```bash
# Test config loading
./tmiserver --config=config-production.yml --validate

# Check logs
journalctl -u tmi -n 50
```

**Common issues**:
- Missing JWT_SECRET
- Database connection failed
- Invalid OAuth credentials

### WebSocket Connections Fail

**Check CORS configuration**:
```bash
# Verify allowed origins
echo $WEBSOCKET_ALLOWED_ORIGINS

# Test WebSocket endpoint (requires auth)
wscat -c "ws://localhost:8080/ws/diagrams/test-id" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Heroku-specific**: Ensure `SERVER_PORT=$PORT` in Procfile

### Database Connection Issues

```bash
# Test PostgreSQL connection
psql -h $POSTGRES_HOST -U $POSTGRES_USER -d $POSTGRES_DATABASE -c "SELECT 1"

# Check migrations
./tmiserver --migrate --config=config-production.yml
```

## Performance Tuning

### Connection Pooling

```go
// In configuration
db.SetMaxOpenConns(25)
db.SetMaxIdleConns(5)
db.SetConnMaxLifetime(5 * time.Minute)
```

### Redis Optimization

```bash
# Monitor Redis performance
redis-cli --latency-history

# Check memory usage
redis-cli info memory
```

### Server Tuning

Adjust timeouts in configuration:
```yaml
server:
  read_timeout: 30s
  write_timeout: 30s
  idle_timeout: 120s
```

## Security Considerations

1. **Always use HTTPS in production** (TLS_ENABLED=true or reverse proxy)
2. **Generate strong JWT secrets** (32+ characters, cryptographically random)
3. **Use SSL for database connections** (POSTGRES_SSL_MODE=require)
4. **Restrict database/Redis network access** (firewall rules)
5. **Keep OAuth secrets secure** (environment variables, not in code)
6. **Enable rate limiting** (at load balancer or reverse proxy)
7. **Regular security updates** (update Go, PostgreSQL, Redis, OS)

## Next Steps

- [Deploy Web Application](Deploying-TMI-Web-Application)
- [Setup Authentication](Setting-Up-Authentication)
- [Configure Database](Database-Setup)
- [Integrate Components](Component-Integration)
- [Post-Deployment Tasks](Post-Deployment)

## Related Pages

- [Planning Your Deployment](Planning-Your-Deployment)
- [Database Setup](Database-Setup)
- [Security Best Practices](Security-Best-Practices)
- [Configuration Reference](Configuration-Reference)

## Detailed Documentation

For comprehensive deployment documentation including troubleshooting, performance tuning, and monitoring, see the [Deployment Guide](https://github.com/ericfitz/tmi/blob/main/docs/migrated/operator/deployment/deployment-guide.md) in the repository.
