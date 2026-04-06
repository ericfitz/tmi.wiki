# TMI Documentation Migration Instructions

This page provides instructions for maintainers of each TMI component repository on how to update their repositories now that documentation has been migrated to the [TMI Wiki](https://github.com/ericfitz/tmi.wiki).

## Overview

The TMI documentation has been consolidated into a comprehensive wiki organized by task area and audience. Component repositories should now point to the wiki as the primary source of documentation while removing duplicated content.

**Wiki URL**: https://github.com/ericfitz/tmi/wiki

---

## TMI Server Repository (`tmi`)

**Repository**: https://github.com/ericfitz/tmi

### Current Status

The README.md Documentation section (lines 78-96) has **already been updated** to point to the wiki with audience-organized links (Developers, Operations Teams, Complete Documentation Index).

### Remaining Actions

#### 1. Clean Up Residual Documentation

Most documentation has already been moved to `docs/migrated/`. One file remains outside that directory:

- `docs/developer/testing/cats-issues-for-endava.md` -- Review whether this should be moved to `docs/migrated/` or deleted.

The `docs/migrated/` directory itself can be deleted once all content has been verified as present in the wiki.

#### 2. Keep These Files (Required for Builds)

**DO NOT DELETE OR MOVE** the `api-schema/` directory. It contains API specifications used in builds:
- `api-schema/tmi-openapi.json` -- OpenAPI 3.0 specification (referenced in Makefile)
- `api-schema/tmi-asyncapi.yml` -- AsyncAPI specification
- `api-schema/api-workflows.json` -- API workflow definitions (Arazzo)

These files are at the repository root in `api-schema/`, not in `docs/`.

#### 3. Architecture Documentation

Architecture documentation has already been moved to `docs/migrated/reference/architecture/` and contains:
- `AUTHORIZATION.md`
- `README.md`
- `oauth-flow-diagrams.md`

No image files (PNG/SVG) remain in the repository. The architecture docs in `docs/migrated/` can be removed once confirmed in the wiki.

---

## TMI-UX Repository (`tmi-ux`)

**Repository**: https://github.com/ericfitz/tmi-ux

### Actions Required

#### 1. Update README.md

The Documentation section (lines 34-41) currently points to the local `docs/` directory. Replace it with:

```markdown
## Documentation

Comprehensive documentation is organized by audience:

- **[Getting Started](https://github.com/ericfitz/tmi/wiki/Using-TMI-for-Threat-Modeling)** - Learn how to use TMI
- **[Web App Deployment](https://github.com/ericfitz/tmi/wiki/Deploying-TMI-Web-Application)** - Deploy the Angular application
- **[Development Setup](https://github.com/ericfitz/tmi/wiki/Getting-Started-with-Development)** - Set up your dev environment
- **[Architecture](https://github.com/ericfitz/tmi/wiki/Architecture-and-Design)** - Understand the system design

See **[TMI Wiki](https://github.com/ericfitz/tmi/wiki)** for the complete documentation catalog.
```

#### 2. Review docs/ Contents

The `docs/` directory contains these subdirectories:

- `docs/agent/` -- contains `interesting-x6-events.txt` (review if still needed)
- `docs/mockups/` -- contains `user-preferences-dialog-mockups.pdf` (keep if actively referenced)
- `docs/reference/` -- contains authentication flow images and a dependency analysis (keep reference material)
- `docs/superpowers/` -- contains development plans and specs (keep, these are active development artifacts)

There are **no** `docs/developer/`, `docs/analysis/`, `docs/implementation/`, or `docs/testing/` directories to archive. No `docs/README.md` file exists.

#### 3. Optionally Create docs/README.md

```markdown
# TMI-UX Documentation

Documentation has been migrated to the [TMI Wiki](https://github.com/ericfitz/tmi/wiki).

## Quick Links

- [Web Application Deployment](https://github.com/ericfitz/tmi/wiki/Deploying-TMI-Web-Application)
- [Development Setup](https://github.com/ericfitz/tmi/wiki/Getting-Started-with-Development)
- [Architecture](https://github.com/ericfitz/tmi/wiki/Architecture-and-Design)
- [Contributing](https://github.com/ericfitz/tmi/wiki/Contributing)

## Local Development

See the [Getting Started with Development](https://github.com/ericfitz/tmi/wiki/Getting-Started-with-Development) guide for complete setup instructions.

Quick start:
\`\`\`bash
pnpm install
pnpm start    # Starts Angular dev server on port 4200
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

📚 **[Complete Client Documentation on the TMI Wiki](https://github.com/ericfitz/tmi/wiki/API-Clients)**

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

- [TMI API Clients Guide](https://github.com/ericfitz/tmi/wiki/API-Clients)
- [API Integration Guide](https://github.com/ericfitz/tmi/wiki/API-Integration)
- [REST API Reference](https://github.com/ericfitz/tmi/wiki/REST-API-Reference)
- [OpenAPI Specification](https://github.com/ericfitz/tmi/blob/main/api-schema/tmi-openapi.json)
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
- **[Tools Documentation](https://github.com/ericfitz/tmi/wiki/API-Clients)** - All TMI tools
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
| **tmi** | Already moved to `docs/migrated/` | `api-schema/*` | ✅ Already done |
| **tmi-ux** | No archivable docs exist | `docs/reference/*`, `docs/superpowers/*` | ✅ Needs update |
| **tmi-clients** | N/A (no docs/) | None required | ✅ Expand |
| **tmi-tf** | N/A (no docs/) | None required | ✅ Add links |
| **tmi-promtail** | N/A (no docs/) | None required | ✅ Expand |

### Files to Never Delete

**In `tmi/api-schema/`** (required for builds):
- ✅ `tmi-openapi.json`
- ✅ `tmi-asyncapi.yml`
- ✅ `api-workflows.json`

---

## Testing the Migration

After making changes, verify:

1. ✅ README links work and point to correct wiki pages
2. ✅ Build processes still work (especially `make build-server` and `make generate` in tmi repo)
3. ✅ No broken links in updated READMEs
4. ✅ Key files in `api-schema/` (OpenAPI, AsyncAPI, Arazzo specs) are still in place

---

## Questions?

If you have questions about these migration instructions, please open an issue in the tmi.wiki repository or contact the documentation maintainer.

**Wiki Repository**: https://github.com/ericfitz/tmi.wiki
