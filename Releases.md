# Releases

This page tracks TMI releases across the core components: **TMI Server** (tmi) and **TMI Web Application** (tmi-ux).

## Release 1.3.0 (Planned)

**Status:** In planning

Release 1.3.0 is a feature release focusing on increased ability to classify threats. Details will be published as planning progresses.

## Release 1.2.0 (In Development)

**Status:** In development (`release/1.2.0` branch)

Release 1.2.0 is a quality-focused release with stability improvements and bug fixes, with few additional features.

| Component | Branch | Notes |
|-----------|--------|-------|
| TMI Server | `main` | Released, current version 1.2.4 |
| TMI-UX | `release/1.2.0` | Releasing February 2026 |

## Release 1.1.0

**Status:** Released (current main branch)

Release 1.1.0 introduced intake survey functionality, enabling teams to gather structured information at the start of the threat modeling process.

**Note:** Build numbers for both TMI Server and TMI-UX were reset to 1.1.0 with this release.

### Highlights

- Intake survey functionality for threat models

## Release 1.0.0

**Status:** Released

The original release of TMI, establishing the core threat modeling platform with collaborative editing, data flow diagrams, and threat management.

### Highlights

- Collaborative real-time editing via WebSockets
- Data flow diagram editor
- Threat management with STRIDE and CIA frameworks
- Role-based access control
- OAuth and SAML authentication
- REST API with OpenAPI 3.0 specification
- PostgreSQL storage with Redis caching
