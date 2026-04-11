# Configuration Management

TMI settings come from three sources: environment variables, configuration files, and the database. When a setting exists in multiple sources, the priority order is: environment > config file > database.

This page explains the priority system, identifies which settings must remain in the config file, and documents the admin API for runtime settings management.

## Three-Tier Priority System

The `SettingsService` resolves every setting value using a three-tier priority system:

1. **Environment variables** (highest priority) -- Variables with the `TMI_` prefix always win. These serve as the operator's emergency override. Set `TMI_JWT_EXPIRATION_SECONDS=1800` and it takes effect regardless of what the config file or database say.

2. **Config file values** (medium priority) -- YAML configuration files are loaded at startup. They override database values but are overridden by environment variables.

3. **Database values** (lowest priority) -- Settings stored in the `system_settings` table. These can be changed at runtime via the admin API without restarting the server.

### Example

Suppose `auth.jwt.expiration_seconds` is configured in multiple places:

| Source | Value |
|--------|-------|
| Database (`system_settings` table) | 7200 |
| Config file (`config-production.yml`) | 3600 |
| Environment variable (`TMI_JWT_EXPIRATION_SECONDS`) | 1800 |

The effective value is **1800** (from the environment variable). If the environment variable is removed, the effective value becomes **3600** (from the config file). The database value of 7200 would only take effect if neither the environment variable nor the config file set this key.

This design means operators can:
- Store most settings in the database for runtime flexibility
- Pin critical settings in the config file for reproducible deployments
- Override anything via environment variables during incidents or debugging

## Infrastructure Keys

Infrastructure keys are settings that **must** come from the config file or environment variables. They cannot be read from the database because they are consumed before the database connection is established, or because reading them from the database would create a circular dependency.

The seeder's `--mode=config` migration automatically keeps these in the config file and only migrates non-infrastructure settings to the database.

| Category | Key Prefixes | Reason |
|----------|-------------|--------|
| Logging | `logging.*` | Consumed before `runServer()` starts |
| Observability | `observability.*` | Initialized before DB connection |
| Database | `database.*` | Circular: needed to connect to the DB |
| Server bootstrap | `server.port`, `server.interface`, `server.tls_*`, `server.cors.*`, `server.trusted_proxies`, `server.http_to_https_redirect`, `server.read_timeout`, `server.write_timeout`, `server.idle_timeout` | Router setup and listener, before settings service |
| Secrets | `secrets.*` | Needed to create the encryptor that decrypts DB settings |
| Auth bootstrap | `auth.build_mode`, `auth.jwt.secret`, `auth.jwt.signing_method` | Phase 3 init, before settings service |
| Lockout prevention | `administrators` | Always honored to prevent admin lockout after DB corruption/reset |

## Runtime Settings via Admin API

Settings stored in the database can be managed at runtime through the admin API. All endpoints require the administrator role.

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/admin/settings` | List all settings with source information |
| `GET` | `/admin/settings/{key}` | Get an individual setting and its effective source |
| `PUT` | `/admin/settings/{key}` | Create or update a setting in the database |
| `DELETE` | `/admin/settings/{key}` | Delete a setting from the database |
| `POST` | `/admin/settings/reencrypt` | Re-encrypt all settings (for key rotation) |

When a setting is retrieved via the API, the response includes the `source` field indicating whether the effective value comes from the environment, config file, or database.

## See Also

- [[Configuration-Reference]] -- Full list of all configuration keys and their defaults
- [[Config-Migration-Guide]] -- Step-by-step guide for migrating config file settings to the database
- [[Database-Tool-Reference]] -- Reference for the `tmi-dbtool` CLI tool
