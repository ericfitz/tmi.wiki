# Database Operations

This guide covers PostgreSQL and Redis operations for TMI, including backup and restore procedures, schema migrations, performance tuning, and routine maintenance.

## Overview

TMI uses two database systems:

- **PostgreSQL** -- Primary data storage for threat models, diagrams, users, and all persistent data
- **Redis** -- Session storage, caching, and real-time WebSocket coordination

The sections that follow provide practical procedures for database operations teams. For initial database deployment, see [[Database-Setup]]. For schema documentation, see [[Database-Schema-Reference]].

## PostgreSQL Operations

### Quick Reference Commands

```bash
# Connection test
psql -h postgres-host -U tmi_user -d tmi -c "SELECT 1"

# Database backup
pg_dump -h postgres-host -U tmi_user -d tmi -Fc -f tmi_backup_$(date +%Y%m%d).dump

# Database restore
pg_restore -h postgres-host -U tmi_user -d tmi tmi_backup_20251112.dump

# Check database status
psql -h postgres-host -U tmi_user -d tmi -c "\dt"

# View table sizes
psql -h postgres-host -U tmi_user -d tmi -c "
  SELECT
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
  FROM pg_tables
  WHERE schemaname = 'public'
  ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC"
```

### Setup and Configuration

For complete installation and initial setup instructions, see [[Database-Setup]].

#### Installation

**Ubuntu/Debian**:

```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

**CentOS/RHEL**:

```bash
sudo yum install postgresql-server postgresql-contrib
sudo postgresql-setup initdb
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

**Docker**:

```bash
docker run -d \
  --name tmi-postgres \
  -e POSTGRES_USER=tmi_user \
  -e POSTGRES_PASSWORD=secure_password \
  -e POSTGRES_DB=tmi \
  -v postgres_data:/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:15
```

#### Database Creation

```sql
-- Connect as superuser
sudo -u postgres psql

-- Create user and database
CREATE USER tmi_user WITH PASSWORD 'secure_password';
CREATE DATABASE tmi OWNER tmi_user;
GRANT ALL PRIVILEGES ON DATABASE tmi TO tmi_user;

-- Connect to tmi database
\c tmi

-- Grant schema privileges
GRANT USAGE ON SCHEMA public TO tmi_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO tmi_user;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO tmi_user;

-- Exit PostgreSQL
\q
```

#### Connection Configuration

TMI uses a single `DATABASE_URL` connection string following the 12-factor app pattern. The database type is automatically detected from the URL scheme.

```bash
# Primary environment variable (required)
TMI_DATABASE_URL=postgres://tmi_user:secure_password@postgres-host:5432/tmi?sslmode=require
```

You can also set the URL in the YAML configuration file:

```yaml
database:
  url: "postgres://tmi_user:secure_password@postgres-host:5432/tmi?sslmode=require"
```

All individual connection parameters (host, port, user, password, database, sslmode) are encoded in the URL. There are no separate environment variables for each parameter. For the full list of configuration options, see [[Configuration-Reference]].

### Schema Management

#### Database Migrations

TMI uses GORM AutoMigrate for schema management. The schema is defined in `api/models/models.go`.

> **Important**: TMI no longer uses SQL migration files. The single source of truth for the database schema is the GORM model definitions.

**Running migrations**:

```bash
# Using Make target (recommended)
make migrate-database

# Or run directly with config file
go run cmd/migrate/main.go --config=config-development.yml

# Validate schema only (no migrations)
go run cmd/migrate/main.go --config=config-development.yml --validate

# Skip data seeding
go run cmd/migrate/main.go --config=config-development.yml --seed=false
```

**Automated migrations** (via TMI server):

TMI server can run migrations automatically on startup. This is the recommended approach for production.

> **Note**: GORM AutoMigrate is additive -- it creates missing tables and columns but does not drop existing ones.

##### Oracle schema evolution (additive only)

On Oracle ADB, AutoMigrate is **strictly additive and idempotent**: it creates
missing tables, columns, indexes, and constraints, but it **never alters an
existing column** (issue #474). This is deliberate -- gorm-oracle's in-place
`ALTER ... MODIFY` reconciliation is non-idempotent (it trips ORA-01442 /
ORA-01430 on cosmetic type/size differences), and TMI uses a single
fresh-schema baseline (#412) with no version-to-version type-change path.

Consequence for operators: **a change to an existing column's type, size, or
nullability on a populated Oracle table will NOT be applied or detected by
AutoMigrate.** Such a change must be a deliberate drop-and-recreate (or a
hand-written `ALTER`). Adding a new column/table/index is handled
automatically. (Adding a new `NOT NULL` column requires a default so Oracle can
backfill existing rows; models already follow this.)

PostgreSQL is unaffected -- it retains GORM's full smart-migration behavior.

##### Changing a column DEFAULT on Oracle

A `default:` struct tag change is a special case of the additive-only
limitation above, and it is easy to miss because it looks like a metadata-only
change rather than a type/size/nullability change.

TMI's `additiveOracleMigrator` (`auth/db/gorm_oracle.go`) makes GORM's
`MigrateColumn` a no-op on Oracle. AutoMigrate calls `MigrateColumn` for every
column that already exists, and on Oracle that call does nothing -- so editing
a model's `default:` tag and redeploying **never alters an existing ADB
column's DEFAULT clause**. PostgreSQL self-heals this on every AutoMigrate
run; Oracle silently keeps whatever DEFAULT the column was created with.

**Every future `default:` tag change therefore needs a hand-written companion
step**: an explicit `ALTER TABLE ... MODIFY (<column> DEFAULT <value>)`
against the Oracle database, run once per environment. AutoMigrate will not do
this for you, and it will not warn you that it didn't.

There is also a trap for the unwary: the schema-fingerprint mechanism
(`internal/dbschema`, #480) computes its fingerprint from the current Go model
tags, not from the live database. Once a boot records the fingerprint for the
model as it exists today, `SchemaFingerprintCurrent` reports "current" -- even
if the ADB column's actual DEFAULT was never updated to match. A clean
fingerprint check is not evidence the manual `ALTER` step happened; it only
means nobody has changed the model tags since the last recorded boot.

**Worked example**: issue #682 found that #649's default-tag fixes
(`UserAPIQuota.MaxRequestsPerMinute` 100 -> 1000,
`AddonInvocationQuota.MaxActiveInvocations` 1 -> 3) never reached the
already-provisioned dev ADB columns. `scripts/oracle-quota-default-fix`
(`make oracle-fix-quota-defaults`) is the hand-written companion step for that
case: it prints the current `DATA_DEFAULT` from `USER_TAB_COLUMNS`, runs the
two `ALTER TABLE ... MODIFY DEFAULT` statements, prints the after state, and
reports (read-only) how many existing rows still carry the stale literal
default value. Use it as the template for the next `default:` tag change on
Oracle.

#### Schema Validation

You can validate that the database schema matches the expected structure:

```bash
# Using Make target (recommended)
make check-database

# Or run migrate with --validate flag
cd cmd/migrate && go run main.go --config ../../config-development.yml --validate
```

The output includes:

- Connection status
- Table existence verification
- Row counts per table

The validation system uses `internal/dbschema/schema.go` for the expected schema definition and `internal/dbschema/validator.go` for the validation logic.

#### Schema Information Queries

```sql
-- List all tables
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY table_name;

-- Show table structure
\d+ table_name

-- List all indexes
SELECT
  schemaname,
  tablename,
  indexname,
  indexdef
FROM pg_indexes
WHERE schemaname = 'public'
ORDER BY tablename, indexname;

-- Show foreign key constraints
SELECT
  tc.table_name,
  kcu.column_name,
  ccu.table_name AS foreign_table_name,
  ccu.column_name AS foreign_column_name
FROM information_schema.table_constraints AS tc
JOIN information_schema.key_column_usage AS kcu
  ON tc.constraint_name = kcu.constraint_name
JOIN information_schema.constraint_column_usage AS ccu
  ON ccu.constraint_name = tc.constraint_name
WHERE tc.constraint_type = 'FOREIGN KEY';

-- Show CHECK constraints
SELECT
  tc.table_name,
  tc.constraint_name,
  cc.check_clause
FROM information_schema.table_constraints tc
JOIN information_schema.check_constraints cc
  ON tc.constraint_name = cc.constraint_name
WHERE tc.constraint_type = 'CHECK'
ORDER BY tc.table_name;
```

### Backup and Recovery

#### Backup Strategies

**1. Logical backups (pg_dump)**:

```bash
# Full database backup (custom format - recommended)
pg_dump -h postgres-host -U tmi_user -d tmi -Fc \
  -f tmi_backup_$(date +%Y%m%d_%H%M%S).dump

# SQL format backup
pg_dump -h postgres-host -U tmi_user -d tmi \
  -f tmi_backup_$(date +%Y%m%d_%H%M%S).sql

# Compressed SQL backup
pg_dump -h postgres-host -U tmi_user -d tmi | \
  gzip > tmi_backup_$(date +%Y%m%d_%H%M%S).sql.gz

# Schema-only backup
pg_dump -h postgres-host -U tmi_user -d tmi --schema-only \
  -f tmi_schema.sql

# Data-only backup
pg_dump -h postgres-host -U tmi_user -d tmi --data-only \
  -f tmi_data.sql
```

**2. Physical backups (pg_basebackup)**:

```bash
# Full cluster backup
pg_basebackup -h postgres-host -U postgres \
  -D /backup/location -Ft -z -P

# Incremental backups require WAL archiving
```

**3. Continuous archiving (WAL)**:

Add the following to `postgresql.conf`:

```
archive_mode = on
archive_command = 'cp %p /archive/location/%f'
wal_level = replica
```

#### Automated Backup Script

Create `/usr/local/bin/backup-tmi.sh`:

```bash
#!/bin/bash
# TMI Database Backup Script

BACKUP_DIR="/var/backups/postgresql/tmi"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
DB_NAME="tmi"
DB_USER="tmi_user"
DB_HOST="postgres-host"
RETENTION_DAYS=7

# Create backup directory
mkdir -p $BACKUP_DIR

# Perform backup
pg_dump -h $DB_HOST -U $DB_USER -d $DB_NAME -Fc \
  -f "$BACKUP_DIR/tmi_$TIMESTAMP.dump"

# Check backup success
if [ $? -eq 0 ]; then
  echo "$(date): Backup completed successfully: tmi_$TIMESTAMP.dump" \
    >> /var/log/tmi/backup.log
else
  echo "$(date): Backup FAILED" >> /var/log/tmi/backup.log
  exit 1
fi

# Remove old backups
find $BACKUP_DIR -name "tmi_*.dump" -mtime +$RETENTION_DAYS -delete

# Optional: Upload to cloud storage
# aws s3 cp "$BACKUP_DIR/tmi_$TIMESTAMP.dump" s3://my-backups/tmi/
```

**Schedule with cron**:

```bash
# Edit crontab
crontab -e

# Add daily backup at 2 AM
0 2 * * * /usr/local/bin/backup-tmi.sh

# Or use a systemd timer (see [[Maintenance-Tasks]])
```

#### Restore Procedures

**From custom-format backup**:

```bash
# Create new database (if needed)
createdb -h postgres-host -U postgres tmi_restore

# Restore from backup
pg_restore -h postgres-host -U tmi_user -d tmi_restore \
  tmi_backup_20251112.dump

# Or restore to existing database (with clean)
pg_restore -h postgres-host -U tmi_user -d tmi --clean \
  tmi_backup_20251112.dump
```

**From SQL backup**:

```bash
# Restore from SQL file
psql -h postgres-host -U tmi_user -d tmi < tmi_backup_20251112.sql

# Restore from compressed backup
gunzip -c tmi_backup_20251112.sql.gz | \
  psql -h postgres-host -U tmi_user -d tmi
```

**Point-in-time recovery** (requires WAL archiving):

```bash
# 1. Restore base backup
pg_basebackup -h postgres-host -U postgres -D /restore/location

# 2. Create recovery.conf
cat > /restore/location/recovery.conf <<EOF
restore_command = 'cp /archive/location/%f %p'
recovery_target_time = '2025-11-12 10:30:00'
EOF

# 3. Start PostgreSQL from restore location
```

### Performance Optimization

#### Connection Pooling

You can configure the connection pool in TMI:

```yaml
database:
  connection_pool:
    max_open_conns: 10 # Maximum open connections (default: 10)
    max_idle_conns: 2 # Idle connections to keep (default: 2)
    conn_max_lifetime: 240 # Maximum connection lifetime in seconds (default: 240 = 4 minutes)
    conn_max_idle_time: 30 # Maximum idle time in seconds before connection is closed (default: 30)
```

Or set these values via environment variables:

```bash
TMI_DB_MAX_OPEN_CONNS=10
TMI_DB_MAX_IDLE_CONNS=2
TMI_DB_CONN_MAX_LIFETIME=240
TMI_DB_CONN_MAX_IDLE_TIME=30
```

TMI also runs a background health monitor that periodically pings the database and refreshes the connection pool if stale connections are detected.

#### Query Performance Analysis

```sql
-- Enable pg_stat_statements extension
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- Find slow queries
SELECT
  query,
  mean_time,
  calls,
  total_time,
  min_time,
  max_time
FROM pg_stat_statements
WHERE mean_time > 100  -- Queries slower than 100ms
ORDER BY mean_time DESC
LIMIT 20;

-- Reset statistics
SELECT pg_stat_statements_reset();
```

#### Index Optimization

```sql
-- Check index usage
SELECT
  schemaname,
  tablename,
  indexname,
  idx_scan AS scans,
  idx_tup_read AS tuples_read,
  idx_tup_fetch AS tuples_fetched
FROM pg_stat_user_indexes
WHERE schemaname = 'public'
ORDER BY idx_scan ASC;

-- Find unused indexes (0 scans)
SELECT
  schemaname,
  tablename,
  indexname,
  indexdef
FROM pg_stat_user_indexes
JOIN pg_indexes USING (schemaname, tablename, indexname)
WHERE schemaname = 'public'
  AND idx_scan = 0
  AND indexname NOT LIKE '%_pkey';

-- Find missing indexes (high sequential scans)
SELECT
  schemaname,
  tablename,
  seq_scan,
  seq_tup_read,
  idx_scan,
  seq_tup_read / seq_scan AS avg_seq_tup_per_scan
FROM pg_stat_user_tables
WHERE seq_scan > 0
  AND schemaname = 'public'
ORDER BY seq_tup_read DESC
LIMIT 20;
```

#### Vacuum and Analyze

```sql
-- Run vacuum and analyze on all tables
VACUUM ANALYZE;

-- Run on a specific table
VACUUM ANALYZE threat_models;

-- Check autovacuum status
SELECT
  schemaname,
  tablename,
  last_vacuum,
  last_autovacuum,
  last_analyze,
  last_autoanalyze,
  n_dead_tup
FROM pg_stat_user_tables
WHERE schemaname = 'public'
ORDER BY n_dead_tup DESC;

-- Full vacuum (requires an exclusive table lock -- use with caution)
VACUUM FULL threat_models;
```

### Monitoring

#### Active Connections

```sql
-- Current connection count
SELECT count(*) FROM pg_stat_activity;

-- Connections by state
SELECT state, count(*)
FROM pg_stat_activity
GROUP BY state;

-- Active queries
SELECT
  pid,
  usename,
  application_name,
  client_addr,
  state,
  query,
  now() - query_start AS duration
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY duration DESC;

-- Long-running transactions
SELECT
  pid,
  now() - xact_start AS duration,
  state,
  query
FROM pg_stat_activity
WHERE xact_start < now() - interval '1 minute'
ORDER BY duration DESC;
```

#### Database Size Monitoring

```sql
-- Database size
SELECT
  pg_database.datname,
  pg_size_pretty(pg_database_size(pg_database.datname)) AS size
FROM pg_database
ORDER BY pg_database_size(pg_database.datname) DESC;

-- Table sizes with indexes
SELECT
  schemaname,
  tablename,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS total_size,
  pg_size_pretty(pg_relation_size(schemaname||'.'||tablename)) AS table_size,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename) -
    pg_relation_size(schemaname||'.'||tablename)) AS indexes_size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
```

### Troubleshooting

#### Connection Issues

**Problem**: Cannot connect to PostgreSQL

```bash
# Check if PostgreSQL is running
systemctl status postgresql

# Check listening port
sudo netstat -nlp | grep 5432

# Test local connection
psql -U postgres -d postgres

# Test remote connection
psql -h postgres-host -U tmi_user -d tmi

# Check pg_hba.conf for connection rules
sudo cat /etc/postgresql/*/main/pg_hba.conf
```

#### Permission Issues

**Problem**: Permission denied errors

```sql
-- Grant necessary privileges
GRANT CONNECT ON DATABASE tmi TO tmi_user;
GRANT USAGE ON SCHEMA public TO tmi_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO tmi_user;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO tmi_user;

-- Grant future table privileges
ALTER DEFAULT PRIVILEGES IN SCHEMA public
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO tmi_user;
```

#### Performance Issues

**Problem**: Slow queries

```sql
-- Enable query logging
ALTER DATABASE tmi SET log_min_duration_statement = 1000; -- Log queries > 1s

-- Check slow queries
SELECT * FROM pg_stat_statements
WHERE mean_time > 1000
ORDER BY mean_time DESC;

-- Analyze query plan
EXPLAIN ANALYZE
SELECT * FROM threats WHERE threat_model_id = 'uuid-here';
```

## Redis Operations

### Quick Reference Commands

```bash
# Connection test
redis-cli -h redis-host -p 6379 -a password ping

# Memory usage
redis-cli -h redis-host -a password info memory

# Key count
redis-cli -h redis-host -a password DBSIZE

# Clear entire cache (use with caution)
redis-cli -h redis-host -a password FLUSHDB

# Monitor commands in real-time
redis-cli -h redis-host -a password monitor

# Check slow commands
redis-cli -h redis-host -a password slowlog get 10
```

### Setup and Configuration

#### Installation

**Ubuntu/Debian**:

```bash
sudo apt update
sudo apt install redis-server
sudo systemctl start redis-server
sudo systemctl enable redis-server
```

**CentOS/RHEL**:

```bash
sudo yum install epel-release
sudo yum install redis
sudo systemctl start redis
sudo systemctl enable redis
```

**Docker**:

```bash
docker run -d \
  --name tmi-redis \
  -p 6379:6379 \
  -v redis_data:/data \
  redis:7 redis-server --appendonly yes
```

#### Configuration

Edit `/etc/redis/redis.conf` to set the options below:

```bash
# Bind to specific interfaces
bind 127.0.0.1 10.0.0.5

# Set password
requirepass your_redis_password

# Memory management
maxmemory 1gb
maxmemory-policy allkeys-lru

# Persistence
save 900 1
save 300 10
save 60 10000

# Disable dangerous commands (recommended for production)
rename-command FLUSHDB ""
rename-command FLUSHALL ""
rename-command CONFIG ""
```

After saving changes, restart Redis:

```bash
sudo systemctl restart redis-server
```

### Key Naming Patterns

TMI uses structured key naming with the following format:

```
{namespace}:{type}:{identifier}:{sub-identifier}
```

**Key categories**:

- **Sessions**: `session:{user_id}:{session_id}` (configurable TTL, default 7 days via refresh token)
- **Cache**: `cache:{entity_type}:{entity_id}` (TTL varies by type: 2m diagrams, 5m sub-resources/lists, 7m metadata, 10m threat models, 15m auth data)
- **Auth Tokens**: `auth:token:{token_id}` (token expiry TTL)
- **Auth Refresh**: `auth:refresh:{refresh_token_id}` (configurable, default 7 days)
- **Auth State**: `auth:state:{state}` (OAuth flow state)
- **Token Blacklist**: `blacklist:token:{jti}` (token expiry TTL)
- **Rate Limiting**: `rate_limit:global:{ip}:{endpoint}`, `rate_limit:user:{user_id}:{action}`, `rate_limit:api:{api_key}:{endpoint}`
- **Locks**: `lock:{resource}:{id}` (30s TTL)
- **Temporary Operations**: `temp:export:{job_id}`, `temp:import:{job_id}`

See [[Database-Schema-Reference]] for the complete Redis schema.

### Cache Operations

#### Cache Statistics

```bash
# Get cache hit rate
redis-cli -h redis-host -a password info stats | \
  awk '/keyspace_hits|keyspace_misses/ {
    split($0,a,":");
    if ($1 ~ /hits/) hits=a[2];
    if ($1 ~ /misses/) misses=a[2]
  }
  END {
    total=hits+misses;
    if (total > 0) {
      rate=(hits/total)*100;
      printf "Hit Rate: %.2f%% (Hits: %d, Misses: %d)\n", rate, hits, misses
    }
  }'

# Key distribution by pattern
for pattern in "cache:*" "session:*" "auth:*"; do
  count=$(redis-cli -h redis-host -a password --scan --pattern "$pattern" | wc -l)
  echo "$pattern: $count keys"
done
```

#### Manual Cache Operations

```bash
# View cache keys
redis-cli -h redis-host -a password --scan --pattern "cache:threat_model:*"

# Get cached value
redis-cli -h redis-host -a password GET "cache:threat_model:uuid-here"

# Check TTL
redis-cli -h redis-host -a password TTL "cache:threat_model:uuid-here"

# Delete specific cache key
redis-cli -h redis-host -a password DEL "cache:threat_model:uuid-here"

# Delete cache by pattern (use with caution)
redis-cli -h redis-host -a password --scan --pattern "cache:threat_model:*" | \
  xargs redis-cli -h redis-host -a password DEL
```

### Backup and Recovery

#### Redis Backup

**RDB snapshots**:

```bash
# Manual snapshot
redis-cli -h redis-host -a password SAVE
# Or background save
redis-cli -h redis-host -a password BGSAVE

# Check last save time
redis-cli -h redis-host -a password LASTSAVE

# Copy RDB file
cp /var/lib/redis/dump.rdb /backup/location/redis_$(date +%Y%m%d).rdb
```

**AOF (Append-Only File)**:

```bash
# Enable AOF in redis.conf:
appendonly yes
appendfilename "appendonly.aof"

# Manual AOF rewrite
redis-cli -h redis-host -a password BGREWRITEAOF

# Copy AOF file
cp /var/lib/redis/appendonly.aof /backup/location/
```

**Automated backup script**:

```bash
#!/bin/bash
# redis-backup.sh

REDIS_HOST="redis-host"
REDIS_PASSWORD="your-password"
BACKUP_DIR="/var/backups/redis"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)

mkdir -p $BACKUP_DIR

# Trigger background save
redis-cli -h $REDIS_HOST -a $REDIS_PASSWORD BGSAVE

# Wait for save to complete
while [ $(redis-cli -h $REDIS_HOST -a $REDIS_PASSWORD LASTSAVE) -eq $LASTSAVE ]; do
  sleep 1
done

# Copy dump file
cp /var/lib/redis/dump.rdb "$BACKUP_DIR/redis_$TIMESTAMP.rdb"

# Clean old backups
find $BACKUP_DIR -name "redis_*.rdb" -mtime +7 -delete

echo "$(date): Redis backup completed" >> /var/log/tmi/redis-backup.log
```

#### Redis Recovery

```bash
# Stop Redis
systemctl stop redis

# Restore RDB file
cp /backup/location/redis_20251112.rdb /var/lib/redis/dump.rdb
chown redis:redis /var/lib/redis/dump.rdb

# Start Redis
systemctl start redis
```

### Performance Tuning

#### Memory Optimization

```bash
# Check memory usage
redis-cli -h redis-host -a password info memory

# Memory usage by key type
redis-cli -h redis-host -a password --bigkeys

# Check slow commands
redis-cli -h redis-host -a password config get slowlog-log-slower-than
redis-cli -h redis-host -a password slowlog get 10

# Monitor latency
redis-cli -h redis-host -a password --latency
```

#### Connection Management

```bash
# Check client connections
redis-cli -h redis-host -a password client list

# Kill specific client
redis-cli -h redis-host -a password client kill <ip:port>

# Set max clients
redis-cli -h redis-host -a password config set maxclients 10000
```

### Troubleshooting

#### High Memory Usage

```bash
# Find memory usage by key pattern
for pattern in cache: session: auth:; do
  count=$(redis-cli --scan --pattern "${pattern}*" | wc -l)
  echo "$pattern: $count keys"
done

# Clear old sessions
redis-cli --scan --pattern "session:*" | \
  while read key; do
    ttl=$(redis-cli TTL "$key")
    if [ $ttl -lt 0 ]; then
      redis-cli DEL "$key"
    fi
  done
```

#### Connection Issues

```bash
# Check if Redis is running
systemctl status redis

# Check listening port
sudo netstat -nlp | grep 6379

# Test connection
redis-cli -h redis-host ping

# Check logs
tail -f /var/log/redis/redis-server.log
```

## Database Security

### PostgreSQL Security

#### User Management

```sql
-- Create read-only user
CREATE USER tmi_readonly WITH PASSWORD 'readonly_password';
GRANT CONNECT ON DATABASE tmi TO tmi_readonly;
GRANT USAGE ON SCHEMA public TO tmi_readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO tmi_readonly;

-- Revoke write access
REVOKE INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public FROM tmi_readonly;
```

#### SSL/TLS Configuration

```bash
# Generate self-signed certificate (development)
openssl req -new -x509 -days 365 -nodes \
  -out /etc/postgresql/server.crt \
  -keyout /etc/postgresql/server.key

# Set permissions
chmod 600 /etc/postgresql/server.key
chown postgres:postgres /etc/postgresql/server.*

# Configure postgresql.conf
ssl = on
ssl_cert_file = '/etc/postgresql/server.crt'
ssl_key_file = '/etc/postgresql/server.key'

# Restart PostgreSQL
systemctl restart postgresql
```

Configure TMI to require SSL by including `sslmode=require` in the `DATABASE_URL`:

```bash
TMI_DATABASE_URL=postgres://tmi_user:password@postgres-host:5432/tmi?sslmode=require
```

### Redis Security

Add the following settings to `redis.conf`:

```bash
# Set a strong password
requirepass your_strong_redis_password_here

# Disable dangerous commands
rename-command FLUSHDB ""
rename-command FLUSHALL ""
rename-command CONFIG "CONFIG-SECRET-NAME"
rename-command KEYS ""

# Bind to specific interface
bind 127.0.0.1
```

After saving changes, restart Redis:

```bash
systemctl restart redis
```

For additional security guidance, see [[Security-Operations]].

## Heroku Database Operations

TMI provides scripts and Make targets for managing the Heroku PostgreSQL database. For the full Heroku deployment guide, see [[Deploying-TMI-Server]].

### Database Reset (Destructive)

> **Warning**: This operation deletes all data and cannot be undone.

To completely reset the Heroku database schema:

```bash
# Using make (recommended)
make reset-db-heroku

# Using script directly
./scripts/heroku-reset-database.sh tmi-server
```

The reset script performs three steps:

1. **Drop schema** -- Executes `DROP SCHEMA public CASCADE; CREATE SCHEMA public` to remove all tables.
2. **Restart server** -- Restarts the Heroku dyno to trigger GORM AutoMigrate on startup.
3. **Verify schema** -- Dynamically counts created tables and verifies that key columns exist (for example, `issue_uri` on `threat_models` and the `notes` table).

### Database Drop Only

To drop the schema without recreating it:

```bash
# Using make
make drop-db-heroku

# Using script directly
./scripts/heroku-drop-database.sh tmi-server
```

### Expected Tables After Reset

After a reset, TMI creates tables from all GORM models defined in `api/models/models.go` and related model files. The table count grows as new features are added. The following table lists the current categories and their tables:

| Category        | Tables                                                                                                                                                     |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| User/Auth       | users, refresh_tokens, client_credentials, groups, group_members, linked_identities                                                                        |
| Teams/Projects  | teams, team_members, team_responsible_parties, team_relationships, team_notes, projects, project_responsible_parties, project_relationships, project_notes |
| Threat Model    | threat_models, threat_model_access, diagrams, threats, assets, documents, notes, repositories, metadata                                                    |
| Collaboration   | collaboration_sessions, session_participants                                                                                                               |
| Webhooks        | webhook_subscriptions, webhook_quotas, webhook_url_deny_list (deliveries stored in Redis)                                                                  |
| Addons          | addons, addon_invocation_quotas                                                                                                                            |
| Surveys         | survey_templates, survey_template_versions, survey_responses, survey_response_access, survey_answers, triage_notes                                         |
| Quotas/Settings | user_api_quotas, user_preferences, system_settings                                                                                                         |
| Audit           | audit_entries, version_snapshots, system_audit_entries                                                                                                     |

### Safety Checklist

Before running a database reset:

- [ ] Confirm data loss is acceptable
- [ ] Notify users of downtime
- [ ] Back up any important data
- [ ] Verify you're targeting the correct Heroku app

### Troubleshooting Heroku Database

```bash
# Check Heroku logs
heroku logs --tail --app tmi-server

# Verify dyno status
heroku ps --app tmi-server

# List tables manually
heroku run -a tmi-server "echo \"\\dt\" | psql \$DATABASE_URL"

# Check PostgreSQL info
heroku pg:info --app tmi-server
```

<!-- Migrated from: docs/operator/heroku-database-reset.md on 2025-01-24 -->

## Related Pages

- [[Monitoring-and-Health]] -- Database monitoring and alerting
- [[Security-Operations]] -- Database security practices
- [[Performance-and-Scaling]] -- Scaling databases
- [[Maintenance-Tasks]] -- Routine maintenance procedures
- [[Database-Setup]] -- Initial database deployment
- [[Database-Schema-Reference]] -- Complete schema documentation
- [[Deploying-TMI-Server]] -- Heroku deployment guide
- [[Configuration-Reference]] -- Full configuration options

<!-- Migrated from: docs/operator/database/README.md on 2025-01-24 -->
