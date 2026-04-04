# Welcome to TMI

<img width="512" height="512" alt="TMI-Logo-512x512" src="https://github.com/user-attachments/assets/ebd5386d-1856-485e-a4fe-025a2b842a85" />

**TMI (Threat Modeling Improved)** is an agent-enabled platform to drive security review processes.  If you have a security review process- usually implemented as an application security (appsec) or product security (prodsec) team, then TMI could help you make that process faster, less toilsome, more thorough, and AI-enabled.

Security reviews are organized as threat models.  TMI's internal workflow and structure enables capturing information and using it during the entire life cycle of the software, not just during the security review.  Collaborative diagramming and threat recording tools enshrine discipline around constructing actual models to systemically identify threats.  TMI's integration capabilities make it easy to easily and quickly build tools to perform security analysis or to reduce security engineer toil.

**Try it now (online instance)** at [https://www.tmi.dev](https://www.tmi.dev)

**[Releases](Releases)** - Release history and upcoming versions

## Quick Overview

TMI consists of 3 core sets of functionality:

- **A REST API server**.  Written in Go, the API server implements a REST API that is fully documented in an OpenAPI schema, and integrates with a database to store information persistently.  All functionality of TMI is implemented in the REST API; the TMI-UX front-end web application simply wraps this API.  All business logic and security authorization occur on the server.
- **A front-end web application, TMI-UX.**  Written in TypeScript and using Angular and Material Design, the web application is how users interact with the API in a natural way.
- **Extensions.**  Written in the language of your choice, extensions can receive change notifications from the server and interact with the server via REST API.  Extensions can:
    - perform any kind of analysis (like agentic AI)
    - integrate with your internal systems such as issue tracking, source control, release management, and so forth.

## Additional features

**Intake**: TMI provides a customizable intake model - admins can construct and publish intake surveys to collect information from teams & individuals requesting security review, and publish multiple surveys to support different workflows.  The intake functionality is completely optional and not necessary to performing security reviews; it's provided for teams that want a simple and flexible intake model.

**Collaborative DFD editing**:  Data flow diagrams may be edited by multiple users at the same time, with every user able to see every other user's changes.  This enables whiteboard-like diagram interaction, and security engineers and product team engineers collaborating on a diagram can quickly and easily ensure that the diagram is correct, resulting in accurate, shared understanding of the software being reviewed.

**Integration**: TMI is easy to integrate with automation such as AI agents.  It can notify automation of changes, and automation can interact with existing threat models via a REST API.  Client credential functionality makes it easy to provision automation with access to the API.  Webhooks can also be triggered by user interaction in TMI-UX if additional "Addon" configuration is provided for a webhook.

**Extensibility**: Every object in TMI is extensible via key-value ("tag-shaped") metadata.  This means you don't have to modify any code if your organization captures additional information as part of your workflow, and you don't have to define custom fields in the UI, etc.  Metadata can be added or modified by the user in the UI, or by automation, to add additional information to the threat model or to specific objects.  Metadata can be used to allow the threat model to start earlier in the engineering process ("shifting left"), when not all technology and implementation decisions have been made.  As the project develops, the diagrams and other artifacts in TMI can be updated.  As concrete engineering decisions are made, the objects in the threat model can be associated with real-world objects by adding metadata to the objects in the threat model.


## What is TMI?

TMI is a server-based web application that enables collaborative threat modeling with:

- **Real-time collaborative diagram editing** via WebSockets
- **Role-based access control** (reader, writer, owner)
- **OAuth** and **SAML** authentication
- **Multiple threat model frameworks** (STRIDE, CIA, etc.)
- Extensive **extensibility**
    - **Rich metadata support** allows you to add your own data to any TMI object
    - **Webhooks** allow your helper apps to subscribe to TMI object change notifications and take action
    - **Addons** allow your webhook helper apps to be invoked from the TMI web application
    - **REST API** all TMI functionality is accessible via the REST API
        - OpenAPI specification is used to build the TMI server; you can use it to generate your own clients
        - Pre-generated clients in Go, Python and Javascript

## Component Ecosystem

TMI consists of multiple integrated components:

### Core Components

- **[TMI Server](https://github.com/ericfitz/tmi)** - Go-based backend API server
  - REST API specified in OpenAPI 3.0
  - WebSocket support for real-time collaboration
  - PostgreSQL database with Redis caching
  - OAuth 2.0 & SAML authentication

- **[TMI-UX](https://github.com/ericfitz/tmi-ux)** - Angular/TypeScript web application
  - Modern, responsive user interface
  - Real-time collaborative editing
  - Diagram editor with data flow visualization
  - Markdown notes with Mermaid support

### Additional Components

- **[TMI Clients](https://github.com/ericfitz/tmi-clients)** - API client libraries
  - Multiple language support
  - Simplified API integration

- **[TMI Terraform Analyzer](https://github.com/ericfitz/tmi-tf)** - Infrastructure analysis tool
  - Automated Terraform code analysis
  - AI-powered security insights
  - Integration with threat models

- **[TMI Promtail Logger](https://github.com/ericfitz/tmi-promtail)** - Logging integration
  - Sends TMI logs to Grafana via Loki
  - Centralized log management

## Quick Navigation by Role

### I want to use TMI
**Go to:** [Getting Started](Using-TMI-for-Threat-Modeling)

Learn how to:
- Access TMI at tmi.dev
- Create threat models
- Build data flow diagrams
- Manage threats
- Collaborate with your team

### I want to deploy TMI
**Go to:** [Deployment](Planning-Your-Deployment)

Learn how to:
- Plan your deployment architecture
- Deploy TMI Server
- Deploy TMI Web Application
- Set up authentication
- Configure databases
- Integrate components

### I want to operate TMI
**Go to:** [Operation](Monitoring-and-Health)

Learn how to:
- Monitor system health
- Manage databases
- Ensure security
- Scale your deployment
- Perform maintenance

### I want to develop/extend TMI
**Go to:** [Development](Getting-Started-with-Development)

Learn how to:
- Set up development environment
- Understand architecture
- Integrate with APIs
- Write tests
- Contribute code
- Build extensions

### I need help
**Go to:** [Troubleshooting](Common-Issues)

Find solutions for:
- Authentication problems
- Connection issues
- WebSocket problems
- Database issues
- Performance problems

## Key Features

### Collaborative Threat Modeling
- Real-time editing with multiple users
- WebSocket-based synchronization
- Role-based permissions
- Conflict-free collaborative editing

### Flexible Data Model
- Multiple threat model frameworks (STRIDE, CIA, etc.)
- Extensible metadata on all objects
- Custom properties and tags
- Rich markdown notes with Mermaid diagrams

### Comprehensive API
- RESTful API with OpenAPI 3.0 spec
- WebSocket API with AsyncAPI spec
- OAuth 2.0 authentication
- Multi-language client libraries

### Enterprise-Ready
- PostgreSQL for reliable data storage
- Redis for caching and real-time coordination
- Horizontal scalability
- Container deployment support
- Comprehensive monitoring and logging

## Architecture Overview

```
┌─────────────────┐
│   TMI Web App   │  (Angular/TypeScript)
│    (tmi-ux)     │
└────────┬────────┘
         │ HTTPS/WSS
         ▼
┌─────────────────┐
│   TMI Server    │  (Go)
│     (tmi)       │
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌──────┐  ┌───────┐
│ PgSQL│  │ Redis │
└──────┘  └───────┘
```

## Documentation Structure

This wiki is organized by task area, aligned with different audiences:

1. **[Getting Started](Using-TMI-for-Threat-Modeling)** - For end users learning to use TMI
2. **[Deployment](Planning-Your-Deployment)** - For operators deploying TMI
3. **[Operation](Monitoring-and-Health)** - For SREs/DevOps running TMI
4. **[Troubleshooting](Common-Issues)** - For everyone solving problems
5. **[Development](Getting-Started-with-Development)** - For contributors and integrators
6. **[Integrations](Issue-Tracker-Integration)** - For power users and developers
7. **[Tools](TMI-API-Clients)** - For using TMI utilities
8. **[API Reference](API-Overview)** - For API integration
9. **[Reference](Configuration-Reference)** - For quick lookup

## Getting Started

### For End Users
1. Visit [tmi.dev](https://www.tmi.dev) to use the hosted version
2. Read [Creating Your First Threat Model](Creating-Your-First-Threat-Model)
3. Explore [Working with Data Flow Diagrams](Working-with-Data-Flow-Diagrams)

### For Self-Hosted Deployment
1. Review [Planning Your Deployment](Planning-Your-Deployment)
2. Follow [Deploying TMI Server](Deploying-TMI-Server)
3. Configure [Setting Up Authentication](Setting-Up-Authentication)

### For Developers
1. Set up your [Development Environment](Getting-Started-with-Development)
2. Understand the [Architecture and Design](Architecture-and-Design)
3. Review [API Integration](API-Integration) guide

## Community & Support

- **GitHub Issues**: Report bugs or request features in component repositories
- **Discussions**: Join conversations about TMI development and usage
- **OpenAPI Specification**: [tmi-openapi.json](https://github.com/ericfitz/tmi/blob/main/api-schema/tmi-openapi.json)

## License

TMI is licensed under the Apache License 2.0, allowing for customization and commercial use.

See [license.txt](https://github.com/ericfitz/tmi/blob/main/license.txt) for details.
