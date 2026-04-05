# Releases

This page tracks TMI releases across the core components: **TMI Server** (tmi) and **TMI Web Application** (tmi-ux).

TMI is actively patched weekly or more often, and patch releases reflect this.  Patch releases are also used for bug fixes.

## Release 1.4.0

**Status:** In development (branch: dev/1.4.0)

Release 1.4.0 has a number of refactors, including breaking changes to the API.  A new set of clients will be published with the release.

Major new features include Timmy (the ability to chat with the threat model) as well as numerous quality updates.  Webhooks and Addons are refactored so that they share completely common code on the server side.  

## Release 1.3.0

**Status:** Released (branch: main)

Release 1.3.0 is a feature release focusing on increased ability to classify threats with CWE and CVSS scoring, and adds more administrative functionality in the UX, terraform templates for deployment, better triage capability, and other improvements.

## Release 1.2.0 (branch: release/1.2.0)

**Status:** Released

Release 1.2.0 is a quality-focused release with stability improvements and bug fixes, with few additional features.

## Release 1.1.0

**Status:** Released

Release 1.1.0 introduced intake survey functionality, enabling teams to gather structured information at the start of the threat modeling process, and support for other databases.  Currently only PostgreSQL and Oracle ADB are fully tested, and support for MySQL and MSSQL is experimental.

**Note:** Build numbers for both TMI Server and TMI-UX were reset to 1.1.0 with this release.

## Release 1.0.0

**Status:** Released

The original release of TMI, establishing the core threat modeling platform with collaborative editing, data flow diagrams, and threat management.

Baby picture:
<img width="1540" height="1035" alt="TMI-GA" src="https://github.com/user-attachments/assets/cab43cc9-feb0-4c01-b9e0-97906acbfe10" />
