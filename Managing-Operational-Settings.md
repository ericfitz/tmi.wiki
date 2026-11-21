# Managing Operational Settings

Operational settings are stored in the `system_settings` database table, seeded from built-in registry defaults on first run, and fully manageable at runtime through the admin API. You do not need to restart the server to change them (with the exception of a small number of static settings — see [Hot vs. Static Settings](#hot-vs-static-settings) below).

This page covers the runtime workflow: reading and writing settings through the admin API, understanding what takes effect immediately, reconfiguring the Timmy AI subsystem and content sources without a restart, migrating YAML config into the database, and rotating encryption keys.

**Out of scope:** Bootstrap settings (database connection, JWT secret, server port, TLS, logging, etc.) are resolved from config files and environment variables at startup and require a restart to change. They are never stored in `system_settings`. See [[Configuration-Model]] for the full bootstrap/operational split, and [[Bootstrapping-Production]] for bootstrap setup.

---

## The Admin Settings API

All endpoints require the **administrator role**. Send a Bearer JWT in the `Authorization` header.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/admin/settings` | List all settings with their effective values and source |
| `GET` | `/admin/settings/{key}` | Get one setting and its effective source |
| `PUT` | `/admin/settings/{key}` | Create or update a setting in the database (hot operational keys only) |
| `DELETE` | `/admin/settings/{key}` | Delete a setting's database row |
| `POST` | `/admin/settings/reencrypt` | Re-encrypt all stored secrets under the current key |

### The `source` field

Every GET response includes a `source` field that tells you where the effective value comes from:

| Source | Meaning |
|---|---|
| `database` | The value is a row in `system_settings` (seeded default, or set via the API or dbtool) |
| `config` | The value came from a config file |
| `environment` | The value came from a `TMI_*` environment variable |

The same precedence applies to every read path, so the response shows the value the server is using:

- A usable **explicit** row (set through `PUT` or a dbtool import) wins over env and config.
- A **seeded default** row loses to explicit config (an env var or a config-file entry).
- With no usable row, the config layer is used.

A row is not usable if it cannot be read (for example, a decrypt failure) or if its value fails the key's semantic validation. In both cases config wins and the server logs a warning naming the key. On a transient database fault, typed reads fall back to config.

### Which keys PUT can change, and `read_only`

`PUT /admin/settings/{key}` is allowed for operational, **hot** keys, even when an env var or config entry sets the key explicitly. The new row is explicit, so it wins on the next read. A config value is therefore a default, not a lock; to go back to it, delete the row.

`PUT` returns **409 Conflict** for:

- static operational keys (change them in config and restart),
- bootstrap keys, including the startup-only `auth.oauth_callback_url` and `features.saml_enabled` (see below),
- provider-subtree keys (`auth.oauth.providers.*`, `auth.saml.providers.*`, `content_oauth.providers.*`),
- keys with no registry definition that config supplies.

The `read_only` field on admin reads is `true` exactly when `PUT` would return 409, whatever the key's source. An env-pinned hot key reads `read_only: false`; a static key reads `read_only: true` even when a seeded row is shown.

`DELETE /admin/settings/{key}` removes the row and returns the key to config or its default. For a bootstrap key it removes a leftover row and returns 204, or returns 404 if there is none.

### Startup-only keys

`auth.oauth_callback_url` and `features.saml_enabled` are not editable at runtime. Set them with `TMI_OAUTH_CALLBACK_URL` and `TMI_SAML_ENABLED` (or in the config file) and restart. Database rows for these keys are ignored. This is being revisited in ericfitz/tmi#1185.

### Secret masking

Settings that are marked as secrets (API keys, client secrets, etc.) are masked in all API responses. The response body will contain a redacted placeholder, not the live value. Secret values are also kept out of error messages and logs, and the admin audit trail redacts them based on the key's Secret classification. Use `POST /admin/settings/reencrypt` to rotate keys, not GET to retrieve them.

### Empty-string values are rejected

A `PUT` request with an empty string value for a string setting is rejected with a 400 error. An empty string would be stored as a NULL CLOB on Oracle, violating the column's NOT NULL constraint. If you need to effectively disable a setting, delete it (`DELETE /admin/settings/{key}`) to fall back to config or the registry default, or set it to a meaningful sentinel value.

### Examples

List all settings:

```bash
curl -s http://localhost:8080/admin/settings \
  -H "Authorization: Bearer $TOKEN" | jq .
```

Read one setting:

```bash
curl -s http://localhost:8080/admin/settings/timmy.enabled \
  -H "Authorization: Bearer $TOKEN" | jq .
```

Update a setting:

```bash
curl -s -X PUT http://localhost:8080/admin/settings/timmy.enabled \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"value": "true"}'
```

Delete a setting (reverts to config or the registry default on next read):

```bash
curl -s -X DELETE http://localhost:8080/admin/settings/timmy.llm_provider \
  -H "Authorization: Bearer $TOKEN"
```

---

## Hot vs. Static Settings

Operational settings have a **mutability** property:

| Mutability | Behavior after `PUT /admin/settings/{key}` |
|---|---|
| **hot** | The new value is picked up at the next use. No restart required. |
| **static** | Not writable through the API (`PUT` returns 409). The server reads the value at boot; change it in config and restart. |

Static settings are read once at startup, so `PUT /admin/settings/{key}` refuses them with 409 rather than storing a value the running server would ignore. Edit the config file or the matching `TMI_*` environment variable and restart.

See [[Configuration-Reference]] for the mutability column of each setting.

---

## Runtime Reconfiguration Without a Restart

Most operational settings are hot. This section covers the subsystems that benefit most from live reconfiguration.

### Timmy AI subsystem

Most of the Timmy AI assistant is DB-backed and hot: whether it is on or off, which model and provider it uses, its API keys, and the embedding model, base URL and dimension can be changed through the admin API with no restart. A few tuning knobs are static (`timmy.llm_max_tokens`, `timmy.query_decomposition_enabled`, `timmy.rerank_top_k`, `timmy.max_memory_mb`, `timmy.inactivity_timeout_seconds`, `timmy.embedding_cleanup_interval_minutes`, `timmy.embedding_idle_days_active`, `timmy.embedding_idle_days_closed`, `timmy.dump_extracted_text_to_note`); `PUT` on those returns 409 and they change through config and a restart.

**Toggling Timmy on or off:**

```bash
# Disable
curl -s -X PUT http://localhost:8080/admin/settings/timmy.enabled \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"value": "false"}'

# Re-enable
curl -s -X PUT http://localhost:8080/admin/settings/timmy.enabled \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"value": "true"}'
```

**Switching model or provider:**

```bash
curl -s -X PUT http://localhost:8080/admin/settings/timmy.llm_provider \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"value": "openai"}'

curl -s -X PUT http://localhost:8080/admin/settings/timmy.llm_model \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"value": "gpt-4o"}'
```

When you change the provider, model, API key, or base URL, Timmy rebuilds its internal client on the next incoming request — no restart, no dropped connections.

**Rotating a Timmy API key:**

```bash
curl -s -X PUT http://localhost:8080/admin/settings/timmy.llm_api_key \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"value": "sk-new-key-value"}'
```

The key is encrypted at rest. After writing, call `POST /admin/settings/reencrypt` if you are also rotating the encryption key (see [Rotating the Encryption Key](#rotating-the-encryption-key)).

**Adjusting tuning knobs** (timeouts, rate limits, history depth, embedding dimension) works the same way for hot keys; each knob is a separate key under `timmy.*`. Hot tuning changes are read live per request; there is no rebuild step.

### Chunk-embed worker and the embedding profile

The monolith stamps the effective embedding profile (model, base URL and dimension, from `timmy.text_embedding_model`, `timmy.text_embedding_base_url` and `timmy.embedding_dimension`) into each job it sends to the `tmi-chunk-embed` worker, and the worker follows it. If a job carries no profile, the worker uses its own environment (`TMI_EMBEDDING_BASE_URL` and the model it was configured with).

The worker only sends requests to a stamped base URL whose host is allowed:

- the host of the worker's own `TMI_EMBEDDING_BASE_URL` is always allowed;
- additional hosts come from the comma-separated `TMI_EMBEDDING_ALLOWED_HOSTS` environment variable on the worker; when that is empty, only the env base URL's host is allowed;
- a job whose stamped host is not allowed fails with the reason `embedding_endpoint_not_allowed`.

The embedding API key never travels in the job. The worker always uses the key from its own Secret (`TMI_EMBEDDING_API_KEY`). The model name is followed without an allowlist check.

A stamped endpoint must also use `https` on port 443, with one exception: an endpoint whose scheme, host and port exactly equal the worker's own `TMI_EMBEDDING_BASE_URL` is accepted as is (this keeps a plain-`http` or non-standard-port development URL working). Any other `http` endpoint, or any other port on an allowlisted host, fails with `embedding_endpoint_not_allowed`. A provider that listens on a port other than 443 must be configured as the worker's `TMI_EMBEDDING_BASE_URL`.

The worker's vectors are not yet ingested by the server; ericfitz/tmi#1186 tracks that. Retrieval today uses the vectors the server computes itself.

### Content sources

The content-source registry and access poller are also DB-backed and runtime-tunable. You can enable or disable individual content sources and toggle the access poller without restarting the server. Use `GET /admin/settings` to identify the relevant `content.*` keys, then `PUT /admin/settings/{key}` to change them.

---

## Migrating Config from YAML to the Database

If you are upgrading from a pre-1.4.0 deployment whose operational settings were in a YAML config file, use `tmi-dbtool` to import those settings into the database. After migration, manage them at runtime via the admin API.

### Build the tool

```bash
make build-dbtool          # PostgreSQL
make build-dbtool-oci      # Oracle ADB
```

### Import a legacy config file (`--import-legacy`)

Use this when your existing YAML file contains operational settings mixed in with bootstrap settings (the pre-1.4.0 layout).

**1. Preview what will happen:**

```bash
tmi-dbtool --import-legacy \
  --input-file config-production.yml \
  --config config-production.yml \
  --dry-run
```

The dry-run output shows which settings would be written to `system_settings` and which are bootstrap-only (and will stay in the file).

**2. Run the import:**

```bash
tmi-dbtool --import-legacy \
  --input-file config-production.yml \
  --config config-production.yml
```

By default the tool:
- Writes a timestamped backup of the source file before modifying it.
- Rewrites the source file in place, leaving only bootstrap settings.
- Writes operational settings to the database; existing DB rows for those keys are **skipped** (not overwritten) to protect any runtime edits you have already made via the API.

**Preserve the original file unchanged** (write a sibling instead):

```bash
tmi-dbtool --import-legacy \
  --input-file config-production.yml \
  --config config-production.yml \
  --no-rewrite
```

This writes `config-production-migrated.yml` alongside the original and leaves `config-production.yml` untouched. The two flags `--no-rewrite` and `--output` are mutually exclusive.

**Skip the automatic backup:**

```bash
tmi-dbtool --import-legacy \
  --input-file config-production.yml \
  --config config-production.yml \
  --no-backup
```

Only use this if you are managing your own backup strategy.

### Import a clean config file (`--import-config`)

Use this to bulk-load settings from any YAML file into the database — for example, to seed a new environment from a reference config or to restore settings from a snapshot.

```bash
# Dry run first
tmi-dbtool --import-config \
  --input-file settings-snapshot.yml \
  --config config-production.yml \
  --dry-run

# Write to DB (skip existing rows by default)
tmi-dbtool --import-config \
  --input-file settings-snapshot.yml \
  --config config-production.yml \
  --output settings-snapshot-migrated.yml
```

**Overwrite behavior:** by default, a key that already exists in `system_settings` is left unchanged. This protects any runtime edits made via the admin API. Pass `--overwrite` to replace existing values with the file values:

```bash
tmi-dbtool --import-config \
  --input-file settings-snapshot.yml \
  --config config-production.yml \
  --overwrite
```

Use `--overwrite` deliberately — it will discard any changes operators have made since the last config file snapshot.

### Encryption during import

If your bootstrap config has a `secrets.*` provider configured, `tmi-dbtool` initializes the encryptor automatically during import. Settings marked as secrets are encrypted at rest when written to `system_settings`. No extra flags are needed; the encryptor picks up its configuration from the file passed to `--config`.

### Common flags

| Flag | Purpose |
|---|---|
| `-c, --import-config` | Import a config file into the database |
| `-l, --import-legacy` | Import a pre-1.4.0 legacy config file |
| `-f, --input-file FILE` | Source YAML file |
| `--config FILE` | Bootstrap config file providing the DB connection (`database.url`) |
| `--output FILE` | Write the post-migration config to this path (with `-c` or `-l`) |
| `--dry-run` | Show what would happen without writing anything |
| `--overwrite` | Replace existing DB rows (with `-c`); default is to skip them |
| `--no-backup` | Skip the timestamped backup of the source file (with `-l`) |
| `--no-rewrite` | Write a sibling `*-migrated.yml` and leave the source unchanged (with `-l`) |
| `-v, --verbose` | Verbose output |

---

## Rotating the Encryption Key

Secret operational settings (API keys, OAuth client secrets, etc.) are encrypted at rest in `system_settings`. When you rotate the encryption key in your secrets provider, re-encrypt the stored values with the new key:

```bash
curl -s -X POST http://localhost:8080/admin/settings/reencrypt \
  -H "Authorization: Bearer $TOKEN"
```

This re-reads every secret setting, decrypts it with the old key, and re-encrypts it under the current key (as configured in the running server's `secrets.*` bootstrap config). The operation is atomic per setting. If it fails partway through, repeat the call — settings that were already re-encrypted under the new key will be skipped or safely overwritten.

Update your secrets provider with the new key **before** calling `reencrypt`, not after.

---

## See Also

- [[Configuration-Model]] — the bootstrap/operational split, hot vs. static, visibility, and the full resolution flow
- [[Configuration-Reference]] — per-key listing with category, mutability, visibility, and description
- [[Bootstrapping-Production]] — bootstrap config files, secret references, and initial server setup
- [[Database-Tool-Reference]] — complete reference for all `tmi-dbtool` commands and flags
