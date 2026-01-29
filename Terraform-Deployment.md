# Terraform Deployment

This guide covers deploying TMI infrastructure using Terraform across multiple cloud providers.

## Overview

TMI provides Terraform modules for automated infrastructure deployment with the following features:

- **Multi-cloud support** - Modular design supports OCI, AWS, GCP, and Azure
- **IMDS authentication** - No static credentials in configuration files
- **Free tier optimized** - Default configurations use free tier resources where available
- **Security by default** - Private subnets, NSGs, encrypted secrets

## Directory Structure

```
terraform/
├── modules/
│   ├── network/oci/      # VCN, subnets, gateways, NSGs
│   ├── database/oci/     # Autonomous Database
│   ├── secrets/oci/      # OCI Vault
│   ├── logging/oci/      # OCI Logging
│   └── compute/oci/      # Container Instances, Load Balancer
├── environments/
│   └── oci-free-tier/    # OCI Always Free deployment
└── ...
```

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
# Interactive login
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

### 3. Deploy Infrastructure

```bash
# Initialize Terraform
make tf-init TF_ENV=oci-free-tier

# Review planned changes
make tf-plan TF_ENV=oci-free-tier

# Apply changes
make tf-apply TF_ENV=oci-free-tier
```

Or use the shortcut:

```bash
make deploy-oci
```

### 4. Access Application

After deployment completes, get the application URL:

```bash
make tf-output TF_ENV=oci-free-tier
```

## Module Reference

### Network Module (OCI)

Creates VCN infrastructure with security-first design.

**Resources created:**
- VCN with DNS label
- Public subnet (load balancer)
- Private subnet (TMI server, Redis)
- Database subnet (ADB)
- Internet Gateway
- NAT Gateway
- Service Gateway (for OCI services)
- Network Security Groups (NSGs)

**Key variables:**

| Variable | Default | Description |
|----------|---------|-------------|
| `vcn_cidr` | `10.0.0.0/16` | VCN CIDR block |
| `public_subnet_cidr` | `10.0.1.0/24` | Public subnet CIDR |
| `private_subnet_cidr` | `10.0.2.0/24` | Private subnet CIDR |
| `database_subnet_cidr` | `10.0.3.0/24` | Database subnet CIDR |

### Database Module (OCI)

Creates Oracle Autonomous Database with private endpoint.

**Resources created:**
- Autonomous Database (Free Tier by default)
- Wallet (auto-downloaded)
- Object Storage bucket for wallet

**Key variables:**

| Variable | Default | Description |
|----------|---------|-------------|
| `is_free_tier` | `true` | Use Always Free tier |
| `db_name` | `tmidb` | Database name (max 14 chars) |
| `db_version` | `23ai` | Oracle Database version |
| `cpu_core_count` | `1` | OCPUs for database |

### Secrets Module (OCI)

Creates OCI Vault for secure secrets storage.

**Resources created:**
- Vault instance
- Master encryption key
- Secrets: db_password, redis_password, jwt_secret
- Combined secrets (single-secret mode)
- Dynamic group for container access
- IAM policy for vault access

**Key variables:**

| Variable | Default | Description |
|----------|---------|-------------|
| `vault_type` | `DEFAULT` | Vault type (DEFAULT or VIRTUAL_PRIVATE) |
| `create_combined_secret` | `true` | Create combined JSON secret |
| `create_dynamic_group` | `true` | Create IAM resources |

### Logging Module (OCI)

Creates centralized logging infrastructure.

**Resources created:**
- Log Group
- Custom logs
- Object Storage bucket for log archive
- Service Connector for log archival
- Notification topic (optional)
- Monitoring alarms (optional)

**Key variables:**

| Variable | Default | Description |
|----------|---------|-------------|
| `retention_days` | `30` | Log retention in days |
| `create_archive_bucket` | `true` | Create archive storage |
| `create_alarms` | `true` | Create monitoring alarms |
| `alert_email` | `null` | Email for alerts |

### Compute Module (OCI)

Creates container instances and load balancer.

**Resources created:**
- TMI server container instance
- Redis container instance
- Flexible load balancer
- Backend set with health checks
- HTTPS listener (with SSL cert)
- HTTP to HTTPS redirect (optional)

**Key variables:**

| Variable | Default | Description |
|----------|---------|-------------|
| `tmi_ocpus` | `1` | OCPUs for TMI server |
| `tmi_memory_gb` | `4` | Memory for TMI server |
| `redis_ocpus` | `1` | OCPUs for Redis |
| `redis_memory_gb` | `2` | Memory for Redis |
| `lb_min_bandwidth_mbps` | `10` | Min LB bandwidth |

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

## SSL/TLS Configuration

### Using Let's Encrypt

For production deployments, configure SSL:

```hcl
ssl_certificate_pem    = file("certs/certificate.pem")
ssl_private_key_pem    = file("certs/private_key.pem")
ssl_ca_certificate_pem = file("certs/ca_certificate.pem")
```

### Without SSL (Development)

For development/testing, omit SSL variables to use HTTP:

```hcl
# No SSL - load balancer listens on port 80
# ssl_certificate_pem = null
```

## Security Considerations

### IMDS Authentication

All OCI authentication uses Instance Metadata Service:

```hcl
provider "oci" {
  region = var.region
  # auth = "InstancePrincipal"  # Enable for IMDS
}
```

### Private Networking

- TMI server and Redis run in private subnets
- No public IPs on container instances
- Database uses private endpoint
- Only load balancer has public IP

### Secrets Management

- All secrets stored in OCI Vault
- Dynamic group provides container access
- No secrets in environment variables or code
- Combined secret mode for efficient access

## Troubleshooting

### Terraform State Issues

```bash
# Refresh state
cd terraform/environments/oci-free-tier
terraform refresh

# Import existing resource
terraform import oci_core_vcn.tmi <vcn-ocid>
```

### Container Instance Issues

```bash
# Check container logs
oci container-instances container-instance get \
  --container-instance-id <instance-ocid>

# View container events
oci container-instances container-instance get-container-logs \
  --container-instance-id <instance-ocid> \
  --container-name tmi-server
```

### Database Connection Issues

1. Verify wallet is mounted correctly
2. Check TNS alias in wallet matches connect string
3. Verify NSG rules allow traffic from container subnet

### Load Balancer Health Check Failures

1. Ensure TMI server is running
2. Check health endpoint returns 200 on `/`
3. Verify NSG allows traffic from load balancer

## Related Documentation

- [OCI Container Deployment](OCI-Container-Deployment)
- [Deploying TMI Server](Deploying-TMI-Server)
- [Database Setup](Database-Setup)
- [Configuration Reference](Configuration-Reference)
