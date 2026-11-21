# Configuration Model

TMI configuration is divided into two distinct categories: **bootstrap** and **operational**. Understanding this split is the single most important concept for operating or developing against TMI. Bootstrap settings must be present before the server can start; operational settings live in the database and can be changed while the server is running.

This page explains the model. For task-specific guides, see [[Configuring-Local-Development]], [[Bootstrapping-Production]], [[Managing-Operational-Settings]], and [[Configuration-Reference]].

---

## The Two Categories

| Property | Bootstrap | Operational |
|---|---|---|
| **Where stored** | Config file and/or environment variables | `system_settings` database table |
| **When read** | Once, at startup | At use time (hot) or once at startup (static) |
| **How to change** | Edit file or env var, then restart | `PUT /admin/settings/{key}` (hot settings only; no restart needed) |
| **Who seeds initial values** | Built-in defaults, overridden by file/env | Built-in registry defaults written to DB on first run |
| **Secrets handling** | Inline literals or secret references (vault/env/file) | Encrypted at rest in the DB; masked in admin responses; rotated via `/admin/settings/reencrypt` |
| **Example keys** | `database.url`, `auth.jwt.secret`, `server.port` | OAuth providers, SAML providers, Timmy settings, feature flags |

The split is not arbitrary — it reflects a chicken-and-egg reality. You cannot store the database connection string inside the database. Any setting that the server needs in order to *reach* its data stores must be a bootstrap setting.

---

## How Values Are Resolved

### Bootstrap settings

```text
Built-in default  →  config-*.yml file  →  TMI_* environment variable
                                                         ↑
                                               (highest precedence)
```

Resolution happens exactly once, at startup. Environment variables always win. If a required setting has no effective value after resolution, `Config.ValidateRequired()` aborts the boot with a clear error naming the missing key.

### Operational settings

```text
First run (system_settings table is empty):
  Built-in registry defaults  ->  written to system_settings table (marked "seeded")

At read time, per key:
  usable explicit row (set via PUT /admin/settings or a dbtool import)
        wins over env, config file and defaults
  else, explicit config (TMI_* env var or config-*.yml entry)
        wins over a seeded default row
  else, seeded default row, or the config layer's default when there is no row
```

Every operational row carries an origin: **seeded** (written from the registry defaults on first run) or **explicit** (set deliberately through `PUT /admin/settings/{key}` or a `dbtool` import). The precedence table is the same on every read path, including the admin settings reads, so the admin API shows the value the server is actually using:

| Config layer | Database row | Winner |
|---|---|---|
| any | usable, explicit | **database** |
| explicit (env var or file entry) | usable, seeded default | **config** |
| default only | usable, seeded default | database |
| any | none, unreadable or invalid | **config** (explicit or default) |

A row is **not usable** when it cannot be read (for example, a decrypt failure after a key change), when its value is empty (an empty value is treated as absent), or when its value fails the key's semantic validation. An unusable row is skipped, so the config layer is used and the server logs a warning naming the key only, never the value. An invalid `TMI_*` or YAML value still stops startup. If the database has a transient fault when a typed read runs, the read falls back to the config layer for that call instead of failing.

In the common case an operational key has no env var and no config-file entry, so the seeded row is what the server uses until an administrator edits it. Once an administrator sets a value through the admin API, that explicit row wins even when an env var or config entry exists for the same key.

Think of it as two independent rules working together: the **category** decides *where* a value is allowed to live (bootstrap keys are file/env only; the settings service refuses to serve them from the database, and operational keys live in `system_settings`), and the **precedence** decides *which* value wins when more than one source supplies a value for the same key.

> **Config values are defaults, not locks.** For an operational, hot key, an env var or config entry sets the value the server uses until an administrator overrides it. It does not block `PUT /admin/settings/{key}`: the new row is explicit and wins on the next read. To return to the config value, delete the row (`DELETE /admin/settings/{key}`). If you need a value that the API cannot change, make it a bootstrap or static setting rather than relying on an env var.

**When the API refuses a write.** `PUT /admin/settings/{key}` returns **409 Conflict** for static keys, bootstrap keys, provider-subtree keys (`auth.oauth.providers.*`, `auth.saml.providers.*`, `content_oauth.providers.*`) and keys the registry does not define but config supplies. Only operational, hot keys are writable. The admin reads report `read_only: true` for exactly these keys, so a UI can disable editing on that flag.

### Startup-only operational-looking keys

`auth.oauth_callback_url` and `features.saml_enabled` are read from config at startup and cannot be changed through the API. Set them with `TMI_OAUTH_CALLBACK_URL` and `TMI_SAML_ENABLED` (or the `auth.oauth.callback_url` and `auth.saml.enabled` YAML paths) and restart. They are classified as bootstrap, so `PUT` returns 409, and any database row left over for either key is inert; `DELETE /admin/settings/{key}` removes it. This is being revisited in ericfitz/tmi#1185.

---

## Secret References

A bootstrap setting that holds a secret does not have to store the secret inline. TMI supports three reference schemes that are resolved at startup:

| Scheme | Format | What happens |
|---|---|---|
| Vault | `vault://PATH` | Secret is fetched from the configured secrets provider (`secrets.provider`) |
| Environment variable | `env://NAME` | The value of environment variable `NAME` is used |
| File | `file://PATH` | The whitespace-trimmed contents of the file at `PATH` are used |
| Inline | *(no prefix)* | The value is used as-is |

Any value that does not begin with a recognized scheme prefix is treated as an inline literal.

Example bootstrap config file showing all four forms:

```yaml
auth:
  jwt:
    secret: vault://secret/tmi/jwt-secret        # fetched from Vault at startup
    signing_method: HS256                          # inline literal

database:
  url: env://DATABASE_URL                         # read from environment variable
  redis:
    password: file:///run/secrets/redis-password  # read from a mounted secret file

secrets:
  provider: vault
```

The `secrets.provider` key selects which backend handles `vault://` references. Supported providers: `env` and `aws`. `vault` is recognized but not yet implemented, so the server fails at startup if it is selected.

---

## Secrets Are Not All Bootstrap

"Secret" and "Bootstrap" are orthogonal properties. Confusing them leads to misconfiguration.

- A **bootstrap secret** is a secret that must be known before the server can start (e.g., the DB password). It is resolved from env/file/vault at startup and never stored in the database.
- An **operational secret** is a secret that is stored *encrypted* in the `system_settings` table, managed through the admin API, and rotated via `/admin/settings/reencrypt`. It never appears in a config file or environment variable.

### Bootstrap secrets (examples)

| Key | Why it must be bootstrap |
|---|---|
| `database.url` | Needed to open the database connection |
| `auth.jwt.secret` | Needed to verify JWTs before any request can be authenticated |
| `database.redis.password` | Needed to connect to Redis |

### Operational secrets (examples)

| Key | Where it lives |
|---|---|
| OAuth provider `client_secret` | Encrypted in `system_settings` |
| `timmy.llm_api_key` | Encrypted in `system_settings` |
| `timmy.text_embedding_api_key` | Encrypted in `system_settings` |
| `timmy.code_embedding_api_key` | Encrypted in `system_settings` |
| `timmy.rerank_api_key` | Encrypted in `system_settings` |

### Timmy as a worked example

Timmy (the AI assistant) is **entirely operational**. No Timmy key is a bootstrap or required setting. Every `timmy.*` key, including the model selection, the provider, all API keys, and all tuning knobs, lives in `system_settings`, and each also accepts a YAML or `TMI_TIMMY_*` environment value. That value acts as the default; an administrator-set row wins over it (see the precedence table above).

Mutability differs by key. Hot `timmy.*` keys, including `timmy.enabled`, the provider and model keys, the API keys, and the embedding profile (`timmy.text_embedding_model`, `timmy.text_embedding_base_url`, `timmy.embedding_dimension`), can be edited at runtime. The static ones cannot: `timmy.llm_max_tokens`, `timmy.query_decomposition_enabled`, `timmy.rerank_top_k`, `timmy.max_memory_mb`, `timmy.inactivity_timeout_seconds`, `timmy.embedding_cleanup_interval_minutes`, `timmy.embedding_idle_days_active`, `timmy.embedding_idle_days_closed` and `timmy.dump_extracted_text_to_note`. `PUT` on a static key returns 409; change it in config and restart.

Two Timmy values are validated. In a production build (`auth.build_mode == "production"`) the server refuses to start if `timmy.dump_extracted_text_to_note` is true. In any build mode it refuses to start if `timmy.llm_provider` is set to anything other than a recognized provider (`openai` or `anthropic`). The check covers the env/YAML configuration, and writing an invalid value for either key through the settings API returns `400 invalid_input`. A stored row that fails validation is treated as unusable (the config layer is used) rather than stopping the server.

This means:

- You can enable or disable Timmy at runtime through the admin API without restarting the server.
- You can rotate Timmy API keys through `/admin/settings/reencrypt` without touching config files.
- A fresh development instance with no Timmy-related environment variables picks up Timmy's configuration from the database defaults seeded on first run.

The broader principle: do not assume that because a setting holds a sensitive value, it must be a bootstrap setting. Check [[Configuration-Reference]] for each key's actual category.

---

## Hot vs. Static Settings

Operational settings have a **mutability** property that tells you what happens when you change a value via the admin API.

| Mutability | Behavior |
|---|---|
| **hot** | The new value is read at the next use. No restart required. |
| **static** | The value was read once at boot. A restart is required for the change to take effect. |

Static operational settings are read once at boot and cannot be changed through the admin API: `PUT /admin/settings/{key}` returns **409 Conflict**. Change the value in config (or the matching `TMI_*` environment variable) and restart. Only hot settings are writable at runtime. The [[Configuration-Reference]] page lists the mutability of each setting.

---

## Visibility

Each setting has a **visibility** that controls where and to whom the value is exposed:

| Visibility | Where it appears |
|---|---|
| `internal` | Server-side only. Never included in any API response. |
| `admin-only` | Visible to administrators via the `/admin` config endpoints. |
| `public` | Exposed on the unauthenticated discovery/config endpoint. Examples: operator name, OAuth provider display data, `server.base_url`. |

A setting cannot be both `public` and a secret. This constraint is enforced at build time by a validation suite — if a registry entry is marked both public and secret, the server will refuse to start. This prevents accidental secret exposure through the discovery endpoint.

---

## The Configuration Files

### Bootstrap-only files

Three files hold bootstrap configuration. Each targets a deployment environment:

| File | Environment |
|---|---|
| `config-development.yml` | Local development |
| `config-test.yml` | Automated test runs |
| `config-production.yml` | Production deployment |

These files contain **only bootstrap keys**. Operational settings do not belong here and will be ignored if placed here.

All three working files are **gitignored** because they contain real secrets (database passwords, JWT signing secrets, etc.). Never commit them.

### Generated example

`config-example.yml` is generated from the classification registry by `make generate-config-example`. It contains all bootstrap keys with `vault://` placeholders for secrets. Use it as a template when setting up a new environment:

```bash
cp config-example.yml config-development.yml
# Then replace the vault:// placeholders with real values or other reference schemes
```

### Database backend selection

The database backend is selected automatically from the URL scheme of `database.url`:

| URL scheme | Backend |
|---|---|
| `postgres://` | PostgreSQL |
| `oracle://` | Oracle Autonomous Database |
| `sqlite://` | SQLite |
| `mysql://` | MySQL |
| `sqlserver://` | SQL Server |

`oracle://` requires the Oracle server image (`Dockerfile.server-oracle`); the default image is built without Oracle support.

See [[Database-Setup]] for backend-specific setup instructions.

---

## Required Settings

Some bootstrap settings are marked `Required` in the registry. If any required setting has an empty effective value after the bootstrap cascade resolves, `Config.ValidateRequired()` aborts startup with a clear error that names the missing key.

Required settings include `database.url`, `auth.jwt.secret`, and `server.port`. You will not get a silently mis-configured server — a missing required value is a hard startup failure.

---

## Flow Diagram

```text
BOOTSTRAP settings
──────────────────
At rest:     config-*.yml  +  TMI_* env vars
             (working files are gitignored; secrets may be vault/env/file references)

At startup:  built-in default
                 ↓  overridden by
             config-*.yml value
                 ↓  overridden by
             TMI_* environment variable   ← wins
                 ↓
             secret reference resolved (vault:// / env:// / file://)
                 ↓
             ValidateRequired() — abort if any required key is empty
                 ↓
             value held in memory for server lifetime

OPERATIONAL settings
────────────────────
At rest:     system_settings table (secrets encrypted at rest)

First run:   built-in registry defaults  →  written to system_settings

At read:     usable explicit row            ← wins over env and config
                 ↓  else
             explicit config (env/file)     ← wins over a seeded default row
                 ↓  else
             seeded row, or config default  ← runtime-editable
             (unreadable or invalid rows are skipped: config is used)

             hot setting     →  writable via PUT /admin/settings/{key}
             static setting  →  read at boot; PUT returns 409, change config and restart
             (DELETE removes the row and returns the key to config/default;
              rotate secrets via /admin/settings/reencrypt)
```

---

## See Also

- [[Configuring-Local-Development]] — set up `config-development.yml` and the development environment
- [[Bootstrapping-Production]] — production bootstrap config, secrets providers, TLS
- [[Managing-Operational-Settings]] — admin API for runtime config, secret rotation
- [[Configuration-Reference]] — full key listing with category, mutability, visibility, and description
