# Seed Tool Reference

`tmi-seed` is the unified command-line tool for seeding TMI databases with system data, test data, and configuration settings.

## Installation

```bash
# Standard build (PostgreSQL)
make build-seed

# Oracle Autonomous Database build
make build-seed-oci
```

The binary is written to `bin/tmi-seed`.

## Modes

`tmi-seed` operates in one of three modes, selected with the `--mode` flag.

### System Mode

Seeds built-in groups (e.g., the administrators group) and the webhook deny list. This is the same seed logic that runs automatically during server startup.

```bash
tmi-seed --mode=system --config=config-development.yml
```

Use this when setting up a new database or after a database reset.

### Data Mode

Seeds entities from a declarative JSON seed file. Entities are created via direct database writes or the TMI REST API, depending on the entity kind.

```bash
tmi-seed --mode=data --input=test/seeds/cats-seed-data.json \
         --config=config-development.yml \
         --server=http://localhost:8080 \
         --user=charlie --provider=tmi
```

Data mode requires:
- A running TMI server (for API-created entities)
- The OAuth callback stub running (`make start-oauth-stub`)
- A valid config file for database access

### Config Mode

Migrates configuration file settings to the database. Infrastructure keys stay in the config file; all other settings are written to the `system_settings` table.

```bash
tmi-seed --mode=config --input=config-production.yml \
         --output=config-production-migrated.yml
```

See [[Config-Migration-Guide]] for the full workflow.

## CLI Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--mode` | _(required)_ | Seed mode: `system`, `data`, or `config` |
| `--config` | _(none)_ | Path to TMI configuration file (provides DB connection). For `config` mode, defaults to `--input` if not set. |
| `--input` | _(none)_ | Path to seed data file (`data` mode) or config YAML (`config` mode). Required for `data` and `config` modes. |
| `--output` | _(auto)_ | Path for migrated config YAML (`config` mode only). If omitted, appends `-migrated` to the input filename. |
| `--server` | `http://localhost:8080` | TMI server URL for API calls (`data` mode) |
| `--user` | `charlie` | OAuth user ID for API authentication (`data` mode) |
| `--provider` | `tmi` | OAuth provider name (`data` mode) |
| `--overwrite` | `false` | Overwrite existing DB settings (`config` mode) |
| `--dry-run` | `false` | Show what would happen without writing |
| `--verbose` | `false` | Enable debug logging |

## Seed Data File Format

Seed data files use a JSON envelope format. See `test/seeds/cats-seed-data.json` for a complete example.

### Envelope Structure

```json
{
  "format_version": "1.0",
  "description": "Human-readable description of this seed file",
  "created_at": "2026-04-10T00:00:00Z",
  "output": {
    "reference_file": "path/to/output.json",
    "reference_yaml": "path/to/output.yml"
  },
  "seeds": [
    { "kind": "...", "ref": "...", "data": { ... } }
  ]
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `format_version` | Yes | Schema version (currently `"1.0"`) |
| `description` | No | Human-readable description |
| `created_at` | No | Timestamp of file creation |
| `output` | No | Configures reference file generation after seeding |
| `output.reference_file` | No | Path for JSON reference output |
| `output.reference_yaml` | No | Path for YAML reference output (used by CATS `--refData`) |
| `seeds` | Yes | Ordered array of seed entries |

### Seed Entry Structure

Each entry in the `seeds` array has:

```json
{
  "kind": "threat_model",
  "ref": "my-tm",
  "data": {
    "name": "Example Threat Model",
    "description": "..."
  }
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `kind` | Yes | Entity type (see Entity Kinds below) |
| `ref` | No | Reference name for cross-referencing by later entries |
| `data` | Yes | Entity-specific fields |

## Entity Kinds

| Kind | Strategy | Required Fields | Description |
|------|----------|----------------|-------------|
| `user` | DB | `user_id`, `provider` | Create user record. Optional: `admin` (bool), `api_quota` |
| `setting` | DB | `key`, `type` | Create system setting. Optional: `value`, `description` |
| `threat_model` | API | `name` | Create threat model |
| `threat` | API | `threat_model_ref`, `name` | Create threat under a threat model |
| `diagram` | API | `threat_model_ref`, `name` | Create diagram under a threat model |
| `document` | API | `threat_model_ref`, `name` | Create document under a threat model |
| `asset` | API | `threat_model_ref`, `name` | Create asset under a threat model |
| `note` | API | `threat_model_ref` | Create note under a threat model |
| `repository` | API | `threat_model_ref`, `name` | Create repository under a threat model |
| `metadata` | API | `target_ref`, `key` | Create metadata on any entity |
| `webhook` | API | _(per schema)_ | Create webhook subscription |
| `webhook_test_delivery` | API | `webhook_ref` | Trigger a test delivery on a webhook |
| `addon` | API | _(per schema)_ | Create addon |
| `client_credential` | API | _(per schema)_ | Create client credential |
| `survey` | API | _(per schema)_ | Create intake survey |
| `survey_response` | API | `survey_ref` | Create survey response |

**Strategy** indicates how the entity is created:
- **DB** -- Written directly to the database via GORM
- **API** -- Created through the TMI REST API (requires a running server)

## Reference Resolution

Seed entries are processed top-to-bottom. The `ref` field on an entry assigns a name that later entries can use to reference the created entity's ID.

Reference fields use the naming convention `{kind}_ref`. For example, a `threat` entry uses `threat_model_ref` to reference a previously created threat model:

```json
{
  "kind": "threat_model",
  "ref": "my-tm",
  "data": { "name": "My Threat Model" }
},
{
  "kind": "threat",
  "ref": "my-threat",
  "data": {
    "threat_model_ref": "my-tm",
    "name": "My Threat"
  }
}
```

When the threat entry is processed, `threat_model_ref: "my-tm"` resolves to the UUID of the threat model created by the earlier entry. The `threat_model_ref` key is removed from the payload before the API call, and the resolved UUID is used to construct the correct API URL.

References that have not been defined yet (or are misspelled) cause a fatal error.

## CATS Integration

The seed tool replaces the legacy `cats-seed` Go program. CATS test data is now defined declaratively in `test/seeds/cats-seed-data.json` instead of being hardcoded in Go source.

### Quick Start

```bash
# Seed CATS test data (calls tmi-seed --mode=data internally)
make cats-seed

# Seed + run CATS fuzzing
make cats-fuzz
```

The `make cats-seed` target is backward compatible -- it builds `tmi-seed`, starts the OAuth stub, and runs the seeder with the CATS seed file. After seeding, it generates:

- `test/outputs/cats/cats-test-data.json` -- JSON reference file with created entity IDs
- `test/outputs/cats/cats-test-data.yml` -- YAML reference data for CATS `--refData` parameter

### Customizing CATS Test Data

To add new entity types for fuzzing, edit `test/seeds/cats-seed-data.json` and add entries to the `seeds` array. The reference file generation handles the new entities automatically.

## See Also

- [[Configuration-Management]] -- Three-tier priority system and infrastructure keys
- [[Config-Migration-Guide]] -- Step-by-step guide for config-to-database migration
- [[Testing]] -- CATS fuzzing setup and test data documentation
