# TMI Documentation Migration Instructions

This document provides specific instructions for maintainers of each TMI component repository on how to update their repositories now that comprehensive documentation has been migrated to the [TMI Wiki](https://github.com/ericfitz/tmi.wiki).

## Overview

The TMI documentation has been consolidated into a comprehensive wiki organized by task area and audience. Component repositories should now point to the wiki as the primary source of documentation while removing duplicated content.

**Wiki URL**: https://github.com/ericfitz/tmi/wiki

---

## TMI Server Repository (`tmi`)

**Repository**: https://github.com/ericfitz/tmi

### Actions Required

#### 1. Update README.md

Replace the "Documentation" section (lines 81-99) with:

```markdown
## Documentation

📚 **[Complete Documentation on the TMI Wiki](https://github.com/ericfitz/tmi/wiki)**

The TMI Wiki provides comprehensive documentation organized by audience and task:

- **[Getting Started](https://github.com/ericfitz/tmi/wiki/Using-TMI-for-Threat-Modeling)** - For end users learning TMI
- **[Deployment Guide](https://github.com/ericfitz/tmi/wiki/Planning-Your-Deployment)** - For operators deploying TMI
- **[Operation Guide](https://github.com/ericfitz/tmi/wiki/Monitoring-and-Health)** - For SREs running TMI
- **[Development Guide](https://github.com/ericfitz/tmi/wiki/Getting-Started-with-Development)** - For contributors
- **[API Reference](https://github.com/ericfitz/tmi/wiki/API-Overview)** - For API integration
- **[Troubleshooting](https://github.com/ericfitz/tmi/wiki/Common-Issues)** - For problem solving

### Quick Links

- [Development Setup](https://github.com/ericfitz/tmi/wiki/Getting-Started-with-Development)
- [Deployment Options](https://github.com/ericfitz/tmi/wiki/Deploying-TMI-Server)
- [API Documentation](http://api-docs.tmi.dev.s3-website-us-east-1.amazonaws.com)
- [OpenAPI Specification](docs/reference/apis/tmi-openapi.json)
```

#### 2. Archive Documentation (Optional but Recommended)

**Move to archive** (or delete if you prefer):

```bash
# Create archive directory
mkdir -p docs/archive

# Move migrated documentation to archive
mv docs/developer/ docs/archive/
mv docs/operator/ docs/archive/
mv docs/agent/ docs/archive/
mv docs/README.md docs/archive/

# Update reference README to point to wiki
cat > docs/reference/README.md << 'EOF'
# TMI Reference Documentation

This directory contains reference materials used in builds and automation.

## API Specifications

- [tmi-openapi.json](apis/tmi-openapi.json) - OpenAPI 3.0 specification (used in builds)
- [tmi-asyncapi.yml](apis/tmi-asyncapi.yml) - AsyncAPI specification (used in builds)
- [api-workflows.json](apis/api-workflows.json) - API workflow definitions (used in builds)

**Note**: These files are used in the build process and must remain in this location.

## Complete Documentation

For all documentation, see the [TMI Wiki](https://github.com/ericfitz/tmi/wiki).
EOF
```

#### 3. Keep These Files (Required for Builds)

**DO NOT DELETE OR MOVE:**
- `docs/reference/apis/tmi-openapi.json`
- `docs/reference/apis/tmi-asyncapi.yml`
- `docs/reference/apis/api-workflows.json`
- `docs/reference/apis/README.md` (can be updated per above)

These files are used in build processes and automation.

#### 4. Update docs/reference/architecture/README.md

Replace content with:

```markdown
# TMI Architecture Documentation

Architecture documentation has been migrated to the [TMI Wiki](https://github.com/ericfitz/tmi/wiki).

See:
- [Architecture and Design](https://github.com/ericfitz/tmi/wiki/Architecture-and-Design)
- [System Architecture](https://github.com/ericfitz/tmi/wiki/Architecture-and-Design#system-architecture)
- [Authentication Flow](https://github.com/ericfitz/tmi/wiki/Architecture-and-Design#authentication-and-authorization-flow)

Architecture diagrams and images in this directory are preserved for reference.
```

**Keep the image files** (oauth-2.0-flow.png, oauth-2.0-flow.svg, tmi-oauth-flow.png) as they may be referenced elsewhere.

---

## TMI-UX Repository (`tmi-ux`)

**Repository**: https://github.com/ericfitz/tmi-ux

### Actions Required

#### 1. Update README.md

Replace the "Documentation" section (lines 34-40) with:

```markdown
## Documentation

📚 **[Complete Documentation on the TMI Wiki](https://github.com/ericfitz/tmi/wiki)**

The TMI Wiki provides comprehensive documentation including:

- **[Getting Started](https://github.com/ericfitz/tmi/wiki/Using-TMI-for-Threat-Modeling)** - Learn how to use TMI
- **[Web App Deployment](https://github.com/ericfitz/tmi/wiki/Deploying-TMI-Web-Application)** - Deploy the Angular application
- **[Development Setup](https://github.com/ericfitz/tmi/wiki/Getting-Started-with-Development)** - Set up your dev environment
- **[Architecture](https://github.com/ericfitz/tmi/wiki/Architecture-and-Design)** - Understand the system design

For web app-specific development details, see [Getting Started with Development](https://github.com/ericfitz/tmi/wiki/Getting-Started-with-Development#tmi-web-app-setup).
```

#### 2. Archive Documentation (Optional but Recommended)

```bash
# Create archive directory
mkdir -p docs/archive

# Move migrated documentation to archive
mv docs/developer/ docs/archive/
mv docs/agent/ docs/archive/
mv docs/analysis/ docs/archive/
mv docs/implementation/ docs/archive/
mv docs/testing/ docs/archive/
mv docs/README.md docs/archive/

# Optionally keep docs/reference/ if it has UX-specific references
# Or move it: mv docs/reference/ docs/archive/
```

#### 3. Update or Create docs/README.md

```markdown
# TMI-UX Documentation

Documentation has been migrated to the [TMI Wiki](https://github.com/ericfitz/tmi/wiki).

## Quick Links

- [Web Application Deployment](https://github.com/ericfitz/tmi/wiki/Deploying-TMI-Web-Application)
- [Development Setup](https://github.com/ericfitz/tmi/wiki/Getting-Started-with-Development)
- [Architecture](https://github.com/ericfitz/tmi/wiki/Architecture-and-Design#tmi-web-app-architecture)
- [Contributing](https://github.com/ericfitz/tmi/wiki/Contributing)

## Local Development

See the [Getting Started with Development](https://github.com/ericfitz/tmi/wiki/Getting-Started-with-Development) guide for complete setup instructions.

Quick start:
\`\`\`bash
pnpm install
pnpm run dev  # Starts on port 4200
\`\`\`
```

---

## TMI Clients Repository (`tmi-clients`)

**Repository**: https://github.com/ericfitz/tmi-clients

### Actions Required

#### 1. Expand README.md

The current README is very minimal. Replace it with:

```markdown
# TMI Clients

REST API clients for the TMI (Threat Modeling Improved) platform.

## Documentation

📚 **[Complete Client Documentation on the TMI Wiki](https://github.com/ericfitz/tmi/wiki/TMI-API-Clients)**

The wiki provides comprehensive guides for:

- **Python Client** - Installation, usage, examples
- **JavaScript Client** - Node.js and browser usage
- **Go Client** - Go-specific integration
- **Java Client** - Maven-based integration
- **API Integration** - REST and WebSocket APIs

## Quick Start

### Python

```bash
pip install tmi-client

# Usage
from tmi_client import ThreatModelClient
client = ThreatModelClient(base_url="https://api.tmi.dev")
```

### JavaScript

```bash
npm install @tmi/client

// Usage
import { ThreatModelClient } from '@tmi/client';
const client = new ThreatModelClient({ baseUrl: 'https://api.tmi.dev' });
```

### Go

```bash
go get github.com/ericfitz/tmi-clients/go

// Usage
import "github.com/ericfitz/tmi-clients/go/client"
c := client.NewClient("https://api.tmi.dev")
```

### Java

```xml
<dependency>
    <groupId>dev.tmi</groupId>
    <artifactId>tmi-client</artifactId>
    <version>1.0.0</version>
</dependency>
```

## Documentation Links

- [TMI API Clients Guide](https://github.com/ericfitz/tmi/wiki/TMI-API-Clients)
- [API Integration Guide](https://github.com/ericfitz/tmi/wiki/API-Integration)
- [REST API Reference](https://github.com/ericfitz/tmi/wiki/REST-API-Reference)
- [OpenAPI Specification](https://github.com/ericfitz/tmi/blob/main/docs/reference/apis/tmi-openapi.json)
- [API Documentation](http://api-docs.tmi.dev.s3-website-us-east-1.amazonaws.com)

## License

Apache License 2.0
```

---

## TMI Terraform Analyzer Repository (`tmi-tf`)

**Repository**: https://github.com/ericfitz/tmi-tf

### Actions Required

#### 1. Update README.md

Replace or append to the README:

**At the top**, add:

```markdown
# TMI Terraform Analysis Tool

Automated Terraform infrastructure analysis tool for threat modeling using Claude AI.

📚 **[Complete Documentation on the TMI Wiki](https://github.com/ericfitz/tmi/wiki/TMI-Terraform-Analyzer)**

The wiki provides comprehensive documentation including installation, configuration, usage, troubleshooting, and best practices.
```

**At the end**, add:

```markdown
## Documentation

For complete documentation, see:

- **[TMI Terraform Analyzer Guide](https://github.com/ericfitz/tmi/wiki/TMI-Terraform-Analyzer)** - Complete installation and usage guide
- **[Tools Documentation](https://github.com/ericfitz/tmi/wiki/TMI-API-Clients)** - All TMI tools
- **[TMI Wiki](https://github.com/ericfitz/tmi/wiki)** - Complete TMI documentation

## Quick Reference

The README above provides a quick reference. For detailed documentation including:
- Advanced configuration
- Troubleshooting
- Best practices
- Architecture details
- Prompt customization

See the [wiki guide](https://github.com/ericfitz/tmi/wiki/TMI-Terraform-Analyzer).
```

**Option**: You can keep the current README content as a "quick reference" and link to the wiki for comprehensive documentation, or replace large sections with "See wiki for details" links.

---

## TMI Promtail Logger Repository (`tmi-promtail`)

**Repository**: https://github.com/ericfitz/tmi-promtail

### Actions Required

#### 1. Update README.md

Replace the minimal README with:

```markdown
# TMI Promtail Logger

Promtail logger to send TMI server logs to Grafana via Loki.

📚 **[Complete Documentation on the TMI Wiki](https://github.com/ericfitz/tmi/wiki/TMI-Promtail-Logger)**

## Overview

This repository contains configuration for deploying Promtail as a Heroku app to forward TMI server logs to Grafana Loki for centralized log management and analysis.

## Quick Start

```bash
# 1. Clone this repository
git clone https://github.com/ericfitz/tmi-promtail
cd tmi-promtail

# 2. Create Heroku app
heroku create your-promtail-app

# 3. Configure Loki credentials
heroku config:set LOKI_URL="https://your-loki-url"
heroku config:set LOKI_USERNAME="your-username"
heroku config:set LOKI_PASSWORD="your-password"

# 4. Deploy
git push heroku main

# 5. Configure TMI server log drain
heroku drains:add https://your-promtail-app.herokuapp.com --app your-tmi-server
```

## Documentation

For complete setup, configuration, and troubleshooting:

- **[TMI Promtail Logger Guide](https://github.com/ericfitz/tmi/wiki/TMI-Promtail-Logger)** - Complete deployment guide
- **[Monitoring and Health](https://github.com/ericfitz/tmi/wiki/Monitoring-and-Health)** - Log aggregation strategies
- **[TMI Wiki](https://github.com/ericfitz/tmi/wiki)** - All TMI documentation

## Files in This Repository

- `promtail-config.yaml` - Promtail configuration
- `Procfile` - Heroku process definition
- `buildpack-run.sh` - Startup script
- `Aptfile` - System dependencies
- `heroku-vars.sh` - Environment variable template

## Support

For issues or questions, see the [Getting Help](https://github.com/ericfitz/tmi/wiki/Getting-Help) guide.

## License

Apache License 2.0
```

---

## Summary of Changes

### For All Repositories

1. ✅ Add prominent link to wiki at top of README
2. ✅ Update or replace documentation sections to point to wiki
3. ✅ Provide quick start/reference in README
4. ✅ Link to relevant wiki pages for detailed documentation

### Specific Actions by Repository

| Repository | Archive docs/ | Keep Files | Update README |
|------------|---------------|------------|---------------|
| **tmi** | ✅ Yes (except reference/apis) | `docs/reference/apis/*` | ✅ Yes |
| **tmi-ux** | ✅ Yes | None required | ✅ Yes |
| **tmi-clients** | N/A (no docs/) | None required | ✅ Expand |
| **tmi-tf** | N/A (no docs/) | None required | ✅ Add links |
| **tmi-promtail** | N/A (no docs/) | None required | ✅ Expand |

### Files to Never Delete

**In `tmi/docs/reference/apis/`** (required for builds):
- ✅ `tmi-openapi.json`
- ✅ `tmi-asyncapi.yml`
- ✅ `api-workflows.json`

---

## Testing the Migration

After making changes, verify:

1. ✅ README links work and point to correct wiki pages
2. ✅ Build processes still work (especially in tmi repo)
3. ✅ No broken links in updated READMEs
4. ✅ Key files (OpenAPI specs) are still in place

---

## Questions?

If you have questions about these migration instructions, please open an issue in the tmi.wiki repository or contact the documentation maintainer.

**Wiki Repository**: https://github.com/ericfitz/tmi.wiki
