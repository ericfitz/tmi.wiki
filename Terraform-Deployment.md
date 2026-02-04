# Terraform Deployment

This guide covers deploying TMI infrastructure using Terraform with multi-cloud support. The current implementation provides comprehensive OCI (Oracle Cloud Infrastructure) modules optimized for the Always Free Tier.

## Overview

TMI provides modular Terraform infrastructure with the following features:

- **Multi-cloud architecture** - Modular design supports OCI today with extensibility for AWS, GCP, and Azure
- **IMDS authentication** - No static credentials in configuration files
- **Free tier optimized** - Default configurations target OCI Always Free resources
- **Security by default** - Private subnets, NSGs, encrypted secrets via OCI Vault
- **Cloud-native logging** - Integrated OCI Logging with archive and alerting

## Directory Structure

```
terraform/
├── modules/
│   ├── network/oci/       # VCN, subnets, gateways, NSGs
│   ├── database/oci/      # Oracle Autonomous Database
│   ├── secrets/oci/       # OCI Vault with KMS encryption
│   ├── logging/oci/       # OCI Logging, archives, alarms
│   ├── compute/oci/       # Container Instances, Load Balancer
│   └── certificates/oci/  # Let's Encrypt certificate automation
└── environments/
    └── oci-free-tier/     # OCI Always Free deployment configuration
```

## Multi-Cloud Architecture

The infrastructure is designed with extensibility in mind. Each module provides:

1. **Cloud-specific implementation** in provider subdirectories (e.g., `modules/network/oci/`)
2. **Standard output interface** for cloud-agnostic orchestration
3. **Consistent variable naming** across providers

### Standard Module Outputs

All modules provide both provider-specific and standardized outputs:

| Module | Standard Outputs |
|--------|------------------|
| Network | `vpc_id`, `private_subnet_ids`, `public_subnet_ids`, `database_subnet_ids` |
| Database | `database_id`, `database_endpoint`, `database_port` |
| Compute | `service_endpoint`, `container_instance_ids`, `load_balancer_dns` |
| Secrets | `secrets_provider_id`, `secrets_endpoint` |
| Logging | `log_group`, `log_stream` |

This design enables future modules (AWS, Azure, GCP) to implement the same interface.

## Prerequisites

### Required Tools

- Terraform 1.5+
- OCI CLI installed and configured
- Docker (for building container images)

### OCI Requirements

- OCI account with appropriate IAM permissions
- Container images pushed to OCI Container Registry
- Auth token for registry authentication

## Quick Start: OCI Free Tier

### 1. Configure OCI CLI

```bash
# Interactive session authentication (recommended)
oci session authenticate

# Or configure with API keys
oci setup config
```

### 2. Create Configuration

```bash
cd terraform/environments/oci-free-tier

# Copy example configuration
cp terraform.tfvars.example terraform.tfvars

# Edit with your values
vim terraform.tfvars
```

**Required variables:**

```hcl
tenancy_ocid    = "ocid1.tenancy.oc1..<unique_id>"
compartment_id  = "ocid1.compartment.oc1..<unique_id>"
region          = "us-ashburn-1"
tmi_image_url   = "us-ashburn-1.ocir.io/<namespace>/tmi:latest"
redis_image_url = "us-ashburn-1.ocir.io/<namespace>/tmi-redis:latest"
```

**Optional variables:**

```hcl
# Naming
name_prefix = "tmi"
dns_label   = "tmi"

# TMI-UX Frontend (optional)
# Enable to deploy the Angular frontend alongside the API
# tmi_ux_enabled   = true
# tmi_ux_image_url = "us-ashburn-1.ocir.io/<namespace>/tmi-ux:latest"

# Hostname Routing (required when tmi_ux_enabled = true)
# Configure separate hostnames for API and UI traffic
# Both hostnames should point to the load balancer IP in DNS
# api_hostname = "api.tmi.dev"
# ui_hostname  = "app.tmi.dev"

# Database
db_name                    = "tmidb"
db_username                = "ADMIN"
prevent_database_destroy   = true

# Passwords (auto-generated if not provided)
# db_password     = "your-secure-password"
# redis_password  = "your-redis-password"
# jwt_secret      = "your-jwt-secret"

# SSL (optional - uses HTTP if not provided)
# ssl_certificate_pem    = file("certs/certificate.pem")
# ssl_private_key_pem    = file("certs/private_key.pem")
# ssl_ca_certificate_pem = file("certs/ca_certificate.pem")

# Alerting (optional)
# alert_email = "alerts@example.com"

# Tags
tags = {
  owner       = "your-name"
  environment = "development"
}
```

### 3. Deploy Infrastructure

```bash
# Initialize Terraform
terraform init

# Review planned changes
terraform plan -out=tfplan

# Apply changes
terraform apply tfplan
```

Or use Make targets:

```bash
make tf-init TF_ENV=oci-free-tier
make tf-plan TF_ENV=oci-free-tier
make tf-apply TF_ENV=oci-free-tier
```

### 4. Access Application

After deployment completes, get the application URL:

```bash
terraform output application_url
```

## Module Reference

### Network Module (OCI)

Creates secure VCN infrastructure with three-tier architecture.

**Resources created:**
- VCN with DNS label (10.0.0.0/16)
- Public subnet (10.0.1.0/24) - Load balancer
- Private subnet (10.0.2.0/24) - TMI server + Redis, TMI-UX
- Database subnet (10.0.3.0/24) - Autonomous Database
- Internet Gateway - Public internet access
- NAT Gateway - Private subnet outbound
- Service Gateway - OCI services (Vault, Logging, Object Storage)
- Network Security Groups (NSGs) - Granular traffic control

**Network Security Groups:**

| NSG | Ingress | Egress |
|-----|---------|--------|
| TMI Server | Port 8080 from LB | Redis (localhost), DB (1521-1522), OCI services |
| Redis | Port 6379 from TMI | None |
| TMI-UX | Port 8080 from LB | HTTPS to internet |
| Load Balancer | HTTP/HTTPS from internet | Port 8080 to TMI, Port 8080 to TMI-UX |
| Database | Port 1521-1522 from TMI | OCI services |

**Key variables:**

| Variable | Default | Description |
|----------|---------|-------------|
| `vcn_cidr` | `10.0.0.0/16` | VCN CIDR block |
| `public_subnet_cidr` | `10.0.1.0/24` | Public subnet CIDR |
| `private_subnet_cidr` | `10.0.2.0/24` | Private subnet CIDR |
| `database_subnet_cidr` | `10.0.3.0/24` | Database subnet CIDR |

### Database Module (OCI)

Creates Oracle Autonomous Database (ADB) with wallet management.

**Resources created:**
- Autonomous Database (Always Free Tier)
- Auto-generated wallet
- Object Storage bucket for wallet backup
- Pre-authenticated request (PAR) for wallet access

**Key features:**
- ECPU compute model (AI database optimized)
- OLTP workload configuration
- Oracle Database 19c
- Auto-login wallet for secure connections

**Key variables:**

| Variable | Default | Description |
|----------|---------|-------------|
| `is_free_tier` | `true` | Use Always Free tier |
| `db_name` | `tmidb` | Database name (max 14 chars) |
| `cpu_core_count` | `1` | ECPUs for database |
| `data_storage_size_in_tbs` | `1` | Storage size in TB |
| `prevent_destroy` | `true` | Prevent accidental deletion |

### Secrets Module (OCI)

Creates OCI Vault for secure secrets management with KMS encryption.

**Resources created:**
- Vault instance (DEFAULT type)
- Master encryption key (AES-256)
- Individual secrets:
  - `tmi-db-password` - Database password
  - `tmi-db-username` - Database username
  - `tmi-redis-password` - Redis password
  - `tmi-jwt-secret` - JWT signing secret
  - `tmi-oauth-client-secret` - OAuth secret (optional)
  - `tmi-api-key` - API key (optional)
- Combined secret (`tmi-all-secrets`) - All secrets in JSON
- Dynamic group for container access
- IAM policy for vault permissions

**Key variables:**

| Variable | Default | Description |
|----------|---------|-------------|
| `vault_type` | `DEFAULT` | Vault type (DEFAULT or VIRTUAL_PRIVATE) |
| `key_protection_mode` | `SOFTWARE` | Key protection (SOFTWARE or HSM) |
| `create_combined_secret` | `true` | Create combined JSON secret |
| `create_dynamic_group` | `true` | Create IAM resources |

### Logging Module (OCI)

Creates centralized logging infrastructure with archival and alerting.

**Resources created:**
- Log Group - Central log collection
- Custom logs - Application log entries
- Object Storage bucket - Log archive (Archive tier)
- Service Connector - Automated log archival
- Notification topic - Alert delivery
- Monitoring alarms - Error rate, health checks

**Key variables:**

| Variable | Default | Description |
|----------|---------|-------------|
| `retention_days` | `30` | Live log retention (1-180 days) |
| `archive_retention_days` | `90` | Archive retention |
| `create_archive_bucket` | `true` | Create archive storage |
| `create_alarms` | `true` | Create monitoring alarms |
| `alert_email` | `null` | Email for alerts |

### Compute Module (OCI)

Creates container instances and load balancer with optional hostname-based routing.

**Architecture:**

The compute module uses a multi-container architecture optimized for OCI Free Tier:

```
┌─────────────────────────────────────────────────────────────┐
│                    Load Balancer (10 Mbps)                  │
│        ┌─────────────────────────────────────────┐          │
│        │         Hostname Routing Policy          │          │
│        │  api.* → TMI API    app.* → TMI-UX      │          │
│        └─────────────────────────────────────────┘          │
└──────────────────────┬──────────────────┬───────────────────┘
                       │                  │
        ┌──────────────▼──────────────┐   │
        │  Container Instance #1      │   │
        │  ┌────────────────────────┐ │   │
        │  │ TMI API Server :8080   │ │   │
        │  └────────────────────────┘ │   │
        │  ┌────────────────────────┐ │   │
        │  │ Redis :6379            │ │   │
        │  └────────────────────────┘ │   │
        └─────────────────────────────┘   │
                                          │
        ┌─────────────────────────────────▼─────┐
        │  Container Instance #2 (Optional)     │
        │  ┌──────────────────────────────────┐ │
        │  │ TMI-UX (Angular) :8080           │ │
        │  └──────────────────────────────────┘ │
        └───────────────────────────────────────┘
```

**Resources created:**

**TMI API + Redis Container Instance (Combined):**
- Shape: CI.Standard.E4.Flex (2 OCPU, 6 GB RAM total)
- Multi-container instance with TMI API and Redis
- Redis accessible at `localhost:6379` within the instance
- Oracle wallet mounted at `/wallet`
- HTTP health check on port 8080 (TMI API)
- TCP health check on port 6379 (Redis)
- Graceful shutdown: 60 seconds
- Restart policy: ALWAYS

**TMI-UX Container Instance (Optional):**
- Shape: CI.Standard.E4.Flex (1 OCPU, 2 GB RAM)
- Angular frontend served by Express.js
- HTTP health check on port 8080
- Graceful shutdown: 30 seconds
- Restart policy: ALWAYS
- Created only when `tmi_ux_enabled = true`

**Environment variables configured (TMI API):**
```
TMI_DATABASE_URL=oracle://user:password@tns_alias
TMI_ORACLE_WALLET_LOCATION=/wallet
TMI_REDIS_URL=redis://:password@localhost:6379
TMI_JWT_SECRET=...
TMI_BUILD_MODE=dev
OAUTH_PROVIDERS_TMI_ENABLED=true
TMI_SECRETS_PROVIDER=oci
TMI_SECRETS_OCI_VAULT_OCID=...
```

**Environment variables configured (TMI-UX):**
```
PORT=8080
NODE_ENV=production
```

**Flexible Load Balancer:**
- Shape: Flexible (10 Mbps for Free Tier)
- Backend sets for TMI API and TMI-UX (when enabled)
- Hostname-based routing policy (when TMI-UX enabled)
- Session persistence (cookie-based)
- Health checks: HTTP GET `/` on port 8080
- HTTPS listener (with SSL certificate)
- HTTP to HTTPS redirect (optional)

**Hostname Routing:**

When TMI-UX is enabled with `api_hostname` and `ui_hostname` configured, the load balancer routes traffic based on the `Host` header:
- Requests to `api_hostname` (e.g., `api.tmi.dev`) → TMI API backend
- Requests to `ui_hostname` (e.g., `app.tmi.dev`) → TMI-UX backend

Both hostnames should be DNS A records pointing to the same load balancer IP.

**Key variables:**

| Variable | Default | Description |
|----------|---------|-------------|
| `tmi_ocpus` | `1` | OCPUs for TMI server |
| `tmi_memory_gb` | `4` | Memory for TMI server |
| `redis_ocpus` | `1` | OCPUs for Redis |
| `redis_memory_gb` | `2` | Memory for Redis |
| `tmi_ux_enabled` | `false` | Enable TMI-UX frontend |
| `tmi_ux_image_url` | `null` | TMI-UX container image URL |
| `tmi_ux_ocpus` | `1` | OCPUs for TMI-UX |
| `tmi_ux_memory_gb` | `2` | Memory for TMI-UX |
| `api_hostname` | `null` | Hostname for API traffic routing |
| `ui_hostname` | `null` | Hostname for UI traffic routing |
| `lb_min_bandwidth_mbps` | `10` | Min LB bandwidth |
| `lb_max_bandwidth_mbps` | `10` | Max LB bandwidth |

### Certificates Module (OCI)

Creates automatic Let's Encrypt certificate provisioning using OCI Functions.

**Resources created:**
- Function Application - Container for certificate manager function
- Certificate Manager Function - Serverless function for ACME automation
- Vault Secrets:
  - `{name_prefix}-acme-account-key` - ACME account private key
  - `{name_prefix}-certificate` - TLS certificate (PEM)
  - `{name_prefix}-private-key` - TLS private key (PEM)
- Dynamic Group - For function resource principal authentication
- IAM Policies:
  - DNS record management (TXT records for challenges)
  - Vault secret read/write access
  - Load Balancer certificate updates

**Certificate Lifecycle:**
1. Function checks certificate expiry from Vault
2. If expiring within threshold (default: 30 days), initiates renewal
3. Creates DNS TXT record for ACME DNS-01 challenge
4. Requests certificate from Let's Encrypt
5. Stores certificate and key in Vault
6. Updates Load Balancer with new certificate
7. Cleans up DNS challenge record

**Key variables:**

| Variable | Default | Description |
|----------|---------|-------------|
| `domain_name` | (required) | Domain name for TLS certificate |
| `dns_zone_id` | (required) | OCID of OCI DNS zone |
| `acme_contact_email` | (required) | Email for Let's Encrypt notifications |
| `acme_directory` | `staging` | ACME directory: `staging` or `production` |
| `certificate_renewal_days` | `30` | Days before expiry to trigger renewal |
| `function_memory_mb` | `256` | Function memory allocation |
| `function_timeout_seconds` | `300` | Function execution timeout |

> **Note**: Start with `staging` directory for testing. Staging certificates are not browser-trusted but validate the full flow without rate limits. Switch to `production` only after verification.

See [Certificate Automation](Certificate-Automation) for detailed configuration and operations.

## Free Tier Resource Limits

The OCI Free Tier configuration respects these limits:

| Resource | Free Tier Limit | Configuration |
|----------|-----------------|---------------|
| Autonomous Database | 1 ECPU, 1 TB storage | `compute_count = 1` |
| Container Instances | 2 instances per AD | TMI+Redis: 1 instance, TMI-UX: 1 instance |
| Load Balancer | 10 Mbps bandwidth | `lb_bandwidth = 10` |
| Virtual Networks | 2 VCNs per region | 1 VCN created |
| Object Storage | 20 GB standard, unlimited archive | Archive tier for logs |

**Note:** The multi-container architecture combines TMI API and Redis into a single container instance to stay within Free Tier limits while still supporting the optional TMI-UX frontend in a second instance.

## SSL/TLS Configuration

### Automatic Certificates (Recommended)

Enable automatic Let's Encrypt certificate provisioning:

```hcl
enable_certificate_automation = true
domain_name                   = "tmi.example.com"
dns_zone_id                   = "ocid1.dns-zone.oc1..<unique_id>"
acme_contact_email            = "admin@example.com"
acme_directory                = "production"  # Use "staging" for testing
```

This creates an OCI Function that automatically:
- Requests certificates from Let's Encrypt using DNS-01 challenges
- Stores certificates in OCI Vault
- Updates the Load Balancer with renewed certificates
- Checks daily for certificates needing renewal

See [Certificate Automation](Certificate-Automation) for detailed setup and operations.

### Manual Certificates

If you prefer to manage certificates manually:

```hcl
ssl_certificate_pem    = file("certs/certificate.pem")
ssl_private_key_pem    = file("certs/private_key.pem")
ssl_ca_certificate_pem = file("certs/ca_certificate.pem")
```

### Without SSL (Development)

Omit SSL variables to use HTTP only:

```hcl
# No SSL configured - load balancer listens on port 80
```

## Security Considerations

### IMDS Authentication

The configuration supports OCI Instance Principal authentication:

```hcl
provider "oci" {
  region = var.region
  auth   = "InstancePrincipal"  # Enable for IMDS
}
```

### Private Networking

- TMI server and Redis run in private subnets
- No public IPs on container instances
- Database accessible only from private subnet
- Only load balancer has public IP

### Secrets Management

- All secrets stored in OCI Vault with AES-256 encryption
- Dynamic group provides container access via IAM
- No secrets in environment variables at rest
- Combined secret mode for efficient access

### Network Security

- NSG-based traffic control (more granular than security lists)
- Service Gateway for internal OCI service access
- NAT Gateway for controlled outbound access

## Code Changes in Feature Branch

The `feature/terraform-multi-cloud` branch includes these code changes:

### Cloud Logging Integration

New cloud logging capability in `internal/slogging/`:

- **cloud_writer.go** - Generic cloud logging interface (`CloudLogWriter`)
- **oci_cloud_writer.go** - OCI Logging service implementation

Features:
- Asynchronous buffered writes (default batch size: 100)
- Automatic periodic flushing (default: 5 seconds)
- Health tracking for cloud provider connectivity
- Graceful shutdown with log flushing

Configuration in logger:
```go
config := slogging.Config{
    CloudWriter:        ociWriter,
    CloudLogLevel:      &slogging.LogLevelInfo,
    CloudLogBufferSize: 1000,
}
```

### SystemSetting Model Updates

Database model changes for Oracle ADB compatibility:

- Renamed `Key` to `SettingKey` (Oracle reserved word)
- Renamed `Type` to `SettingType` (Oracle reserved word)
- Added GORM column tags for explicit column naming
- Removed default value tag (Oracle syntax incompatibility)
- Removed foreign key relationship (Oracle migration issues)

### Environment Variable Support

- `TMI_LOG_DIR` environment variable for early logger initialization
- `TMI_SECRETS_PROVIDER=oci` for OCI Vault integration
- `TMI_SECRETS_OCI_VAULT_OCID` for vault configuration

## Make Targets

| Target | Description |
|--------|-------------|
| `tf-init` | Initialize Terraform |
| `tf-validate` | Validate configuration |
| `tf-fmt` | Format Terraform files |
| `tf-plan` | Plan infrastructure changes |
| `tf-apply` | Apply infrastructure changes |
| `tf-output` | Show outputs |
| `tf-destroy` | Destroy infrastructure |
| `deploy-oci` | Deploy to OCI Free Tier |
| `deploy-oci-plan` | Plan OCI deployment |

## Outputs

After deployment, these outputs are available:

```bash
# Application access
terraform output application_url
terraform output load_balancer_ip

# Hostname-based URLs (when TMI-UX is enabled)
terraform output api_url
terraform output ui_url

# Network
terraform output vcn_id
terraform output private_subnet_id

# Database
terraform output database_id
terraform output database_connection_strings

# Containers
terraform output tmi_container_instance_id      # TMI API + Redis combined instance
terraform output redis_container_instance_id    # Same as tmi_container_instance_id
terraform output tmi_ux_container_instance_id   # TMI-UX instance (when enabled)

# Secrets
terraform output vault_id
terraform output secret_names

# Logging
terraform output log_group_id
terraform output archive_bucket_name

# Certificates (when enabled)
terraform output certificate_function_id
terraform output certificate_invoke_command
terraform output certificate_config
```

## Troubleshooting

### Terraform State Issues

```bash
# Refresh state
terraform refresh

# Import existing resource
terraform import oci_core_vcn.tmi <vcn-ocid>
```

### Container Instance Issues

```bash
# Check container status
oci container-instances container-instance get \
  --container-instance-id <instance-ocid>

# View container logs
oci container-instances container-instance get-container-logs \
  --container-instance-id <instance-ocid> \
  --container-name tmi-server
```

### Database Connection Issues

1. Verify wallet is mounted at `/wallet`
2. Check TNS alias matches `tnsnames.ora`
3. Verify NSG allows traffic from TMI container subnet
4. Check container environment variables

### Load Balancer Health Check Failures

1. Ensure TMI server is running and healthy
2. Check health endpoint returns 200 on `/`
3. Verify NSG allows traffic from load balancer
4. Check container logs for startup errors

### Vault Access Issues

1. Verify dynamic group includes container instance
2. Check IAM policy grants read access
3. Verify vault OCID is correct
4. Check container can reach OCI services via Service Gateway

## Related Documentation

- [Certificate Automation](Certificate-Automation)
- [OCI Container Deployment](OCI-Container-Deployment)
- [Cloud Logging](Cloud-Logging)
- [Deploying TMI Server](Deploying-TMI-Server)
- [Database Setup](Database-Setup)
- [Configuration Reference](Configuration-Reference)
