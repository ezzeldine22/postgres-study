---
title: PostgreSQL & PL/pgSQL — From Zero to Hero (Production Edition)
tags: [postgresql, plpgsql, dba, sre, database]
target: PostgreSQL 16 / 17 (PG 18 notes where relevant)
---

# PostgreSQL & PL/pgSQL — From Zero to Hero (Production Edition)

> [!info] Who this is for
> A backend engineer coming from **C# / ASP.NET Core / EF Core / SQL Server**, now running Linux (RHEL/Rocky) in production as an SRE. The guide covers both sides: **writing** correct, fast SQL and PL/pgSQL, and **operating** PostgreSQL safely at scale.

## How to Use This Guide

- **Order.** Levels build on each other. Level 1 creates the running example schema (`elearning` database, `app` schema) that every later level uses, so run that script once and keep the database around.
- **Callouts.** Each topic follows the pattern *explanation → runnable SQL → pitfalls → best practice*:
  - `⚠️ Production Pitfalls` — things that have caused real outages.
  - `💡 Best Practice` — what an experienced DBA would do.
  - `🆚 SQL Server` — where PostgreSQL behaves differently from what you know.
- **Version tags.** `PG13+`, `PG15+`, `PG17+`, `PG18+` mark the minimum version for a feature. Everything without a tag works on PostgreSQL 12 and later.
- **Exercises.** Each level ends with exercises. Solutions are in collapsible `<details>` blocks, so try first.
- **Links.** The Table of Contents uses Obsidian heading links (`[[#Heading]]`), so clicking works inside Obsidian.

## Table of Contents

- [[#Level 0 - Setup and Foundations|Level 0 — Setup & Foundations]]
  - [[#0.1 What PostgreSQL Is]]
  - [[#0.2 Architecture Overview]]
  - [[#0.3 Installing on RHEL and Rocky Linux]]
  - [[#0.4 Running PostgreSQL in Docker]]
  - [[#0.5 postgresql.conf and pg_hba.conf Basics]]
  - [[#0.6 psql Mastery]]
  - [[#0.7 GUI Tools - pgAdmin and DBeaver]]
  - [[#0.8 Databases, Schemas, Roles and search_path]]
  - [[#0.9 Level 0 Exercises]]
- [[#Level 1 - SQL Fundamentals|Level 1 — SQL Fundamentals]]
  - [[#1.1 Data Types]]
  - [[#1.2 DDL - CREATE, ALTER, DROP]]
  - [[#1.3 Constraints]]
  - [[#1.4 IDENTITY vs SERIAL vs UUID Keys]]
  - [[#1.5 The Running Example Schema and Seed Data]]
  - [[#1.6 DML - INSERT, UPDATE, DELETE and RETURNING]]
  - [[#1.7 UPSERT with ON CONFLICT]]
  - [[#1.8 MERGE]]
  - [[#1.9 SELECT, Filtering and Sorting]]
  - [[#1.10 Pagination - OFFSET vs Keyset]]
  - [[#1.11 Joins Including LATERAL]]
  - [[#1.12 GROUP BY, HAVING, Aggregates and FILTER]]
  - [[#1.13 Level 1 Exercises]]
- [[#Level 2 - Intermediate SQL|Level 2 — Intermediate SQL]]
  - [[#2.1 Subqueries]]
  - [[#2.2 CTEs]]
  - [[#2.3 Recursive CTEs for Hierarchies]]
  - [[#2.4 Window Functions]]
  - [[#2.5 Views]]
  - [[#2.6 Materialized Views and Refresh Strategies]]
  - [[#2.7 JSONB Deep Dive]]
  - [[#2.8 Full-Text Search]]
  - [[#2.9 Generated Columns and Sequences]]
  - [[#2.10 DISTINCT ON]]
  - [[#2.11 GROUPING SETS, ROLLUP and CUBE]]
  - [[#2.12 Level 2 Exercises]]
- [[#Level 3 - PL/pgSQL from Zero to Advanced|Level 3 — PL/pgSQL from Zero to Advanced]]
  - [[#3.1 Anonymous DO Blocks and Block Structure]]
  - [[#3.2 Variables, Type Anchors and Records]]
  - [[#3.3 Control Flow]]
  - [[#3.4 Functions vs Procedures]]
  - [[#3.5 Parameters and Return Styles]]
  - [[#3.6 Volatility, STRICT, SECURITY DEFINER and PARALLEL]]
  - [[#3.7 Errors and Exception Handling]]
  - [[#3.8 Cursors]]
  - [[#3.9 Dynamic SQL and Injection Prevention]]
  - [[#3.10 Triggers]]
  - [[#3.11 Event Triggers]]
  - [[#3.12 PL/pgSQL Performance]]
  - [[#3.13 Testing with pgTAP]]
  - [[#3.14 PL/pgSQL vs Oracle PL/SQL vs T-SQL]]
  - [[#3.15 Level 3 Exercises]]
- [[#Level 4 - Performance and Query Optimization|Level 4 — Performance & Query Optimization]]
  - [[#4.1 How the Planner Works]]
  - [[#4.2 EXPLAIN and Reading Plans]]
  - [[#4.3 Index Types]]
  - [[#4.4 Composite, Partial, Expression and Covering Indexes]]
  - [[#4.5 Index-Only Scans and When Indexes Hurt]]
  - [[#4.6 Statistics, ANALYZE and Extended Statistics]]
  - [[#4.7 Common Anti-Patterns]]
  - [[#4.8 Finding Slow Queries - pg_stat_statements and auto_explain]]
  - [[#4.9 Memory and Planner Tuning]]
  - [[#4.10 Level 4 Exercises]]
- [[#Level 5 - Concurrency, Transactions and Internals|Level 5 — Concurrency, Transactions & Internals]]
  - [[#5.1 ACID and Transactions]]
  - [[#5.2 MVCC Internals]]
  - [[#5.3 Isolation Levels and Anomalies]]
  - [[#5.4 Row Locks - FOR UPDATE, SKIP LOCKED, NOWAIT]]
  - [[#5.5 Table Lock Levels]]
  - [[#5.6 Advisory Locks]]
  - [[#5.7 Deadlocks and Lock Debugging]]
  - [[#5.8 Job Queue with SKIP LOCKED]]
  - [[#5.9 VACUUM, Autovacuum and Bloat]]
  - [[#5.10 HOT Updates and fillfactor]]
  - [[#5.11 Transaction ID Wraparound]]
  - [[#5.12 WAL, Checkpoints, TOAST and Page Layout]]
  - [[#5.13 Level 5 Exercises]]
- [[#Level 6 - Production Database Design|Level 6 — Production Database Design]]
  - [[#6.1 Normalization vs Denormalization at Scale]]
  - [[#6.2 Partitioning]]
  - [[#6.3 Multi-Tenancy Patterns]]
  - [[#6.4 Zero-Downtime Migrations]]
  - [[#6.5 Soft Deletes, Audit Tables and Temporal Data]]
  - [[#6.6 Outbox Pattern and Idempotency Keys]]
  - [[#6.7 Hot Rows and Counters]]
  - [[#6.8 Very Large Tables]]
  - [[#6.9 Level 6 Exercises]]
- [[#Level 7 - High Availability, Replication and Scaling|Level 7 — High Availability, Replication & Scaling]]
  - [[#7.1 Streaming Replication]]
  - [[#7.2 Replication Slots and Lag Monitoring]]
  - [[#7.3 Logical Replication and CDC]]
  - [[#7.4 Failover with Patroni, etcd and HAProxy]]
  - [[#7.5 Connection Pooling with PgBouncer and Npgsql]]
  - [[#7.6 Read Replicas and Read-Write Splitting]]
  - [[#7.7 Horizontal Scaling with Citus and Sharding]]
  - [[#7.8 Managed PostgreSQL - What Changes]]
  - [[#7.9 Level 7 Exercises]]
- [[#Level 8 - Backup, Recovery and Disaster Recovery|Level 8 — Backup, Recovery & DR]]
  - [[#8.1 Logical vs Physical Backups]]
  - [[#8.2 WAL Archiving and PITR Step by Step]]
  - [[#8.3 pgBackRest, Barman and WAL-G]]
  - [[#8.4 RPO, RTO and Restore Testing]]
  - [[#8.5 DR Runbook Template]]
  - [[#8.6 Level 8 Exercises]]
- [[#Level 9 - Security|Level 9 — Security]]
  - [[#9.1 Roles, Privileges and Least Privilege]]
  - [[#9.2 Authentication and TLS]]
  - [[#9.3 Row-Level Security for Multi-Tenancy]]
  - [[#9.4 Auditing with pgaudit]]
  - [[#9.5 Encryption and Secrets]]
  - [[#9.6 SECURITY DEFINER Hardening and search_path Attacks]]
  - [[#9.7 Level 9 Exercises]]
- [[#Level 10 - Monitoring and Operations|Level 10 — Monitoring & Operations (SRE View)]]
  - [[#10.1 Key System Views]]
  - [[#10.2 Diagnostic Queries Cheat Sheet]]
  - [[#10.3 Prometheus, Grafana and Alerts]]
  - [[#10.4 Logging and pgBadger]]
  - [[#10.5 Incident Runbooks]]
  - [[#10.6 Upgrades]]
  - [[#10.7 Level 10 Exercises]]
- [[#Level 11 - Ecosystem and Extensions|Level 11 — Ecosystem & Extensions]]
  - [[#11.1 Extension Basics]]
  - [[#11.2 PostGIS]]
  - [[#11.3 TimescaleDB]]
  - [[#11.4 pgvector]]
  - [[#11.5 pg_cron]]
  - [[#11.6 pg_trgm]]
  - [[#11.7 UUIDs, hstore and postgres_fdw]]
  - [[#11.8 PostgreSQL from .NET]]
  - [[#11.9 Level 11 Exercises]]
- [[#Appendices]]
  - [[#Appendix A - Master Cheat Sheet]]
  - [[#Appendix B - SQL Server to PostgreSQL Migration Cheat Sheet]]
  - [[#Appendix C - Production Readiness Checklist]]
  - [[#Appendix D - Interview Questions]]
  - [[#Appendix E - Learning Path and Resources]]

---

## Level 0 - Setup and Foundations

### 0.1 What PostgreSQL Is

PostgreSQL is an open-source, object-relational database. It has more than 35 years of development behind it and is developed in the open by a community rather than owned by one vendor. A new **major version ships every year** (around September/October) and each major version gets **5 years** of minor releases (bug and security fixes). Version numbers are `MAJOR.MINOR`, e.g. `17.2`: you upgrade minors by swapping binaries, while majors need `pg_upgrade`, dump/restore or logical replication (Level 10).

What sets it apart:

| Strength | What it means for you |
|---|---|
| Standards compliance | Window functions, CTEs, `MERGE`, `LATERAL`, SQL/JSON — most of what you know from SQL Server works, with different syntax in places |
| Extensibility | Custom types, operators, index methods and languages; extensions like PostGIS, pgvector and TimescaleDB plug straight in |
| MVCC by default | Readers never block writers and writers never block readers. There is no `NOLOCK` because you don't need it |
| Rich types | `jsonb`, arrays, ranges, `uuid`, `inet`, enums, composite types |
| Transactional DDL | `CREATE TABLE`, `ALTER TABLE` and most other DDL can be rolled back inside a transaction |

> [!note] 🆚 SQL Server
> - There is **no SQL Agent**. Scheduling is done with `pg_cron`, systemd timers or Kubernetes CronJobs.
> - There are **no cross-database queries** (`otherdb.dbo.table`). Use **schemas** inside one database, or `postgres_fdw`.
> - Identifiers fold to **lowercase** unless double-quoted: `CREATE TABLE Users` creates `users`. Never use quoted mixed-case names (EF Core does this by default unless you configure snake_case naming; see Level 11).
> - String comparison is **case-sensitive** by default (`'A' <> 'a'`). Use `citext`, `ILIKE` or `lower()` with an expression index, or a nondeterministic ICU collation.
> - `''` (empty string) and `NULL` are different, as in SQL Server and unlike Oracle.

### 0.2 Architecture Overview

PostgreSQL uses a **process-per-connection** model. SQL Server, by contrast, uses a thread pool inside a single process.

```
                         ┌──────────────────────────────────────────────┐
 client ──TCP 5432──►    │ postmaster (the parent "postgres" process)   │
                         │  - listens, authenticates (pg_hba.conf)      │
                         │  - fork()s one backend per connection        │
                         └───────┬──────────────────────────────────────┘
                                 │ fork
          ┌──────────────────────┼──────────────────────────────┐
          ▼                      ▼                              ▼
   backend (client 1)     backend (client 2)   ...     background workers
   - parses/plans/execs   - private work_mem           - checkpointer
   - private work_mem                                  - background writer
          │                      │                     - walwriter
          ▼                      ▼                     - autovacuum launcher + workers
 ┌─────────────────────── SHARED MEMORY ─────────────┐ - archiver (if archive_mode)
 │ shared_buffers (8 KB data pages cache)            │ - walsender / walreceiver
 │ WAL buffers │ lock table │ CLOG/commit status     │ - logical replication launcher
 │ cumulative stats (PG15+ live in shared memory)    │ - parallel query workers
 └───────────────────────┬───────────────────────────┘ - io workers (PG18+ async I/O)
                         ▼
      OS page cache (PostgreSQL relies on it heavily: "double buffering")
                         ▼
   $PGDATA: base/ (tables & indexes)   pg_wal/ (write-ahead log)   pg_xact/ ...
```

Key components:

- **postmaster** starts everything, accepts connections and forks a **backend** process for each one. A backend costs several MB of RAM plus per-query `work_mem`. That is why 5,000 direct connections hurt and why connection pooling (PgBouncer, Level 7) is mandatory at scale.
- **shared_buffers** is PostgreSQL's page cache (8 KB pages). Unlike SQL Server's buffer pool, which tries to take most of the RAM, PostgreSQL deliberately leaves a lot of memory to the **OS page cache**. A common starting point is `shared_buffers` ≈ 25% of RAM.
- **WAL (Write-Ahead Log)**: every change is first written to WAL in `pg_wal/` and fsynced at commit. Data pages are written later by the **checkpointer** and **background writer**. WAL is also what drives crash recovery, replication and PITR. It is the counterpart of SQL Server's transaction log, but there are no recovery-model settings like FULL or SIMPLE. WAL retention is governed by checkpoints, `wal_keep_size`, replication slots and archiving.
- **autovacuum** cleans up dead row versions left behind by MVCC (Level 5). It is not optional, so never disable it.

Run this to see the process tree yourself:

```bash
ps -ef --forest | grep -E '[p]ostgres'
# postgres: checkpointer / background writer / walwriter / autovacuum launcher / logical replication launcher
# postgres: app_api elearning 10.0.0.12(53422) idle    <- a client backend
```

```sql
-- The same thing from inside the database
SELECT pid, backend_type, usename, datname, state
FROM pg_stat_activity
ORDER BY backend_type;

-- Where does a table live on disk?
SELECT current_setting('data_directory') AS pgdata,
       pg_relation_filepath('pg_class')  AS file_of_pg_class;
```

The data directory (`$PGDATA`) contains:

| Path | Contents |
|---|---|
| `base/<db_oid>/<relfilenode>` | Table/index files, split into 1 GB segments, plus `_fsm` (free space map) and `_vm` (visibility map) forks |
| `global/` | Cluster-wide catalogs (roles, databases) |
| `pg_wal/` | WAL segments (16 MB each by default) — **never delete files here by hand** |
| `pg_xact/` | Commit status of transactions |
| `postgresql.conf`, `postgresql.auto.conf`, `pg_hba.conf`, `pg_ident.conf` | Configuration |
| `postmaster.pid` | Lock file of the running server |

> [!note] Terminology
> A **cluster** in PostgreSQL is *one server instance with one data directory*, which can hold many databases. It does **not** mean multiple machines (that's an "HA cluster").

> [!warning] ⚠️ Production Pitfalls
> - Running out of disk in `pg_wal/` **stops the server**. Typical causes are a stale replication slot, a failing `archive_command`, or a long-running transaction combined with huge write volumes.
> - Because there is one process per connection, `max_connections = 2000` without a pooler wastes memory and increases lock contention on internal structures.

> [!tip] 💡 Best Practice
> Put `pg_wal` on fast, low-latency storage, monitor its size, and treat "WAL directory growing" as a page-worthy alert.

### 0.3 Installing on RHEL and Rocky Linux

Use the **PGDG repository** (from postgresql.org) rather than the AppStream module. It gives you current major versions and contrib extensions, and lets you install several major versions side by side, which `pg_upgrade` needs.

```bash
# RHEL / Rocky / Alma 9 (x86_64)
sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm
sudo dnf -qy module disable postgresql          # stop AppStream's older postgresql from shadowing PGDG
sudo dnf install -y postgresql17-server postgresql17-contrib

# Initialise the cluster (data dir: /var/lib/pgsql/17/data)
sudo /usr/pgsql-17/bin/postgresql-17-setup initdb

# Optional but recommended: data checksums (default ON for new clusters in PG18+)
# To enable at initdb time instead:
#   sudo PGSETUP_INITDB_OPTIONS="--data-checksums" /usr/pgsql-17/bin/postgresql-17-setup initdb

sudo systemctl enable --now postgresql-17
sudo systemctl status postgresql-17

# Connect as the OS 'postgres' user (peer authentication)
sudo -iu postgres psql -c "SELECT version();"
```

Open the firewall and handle SELinux:

```bash
sudo firewall-cmd --permanent --add-service=postgresql   # tcp/5432
sudo firewall-cmd --reload

# Non-default port? Tell SELinux about it, or the server will fail to bind:
sudo semanage port -a -t postgresql_port_t -p tcp 5433

# Non-default data directory? Label it:
sudo semanage fcontext -a -t postgresql_db_t "/data/pgsql(/.*)?"
sudo restorecon -Rv /data/pgsql
```

Custom data directory via a systemd drop-in, which survives package upgrades:

```bash
sudo systemctl edit postgresql-17
# [Service]
# Environment=PGDATA=/data/pgsql/17/data
```

Useful paths on RHEL (PGDG):

| What | Where |
|---|---|
| Binaries | `/usr/pgsql-17/bin/` (`pg_ctl`, `pg_basebackup`, `pg_upgrade`…) |
| Data directory | `/var/lib/pgsql/17/data/` |
| Logs | `/var/lib/pgsql/17/data/log/` (`logging_collector = on` by default in PGDG) |
| Service | `postgresql-17.service` |

> [!warning] ⚠️ Production Pitfalls
> - `dnf update` performs **minor** upgrades (17.1 → 17.2) and restarts nothing by itself. You must restart the service to pick up the new binaries. Plan it, and on HA setups do it replica-first.
> - If you forget `module disable postgresql`, `dnf install postgresql-server` can silently install the older AppStream version.
> - Don't run PostgreSQL on a filesystem with `noatime` problems or network storage that lies about `fsync`. Durability depends on `fsync` being honest.

> [!tip] 💡 Best Practice
> Pin the major version in config management (Ansible: `postgresql17-server`), enable `--data-checksums` on new clusters, and put the data directory on its own XFS volume.

### 0.4 Running PostgreSQL in Docker

This is ideal for learning and local development:

```bash
docker run -d --name pg17 \
  -e POSTGRES_PASSWORD=devpass \
  -e POSTGRES_DB=elearning \
  -p 5432:5432 \
  -v pg17data:/var/lib/postgresql/data \
  postgres:17

docker exec -it pg17 psql -U postgres -d elearning
```

To get a tuned dev instance with `pg_stat_statements` preloaded, use `docker-compose.yml`:

```yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: devpass
      POSTGRES_DB: elearning
    ports: ["5432:5432"]
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./init:/docker-entrypoint-initdb.d      # *.sql / *.sh run once on first init
    command:
      - postgres
      - -c
      - shared_preload_libraries=pg_stat_statements
      - -c
      - log_min_duration_statement=200ms
      - -c
      - shared_buffers=512MB
volumes:
  pgdata:
```

> [!warning] ⚠️ Production Pitfalls
> - Scripts in `docker-entrypoint-initdb.d` run **only when the volume is empty**. Changing them later does nothing.
> - The `postgres:18` image changed the volume path to `/var/lib/postgresql` (with versioned subdirectories). Read the image notes before bumping the tag on an existing volume.
> - In Docker you need `--shm-size` (e.g. `--shm-size=1g`) for parallel queries. The default 64 MB `/dev/shm` causes `could not resize shared memory segment` errors.

> [!tip] 💡 Best Practice
> In production on VMs/bare metal, prefer packages (PGDG) plus Patroni. On Kubernetes, use a mature operator (CloudNativePG, Crunchy PGO, Zalando) rather than a hand-rolled StatefulSet.

### 0.5 postgresql.conf and pg_hba.conf Basics

**`postgresql.conf`** holds the server settings ("GUCs"). Each setting has a **context** that tells you how to apply a change:

```sql
SELECT name, setting, unit, context, source, pending_restart
FROM pg_settings
WHERE name IN ('shared_buffers','work_mem','max_connections','log_min_duration_statement');
```

| context | How the change takes effect |
|---|---|
| `postmaster` | Restart required (e.g. `shared_buffers`, `max_connections`, `shared_preload_libraries`) |
| `sighup` | Reload: `SELECT pg_reload_conf();` or `systemctl reload postgresql-17` |
| `superuser` / `user` | Can also be set per session/role/database with `SET` / `ALTER ROLE ... SET` |

```sql
-- Writes to postgresql.auto.conf (overrides postgresql.conf); survives restarts
ALTER SYSTEM SET log_min_duration_statement = '250ms';
SELECT pg_reload_conf();

-- Did a config edit have a typo?
SELECT sourcefile, sourceline, name, error FROM pg_file_settings WHERE error IS NOT NULL;

-- Per-role and per-database defaults
ALTER ROLE app_api SET statement_timeout = '30s';
ALTER DATABASE elearning SET timezone = 'UTC';
```

A minimal production-sane starting point for a 16 GB / 4 vCPU VM with SSD:

```ini
listen_addresses = '*'                 # then restrict with pg_hba.conf + firewall
max_connections = 200                  # put PgBouncer in front for more clients
shared_buffers = 4GB                   # ~25% RAM
effective_cache_size = 12GB            # ~75% RAM (planner hint only, allocates nothing)
work_mem = 16MB                        # per sort/hash node, per backend (!)
maintenance_work_mem = 1GB             # VACUUM, CREATE INDEX
wal_level = replica
max_wal_size = 8GB
checkpoint_timeout = 15min
random_page_cost = 1.1                 # SSD
password_encryption = scram-sha-256
log_min_duration_statement = 250ms
log_lock_waits = on
log_temp_files = 0
log_autovacuum_min_duration = 10s
shared_preload_libraries = 'pg_stat_statements'
```

**`pg_hba.conf`** (host-based authentication) controls **who may connect from where, and how**. Rules are evaluated **top to bottom; the first match wins**.

```text
# TYPE    DATABASE    USER          ADDRESS          METHOD
local     all         postgres                       peer            # OS user 'postgres' only
local     all         all                            scram-sha-256
hostssl   elearning   app_api       10.0.1.0/24      scram-sha-256   # app subnet, TLS required
hostssl   replication replicator    10.0.2.0/24      scram-sha-256   # streaming replicas
host      all         all           0.0.0.0/0        reject          # explicit deny at the end
```

```sql
-- Inspect the parsed file (shows errors per line)
SELECT line_number, type, database, user_name, address, auth_method, error
FROM pg_hba_file_rules;
```

> [!warning] ⚠️ Production Pitfalls
> - `trust` means "no password". Never use it on anything reachable from the network.
> - Editing `pg_hba.conf` needs a **reload**, not a restart. A syntax error makes the reload keep the *old* rules, so check `pg_hba_file_rules` afterwards.
> - Setting `work_mem = 1GB` globally is a classic outage: 100 connections × several sort nodes × 1 GB = OOM killer.

> [!tip] 💡 Best Practice
> Keep `postgresql.conf` in version control (Ansible/Patroni templates), use `ALTER SYSTEM` only for emergencies, and set risky limits (`statement_timeout`, `idle_in_transaction_session_timeout`) **per role**, not globally.

### 0.6 psql Mastery

`psql` is the DBA's main tool. Learn it like you learned `bash`.

```bash
psql "host=db1 port=5432 dbname=elearning user=app_api sslmode=require"
psql -h db1 -U postgres -d elearning -c "SELECT now();"           # one-shot
psql -d elearning -f migration.sql -v ON_ERROR_STOP=1             # scripts: stop on first error
psql -d elearning -At -c "SELECT count(*) FROM app.users"         # unaligned, tuples only (for bash)
```

Passwords go in `~/.pgpass` (`chmod 600`), never on the command line:

```text
# hostname:port:database:username:password
db1:5432:elearning:app_api:S3cr3t!
```

Essential meta-commands:

| Command | What it does |
|---|---|
| `\l` / `\c dbname` | List databases / connect to one |
| `\dn` / `\dt app.*` / `\dv` / `\dm` | Schemas / tables / views / materialized views |
| `\d+ app.orders` | Table definition, indexes, constraints, size, storage |
| `\di+` / `\df+ app.*` / `\dx` | Indexes / functions / installed extensions |
| `\du` / `\dp app.orders` | Roles / privileges on an object |
| `\sf app.fn_name` / `\ef app.fn_name` | Show / edit function source |
| `\x auto` | Expanded output when rows are wide |
| `\timing on` | Show execution time of each statement |
| `\e` | Open the last query in `$EDITOR` |
| `\i file.sql` / `\o out.txt` | Run a file / redirect output |
| `\watch 2` | Re-run the last query every 2 seconds (great for monitoring) |
| `\gset` | Store result columns into psql variables |
| `\gexec` | Execute each result cell as a SQL statement |
| `\conninfo` / `\password` | Show connection / change a password safely |
| `\copy t FROM 'file.csv' CSV HEADER` | Client-side COPY (file on your machine, not the server) |
| `\errverbose` | Full detail of the last error |
| `\set ECHO_HIDDEN on` | Show the SQL that meta-commands run (great for learning the catalogs) |

`\gexec` and `\gset` in action:

```sql
-- Generate and run ANALYZE for every table in schema app
SELECT format('ANALYZE %I.%I', schemaname, relname)
FROM pg_stat_user_tables WHERE schemaname = 'app' \gexec

-- Capture a value into a variable
SELECT max(id) AS max_order FROM app.orders \gset
\echo :max_order
```

A good `~/.psqlrc`:

```text
\set QUIET 1
\pset null '∅'
\pset linestyle unicode
\pset border 2
\x auto
\timing on
\set ON_ERROR_ROLLBACK interactive
\set COMP_KEYWORD_CASE upper
\set HISTCONTROL ignoredups
\set HISTFILE ~/.psql_history- :DBNAME
\set PROMPT1 '%[%033[1;33m%]%n@%M%[%033[0m%]:%/%R%x%# '
-- saved queries: type :activity or :locks
\set activity 'SELECT pid, usename, state, wait_event_type, wait_event, now()-query_start AS dur, left(query,80) q FROM pg_stat_activity WHERE state <> ''idle'' AND pid <> pg_backend_pid() ORDER BY dur DESC NULLS LAST;'
\set locks 'SELECT pid, pg_blocking_pids(pid) AS blocked_by, left(query,80) q FROM pg_stat_activity WHERE cardinality(pg_blocking_pids(pid)) > 0;'
\unset QUIET
```

> [!warning] ⚠️ Production Pitfalls
> - psql runs in **autocommit** mode by default. `DELETE FROM app.orders;` is committed the moment you press Enter. On production, start with `BEGIN;` and check the row count before you `COMMIT;`.
> - `ON_ERROR_ROLLBACK interactive` only applies to interactive sessions. Scripts still need `-v ON_ERROR_STOP=1` and an explicit `BEGIN; ... COMMIT;` (or `--single-transaction`).

> [!tip] 💡 Best Practice
> Give production a visibly different prompt (red, with hostname). `%M` shows the host and `%x` shows `*` when you are inside a transaction.

### 0.7 GUI Tools - pgAdmin and DBeaver

| Tool | Good for | Notes |
|---|---|---|
| **pgAdmin 4** | Official tool, server dashboards, graphical EXPLAIN, backups via GUI | Runs as a web app or desktop app |
| **DBeaver** | Multi-database (handy with SQL Server + PG side by side), ER diagrams, data editing | Community edition is enough |
| **DataGrip / Rider** | Best SQL editing and refactoring, JetBrains integration | Paid |
| **Azure Data Studio** | Familiar if you come from SQL Server | PostgreSQL extension is limited and the product is being retired; prefer the others |
| **explain.depesz.com / explain.dalibo.com** | Visualising `EXPLAIN (ANALYZE, BUFFERS)` output | Paste the plan text; don't paste sensitive literals |

> [!warning] ⚠️ Production Pitfalls
> GUI tools often open a transaction and leave it **idle in transaction** while you look at results. That holds locks and blocks VACUUM cleanup. Set `idle_in_transaction_session_timeout` for human roles, and use auto-commit in the GUI for production connections.

> [!tip] 💡 Best Practice
> Give humans **read-only** roles on production by default, with a separate, audited role for writes.

### 0.8 Databases, Schemas, Roles and search_path

The hierarchy is: **cluster → databases → schemas → objects**. Roles are **cluster-wide**.

| PostgreSQL | SQL Server equivalent |
|---|---|
| Cluster (one instance) | Instance |
| Database | Database (but **no cross-DB queries** in PG) |
| Schema (`public` by default) | Schema (`dbo` by default) |
| Role with `LOGIN` | Login + User (PG has one concept: a role) |
| Role without `LOGIN` | Database role / group |
| `search_path` | Default schema |

```sql
-- As superuser (postgres)
CREATE ROLE app_owner NOLOGIN;                                   -- owns objects; nobody logs in as it
CREATE ROLE app_rw    NOLOGIN;                                   -- group: read/write
CREATE ROLE app_ro    NOLOGIN;                                   -- group: read only
CREATE ROLE app_api   LOGIN PASSWORD 'change-me' IN ROLE app_rw; -- the application's login
CREATE ROLE ezz       LOGIN PASSWORD 'change-me' IN ROLE app_ro; -- a human

CREATE DATABASE elearning OWNER app_owner
  ENCODING 'UTF8' LC_COLLATE 'C.UTF-8' LC_CTYPE 'C.UTF-8' TEMPLATE template0;

\c elearning
CREATE SCHEMA app AUTHORIZATION app_owner;
REVOKE CREATE ON SCHEMA public FROM PUBLIC;       -- already the default in PG15+
GRANT USAGE ON SCHEMA app TO app_rw, app_ro;

-- Every role finds app objects without qualifying them
ALTER ROLE app_api SET search_path = app, public;
ALTER ROLE ezz     SET search_path = app, public;

SHOW search_path;
SELECT current_user, session_user, current_schema();
```

How `search_path` works: unqualified names are resolved by trying each schema in order. The default is `"$user", public`, so a schema named after the role is searched first. `pg_catalog` is always searched implicitly (first, unless listed explicitly), and `pg_temp` holds temporary tables.

> [!warning] ⚠️ Production Pitfalls
> - **Collation versions.** Databases using libc collations (e.g. `en_US.UTF-8`) depend on the OS glibc. The RHEL 8 → 9 glibc upgrade changed sort order, which **silently corrupts text indexes**. After OS upgrades, `REINDEX` text indexes, or use the `C`/`C.UTF-8` or ICU collations (PG17+ also has the built-in `builtin` provider). Check `pg_database.datcollversion` and the warnings in the log.
> - Objects created in a schema by the wrong role are owned by that role. Use `ALTER DEFAULT PRIVILEGES` (Level 9) and run migrations as the owner role.

> [!tip] 💡 Best Practice
> One application = one database = one or a few schemas. Separate **owner** (migrations), **rw** (app) and **ro** (reporting/humans) roles from day one. Grant to group roles, never directly to login roles.

### 0.9 Level 0 Exercises

1. Find which settings would require a restart if changed, and list the ones that currently have a `pending_restart`.
2. Show the data directory, server version and uptime with one query.
3. Write a `pg_hba.conf` line allowing role `reporting` to connect to database `elearning` from `10.0.5.10` only, over TLS with SCRAM.
4. Use `\gexec` to generate `GRANT SELECT` statements for every table in schema `app` to role `app_ro`.
5. Explain why PostgreSQL needs connection pooling more than SQL Server does.

<details><summary>Solutions</summary>

```sql
-- 1
SELECT name, setting FROM pg_settings WHERE context = 'postmaster' ORDER BY name;
SELECT name, setting FROM pg_settings WHERE pending_restart;

-- 2
SELECT current_setting('data_directory')          AS data_dir,
       version()                                  AS version,
       now() - pg_postmaster_start_time()         AS uptime;
```

```text
# 3
hostssl  elearning  reporting  10.0.5.10/32  scram-sha-256
```

```sql
-- 4
SELECT format('GRANT SELECT ON %I.%I TO app_ro', schemaname, tablename)
FROM pg_tables WHERE schemaname = 'app' \gexec
-- (Better long-term: GRANT SELECT ON ALL TABLES IN SCHEMA app TO app_ro; + ALTER DEFAULT PRIVILEGES)
```

5. Each PostgreSQL connection is a separate OS **process** with its own memory (catalog caches, `work_mem` allocations), and forking/authenticating is relatively expensive. SQL Server multiplexes connections onto a thread pool inside one process. Thousands of mostly idle PG connections waste RAM and increase contention on snapshot computation. A pooler (PgBouncer) multiplexes many client connections onto a few server backends.

</details>

---

## Level 1 - SQL Fundamentals

### 1.1 Data Types

Choosing types correctly is the cheapest performance and correctness win you will ever get.

| Need | Use | Avoid | 🆚 SQL Server |
|---|---|---|---|
| Integer PK | `bigint` (+ IDENTITY) | `int` on tables that may pass 2.1B rows | `BIGINT IDENTITY` |
| Money | `numeric(12,2)` (exact) | `float`/`real` (binary rounding); `money` type (locale-dependent) | `DECIMAL(12,2)` |
| Text | `text` (or `varchar(n)` only if n is a real business rule) | `char(n)` (space-padded) | No `NVARCHAR`: all text is UTF-8 if the DB encoding is UTF8. `text` ≈ `NVARCHAR(MAX)` with no performance penalty |
| Case-insensitive text | `citext` extension, or `lower()` index | — | Default CI collations |
| Boolean | `boolean` | `smallint` flags | `BIT` |
| Point in time | `timestamptz` | `timestamp` (no time zone) for events | `DATETIMEOFFSET` (but PG stores UTC, not the offset) |
| Date only | `date` | — | `DATE` |
| Duration | `interval` | integer seconds | — |
| GUID | `uuid` (16 bytes) | `text` UUIDs (36+ bytes) | `UNIQUEIDENTIFIER` |
| Semi-structured | `jsonb` | `json` (unless you need key order/duplicates preserved) | `NVARCHAR(MAX)` + JSON functions |
| Lists | `text[]`, `int[]` | Comma-separated strings | No arrays (TVPs/STRING_SPLIT) |
| Fixed set of states | `ENUM` or a lookup table / `CHECK` | Free-form text | No enums |
| Intervals of values | `tstzrange`, `daterange`, `int4range` (+ `EXCLUDE`) | Two columns with no constraint | — |
| IP addresses | `inet` / `cidr` | `text` | — |
| Binary | `bytea` | Large blobs in DB at all (prefer object storage) | `VARBINARY(MAX)` |

```sql
-- timestamptz vs timestamp: the most important type lesson
SET timezone = 'Africa/Cairo';
SELECT '2026-03-01 10:00:00+00'::timestamptz;          -- displayed in session TZ: 2026-03-01 12:00:00+02
SELECT '2026-03-01 10:00:00+00'::timestamp;            -- offset silently DROPPED: 2026-03-01 10:00:00

-- timestamptz stores an absolute instant (internally UTC); display depends on the session timezone
SELECT now() AT TIME ZONE 'UTC' AS utc_wall_clock, now() AS instant;

-- numeric vs float for money
SELECT 0.1::float8 + 0.2::float8 = 0.3 AS float_equal,     -- false
       0.1::numeric + 0.2::numeric = 0.3 AS numeric_equal; -- true

-- Arrays
SELECT ARRAY['sql','linux'] @> ARRAY['sql'] AS contains,   -- true
       'devops' = ANY (ARRAY['sql','devops']) AS any_match,
       array_length(ARRAY[1,2,3], 1) AS len,
       unnest(ARRAY['a','b']) AS each_element;

-- Ranges
SELECT tstzrange('2026-01-01', '2026-02-01') @> '2026-01-15'::timestamptz AS in_range,
       daterange('2026-01-01','2026-01-10') && daterange('2026-01-05','2026-01-20') AS overlaps;

-- Enum
CREATE TYPE demo_mood AS ENUM ('sad','ok','happy');
SELECT 'happy'::demo_mood > 'sad'::demo_mood;   -- true: enums sort by declaration order
DROP TYPE demo_mood;

-- UUID (gen_random_uuid() is built in since PG13; uuidv7() is built in from PG18)
SELECT gen_random_uuid();
```

> [!warning] ⚠️ Production Pitfalls
> - **ENUMs**: adding a value (`ALTER TYPE ... ADD VALUE`) is cheap, but **removing or renaming values is painful**, and before PG12 adding a value couldn't run inside a transaction block. For states that change often, use a lookup table with an FK or a `CHECK` constraint.
> - `timestamp without time zone` + servers in different time zones + DST = corrupted analytics. Store `timestamptz`, convert at the edges.
> - `int` PKs running out at 2,147,483,647 is a classic multi-hour outage: converting the column to `bigint` rewrites the table under an exclusive lock.
> - `varchar(50)` → `varchar(100)` is a metadata-only change, but `varchar(100)` → `varchar(50)` rewrites/validates the table.

> [!tip] 💡 Best Practice
> Default to `bigint`, `text`, `timestamptz`, `numeric` for money, `jsonb` for flexible attributes, and `uuid` for externally visible IDs. Keep each column's meaning narrow: a `CHECK` constraint is cheaper than a data clean-up project.

### 1.2 DDL - CREATE, ALTER, DROP

```sql
CREATE TABLE IF NOT EXISTS app.tags (
    id   bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name text NOT NULL UNIQUE
);

ALTER TABLE app.tags ADD COLUMN description text;
ALTER TABLE app.tags ALTER COLUMN description SET DEFAULT '';
ALTER TABLE app.tags RENAME COLUMN description TO summary;
ALTER TABLE app.tags ALTER COLUMN name TYPE varchar(100);  -- may rewrite/scan: see Level 6
ALTER TABLE app.tags DROP COLUMN summary;                  -- metadata-only; space reclaimed later
COMMENT ON TABLE app.tags IS 'Free-form course tags';

-- Transactional DDL: try it, inspect, roll back
BEGIN;
  DROP TABLE app.tags;
  SELECT to_regclass('app.tags');   -- NULL: it's gone... inside this transaction
ROLLBACK;
SELECT to_regclass('app.tags');     -- back

DROP TABLE IF EXISTS app.tags;      -- add CASCADE only when you KNOW what depends on it
```

`ALTER TABLE` lock and rewrite behaviour you must know (details in Level 6):

| Operation | Rewrites table? | Lock |
|---|---|---|
| `ADD COLUMN` (nullable, no default) | No | ACCESS EXCLUSIVE (brief) |
| `ADD COLUMN ... DEFAULT <constant>` (PG11+) | No | ACCESS EXCLUSIVE (brief) |
| `ADD COLUMN ... DEFAULT now()` (stable: evaluated once) | No | ACCESS EXCLUSIVE (brief) |
| `ADD COLUMN ... DEFAULT random()` / `clock_timestamp()` / `gen_random_uuid()` (volatile) | **Yes** | ACCESS EXCLUSIVE for the whole rewrite |
| `ALTER COLUMN TYPE` (most changes) | **Yes** | ACCESS EXCLUSIVE for the whole rewrite |
| `SET NOT NULL` | Full scan (skipped if a validated `CHECK (col IS NOT NULL)` exists, PG12+) | ACCESS EXCLUSIVE |
| `ADD CONSTRAINT ... NOT VALID` then `VALIDATE` | No | Brief, then SHARE UPDATE EXCLUSIVE |
| `DROP COLUMN` | No | ACCESS EXCLUSIVE (brief) |

> [!warning] ⚠️ Production Pitfalls
> Even a "brief" ACCESS EXCLUSIVE lock **queues behind** any long-running query on the table, and **every new query queues behind it**. One `ALTER TABLE` waiting on a 10-minute report can freeze your whole app. Always `SET lock_timeout = '3s'` before DDL in production and retry.

> [!tip] 💡 Best Practice
> Run migrations as the owner role inside a transaction with `lock_timeout` and `statement_timeout` set, and keep each migration small (one concern per migration).

### 1.3 Constraints

```sql
CREATE TABLE app.coupons (
    id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,               -- PK = UNIQUE + NOT NULL
    code        text NOT NULL,
    course_id   bigint REFERENCES app.courses(id) ON DELETE CASCADE,           -- FK (needs courses from 1.5)
    discount    numeric(5,2) NOT NULL CHECK (discount > 0 AND discount <= 100),
    valid       tstzrange NOT NULL,
    max_uses    int CHECK (max_uses IS NULL OR max_uses > 0),
    CONSTRAINT coupons_code_uk UNIQUE (code)
);
```

**UNIQUE and NULLs.** Multiple NULLs are allowed by default because NULL ≠ NULL. In PG15+ you can change that:

```sql
CREATE TABLE app.demo_u (a int, b int, UNIQUE NULLS NOT DISTINCT (a, b));   -- PG15+
DROP TABLE app.demo_u;
```

> 🆚 SQL Server: a `UNIQUE` constraint there allows **only one** NULL. PostgreSQL allows many unless you use `NULLS NOT DISTINCT`.

**EXCLUDE constraints** generalise UNIQUE: "no two rows may satisfy this operator". The classic example is no overlapping bookings:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;   -- lets GiST handle '=' on scalar columns

CREATE TABLE app.live_sessions (
    id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    instructor_id bigint NOT NULL,
    during      tstzrange NOT NULL,
    EXCLUDE USING gist (instructor_id WITH =, during WITH &&)   -- same instructor, overlapping time = rejected
);

INSERT INTO app.live_sessions (instructor_id, during) VALUES (50, '[2026-12-20 10:00+00, 2026-12-20 11:00+00)');
INSERT INTO app.live_sessions (instructor_id, during) VALUES (50, '[2026-12-20 10:30+00, 2026-12-20 11:30+00)');
-- ERROR: conflicting key value violates exclusion constraint
```

**FK actions**: `ON DELETE {NO ACTION | RESTRICT | CASCADE | SET NULL | SET DEFAULT}`. **Deferrable** constraints are checked at commit instead of per statement:

```sql
ALTER TABLE app.coupons
  DROP CONSTRAINT coupons_code_uk,
  ADD CONSTRAINT coupons_code_uk UNIQUE (code) DEFERRABLE INITIALLY IMMEDIATE;

BEGIN;
SET CONSTRAINTS app.coupons_code_uk DEFERRED;   -- e.g. swapping two codes
-- UPDATE ... UPDATE ...
COMMIT;                                         -- checked here
```

> [!warning] ⚠️ Production Pitfalls
> - PostgreSQL does **not** automatically index foreign key columns (neither does SQL Server). Without an index on `child.parent_id`, every `DELETE` on the parent **sequentially scans the child** and takes locks for longer. Index FK columns.
> - `ON DELETE CASCADE` across big tables can delete millions of rows in one transaction. Know your cascade graph.

> [!tip] 💡 Best Practice
> Put business rules in constraints (`CHECK`, `EXCLUDE`, FK, `UNIQUE`). They are enforced for *every* writer, including the hotfix someone runs by hand at 3 a.m. Name constraints explicitly so migrations and error handling can refer to them.

### 1.4 IDENTITY vs SERIAL vs UUID Keys

```sql
-- Legacy: serial = int + sequence + default nextval(); sequence ownership is loose
CREATE TABLE t_serial (id serial PRIMARY KEY);

-- Standard SQL (PG10+): prefer this
CREATE TABLE t_identity (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY);

INSERT INTO t_identity (id) VALUES (42);                         -- ERROR: GENERATED ALWAYS
INSERT INTO t_identity (id) OVERRIDING SYSTEM VALUE VALUES (42); -- explicit override (data migrations)

-- After bulk-loading explicit IDs, move the sequence forward:
SELECT setval(pg_get_serial_sequence('t_identity','id'), (SELECT max(id) FROM t_identity));

DROP TABLE t_serial, t_identity;
```

| | `serial` | `IDENTITY` | `uuid` (v4 random) | `uuid` v7 (time-ordered) |
|---|---|---|---|---|
| Size | 4/8 bytes | 4/8 bytes | 16 bytes | 16 bytes |
| Standard SQL | No | Yes | — | — |
| Protects against manual inserts | No | `ALWAYS`: yes | — | — |
| Generated in app (no round trip) | No | No | Yes | Yes |
| B-tree locality | Excellent | Excellent | **Poor** (random inserts → page splits, cache misses, WAL bloat) | Good |
| Guessable / enumerable | Yes | Yes | No | Partly (timestamp visible) |

> 🆚 SQL Server: `IDENTITY(1,1)` ≈ `GENERATED ... AS IDENTITY`. `NEWSEQUENTIALID()` ≈ UUIDv7. `SCOPE_IDENTITY()` ≈ `INSERT ... RETURNING id`. Sequences may have **gaps** in both systems (rollbacks, caching, crashes). Never rely on gap-free IDs.

> [!tip] 💡 Best Practice
> The pattern used in this guide is `bigint` identity as the internal PK (compact FKs, great locality) plus a `uuid` `public_id` exposed in APIs and URLs. If you need app-generated UUID PKs, use **UUIDv7** (built-in `uuidv7()` in PG18, or generate it in .NET 9+ with `Guid.CreateVersion7()`).

### 1.5 The Running Example Schema and Seed Data

This is the e-learning / e-commerce schema used for the rest of the guide. Run it once as a superuser in the `elearning` database (Docker from 0.4 is fine).

```sql
-- ============ elearning schema (run as postgres in DB elearning) ============
CREATE SCHEMA IF NOT EXISTS app;

-- Extensions first, into public (CREATE EXTENSION installs into the first schema of search_path)
CREATE EXTENSION IF NOT EXISTS citext             SCHEMA public;
CREATE EXTENSION IF NOT EXISTS pg_trgm            SCHEMA public;
CREATE EXTENSION IF NOT EXISTS btree_gist         SCHEMA public;
CREATE EXTENSION IF NOT EXISTS pg_stat_statements SCHEMA public;   -- needs shared_preload_libraries (see 0.4)

SET search_path = app, public;

CREATE TYPE app.user_role      AS ENUM ('student','instructor','admin');
CREATE TYPE app.order_status   AS ENUM ('pending','paid','failed','refunded','cancelled');
CREATE TYPE app.payment_status AS ENUM ('initiated','succeeded','failed','refunded');

CREATE TABLE app.users (
    id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    public_id   uuid        NOT NULL DEFAULT gen_random_uuid() UNIQUE,
    email       citext      NOT NULL UNIQUE,
    full_name   text        NOT NULL,
    role        app.user_role NOT NULL DEFAULT 'student',
    profile     jsonb       NOT NULL DEFAULT '{}',
    is_active   boolean     NOT NULL DEFAULT true,
    created_at  timestamptz NOT NULL DEFAULT now(),
    updated_at  timestamptz NOT NULL DEFAULT now(),
    deleted_at  timestamptz
);

CREATE TABLE app.courses (
    id            bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    instructor_id bigint      NOT NULL REFERENCES app.users(id),
    title         text        NOT NULL,
    slug          text        NOT NULL UNIQUE,
    description   text,
    price         numeric(12,2) NOT NULL CHECK (price >= 0),
    currency      char(3)     NOT NULL DEFAULT 'USD',
    tags          text[]      NOT NULL DEFAULT '{}',
    level         smallint    CHECK (level BETWEEN 1 AND 5),
    published_at  timestamptz,
    created_at    timestamptz NOT NULL DEFAULT now(),
    updated_at    timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX courses_instructor_idx ON app.courses (instructor_id);

CREATE TABLE app.enrollments (
    user_id      bigint      NOT NULL REFERENCES app.users(id),
    course_id    bigint      NOT NULL REFERENCES app.courses(id),
    enrolled_at  timestamptz NOT NULL DEFAULT now(),
    progress_pct numeric(5,2) NOT NULL DEFAULT 0 CHECK (progress_pct BETWEEN 0 AND 100),
    completed_at timestamptz,
    PRIMARY KEY (user_id, course_id)
);
CREATE INDEX enrollments_course_idx ON app.enrollments (course_id);

CREATE TABLE app.orders (
    id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id      bigint      NOT NULL REFERENCES app.users(id),
    status       app.order_status NOT NULL DEFAULT 'pending',
    total_amount numeric(12,2) NOT NULL CHECK (total_amount >= 0),
    currency     char(3)     NOT NULL DEFAULT 'USD',
    created_at   timestamptz NOT NULL DEFAULT now(),
    updated_at   timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX orders_user_created_idx ON app.orders (user_id, created_at DESC);

CREATE TABLE app.order_items (
    order_id   bigint NOT NULL REFERENCES app.orders(id) ON DELETE CASCADE,
    course_id  bigint NOT NULL REFERENCES app.courses(id),
    unit_price numeric(12,2) NOT NULL CHECK (unit_price >= 0),
    PRIMARY KEY (order_id, course_id)
);
CREATE INDEX order_items_course_idx ON app.order_items (course_id);

CREATE TABLE app.payments (
    id              bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id        bigint      NOT NULL REFERENCES app.orders(id),
    provider        text        NOT NULL,             -- 'paymob', 'stripe', ...
    provider_ref    text,                             -- provider's transaction id
    idempotency_key uuid        NOT NULL UNIQUE,
    amount          numeric(12,2) NOT NULL CHECK (amount > 0),
    status          app.payment_status NOT NULL DEFAULT 'initiated',
    raw_response    jsonb,
    created_at      timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT payments_provider_ref_uk UNIQUE (provider, provider_ref)
);
CREATE INDEX payments_order_idx ON app.payments (order_id);
```

Seed realistic volumes (≈ 100k users, 5k courses, 500k enrollments, 300k orders) so that plans in Level 4 look like production:

```sql
-- Users: every 50th user is an instructor (ids 50, 100, ... 100000)
INSERT INTO app.users (email, full_name, role, profile, created_at)
SELECT 'user' || g || '@example.com',
       'User ' || g,
       (CASE WHEN g % 50 = 0 THEN 'instructor' ELSE 'student' END)::app.user_role,
       jsonb_build_object(
           'country', (ARRAY['EG','US','DE','IN','BR'])[1 + g % 5],
           'marketing_opt_in', g % 3 = 0,
           'interests', jsonb_build_array((ARRAY['sql','dotnet','linux','devops','ai'])[1 + g % 5]))
     , now() - (g % 1000) * interval '1 day'
FROM generate_series(1, 100000) AS g;

INSERT INTO app.courses (instructor_id, title, slug, description, price, tags, level, published_at)
SELECT 50 * (1 + g % 2000),
       'Course ' || g || ' - ' || (ARRAY['PostgreSQL','ASP.NET Core','Linux Admin','Kubernetes','Machine Learning'])[1 + g % 5],
       'course-' || g,
       'Learn ' || (ARRAY['indexes and query tuning','minimal APIs and EF Core','systemd and SELinux','operators and helm','embeddings and vectors'])[1 + g % 5],
       round((random() * 200)::numeric, 2),
       ARRAY[(ARRAY['sql','dotnet','linux','devops','ai'])[1 + g % 5]],
       1 + g % 5,
       CASE WHEN g % 10 = 0 THEN NULL ELSE now() - (g % 365) * interval '1 day' END
FROM generate_series(1, 5000) AS g;

INSERT INTO app.enrollments (user_id, course_id, enrolled_at, progress_pct, completed_at)
SELECT u, c, now() - random() * interval '365 days', p,
       CASE WHEN p = 100 THEN now() - random() * interval '30 days' END
FROM (
    SELECT 1 + (random() * 99999)::int AS u,
           1 + (random() * 4999)::int  AS c,
           LEAST(100, round((random() * 110)::numeric, 2)) AS p
    FROM generate_series(1, 500000)
) s
ON CONFLICT DO NOTHING;

INSERT INTO app.orders (user_id, status, total_amount, created_at)
SELECT 1 + (random() * 99999)::int,
       (ARRAY['pending','paid','paid','paid','failed','refunded'])[1 + floor(random() * 6)::int]::app.order_status,
       round((random() * 300)::numeric, 2),
       now() - random() * interval '730 days'
FROM generate_series(1, 300000);

INSERT INTO app.order_items (order_id, course_id, unit_price)
SELECT o.id, 1 + (o.id % 5000), o.total_amount FROM app.orders o;

INSERT INTO app.payments (order_id, provider, provider_ref, idempotency_key, amount, status, created_at)
SELECT id, 'paymob', 'txn_' || id, gen_random_uuid(), total_amount, 'succeeded', created_at + interval '1 minute'
FROM app.orders
WHERE status = 'paid' AND total_amount > 0;

ANALYZE;   -- refresh planner statistics after bulk loads

SELECT relname, n_live_tup, pg_size_pretty(pg_total_relation_size(relid)) AS total_size
FROM pg_stat_user_tables WHERE schemaname = 'app' ORDER BY pg_total_relation_size(relid) DESC;
```

> [!tip] 💡 Best Practice
> `generate_series` + `random()` is the fastest way to reproduce a performance problem locally. Always test query plans against **production-like row counts**, because the planner picks completely different strategies for 1,000 vs 10,000,000 rows.

### 1.6 DML - INSERT, UPDATE, DELETE and RETURNING

```sql
-- Multi-row insert + RETURNING (≈ OUTPUT INSERTED.* in SQL Server)
INSERT INTO app.users (email, full_name, role)
VALUES ('ezz@example.com', 'Ezz Eldine', 'admin'),
       ('sara@example.com', 'Sara Ali', 'instructor')
RETURNING id, public_id, created_at;

-- INSERT ... SELECT
INSERT INTO app.enrollments (user_id, course_id)
SELECT u.id, 1 FROM app.users u WHERE u.email = 'ezz@example.com'
ON CONFLICT DO NOTHING;

-- UPDATE with a join: PostgreSQL uses UPDATE ... FROM (not UPDATE ... JOIN)
UPDATE app.orders o
SET    status = 'refunded', updated_at = now()
FROM   app.payments p
WHERE  p.order_id = o.id
  AND  p.status   = 'refunded'
  AND  o.status  <> 'refunded'
RETURNING o.id, o.status;

-- DELETE with a join: DELETE ... USING
DELETE FROM app.enrollments e
USING app.users u
WHERE e.user_id = u.id AND u.deleted_at IS NOT NULL
RETURNING e.*;

-- Data-modifying CTE: move rows atomically, in one statement
WITH moved AS (
    DELETE FROM app.orders
    WHERE status = 'cancelled' AND created_at < now() - interval '2 years'
    RETURNING *
)
SELECT count(*) FROM moved;     -- in Level 6 we INSERT these into an archive table instead

-- Fast bulk load: COPY (server-side file) or \copy (client-side file)
-- \copy app.users (email, full_name) FROM 'users.csv' WITH (FORMAT csv, HEADER true)
-- PG17+: COPY ... WITH (ON_ERROR ignore) skips rows with type-conversion errors
```

> 🆚 SQL Server: `TOP (n)` in `UPDATE`/`DELETE` doesn't exist. Use `WHERE id IN (SELECT id ... LIMIT n)` or `ctid` tricks (see batching in Level 6). `TRUNCATE` is transactional in PostgreSQL and can be rolled back.

> [!warning] ⚠️ Production Pitfalls
> - An `UPDATE`/`DELETE` of millions of rows in one transaction creates millions of dead tuples, a huge WAL spike (replicas lag), and holds row locks until commit. **Batch it** (Level 6).
> - `UPDATE ... FROM` with a join that matches **multiple** source rows updates the target row with an **arbitrary** one of them. No error is raised, unlike `MERGE`.

> [!tip] 💡 Best Practice
> Always use `RETURNING` instead of a follow-up `SELECT`. It saves a round trip and is race-free. For ad-hoc production fixes: `BEGIN;` → statement with `RETURNING` → check → `COMMIT`.

### 1.7 UPSERT with ON CONFLICT

```sql
-- Insert or update progress for an enrollment
INSERT INTO app.enrollments AS e (user_id, course_id, progress_pct)
VALUES (1, 10, 35.5)
ON CONFLICT (user_id, course_id)                 -- needs a unique index/constraint on exactly these columns
DO UPDATE SET progress_pct = GREATEST(e.progress_pct, EXCLUDED.progress_pct),   -- EXCLUDED = proposed row
              completed_at = CASE WHEN EXCLUDED.progress_pct = 100 THEN now() ELSE e.completed_at END
WHERE e.progress_pct < EXCLUDED.progress_pct     -- skip no-op updates (avoids dead tuples)
RETURNING *;

-- Idempotent insert: ignore duplicates
INSERT INTO app.payments (order_id, provider, idempotency_key, amount)
VALUES (1, 'paymob', '7b0a0c8e-3a55-4b8c-9b2f-0a6f0c1d2e3f', 10.00)
ON CONFLICT (idempotency_key) DO NOTHING
RETURNING id;          -- returns NO row if it already existed — handle that in the app

-- Conflict on a named constraint
INSERT INTO app.payments (order_id, provider, provider_ref, idempotency_key, amount)
VALUES (1, 'paymob', 'txn_1', gen_random_uuid(), 10.00)
ON CONFLICT ON CONSTRAINT payments_provider_ref_uk DO NOTHING;
```

> 🆚 SQL Server: `ON CONFLICT` is **atomic and race-free** without the `HOLDLOCK`/`SERIALIZABLE` hints that a T-SQL `MERGE` upsert needs.

> [!warning] ⚠️ Production Pitfalls
> - `ON CONFLICT DO UPDATE` **cannot update the same row twice in one statement**. Deduplicate the source rows first, otherwise you get `ON CONFLICT DO UPDATE command cannot affect row a second time`.
> - Each conflicting `INSERT` still **consumes a sequence value**. High-conflict upsert loops burn through `int` identities surprisingly fast.

> [!tip] 💡 Best Practice
> Use `ON CONFLICT` for single-table upserts and idempotency. Use `MERGE` for multi-branch sync logic.

### 1.8 MERGE

`MERGE` is PG15+. PG17 adds `RETURNING` and `WHEN NOT MATCHED BY SOURCE`.

```sql
-- Sync course prices from a staging table
CREATE TEMP TABLE price_feed (slug text PRIMARY KEY, price numeric(12,2));
INSERT INTO price_feed VALUES ('course-1', 49.99), ('course-2', 0), ('course-999999', 10);

MERGE INTO app.courses AS c
USING price_feed AS f
   ON c.slug = f.slug
WHEN MATCHED AND f.price = 0 THEN
     UPDATE SET price = 0, tags = array_append(c.tags, 'free'), updated_at = now()
WHEN MATCHED AND c.price <> f.price THEN
     UPDATE SET price = f.price, updated_at = now()
WHEN NOT MATCHED THEN
     DO NOTHING                     -- we don't create courses from a price feed
RETURNING merge_action(), c.slug, c.price;   -- PG17+
```

> [!warning] ⚠️ Production Pitfalls
> - Unlike `ON CONFLICT`, `MERGE` in READ COMMITTED **can fail with a unique violation** if a concurrent transaction inserts the same key between the match check and the insert. For concurrent upserts of single rows, `ON CONFLICT` is the safe choice.
> - If a target row matches more than one source row, `MERGE` raises an error, which is good. Make the source unique.

> [!tip] 💡 Best Practice
> Use `MERGE` for batch synchronisation (ETL, staging → live) run by one writer at a time, ideally holding an advisory lock (Level 5).

### 1.9 SELECT, Filtering and Sorting

```sql
SELECT c.id, c.title, c.price
FROM   app.courses c
WHERE  c.published_at IS NOT NULL
  AND  c.price BETWEEN 10 AND 50
  AND  c.tags && ARRAY['sql','linux']        -- array overlap
  AND  c.title ILIKE '%postgres%'            -- case-insensitive LIKE (pg_trgm index helps, Level 11)
ORDER  BY c.price DESC NULLS LAST, c.id
LIMIT  20;

-- IS DISTINCT FROM: NULL-safe comparison
SELECT count(*) FROM app.courses WHERE level IS DISTINCT FROM 3;   -- includes NULL levels

-- CASE, COALESCE, NULLIF
SELECT title,
       CASE WHEN price = 0 THEN 'free' WHEN price < 50 THEN 'cheap' ELSE 'premium' END AS bucket,
       COALESCE(description, '(no description)') AS descr,
       100 / NULLIF(level, 0) AS safe_div
FROM app.courses LIMIT 5;

-- Casting: :: (Postgres) or CAST(x AS type) (standard)
SELECT '42'::int + 1, CAST('2026-12-17' AS date), now()::date;
```

> 🆚 SQL Server: use `LIMIT n` / `FETCH FIRST n ROWS ONLY` instead of `TOP n`, `||` instead of `+` for string concatenation (and `NULL || 'x'` is NULL; use `concat()` to ignore NULLs), and `COALESCE` instead of `ISNULL`. Standard `LIKE` is case-sensitive, so use `ILIKE`.

> [!warning] ⚠️ Production Pitfalls
> - `NOT IN (subquery)` returns **no rows** if the subquery yields a single NULL. Use `NOT EXISTS`.
> - Without `ORDER BY`, row order is **undefined** and changes after VACUUM, updates or a parallel plan. Never rely on "insertion order".

> [!tip] 💡 Best Practice
> Make every `ORDER BY` used for paging **deterministic** by adding a unique tie-breaker column such as `id`.

### 1.10 Pagination - OFFSET vs Keyset

`OFFSET 100000` means "produce 100,020 rows and throw away 100,000", so it gets slower the deeper you go. **Keyset (seek) pagination** remembers the last row seen instead:

```sql
-- Page 1
SELECT id, user_id, total_amount, created_at
FROM app.orders
WHERE user_id = 42
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- Next page: pass the last row's (created_at, id) from the previous page
SELECT id, user_id, total_amount, created_at
FROM app.orders
WHERE user_id = 42
  AND (created_at, id) < ('2026-06-01 10:00:00+00', 123456)   -- row-value comparison
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- Supporting index (column order and sort direction match the ORDER BY)
CREATE INDEX orders_user_created_id_idx ON app.orders (user_id, created_at DESC, id DESC);
```

| | OFFSET/LIMIT | Keyset |
|---|---|---|
| Deep page cost | O(offset) — grows linearly | O(log n) — constant |
| Jump to page 57 | Yes | No (only next/prev) |
| Stable under concurrent inserts | No (rows shift, duplicates/skips) | Yes |
| Good for | Admin UIs, small tables | APIs, infinite scroll, exports, batch jobs |

> [!warning] ⚠️ Production Pitfalls
> `SELECT count(*)` for "total pages" on a big table is a full scan in PostgreSQL. There is no stored row count, because MVCC means visibility differs per transaction. Use an estimate (`reltuples` from `pg_class`) or don't show totals.

> [!tip] 💡 Best Practice
> Return an opaque cursor (base64 of `created_at|id`) from your API instead of page numbers. EF Core supports this with `.Where(o => o.CreatedAt < lastTs || (o.CreatedAt == lastTs && o.Id < lastId))`, and Npgsql's EF provider also has `EF.Functions.GreaterThan(ValueTuple...)` for row-value comparisons.

### 1.11 Joins Including LATERAL

```sql
-- INNER / LEFT / RIGHT / FULL / CROSS as in SQL Server
SELECT u.email, o.id AS order_id
FROM app.users u
LEFT JOIN app.orders o ON o.user_id = u.id AND o.status = 'paid'   -- filter in ON keeps users without paid orders
WHERE u.id <= 100;

-- Anti-join: users who never ordered (prefer NOT EXISTS over NOT IN / LEFT JOIN ... IS NULL)
SELECT u.id, u.email
FROM app.users u
WHERE NOT EXISTS (SELECT 1 FROM app.orders o WHERE o.user_id = u.id)
LIMIT 10;

-- Semi-join: instructors who have at least one published course
SELECT u.id, u.full_name
FROM app.users u
WHERE u.role = 'instructor'
  AND EXISTS (SELECT 1 FROM app.courses c WHERE c.instructor_id = u.id AND c.published_at IS NOT NULL)
LIMIT 10;

-- LATERAL: "for each row on the left, run this subquery" (≈ CROSS/OUTER APPLY in SQL Server)
-- Top-3 most recent orders per user
SELECT u.id, u.email, r.id AS order_id, r.created_at
FROM app.users u
CROSS JOIN LATERAL (
    SELECT o.id, o.created_at
    FROM app.orders o
    WHERE o.user_id = u.id
    ORDER BY o.created_at DESC
    LIMIT 3
) r
WHERE u.id BETWEEN 1 AND 50;

-- LEFT JOIN LATERAL ... ON true keeps users with no orders (≈ OUTER APPLY)
SELECT u.id, last_o.created_at AS last_order_at
FROM app.users u
LEFT JOIN LATERAL (
    SELECT created_at FROM app.orders o WHERE o.user_id = u.id ORDER BY created_at DESC LIMIT 1
) last_o ON true
WHERE u.id <= 20;

-- Set-returning function in LATERAL: one row per tag
SELECT c.id, t.tag
FROM app.courses c
CROSS JOIN LATERAL unnest(c.tags) AS t(tag)
WHERE c.id <= 5;
```

> [!warning] ⚠️ Production Pitfalls
> - A `WHERE right_table.col = x` clause after a `LEFT JOIN` silently turns it into an INNER JOIN. Put the filter in `ON`.
> - `LATERAL` with `LIMIT` is fast only when an index supports the inner `WHERE ... ORDER BY` (here `orders (user_id, created_at DESC)`); otherwise it's N sorts.

> [!tip] 💡 Best Practice
> "Top-N per group" → `LATERAL` + index (when groups are few or selected) or `ROW_NUMBER()` (when you need all groups; Level 2).

### 1.12 GROUP BY, HAVING, Aggregates and FILTER

```sql
-- Revenue per month with FILTER (cleaner than SUM(CASE WHEN ...))
SELECT date_trunc('month', created_at)                         AS month,
       count(*)                                                AS orders,
       count(*)       FILTER (WHERE status = 'paid')           AS paid_orders,
       sum(total_amount) FILTER (WHERE status = 'paid')        AS revenue,
       round(avg(total_amount) FILTER (WHERE status = 'paid'), 2) AS avg_ticket
FROM app.orders
WHERE created_at >= now() - interval '12 months'
GROUP BY 1
ORDER BY 1;

-- HAVING filters groups
SELECT c.instructor_id, count(*) AS courses, sum(c.price) AS catalog_value
FROM app.courses c
GROUP BY c.instructor_id
HAVING count(*) >= 3
ORDER BY catalog_value DESC
LIMIT 10;

-- Useful aggregates
SELECT string_agg(title, ', ' ORDER BY title)             AS titles,      -- ≈ STRING_AGG
       array_agg(DISTINCT level ORDER BY level)           AS levels,
       jsonb_agg(jsonb_build_object('id', id, 'price', price)) AS as_json,
       bool_or(price = 0)                                 AS has_free,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY price) AS median_price,
       mode() WITHIN GROUP (ORDER BY level)               AS most_common_level
FROM app.courses
WHERE instructor_id = 50;
```

> 🆚 SQL Server: PostgreSQL allows selecting non-aggregated columns when you `GROUP BY` the table's **primary key** (functional dependency). `GROUP BY 1` (by position) also works.

> [!warning] ⚠️ Production Pitfalls
> `count(DISTINCT x)` over millions of rows sorts everything and can spill to disk (`temp_files` in logs). For dashboards, consider approximate counting (HyperLogLog extension) or pre-aggregated tables.

> [!tip] 💡 Best Practice
> Prefer `FILTER (WHERE ...)` for conditional aggregates. It's readable, and it's standard SQL.

### 1.13 Level 1 Exercises

1. Write a query returning, for each course, the number of enrollments and the completion rate (%), only for courses with ≥ 100 enrollments, best completion rate first.
2. Upsert a user by email: insert if new; if it exists, update `full_name` only if it actually changed. Return the id and whether it was an insert.
3. Get the 2 most recent **paid** orders for users 1–10, including users who have none.
4. Implement keyset pagination over `app.courses` ordered by `price DESC, id ASC`.
5. Add a constraint so that a payment's `amount` can never exceed 100,000 without locking the table for a long time.

<details><summary>Solutions</summary>

```sql
-- 1
SELECT c.id, c.title,
       count(*) AS enrollments,
       round(100.0 * count(*) FILTER (WHERE e.completed_at IS NOT NULL) / count(*), 2) AS completion_rate
FROM app.courses c
JOIN app.enrollments e ON e.course_id = c.id
GROUP BY c.id
HAVING count(*) >= 100
ORDER BY completion_rate DESC;

-- 2  (xmax = 0 is a well-known trick: true for freshly inserted rows)
INSERT INTO app.users AS u (email, full_name)
VALUES ('ezz@example.com', 'Ezz Reda')
ON CONFLICT (email) DO UPDATE
   SET full_name = EXCLUDED.full_name, updated_at = now()
   WHERE u.full_name IS DISTINCT FROM EXCLUDED.full_name
RETURNING id, (xmax = 0) AS inserted;
-- Note: if nothing changed, no row is returned at all (the WHERE suppressed the update).

-- 3
SELECT u.id, o.id AS order_id, o.created_at
FROM app.users u
LEFT JOIN LATERAL (
   SELECT id, created_at FROM app.orders
   WHERE user_id = u.id AND status = 'paid'
   ORDER BY created_at DESC LIMIT 2
) o ON true
WHERE u.id BETWEEN 1 AND 10
ORDER BY u.id, o.created_at DESC;

-- 4  (mixed directions: row comparison doesn't work directly; expand it)
SELECT id, title, price FROM app.courses
WHERE price < 49.99 OR (price = 49.99 AND id > 1234)
ORDER BY price DESC, id ASC
LIMIT 20;
-- index: CREATE INDEX ON app.courses (price DESC, id ASC);

-- 5
SET lock_timeout = '3s';
ALTER TABLE app.payments ADD CONSTRAINT payments_amount_max_ck CHECK (amount <= 100000) NOT VALID;
ALTER TABLE app.payments VALIDATE CONSTRAINT payments_amount_max_ck;   -- scans without blocking writes
```

</details>

---

## Level 2 - Intermediate SQL

### 2.1 Subqueries

```sql
-- Scalar subquery (must return 0 or 1 row)
SELECT c.id, c.title,
       (SELECT count(*) FROM app.enrollments e WHERE e.course_id = c.id) AS students
FROM app.courses c
WHERE c.id <= 10;

-- IN / EXISTS / ANY / ALL
SELECT * FROM app.courses WHERE instructor_id IN (SELECT id FROM app.users WHERE profile->>'country' = 'EG') LIMIT 5;
SELECT * FROM app.courses WHERE price > ALL (SELECT price FROM app.courses WHERE level = 1) LIMIT 5;

-- Derived table (subquery in FROM) — must have an alias
SELECT bucket, count(*)
FROM (SELECT width_bucket(price, 0, 200, 4) AS bucket FROM app.courses) t
GROUP BY bucket ORDER BY bucket;
```

> [!warning] ⚠️ Production Pitfalls
> A correlated scalar subquery in the `SELECT` list runs **once per output row**. On 10 rows that's fine; on a 1M-row export it's 1M index lookups. Rewrite as a `JOIN` + `GROUP BY` or `LATERAL`.

> [!tip] 💡 Best Practice
> Use `EXISTS` for "is there at least one" checks. The planner turns it into a semi-join and stops at the first match.

### 2.2 CTEs

```sql
WITH paid AS (
    SELECT user_id, sum(total_amount) AS spent
    FROM app.orders
    WHERE status = 'paid'
    GROUP BY user_id
), top_spenders AS (
    SELECT user_id, spent FROM paid ORDER BY spent DESC LIMIT 10
)
SELECT u.email, t.spent
FROM top_spenders t JOIN app.users u ON u.id = t.user_id
ORDER BY t.spent DESC;
```

**CTE materialization (PG12+).** A CTE that is referenced **once** and has no side effects is **inlined** into the main query, so the planner optimises across it. A CTE referenced more than once is computed once and stored (an "optimisation fence"). You can control this explicitly:

```sql
WITH recent AS NOT MATERIALIZED (           -- force inlining: filters get pushed down into it
    SELECT * FROM app.orders WHERE created_at > now() - interval '30 days'
)
SELECT * FROM recent WHERE user_id = 42;

WITH expensive AS MATERIALIZED (            -- force computing once (e.g. reused, or to stop a bad plan)
    SELECT course_id, count(*) AS n FROM app.enrollments GROUP BY course_id
)
SELECT * FROM expensive WHERE n > 200;
```

> 🆚 SQL Server: T-SQL CTEs are always inlined (re-evaluated per reference). PostgreSQL before 12 always materialized them, which is why old blog posts call CTEs "slow".

> [!warning] ⚠️ Production Pitfalls
> Data-modifying CTEs (`WITH x AS (DELETE ... RETURNING ...)`) all see the **same snapshot**. Two CTEs cannot see each other's changes to the same table, and updating the same row twice in one statement has unpredictable results.

> [!tip] 💡 Best Practice
> Use CTEs for readability. If a plan regressed after an upgrade from PG ≤ 11, check whether a CTE is now inlined and add `MATERIALIZED` where you need the fence.

### 2.3 Recursive CTEs for Hierarchies

Add a category tree to the schema:

```sql
CREATE TABLE app.categories (
    id        bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    parent_id bigint REFERENCES app.categories(id),
    name      text NOT NULL
);
CREATE INDEX categories_parent_idx ON app.categories (parent_id);

INSERT INTO app.categories (parent_id, name) VALUES
 (NULL, 'Engineering'),         -- 1
 (1,    'Databases'),           -- 2
 (2,    'PostgreSQL'),          -- 3
 (3,    'Performance'),         -- 4
 (1,    'DevOps'),              -- 5
 (5,    'Linux'),               -- 6
 (NULL, 'Business');            -- 7

-- Walk down from a root: full subtree with depth and path
WITH RECURSIVE tree AS (
    SELECT id, parent_id, name, 1 AS depth, ARRAY[id] AS path, name::text AS breadcrumb
    FROM app.categories WHERE parent_id IS NULL
  UNION ALL
    SELECT c.id, c.parent_id, c.name, t.depth + 1, t.path || c.id, t.breadcrumb || ' > ' || c.name
    FROM app.categories c
    JOIN tree t ON c.parent_id = t.id
    WHERE t.depth < 20                         -- safety net against runaway recursion
)
SELECT repeat('  ', depth - 1) || name AS indented, breadcrumb, path
FROM tree ORDER BY path;

-- Walk up: ancestors of 'Performance'
WITH RECURSIVE up AS (
    SELECT id, parent_id, name FROM app.categories WHERE name = 'Performance'
  UNION ALL
    SELECT c.id, c.parent_id, c.name FROM app.categories c JOIN up ON c.id = up.parent_id
)
SELECT * FROM up;

-- PG14+: built-in cycle detection and ordering
WITH RECURSIVE tree AS (
    SELECT id, parent_id, name FROM app.categories WHERE parent_id IS NULL
  UNION ALL
    SELECT c.id, c.parent_id, c.name FROM app.categories c JOIN tree t ON c.parent_id = t.id
) SEARCH DEPTH FIRST BY id SET ordercol
  CYCLE id SET is_cycle USING cycle_path
SELECT * FROM tree ORDER BY ordercol;

-- Generating series with recursion (e.g. calendar)
WITH RECURSIVE d(day) AS (
    SELECT date '2026-12-01'
  UNION ALL
    SELECT day + 1 FROM d WHERE day < date '2026-12-31'
)
SELECT day FROM d;   -- (generate_series is simpler; this shows the mechanics)
```

> [!warning] ⚠️ Production Pitfalls
> Bad data with a cycle (A → B → A) makes a recursive CTE run until it hits memory/disk limits. Always add a depth limit or `CYCLE` detection when the data is user-editable.

> [!tip] 💡 Best Practice
> For deep, read-heavy trees, look at the `ltree` extension (materialized paths, GiST-indexable `@>`/`<@` queries) or a closure table. Recursive CTEs are perfect for moderate trees.

### 2.4 Window Functions

Window functions compute over a set of rows **related to the current row** without collapsing rows the way `GROUP BY` does.

```sql
-- Ranking per partition
SELECT instructor_id, id, title, price,
       row_number() OVER w AS rn,          -- 1,2,3,4 (unique)
       rank()       OVER w AS rnk,         -- 1,2,2,4 (gaps on ties)
       dense_rank() OVER w AS drnk,        -- 1,2,2,3
       ntile(4)     OVER w AS quartile
FROM app.courses
WHERE instructor_id IN (50, 100)
WINDOW w AS (PARTITION BY instructor_id ORDER BY price DESC);

-- Top-N per group (all groups)
SELECT * FROM (
    SELECT c.*, row_number() OVER (PARTITION BY instructor_id ORDER BY price DESC) AS rn
    FROM app.courses c
) x WHERE rn <= 3 LIMIT 30;

-- LAG / LEAD: compare with previous/next row (time between a user's orders)
SELECT user_id, id, created_at,
       created_at - lag(created_at) OVER (PARTITION BY user_id ORDER BY created_at) AS since_prev,
       lead(total_amount) OVER (PARTITION BY user_id ORDER BY created_at)            AS next_amount
FROM app.orders
WHERE user_id = 42;

-- Running total and moving average with explicit frames
SELECT day, revenue,
       sum(revenue) OVER (ORDER BY day ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total,
       round(avg(revenue) OVER (ORDER BY day ROWS BETWEEN 6 PRECEDING AND CURRENT ROW), 2) AS ma_7d,
       revenue - first_value(revenue) OVER (ORDER BY day) AS vs_first_day
FROM (
    SELECT created_at::date AS day, sum(total_amount) AS revenue
    FROM app.orders
    WHERE status = 'paid' AND created_at >= now() - interval '60 days'
    GROUP BY 1
) d
ORDER BY day;

-- Share of total
SELECT status, count(*) AS n,
       round(100.0 * count(*) / sum(count(*)) OVER (), 2) AS pct
FROM app.orders GROUP BY status;
```

Frame modes:

| Mode | Meaning | Example |
|---|---|---|
| `ROWS` | Physical rows | `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW` = last 7 rows |
| `RANGE` | Value range of the ORDER BY column; peers (ties) are included | `RANGE BETWEEN interval '7 days' PRECEDING AND CURRENT ROW` |
| `GROUPS` | Groups of peers (PG11+) | `GROUPS BETWEEN 1 PRECEDING AND CURRENT ROW` |

> [!warning] ⚠️ Production Pitfalls
> - The **default frame** with `ORDER BY` is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. Ties are included, so a "running total" jumps by the sum of all tied rows at once, and `last_value()` returns the current row's last peer rather than the partition's last row. Write frames explicitly.
> - Window functions run **after** `WHERE`, so you can't filter on them directly. Wrap them in a subquery or CTE.

> [!tip] 💡 Best Practice
> Name windows with the `WINDOW` clause when several functions share one. An index matching `PARTITION BY ... ORDER BY ...` can avoid the sort.

### 2.5 Views

```sql
CREATE OR REPLACE VIEW app.v_published_courses AS
SELECT c.id, c.slug, c.title, c.price, u.full_name AS instructor
FROM app.courses c
JOIN app.users u ON u.id = c.instructor_id
WHERE c.published_at IS NOT NULL;

-- Simple single-table views are automatically updatable
CREATE OR REPLACE VIEW app.v_active_users AS
SELECT id, email, full_name, role FROM app.users WHERE deleted_at IS NULL
WITH CHECK OPTION;     -- inserts/updates through the view must satisfy its WHERE

-- PG15+: run the view with the *caller's* privileges (important with RLS)
ALTER VIEW app.v_published_courses SET (security_invoker = true);
```

> [!warning] ⚠️ Production Pitfalls
> - `CREATE OR REPLACE VIEW` can only **add columns at the end**. It can't rename or drop them, or change their types. Changing a view means `DROP` + `CREATE` (and re-granting), and dependent views block dropping. Keep view stacks shallow.
> - By default a view runs with its **owner's** privileges, so it can bypass RLS on the underlying tables. Use `security_invoker = true` on PG15+.

> [!tip] 💡 Best Practice
> Use views as a **stable API** for reporting users and BI tools, so you can refactor tables underneath.

### 2.6 Materialized Views and Refresh Strategies

A materialized view stores the query result physically. It's great for expensive dashboards, but the data is only as fresh as the last refresh.

```sql
CREATE MATERIALIZED VIEW app.mv_course_stats AS
SELECT c.id AS course_id,
       count(e.user_id)                                        AS enrollments,
       count(e.completed_at)                                   AS completions,
       round(avg(e.progress_pct), 2)                           AS avg_progress,
       max(e.enrolled_at)                                      AS last_enrollment
FROM app.courses c
LEFT JOIN app.enrollments e ON e.course_id = c.id
GROUP BY c.id
WITH DATA;

-- A UNIQUE index is REQUIRED for CONCURRENTLY
CREATE UNIQUE INDEX mv_course_stats_pk ON app.mv_course_stats (course_id);

REFRESH MATERIALIZED VIEW app.mv_course_stats;               -- blocks readers (ACCESS EXCLUSIVE) during refresh
REFRESH MATERIALIZED VIEW CONCURRENTLY app.mv_course_stats;  -- readers keep reading old data; slower; needs unique index
```

| Strategy | How | Trade-off |
|---|---|---|
| Scheduled full refresh | `pg_cron` every N minutes with `CONCURRENTLY` | Simple; staleness = interval; whole query re-run each time |
| Refresh on demand | App/ETL triggers after a batch load | Fresh after loads; refreshes can pile up |
| Summary table + triggers | Maintain counts incrementally (Level 6 counters) | Always fresh; adds write overhead and hot-row risk |
| Incremental view maintenance | `pg_ivm` extension | Not in core; check your platform supports it |

```sql
-- With pg_cron (Level 11)
SELECT cron.schedule('refresh-course-stats', '*/10 * * * *',
  $$REFRESH MATERIALIZED VIEW CONCURRENTLY app.mv_course_stats$$);
```

> [!warning] ⚠️ Production Pitfalls
> - Two overlapping `REFRESH ... CONCURRENTLY` runs queue up behind each other. If a refresh takes longer than its schedule interval, you get a permanent backlog. Monitor refresh duration.
> - `CONCURRENTLY` computes a diff and generates dead tuples in the MV. If it changes a large share of the rows, a plain refresh at a quiet time can be cheaper.

> [!tip] 💡 Best Practice
> Add a `refreshed_at` column (`now() AS refreshed_at` in the query) so dashboards can show staleness, and alert if it gets too old.

### 2.7 JSONB Deep Dive

`jsonb` is stored as a decomposed binary format: keys are de-duplicated and sorted, it is fast to query and it can be indexed. Plain `json` is stored as text and re-parsed on every access.

```sql
-- Operators
SELECT profile -> 'interests'          AS json_value,      -- jsonb
       profile ->> 'country'           AS text_value,      -- text
       profile #>> '{interests,0}'     AS first_interest,  -- path → text
       profile ? 'country'             AS has_key,
       profile ?| ARRAY['phone','country'] AS any_key,
       profile @> '{"country":"EG"}'   AS contains          -- containment (indexable)
FROM app.users WHERE id = 5;

-- Modify
UPDATE app.users
SET profile = jsonb_set(profile, '{preferences,theme}', '"dark"', true)    -- create_missing = true
          || '{"beta": true}'                                               -- merge (top level)
WHERE id = 5
RETURNING profile;

UPDATE app.users SET profile = profile - 'beta' WHERE id = 5;               -- remove key
UPDATE app.users SET profile = profile #- '{preferences,theme}' WHERE id = 5; -- remove path

-- Subscript syntax (PG14+)
UPDATE app.users SET profile['preferences']['lang'] = '"ar"' WHERE id = 5;

-- Expand into rows
SELECT u.id, i.value #>> '{}' AS interest
FROM app.users u, jsonb_array_elements(u.profile -> 'interests') AS i(value)
WHERE u.id <= 3;

SELECT * FROM jsonb_each_text('{"a":1,"b":"x"}');
SELECT * FROM jsonb_to_record('{"id":1,"name":"x"}') AS r(id int, name text);

-- SQL/JSON path (PG12+)
SELECT jsonb_path_query(profile, '$.interests[*] ? (@ == "sql")') FROM app.users WHERE id = 1;
SELECT count(*) FROM app.users WHERE profile @? '$.interests[*] ? (@ == "linux")';
SELECT count(*) FROM app.users WHERE profile @@ '$.marketing_opt_in == true';

-- SQL/JSON standard functions: PG16 (IS JSON, JSON_OBJECT, JSON_ARRAY), PG17 (JSON_TABLE, JSON_VALUE, JSON_QUERY, JSON_EXISTS)
SELECT JSON_VALUE(profile, '$.country') FROM app.users WHERE id = 1;    -- PG17+
SELECT jt.*
FROM app.payments p,
     JSON_TABLE(coalesce(p.raw_response, '{"items":[]}'), '$.items[*]'
         COLUMNS (sku text PATH '$.sku', qty int PATH '$.qty')) AS jt   -- PG17+
LIMIT 5;
```

**Indexing JSONB:**

```sql
-- Option 1: GIN on the whole document (supports @>, ?, ?|, ?&, @?, @@)
CREATE INDEX users_profile_gin ON app.users USING gin (profile);

-- Option 2: jsonb_path_ops — smaller and faster, but supports only @>, @?, @@ (no key-exists ?)
CREATE INDEX users_profile_gin_path ON app.users USING gin (profile jsonb_path_ops);

-- Option 3: B-tree expression index for one hot scalar key (equality / range / sorting)
CREATE INDEX users_country_idx ON app.users ((profile ->> 'country'));

EXPLAIN SELECT id FROM app.users WHERE profile @> '{"country":"EG"}';      -- uses GIN
EXPLAIN SELECT id FROM app.users WHERE profile ->> 'country' = 'EG';       -- uses the expression index
```

> [!important] When NOT to use JSONB
> - For attributes you **filter, join, sort or aggregate on regularly**. Those want real columns, with statistics, types, constraints and smaller indexes.
> - For **relationships** (arrays of IDs inside JSON), because you can't have FKs into JSON.
> - When the whole document gets **updated frequently**: every update rewrites the entire value (and its TOAST chunks), even to change one key.
> - For documents larger than ~2 KB that are updated often, since they get TOASTed and each update writes them out again.

> [!warning] ⚠️ Production Pitfalls
> - `profile ->> 'country' = 'EG'` **cannot** use a GIN index on `profile`. Write it as `profile @> '{"country":"EG"}'` or add an expression index.
> - The planner has **no statistics inside JSONB** (it guesses selectivity for `@>`), which leads to bad row estimates. Extract hot keys into columns (generated columns work well for this; see 2.9).

> [!tip] 💡 Best Practice
> Use a hybrid model: real columns for core fields, plus a `jsonb` column for the long tail (provider payloads, user preferences, feature flags). Validate shape with `CHECK (jsonb_typeof(profile) = 'object')` or a JSON-schema check in the app.

### 2.8 Full-Text Search

```sql
-- Basics: documents become tsvector (normalised lexemes), queries become tsquery
SELECT to_tsvector('english', 'Mastering PostgreSQL indexes and query tuning');
-- 'index':3 'master':1 'postgresql':2 'queri':5 'tune':6

SELECT to_tsvector('english', 'Tuning queries in PostgreSQL') @@ to_tsquery('english', 'query & tune');      -- true
SELECT websearch_to_tsquery('english', '"query tuning" -mysql postgres');   -- Google-like syntax, safe for user input

-- Store a weighted tsvector as a generated column + GIN index
ALTER TABLE app.courses
  ADD COLUMN search tsvector GENERATED ALWAYS AS (
      setweight(to_tsvector('english', coalesce(title, '')), 'A') ||
      setweight(to_tsvector('english', coalesce(description, '')), 'B')
  ) STORED;                                     -- note: rewrites the table once
CREATE INDEX courses_search_gin ON app.courses USING gin (search);

-- Ranked search with highlighted snippets
SELECT id, title,
       ts_rank_cd(search, q) AS rank,
       ts_headline('english', coalesce(description, ''), q, 'MaxFragments=1, MinWords=5, MaxWords=20') AS snippet
FROM app.courses, websearch_to_tsquery('english', 'query tuning') AS q
WHERE search @@ q
ORDER BY rank DESC
LIMIT 10;
```

| Option | Good at | Weak at |
|---|---|---|
| Built-in FTS | Word/stem search, ranking, no extra infra | Typos, fuzzy matching, language-mixed text, faceting at scale |
| `pg_trgm` | Fuzzy/typo-tolerant, `ILIKE '%x%'`, similarity | Linguistic stemming |
| Elasticsearch/OpenSearch | Large-scale relevance tuning, facets, analyzers | Another system to run and keep in sync (via outbox/CDC) |

> [!warning] ⚠️ Production Pitfalls
> - `to_tsvector(text)` without an explicit config uses `default_text_search_config`, which makes it unusable in an index expression (not immutable). Always pass `'english'` (or `'simple'` for non-English/Arabic text).
> - The `english` stemmer mangles Arabic and mixed-language content. Use the `simple` config plus `pg_trgm`, or a dedicated search engine.

> [!tip] 💡 Best Practice
> Start with built-in FTS plus `pg_trgm`. You only need Elasticsearch when relevance tuning or scale clearly demand it, and when you do, feed it from PostgreSQL via the outbox pattern (Level 6) or CDC (Level 7).

### 2.9 Generated Columns and Sequences

```sql
-- Stored generated column (PG12+). PG18+ also supports VIRTUAL (computed on read) and makes it the default.
ALTER TABLE app.users
  ADD COLUMN country text GENERATED ALWAYS AS (profile ->> 'country') STORED;
CREATE INDEX users_country_gen_idx ON app.users (country);
-- now: WHERE country = 'EG' has real statistics and a B-tree index

-- Generated column expressions must be IMMUTABLE: no now(), no other tables, no user-defined STABLE functions.

-- Sequences directly
CREATE SEQUENCE app.invoice_no_seq START 1000 INCREMENT 1 CACHE 1;
SELECT nextval('app.invoice_no_seq'), currval('app.invoice_no_seq');
SELECT setval('app.invoice_no_seq', 5000);                -- next nextval() returns 5001
SELECT last_value, is_called FROM app.invoice_no_seq;

-- Gapless numbering (e.g. legal invoice numbers): sequences CAN'T do it. Use a counter row + row lock.
CREATE TABLE app.counters (name text PRIMARY KEY, value bigint NOT NULL);
INSERT INTO app.counters VALUES ('invoice', 0);

UPDATE app.counters SET value = value + 1 WHERE name = 'invoice' RETURNING value;
-- serialises all invoice creation on that row — acceptable only for low-volume, legally required numbering
```

> [!warning] ⚠️ Production Pitfalls
> - Sequences are **non-transactional**: `nextval()` is never rolled back, so gaps are normal.
> - Logical replication does **not** replicate sequence values (before PG19's sequence sync, if your version has it). After a logical-replication upgrade or failover, **bump the sequences** on the new primary, or inserts will fail with duplicate keys.

> [!tip] 💡 Best Practice
> Use stored generated columns to make JSONB keys and computed values indexable and visible to statistics, without touching application write code.

### 2.10 DISTINCT ON

`DISTINCT ON` is PostgreSQL-specific: "keep the first row of each group according to `ORDER BY`". It's the shortest way to write "latest row per key".

```sql
-- Latest order per user
SELECT DISTINCT ON (user_id) user_id, id, status, created_at
FROM app.orders
WHERE user_id <= 100
ORDER BY user_id, created_at DESC, id DESC;   -- the DISTINCT ON columns must lead the ORDER BY
```

| Approach | Best when |
|---|---|
| `DISTINCT ON` | Moderate group sizes; concise; one pass over sorted data |
| `ROW_NUMBER() ... WHERE rn = 1` | You need N > 1 or portable SQL |
| `LATERAL ... LIMIT 1` | Few groups selected, with an index on `(key, sort_col)`: one index probe per group |

> [!tip] 💡 Best Practice
> With an index on `(user_id, created_at DESC)`, `DISTINCT ON` can read pre-sorted data. When there are many rows per group, `LATERAL` with a "loose index scan" pattern is faster. Benchmark with `EXPLAIN ANALYZE`.

### 2.11 GROUPING SETS, ROLLUP and CUBE

```sql
-- Revenue by year and status, with subtotals per year and a grand total
SELECT extract(year FROM created_at)::int AS yr,
       status,
       sum(total_amount) AS amount,
       GROUPING(extract(year FROM created_at), status) AS grp   -- bitmask: which columns are rolled up
FROM app.orders
GROUP BY ROLLUP (extract(year FROM created_at), status)
ORDER BY yr NULLS LAST, status NULLS LAST;

-- CUBE: all combinations (yr, status), (yr), (status), ()
SELECT extract(year FROM created_at)::int AS yr, status, count(*)
FROM app.orders
GROUP BY CUBE (1, 2)
ORDER BY 1 NULLS LAST, 2 NULLS LAST;

-- GROUPING SETS: exactly the groupings you list
SELECT profile->>'country' AS country, role, count(*)
FROM app.users
GROUP BY GROUPING SETS ((profile->>'country'), (role), ());
```

> [!tip] 💡 Best Practice
> Use `GROUPING()` to tell "subtotal NULL" apart from a real NULL value in the data, and label rows with `CASE WHEN GROUPING(x) = 1 THEN 'TOTAL' ELSE x END`.

### 2.12 Level 2 Exercises

1. For each instructor, find their most expensive course and the gap in price to their second most expensive (use window functions).
2. Write a recursive CTE that returns every category with the number of descendants it has.
3. Create a materialized view of daily revenue for the last 90 days that can be refreshed without blocking readers.
4. Find users whose profile `interests` contain `"ai"`, using an index. Show both the `@>` and the jsonpath approaches.
5. Build a 7-day moving average of new enrollments per day.

<details><summary>Solutions</summary>

```sql
-- 1
SELECT instructor_id, title, price, price - next_price AS gap_to_second
FROM (
  SELECT instructor_id, title, price,
         lead(price) OVER (PARTITION BY instructor_id ORDER BY price DESC, id) AS next_price,
         row_number() OVER (PARTITION BY instructor_id ORDER BY price DESC, id) AS rn
  FROM app.courses
) x WHERE rn = 1
ORDER BY gap_to_second DESC NULLS LAST
LIMIT 20;

-- 2
WITH RECURSIVE pairs AS (           -- (ancestor, descendant) pairs
  SELECT parent_id AS ancestor, id AS descendant FROM app.categories WHERE parent_id IS NOT NULL
  UNION ALL
  SELECT c.parent_id, p.descendant
  FROM pairs p JOIN app.categories c ON c.id = p.ancestor
  WHERE c.parent_id IS NOT NULL
)
SELECT cat.id, cat.name, count(p.descendant) AS descendants
FROM app.categories cat LEFT JOIN pairs p ON p.ancestor = cat.id
GROUP BY cat.id, cat.name ORDER BY cat.id;

-- 3
CREATE MATERIALIZED VIEW app.mv_daily_revenue AS
SELECT created_at::date AS day, sum(total_amount) AS revenue, count(*) AS orders, now() AS refreshed_at
FROM app.orders
WHERE status = 'paid' AND created_at >= current_date - 90
GROUP BY 1;
CREATE UNIQUE INDEX ON app.mv_daily_revenue (day);
REFRESH MATERIALIZED VIEW CONCURRENTLY app.mv_daily_revenue;

-- 4  (index from 2.7: users_profile_gin or users_profile_gin_path)
SELECT count(*) FROM app.users WHERE profile @> '{"interests":["ai"]}';
SELECT count(*) FROM app.users WHERE profile @? '$.interests[*] ? (@ == "ai")';

-- 5
SELECT day, n,
       round(avg(n) OVER (ORDER BY day ROWS BETWEEN 6 PRECEDING AND CURRENT ROW), 1) AS ma7
FROM (SELECT enrolled_at::date AS day, count(*) AS n FROM app.enrollments GROUP BY 1) d
ORDER BY day DESC LIMIT 30;
```

</details>

---

## Level 3 - PL/pgSQL from Zero to Advanced

PL/pgSQL is PostgreSQL's procedural language: SQL plus variables, control flow and error handling. It runs **inside the server process**, so it is ideal for logic that must be close to the data: validation, triggers, batch maintenance, and multi-statement operations that should be one round trip.

> 🆚 SQL Server: think "T-SQL stored procedures", with three big differences. (1) Functions and procedures are different things (3.4). (2) Result sets are returned through `RETURNS TABLE`/`SETOF`, not by a stray `SELECT` at the end of a procedure. (3) Every function body is a string literal, usually written with **dollar quoting** `$$ ... $$`.

### 3.1 Anonymous DO Blocks and Block Structure

```sql
DO $$
<<main>>                                      -- optional label (note: OUTER is a reserved word)
DECLARE
    v_users  bigint;
    v_now    timestamptz := now();
BEGIN
    SELECT count(*) INTO v_users FROM app.users;
    RAISE NOTICE 'users: % at %', v_users, v_now;   -- % placeholders, like printf

    DECLARE                                   -- nested block with its own scope
        v_users bigint := 0;                  -- shadows main.v_users
    BEGIN
        RAISE NOTICE 'inner: %, outer: %', v_users, main.v_users;
    END;
END main
$$;
```

Every block has the shape `[DECLARE ...] BEGIN ... [EXCEPTION ...] END`. A `DO` block is an anonymous function returning `void`: it's great for one-off scripts and migrations, but it cannot return rows or take parameters. For parameters, use psql variables with a temporary function, or `set_config()` plus `current_setting()`.

> [!tip] 💡 Best Practice
> Use `$fn$ ... $fn$` style tags when a body contains `$$` itself (e.g. a function that generates another function).

### 3.2 Variables, Type Anchors and Records

```sql
DO $$
DECLARE
    c_vat        CONSTANT numeric := 0.14;
    v_email      app.users.email%TYPE;        -- follows the column's type if it changes
    v_user       app.users%ROWTYPE;           -- a whole row of app.users
    v_any        record;                      -- shape decided at assignment time
    v_count      int;
    v_ids        bigint[] := ARRAY[1, 2, 3];
BEGIN
    SELECT * INTO STRICT v_user FROM app.users WHERE id = 1;   -- STRICT: error if 0 or >1 rows
    v_email := v_user.email;

    SELECT id, title, price INTO v_any FROM app.courses ORDER BY price DESC LIMIT 1;
    RAISE NOTICE 'user % (%), priciest course: % at % (+VAT %)',
        v_user.id, v_email, v_any.title, v_any.price, round(v_any.price * (1 + c_vat), 2);

    UPDATE app.courses SET updated_at = now() WHERE id = ANY (v_ids);
    GET DIAGNOSTICS v_count = ROW_COUNT;      -- rows affected by the last statement
    RAISE NOTICE 'touched % courses, FOUND=%', v_count, FOUND;

    SELECT id INTO v_count FROM app.users WHERE id = -1;   -- no STRICT: no row → NULL, FOUND = false
    IF NOT FOUND THEN
        RAISE NOTICE 'no such user';
    END IF;
END $$;
```

| Construct | Meaning |
|---|---|
| `col%TYPE` | Same type as a column or variable |
| `tbl%ROWTYPE` | Composite type of a table row |
| `record` | Generic row; its structure is fixed at the first assignment |
| `SELECT ... INTO v` | Takes the first row and silently ignores the rest; NULL if there are no rows |
| `SELECT ... INTO STRICT v` | Exactly one row, or `NO_DATA_FOUND` / `TOO_MANY_ROWS` |
| `FOUND` | Did the last SQL statement affect or return a row? |
| `GET DIAGNOSTICS x = ROW_COUNT` | Number of rows processed |
| `PERFORM query` | Run a `SELECT` and discard the result (`SELECT` without `INTO` is an error in PL/pgSQL) |

> [!warning] ⚠️ Production Pitfalls
> Name collisions: a variable called `email` and a column called `email` in the same query cause `column reference "email" is ambiguous`. Prefix variables (`v_`, `p_`) and parameters consistently.

> [!tip] 💡 Best Practice
> Use `INTO STRICT` whenever exactly one row is expected. It turns silent data bugs into loud errors.

### 3.3 Control Flow

```sql
DO $$
DECLARE
    v_level   int := 3;
    v_label   text;
    i         int;
    v_tag     text;
    v_matrix  int[] := ARRAY[[1,2],[3,4]];
    v_row     int[];
    r         record;
BEGIN
    -- IF / ELSIF / ELSE
    IF v_level >= 4 THEN v_label := 'advanced';
    ELSIF v_level >= 2 THEN v_label := 'intermediate';
    ELSE v_label := 'beginner';
    END IF;

    -- CASE (searched and simple forms)
    v_label := CASE v_level WHEN 1 THEN 'intro' WHEN 5 THEN 'expert' ELSE v_label END;
    RAISE NOTICE 'label=%', v_label;

    -- Basic LOOP with EXIT / CONTINUE
    i := 0;
    LOOP
        i := i + 1;
        CONTINUE WHEN i % 2 = 0;
        EXIT WHEN i > 7;
        RAISE NOTICE 'odd %', i;
    END LOOP;

    -- WHILE
    WHILE i > 5 LOOP i := i - 1; END LOOP;

    -- Integer FOR (inclusive bounds), REVERSE and BY
    FOR i IN REVERSE 10..1 BY 3 LOOP RAISE NOTICE 'countdown %', i; END LOOP;

    -- Query FOR loop (implicitly uses a cursor; fetches in batches)
    FOR r IN SELECT id, title FROM app.courses ORDER BY id LIMIT 3 LOOP
        RAISE NOTICE 'course % - %', r.id, r.title;
    END LOOP;

    -- FOREACH over an array (and SLICE for multi-dimensional arrays)
    FOREACH v_tag IN ARRAY ARRAY['sql','linux','ai'] LOOP
        RAISE NOTICE 'tag %', v_tag;
    END LOOP;
    FOREACH v_row SLICE 1 IN ARRAY v_matrix LOOP
        RAISE NOTICE 'row %', v_row;
    END LOOP;
END $$;
```

> [!tip] 💡 Best Practice
> Every time you write `FOR r IN SELECT ... LOOP UPDATE ... WHERE id = r.id`, stop and ask whether a single `UPDATE ... FROM` would do the job (3.12). Loops are for orchestration, not for row-by-row data processing.

### 3.4 Functions vs Procedures

| | `FUNCTION` | `PROCEDURE` (PG11+) |
|---|---|---|
| Invoked with | `SELECT fn(...)` / in any expression | `CALL proc(...)` |
| Returns | A value, a row, or a set of rows | Nothing (but `INOUT`/`OUT` params return one row; `OUT` PG14+) |
| Transaction control (`COMMIT`/`ROLLBACK` inside) | **No**: it always runs inside the caller's transaction | **Yes**, if called at top level (not inside an explicit transaction or function) |
| Usable in queries, indexes, triggers, `CHECK` | Yes | No |
| Typical use | Business operations, computations, triggers | Batch jobs, maintenance, long data migrations |

A function that performs checkout atomically, with business validations and custom error codes:

```sql
CREATE OR REPLACE FUNCTION app.checkout(p_user_id bigint, p_course_ids bigint[])
RETURNS app.orders
LANGUAGE plpgsql
AS $$
DECLARE
    v_order   app.orders;
    v_total   numeric(12,2);
    v_missing bigint[];
BEGIN
    IF p_course_ids IS NULL OR cardinality(p_course_ids) = 0 THEN
        RAISE EXCEPTION 'cart is empty' USING ERRCODE = 'EL001';
    END IF;

    SELECT array_agg(x) INTO v_missing
    FROM unnest(p_course_ids) AS x
    WHERE NOT EXISTS (SELECT 1 FROM app.courses c WHERE c.id = x AND c.published_at IS NOT NULL);

    IF v_missing IS NOT NULL THEN
        RAISE EXCEPTION 'courses not available: %', v_missing
              USING ERRCODE = 'EL002', HINT = 'Remove unpublished or unknown courses from the cart';
    END IF;

    IF EXISTS (SELECT 1 FROM app.enrollments WHERE user_id = p_user_id AND course_id = ANY (p_course_ids)) THEN
        RAISE EXCEPTION 'user % already enrolled in one of the courses', p_user_id USING ERRCODE = 'EL003';
    END IF;

    SELECT sum(price) INTO v_total FROM app.courses WHERE id = ANY (p_course_ids);

    INSERT INTO app.orders (user_id, total_amount)
    VALUES (p_user_id, v_total)
    RETURNING * INTO v_order;

    INSERT INTO app.order_items (order_id, course_id, unit_price)
    SELECT v_order.id, c.id, c.price FROM app.courses c WHERE c.id = ANY (p_course_ids);

    RETURN v_order;
END;
$$;

SELECT * FROM app.checkout((SELECT id FROM app.users WHERE email = 'sara@example.com'), ARRAY[3, 4]::bigint[]);
SELECT * FROM app.checkout(1, ARRAY[]::bigint[]);    -- ERROR: cart is empty (SQLSTATE EL001)
```

A procedure that purges data in batches, **committing between batches** so locks are short, WAL is spread out and autovacuum can keep up:

```sql
CREATE OR REPLACE PROCEDURE app.purge_failed_orders(
    p_older_than interval DEFAULT '90 days',
    p_batch      int      DEFAULT 5000)
LANGUAGE plpgsql
AS $$
DECLARE
    v_rows  int;
    v_total bigint := 0;
BEGIN
    LOOP
        DELETE FROM app.orders
        WHERE id IN (
            SELECT o.id FROM app.orders o
            WHERE o.status = 'failed' AND o.created_at < now() - p_older_than
              AND NOT EXISTS (SELECT 1 FROM app.payments p WHERE p.order_id = o.id)  -- keep anything with payment history
            ORDER BY o.id
            LIMIT p_batch);
        GET DIAGNOSTICS v_rows = ROW_COUNT;
        v_total := v_total + v_rows;
        COMMIT;                                  -- ends this batch's transaction; a new one starts
        RAISE NOTICE 'batch done: % rows (total %)', v_rows, v_total;
        EXIT WHEN v_rows < p_batch;
        PERFORM pg_sleep(0.2);                   -- breathe: let replicas and autovacuum catch up
    END LOOP;
END;
$$;

CALL app.purge_failed_orders(p_older_than => '1 year', p_batch => 2000);
```

> [!warning] ⚠️ Production Pitfalls
> - `COMMIT` inside a procedure fails with `invalid transaction termination` if the procedure was called inside `BEGIN ... COMMIT`, from a function, or from a block that has an `EXCEPTION` clause. EF Core/Npgsql calls made inside a `TransactionScope` or `BeginTransaction()` hit this.
> - A long-running **function** is a single transaction. It holds locks and prevents VACUUM from cleaning dead rows for its whole duration.

> [!tip] 💡 Best Practice
> Use functions for application operations: one atomic unit, and the caller controls the transaction. Use procedures for maintenance jobs that need to commit as they go (purges, backfills), and schedule them with `pg_cron` or a systemd timer.

### 3.5 Parameters and Return Styles

```sql
-- OUT parameters: returns one row with named columns
CREATE OR REPLACE FUNCTION app.user_stats(p_user_id bigint, OUT orders int, OUT spent numeric)
LANGUAGE sql STABLE
AS $$
    SELECT count(*)::int, coalesce(sum(total_amount), 0)
    FROM app.orders WHERE user_id = p_user_id AND status = 'paid';
$$;
SELECT * FROM app.user_stats(42);

-- INOUT
CREATE OR REPLACE PROCEDURE app.add_vat(INOUT p_amount numeric, p_rate numeric DEFAULT 0.14)
LANGUAGE plpgsql AS $$ BEGIN p_amount := round(p_amount * (1 + p_rate), 2); END $$;
CALL app.add_vat(100);                            -- returns p_amount = 114.00

-- RETURNS TABLE + RETURN QUERY (the most common "return a result set" style)
CREATE OR REPLACE FUNCTION app.course_revenue(p_from timestamptz, p_to timestamptz DEFAULT now())
RETURNS TABLE (course_id bigint, title text, sold bigint, revenue numeric)
LANGUAGE plpgsql STABLE
AS $$
BEGIN
    RETURN QUERY
    SELECT c.id, c.title, count(*), sum(oi.unit_price)
    FROM app.order_items oi
    JOIN app.orders  o ON o.id = oi.order_id AND o.status = 'paid'
    JOIN app.courses c ON c.id = oi.course_id
    WHERE o.created_at >= p_from AND o.created_at < p_to
    GROUP BY c.id, c.title
    ORDER BY 4 DESC;
END;
$$;
SELECT * FROM app.course_revenue(now() - interval '30 days') LIMIT 10;

-- RETURNS SETOF <table> + VARIADIC + defaults
CREATE OR REPLACE FUNCTION app.courses_with_any_tag(VARIADIC p_tags text[])
RETURNS SETOF app.courses
LANGUAGE sql STABLE
AS $$ SELECT * FROM app.courses WHERE tags && p_tags ORDER BY id $$;
SELECT id, title FROM app.courses_with_any_tag('sql', 'ai') LIMIT 5;
SELECT id, title FROM app.courses_with_any_tag(VARIADIC ARRAY['linux']) LIMIT 5;

-- RETURN NEXT: build a set row by row (use only when rows are computed procedurally)
CREATE OR REPLACE FUNCTION app.fibonacci(p_n int)
RETURNS SETOF bigint LANGUAGE plpgsql IMMUTABLE AS $$
DECLARE a bigint := 0; b bigint := 1; i int;
BEGIN
    FOR i IN 1..p_n LOOP
        RETURN NEXT a;
        SELECT b, a + b INTO a, b;
    END LOOP;
END $$;
SELECT * FROM app.fibonacci(10);

-- Named and mixed notation
SELECT * FROM app.course_revenue(p_to => now(), p_from => now() - interval '7 days');

-- PG14+: SQL-standard body; parsed at creation, dependencies tracked (can't drop a used table)
CREATE OR REPLACE FUNCTION app.course_price(p_id bigint) RETURNS numeric
LANGUAGE sql STABLE
BEGIN ATOMIC
    SELECT price FROM app.courses WHERE id = p_id;
END;
```

> [!warning] ⚠️ Production Pitfalls
> - **Overloading** plus defaults leads to `function ... is not unique` errors. `CREATE OR REPLACE` with a different parameter list creates a **second** function instead of replacing the first. Drop the old signature explicitly in migrations.
> - `RETURN QUERY` buffers the **entire** result in memory (spilling to disk via a tuplestore) before returning it. It doesn't stream, so for huge exports use a cursor or plain SQL.

> [!tip] 💡 Best Practice
> If a function body is a single `SELECT`, write it in `LANGUAGE sql`. Simple SQL functions can be **inlined** into the calling query, so the planner sees through them and can use indexes. PL/pgSQL functions are black boxes to the planner.

### 3.6 Volatility, STRICT, SECURITY DEFINER and PARALLEL

| Volatility | Promise | Planner may... | Examples |
|---|---|---|---|
| `IMMUTABLE` | Same inputs → same output **forever**; no DB reads | Pre-evaluate at plan time; use in **indexes** and generated columns | `lower(text)`, math |
| `STABLE` | Same output **within one statement**; may read DB | Evaluate once per scan for index comparisons | `now()`, lookups |
| `VOLATILE` (default) | Anything; may modify DB | Call it for **every row**, no optimisation | `random()`, `nextval()`, anything that writes |

```sql
CREATE OR REPLACE FUNCTION app.normalize_email(p text)
RETURNS text
LANGUAGE sql
IMMUTABLE
STRICT                 -- returns NULL immediately if any argument is NULL (body is not executed)
PARALLEL SAFE          -- may run in parallel workers
AS $$ SELECT lower(trim(p)) $$;

CREATE INDEX users_email_norm_idx ON app.users (app.normalize_email(email::text));
```

Other attributes:

| Attribute | Use |
|---|---|
| `PARALLEL SAFE / RESTRICTED / UNSAFE` (default unsafe) | Unsafe functions block parallel query for the whole statement |
| `COST n`, `ROWS n` | Tell the planner how expensive a function is and how many rows a set-returning function yields |
| `LEAKPROOF` | Safe to push below RLS / security barrier views (superuser only) |
| `SET param = value` | Pin a setting for the duration of the call (e.g. `search_path`) |
| `SECURITY DEFINER` | Run with the **owner's** privileges (like `EXECUTE AS OWNER` in T-SQL) |

`SECURITY DEFINER` lets low-privilege roles do one specific privileged thing. It is also a privilege-escalation risk if written carelessly:

```sql
CREATE OR REPLACE FUNCTION app.anonymize_user(p_user_id bigint)
RETURNS void
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path = pg_catalog, pg_temp         -- MANDATORY: stop callers hijacking names via search_path
AS $$
BEGIN
    UPDATE app.users                          -- fully qualified names everywhere
    SET email      = 'deleted-' || id || '@invalid',
        full_name  = 'Deleted user',
        profile    = '{}'::jsonb,
        deleted_at = now()
    WHERE id = p_user_id;
END;
$$;

REVOKE EXECUTE ON FUNCTION app.anonymize_user(bigint) FROM PUBLIC;   -- functions are executable by PUBLIC by default!
GRANT  EXECUTE ON FUNCTION app.anonymize_user(bigint) TO app_rw;
```

> [!warning] ⚠️ Production Pitfalls
> - **Lying about volatility** corrupts results. A function marked `IMMUTABLE` that reads a table gives stale answers from indexes after the table changes, and it can be constant-folded at plan time.
> - A `VOLATILE` function in `WHERE` prevents index use on that comparison (`WHERE created_at > my_volatile_cutoff()` → sequential scan).
> - A `SECURITY DEFINER` function without `SET search_path` can be exploited by a caller who creates `pg_temp.lower()` or a table with the same name in a schema earlier in their path (Level 9).

> [!tip] 💡 Best Practice
> Declare the **strictest correct** volatility. Mark pure helper functions `IMMUTABLE PARALLEL SAFE`. Every `SECURITY DEFINER` function gets `SET search_path`, schema-qualified references, and `REVOKE ... FROM PUBLIC`.

### 3.7 Errors and Exception Handling

```sql
-- RAISE levels: DEBUG, LOG, INFO, NOTICE, WARNING, EXCEPTION (only EXCEPTION aborts)
DO $$
BEGIN
    RAISE DEBUG   'only visible with client_min_messages = debug';
    RAISE NOTICE  'progress: % %%', 50;                     -- %% prints a literal %
    RAISE WARNING 'something looks odd' USING DETAIL = 'row 42 has negative price';
END $$;

-- Raise with full metadata
DO $$
BEGIN
    RAISE EXCEPTION USING
        MESSAGE = 'payment amount mismatch',
        DETAIL  = 'order 10 expects 99.00, provider sent 98.00',
        HINT    = 'Check currency conversion',
        ERRCODE = 'EL010';                                   -- custom 5-char SQLSTATE
END $$;
```

Catching errors:

```sql
CREATE OR REPLACE FUNCTION app.safe_enroll(p_user_id bigint, p_course_id bigint)
RETURNS text
LANGUAGE plpgsql
AS $$
DECLARE
    v_state  text;
    v_msg    text;
    v_detail text;
    v_ctx    text;
BEGIN
    INSERT INTO app.enrollments (user_id, course_id) VALUES (p_user_id, p_course_id);
    RETURN 'enrolled';
EXCEPTION
    WHEN unique_violation THEN                    -- SQLSTATE 23505
        RETURN 'already enrolled';
    WHEN foreign_key_violation THEN               -- 23503
        RETURN 'unknown user or course';
    WHEN SQLSTATE 'EL001' THEN                    -- custom code
        RETURN 'custom';
    WHEN OTHERS THEN                              -- everything else except QUERY_CANCELED/ASSERT_FAILURE
        GET STACKED DIAGNOSTICS
            v_state  = RETURNED_SQLSTATE,
            v_msg    = MESSAGE_TEXT,
            v_detail = PG_EXCEPTION_DETAIL,
            v_ctx    = PG_EXCEPTION_CONTEXT;
        RAISE WARNING 'safe_enroll failed: % % (%) ctx: %', v_state, v_msg, v_detail, v_ctx;
        RAISE;                                    -- re-throw the original error
END;
$$;

SELECT app.safe_enroll(1, 1), app.safe_enroll(1, 1), app.safe_enroll(1, 999999);

-- ASSERT for internal invariants (can be disabled with plpgsql.check_asserts = off)
DO $$ BEGIN ASSERT (SELECT count(*) FROM app.users) > 0, 'users table is empty'; END $$;
```

How it works: entering a block with an `EXCEPTION` clause creates a **subtransaction (savepoint)**. When an error is caught, all changes made inside that block are rolled back and execution continues in the handler.

Common SQLSTATEs (map them in .NET via `PostgresException.SqlState` or the `PostgresErrorCodes` constants):

| SQLSTATE | Condition name | Typical cause |
|---|---|---|
| `23505` | `unique_violation` | Duplicate key |
| `23503` | `foreign_key_violation` | Missing parent / still referenced |
| `23514` | `check_violation` | CHECK failed |
| `23P01` | `exclusion_violation` | EXCLUDE constraint |
| `40001` | `serialization_failure` | Serializable/repeatable-read conflict → **retry** |
| `40P01` | `deadlock_detected` | Deadlock → **retry** |
| `55P03` | `lock_not_available` | `NOWAIT` / `lock_timeout` |
| `57014` | `query_canceled` | `statement_timeout` or a cancel request |
| `P0001` | `raise_exception` | `RAISE EXCEPTION` without an ERRCODE |
| `P0002` / `P0003` | `no_data_found` / `too_many_rows` | `INTO STRICT` |

> [!warning] ⚠️ Production Pitfalls
> - **Each entry into an EXCEPTION block costs a subtransaction.** An exception block inside a loop over 1M rows creates 1M subtransactions. Beyond 64 subtransactions per transaction (the per-backend cache), you get `SubtransSLRU` contention that can slow down **the whole server**, especially on replicas. Prefer `ON CONFLICT`, `IF EXISTS` checks or set-based logic.
> - `WHEN OTHERS THEN NULL;` (swallowing errors) hides bugs and partial failures. At minimum log the error and re-raise it.

> [!tip] 💡 Best Practice
> Define a small catalogue of **custom SQLSTATEs** for business errors (`EL001` = empty cart, ...) and map them to HTTP responses in your API middleware. Let unexpected errors propagate.

### 3.8 Cursors

A cursor lets you process a large result set **a chunk at a time** instead of materialising it. `FOR r IN SELECT ...` already uses one implicitly, so you need explicit cursors only for finer control.

```sql
-- Explicit bound cursor with parameters
DO $$
DECLARE
    cur CURSOR (p_level int) FOR SELECT id, price FROM app.courses WHERE level = p_level ORDER BY id;
    r   record;
    n   int := 0;
BEGIN
    OPEN cur(3);
    LOOP
        FETCH cur INTO r;
        EXIT WHEN NOT FOUND;
        n := n + 1;
    END LOOP;
    CLOSE cur;
    RAISE NOTICE 'level-3 courses: %', n;
END $$;

-- Scrollable cursor: move backwards and jump around
DO $$
DECLARE
    c SCROLL CURSOR FOR SELECT id FROM app.courses ORDER BY id;
    v bigint;
BEGIN
    OPEN c;
    FETCH LAST  FROM c INTO v;  RAISE NOTICE 'last %',  v;
    FETCH PRIOR FROM c INTO v;  RAISE NOTICE 'prior %', v;
    FETCH ABSOLUTE 10 FROM c INTO v; RAISE NOTICE '10th %', v;
    CLOSE c;
END $$;

-- refcursor: return an open cursor to the client, which fetches in pages
CREATE OR REPLACE FUNCTION app.open_user_orders(p_user_id bigint, p_cur refcursor DEFAULT 'user_orders')
RETURNS refcursor LANGUAGE plpgsql AS $$
BEGIN
    OPEN p_cur FOR
        SELECT id, status, total_amount, created_at
        FROM app.orders WHERE user_id = p_user_id ORDER BY created_at;
    RETURN p_cur;
END $$;

BEGIN;                                   -- cursors live only inside a transaction (unless WITH HOLD)
SELECT app.open_user_orders(42);
FETCH 5 FROM user_orders;
FETCH 5 FROM user_orders;
CLOSE user_orders;
COMMIT;

-- Updating "where current of" the cursor
DO $$
DECLARE
    c CURSOR FOR SELECT id, price FROM app.courses WHERE level = 5 FOR UPDATE;
BEGIN
    FOR r IN c LOOP
        IF r.price < 1 THEN
            UPDATE app.courses SET price = 1 WHERE CURRENT OF c;
        END IF;
    END LOOP;
END $$;
```

> [!warning] ⚠️ Production Pitfalls
> - A cursor that's left open keeps its **transaction and snapshot** open. With PgBouncer in transaction mode, cursors across transactions don't work at all.
> - `DECLARE ... WITH HOLD` materialises the entire result at commit, so it is not a free lunch.

> [!tip] 💡 Best Practice
> For paging through data from an application, keyset pagination (1.10) usually beats server-side cursors: it's stateless, pooler-friendly and restartable.

### 3.9 Dynamic SQL and Injection Prevention

Use `EXECUTE` when an identifier (table, column, schema) is only known at runtime.

| `format()` placeholder | Use for | Output for input `O'Brien` / `Order Items` |
|---|---|---|
| `%I` | Identifiers | `"Order Items"` (quoted only when needed) |
| `%L` | Literals | `'O''Brien'` (NULL → `NULL`) |
| `%s` | Raw text — **dangerous** with user input | `O'Brien` |
| `USING $1, $2` | **Values** (best): passed as real parameters, never parsed as SQL | — |

```sql
-- ✅ Safe: identifiers via %I / regclass, values via USING
CREATE OR REPLACE FUNCTION app.count_where(p_table regclass, p_column text, p_value text)
RETURNS bigint
LANGUAGE plpgsql STABLE
AS $$
DECLARE
    n bigint;
BEGIN
    EXECUTE format('SELECT count(*) FROM %s WHERE %I::text = $1', p_table, p_column)
       INTO n
      USING p_value;
    RETURN n;
END;
$$;

SELECT app.count_where('app.orders', 'status', 'paid');
SELECT app.count_where('app.users', 'full_name', 'x'' OR ''1''=''1');   -- just a weird name; returns 0

-- ❌ Vulnerable: concatenating user input into SQL
--   EXECUTE 'SELECT count(*) FROM app.users WHERE full_name = ''' || p_value || '''';
--   p_value = x' OR '1'='1   → returns every row (or worse: '; DROP TABLE ...)

-- Dynamic DDL: apply the updated_at trigger (3.10) to several tables
DO $$
DECLARE t text;
BEGIN
    FOREACH t IN ARRAY ARRAY['users','courses','orders'] LOOP
        EXECUTE format('DROP TRIGGER IF EXISTS trg_%s_updated_at ON app.%I', t, t);
        -- (trigger function is created in 3.10; run that first)
    END LOOP;
END $$;
```

> [!warning] ⚠️ Production Pitfalls
> - `regclass` parameters validate that the table exists **and** quote it correctly. Prefer them over `text` for table names.
> - Dynamic SQL is planned **on every execution** (no plan caching). That's fine for DDL and reports, but avoid it in hot paths.
> - `%I::text = $1` (as above) defeats indexes on the column. A production version should look up the column type and cast the parameter instead.

> [!tip] 💡 Best Practice
> The rule is the same as in C# with `SqlCommand`: **values are always parameters (`USING`)**, identifiers go through `%I`/`regclass`, and `%s` is only for SQL fragments you wrote yourself.

### 3.10 Triggers

Trigger flavours:

| Timing | Level | On | Typical use |
|---|---|---|---|
| `BEFORE` | ROW | table | Modify/validate `NEW` (`updated_at`, normalisation); `RETURN NULL` skips the row |
| `AFTER` | ROW | table | Auditing, outbox events (sees the final row) |
| `AFTER` | STATEMENT | table | Once per statement; with **transition tables** sees all changed rows |
| `INSTEAD OF` | ROW | **view** | Make complex views writable |

**updated_at trigger:**

```sql
CREATE OR REPLACE FUNCTION app.tg_set_updated_at()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    NEW.updated_at := now();
    RETURN NEW;
END;
$$;

DO $$
DECLARE t text;
BEGIN
    FOREACH t IN ARRAY ARRAY['users','courses','orders'] LOOP
        EXECUTE format('DROP TRIGGER IF EXISTS trg_%s_updated_at ON app.%I', t, t);
        EXECUTE format(
          'CREATE TRIGGER trg_%s_updated_at BEFORE UPDATE ON app.%I
             FOR EACH ROW EXECUTE FUNCTION app.tg_set_updated_at()', t, t);
    END LOOP;
END $$;
```

> [!note] Why no `WHEN (OLD.* IS DISTINCT FROM NEW.*)`?
> That condition is a nice way to skip no-op updates, and you can use it on most tables. Here it fails on `app.users` because a `BEFORE` trigger's `WHEN` clause cannot reference **generated columns** of `NEW` (we added `country` in 2.9), and generated values aren't computed yet at that point. Use the `WHEN` clause on tables without generated columns, or compare specific columns instead.

**Generic audit-log trigger** (stores before/after images and only the changed keys):

```sql
CREATE TABLE app.audit_log (
    id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    table_name  text        NOT NULL,
    op          text        NOT NULL,                     -- INSERT / UPDATE / DELETE
    row_pk      text,
    old_data    jsonb,
    new_data    jsonb,
    changed     jsonb,                                    -- only keys whose value changed
    db_user     text        NOT NULL DEFAULT current_user,
    app_user    text        DEFAULT current_setting('app.user_id', true),   -- set by the app per transaction
    txid        bigint      NOT NULL DEFAULT txid_current(),
    changed_at  timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX audit_log_table_pk_idx ON app.audit_log (table_name, row_pk);
CREATE INDEX audit_log_changed_at_brin ON app.audit_log USING brin (changed_at);

CREATE OR REPLACE FUNCTION app.tg_audit()
RETURNS trigger
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path = pg_catalog, pg_temp
AS $$
DECLARE
    v_old jsonb := CASE WHEN TG_OP IN ('UPDATE','DELETE') THEN to_jsonb(OLD) END;
    v_new jsonb := CASE WHEN TG_OP IN ('INSERT','UPDATE') THEN to_jsonb(NEW) END;
    v_changed jsonb;
BEGIN
    IF TG_OP = 'UPDATE' THEN
        SELECT jsonb_object_agg(n.key, n.value) INTO v_changed
        FROM jsonb_each(v_new) n
        WHERE v_old -> n.key IS DISTINCT FROM n.value;
        IF v_changed IS NULL THEN
            RETURN NULL;                     -- nothing changed; AFTER trigger return value is ignored anyway
        END IF;
    END IF;

    INSERT INTO app.audit_log (table_name, op, row_pk, old_data, new_data, changed)
    VALUES (TG_TABLE_SCHEMA || '.' || TG_TABLE_NAME, TG_OP,
            coalesce(v_new, v_old) ->> 'id', v_old, v_new, v_changed);
    RETURN NULL;
END;
$$;

CREATE TRIGGER trg_payments_audit
AFTER INSERT OR UPDATE OR DELETE ON app.payments
FOR EACH ROW EXECUTE FUNCTION app.tg_audit();

-- Try it: the app tags the transaction with the acting user
BEGIN;
SELECT set_config('app.user_id', 'admin:42', true);    -- true = local to this transaction (pooler-safe)
UPDATE app.payments SET status = 'refunded' WHERE id = 1;
COMMIT;
SELECT op, row_pk, changed, app_user FROM app.audit_log ORDER BY id DESC LIMIT 1;
```

**Statement-level trigger with transition tables** — one invocation per statement, set-based. This is the closest equivalent to the T-SQL `inserted`/`deleted` pseudo-tables:

```sql
CREATE TABLE app.course_sales (course_id bigint PRIMARY KEY, sold bigint NOT NULL DEFAULT 0);

CREATE OR REPLACE FUNCTION app.tg_order_items_sales()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO app.course_sales AS s (course_id, sold)
    SELECT course_id, count(*) FROM new_rows GROUP BY course_id
    ON CONFLICT (course_id) DO UPDATE SET sold = s.sold + EXCLUDED.sold;
    RETURN NULL;
END $$;

CREATE TRIGGER trg_order_items_sales
AFTER INSERT ON app.order_items
REFERENCING NEW TABLE AS new_rows
FOR EACH STATEMENT EXECUTE FUNCTION app.tg_order_items_sales();
```

**INSTEAD OF trigger** on a join view:

```sql
CREATE OR REPLACE VIEW app.v_enrollment_detail AS
SELECT e.user_id, u.email, e.course_id, c.slug, e.progress_pct
FROM app.enrollments e
JOIN app.users u ON u.id = e.user_id
JOIN app.courses c ON c.id = e.course_id;

CREATE OR REPLACE FUNCTION app.tg_v_enrollment_detail_ins()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO app.enrollments (user_id, course_id)
    SELECT u.id, c.id FROM app.users u, app.courses c
    WHERE u.email = NEW.email AND c.slug = NEW.slug
    ON CONFLICT DO NOTHING;
    RETURN NEW;
END $$;

CREATE TRIGGER trg_v_enrollment_detail_ins
INSTEAD OF INSERT ON app.v_enrollment_detail
FOR EACH ROW EXECUTE FUNCTION app.tg_v_enrollment_detail_ins();

INSERT INTO app.v_enrollment_detail (email, slug) VALUES ('ezz@example.com', 'course-7');
```

Trigger variables you'll use most: `NEW`, `OLD`, `TG_OP`, `TG_TABLE_NAME`, `TG_TABLE_SCHEMA`, `TG_WHEN`, `TG_LEVEL`, `TG_ARGV[]`.

> [!warning] ⚠️ Production Pitfalls
> - Triggers fire **alphabetically by name** when several match the same event. Name them deliberately (`trg_10_...`, `trg_20_...`).
> - Row-level triggers on bulk operations: a 10M-row `UPDATE` runs the trigger function 10M times. Audit triggers can **double** your WAL volume and table bloat.
> - Hidden logic: ORMs and developers don't see triggers. Document them, and keep them small and fast.
> - `session_replication_role = replica` (used by some logical-replication tools and `pg_restore --disable-triggers`) **disables ordinary triggers**, so audit rows go missing during those operations.

> [!tip] 💡 Best Practice
> Use triggers for **invariants and bookkeeping** (timestamps, audit, denormalised counters, outbox), not for business workflows. Put the business flow in application code or explicit functions. Use `WHEN (...)` conditions so the function isn't even called when it isn't needed.

### 3.11 Event Triggers

Event triggers fire on **DDL** events (and on login from PG17): `ddl_command_start`, `ddl_command_end`, `sql_drop`, `table_rewrite` and `login`. Only superusers can create them.

```sql
CREATE TABLE app.ddl_log (
    id              bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    at              timestamptz NOT NULL DEFAULT now(),
    username        text        NOT NULL DEFAULT session_user,
    command_tag     text,
    object_type     text,
    object_identity text
);

CREATE OR REPLACE FUNCTION app.et_log_ddl()
RETURNS event_trigger LANGUAGE plpgsql AS $$
DECLARE r record;
BEGIN
    FOR r IN SELECT * FROM pg_event_trigger_ddl_commands() LOOP
        INSERT INTO app.ddl_log (command_tag, object_type, object_identity)
        VALUES (r.command_tag, r.object_type, r.object_identity);
    END LOOP;
END $$;

CREATE EVENT TRIGGER et_log_ddl ON ddl_command_end EXECUTE FUNCTION app.et_log_ddl();

-- Guard rail: block DROP TABLE unless explicitly allowed in the session
CREATE OR REPLACE FUNCTION app.et_block_drop()
RETURNS event_trigger LANGUAGE plpgsql AS $$
BEGIN
    IF current_setting('app.allow_drop', true) IS DISTINCT FROM 'on' THEN
        RAISE EXCEPTION 'DROP TABLE is blocked here. Run SET app.allow_drop = on; if you really mean it.';
    END IF;
END $$;

CREATE EVENT TRIGGER et_block_drop ON ddl_command_start
    WHEN TAG IN ('DROP TABLE') EXECUTE FUNCTION app.et_block_drop();

CREATE TABLE app.tmp_x (id int);
DROP TABLE app.tmp_x;                     -- ERROR: blocked
SET app.allow_drop = on;
DROP TABLE app.tmp_x;                     -- works
RESET app.allow_drop;
SELECT * FROM app.ddl_log ORDER BY id DESC LIMIT 5;

-- In your learning database, remove the guard so later examples that drop tables work:
DROP EVENT TRIGGER et_block_drop;
```

> [!warning] ⚠️ Production Pitfalls
> A buggy event trigger can block **all DDL**, including the DDL needed to fix it. A buggy `login` event trigger (PG17) can block all logins. Recovery means starting the server with `event_triggers = off` (PG17+) or in single-user mode. Test event triggers carefully.

> [!tip] 💡 Best Practice
> Use event triggers for DDL auditing and guard rails in shared environments. Logical-replication setups also use them to capture DDL, since DDL itself isn't replicated.

### 3.12 PL/pgSQL Performance

**1. Think in sets, not rows.**

```sql
-- ❌ Row-by-row: one UPDATE per row, each with its own executor start-up
DO $$
DECLARE r record;
BEGIN
    FOR r IN SELECT id FROM app.courses WHERE level = 1 LOOP
        UPDATE app.courses SET price = price * 1.10 WHERE id = r.id;
    END LOOP;
END $$;

-- ✅ Set-based: one statement, often 10–100× faster
UPDATE app.courses SET price = price * 1.10 WHERE level = 1;
```

**2. Understand plan caching.** Static SQL inside PL/pgSQL is prepared once per session. For the first 5 executions PostgreSQL builds **custom plans** using the actual parameter values. After that it may switch to a **generic plan** if that isn't estimated to be worse. With skewed data (one tenant holding 90% of rows), a generic plan can be terrible for some values:

```sql
SET plan_cache_mode = force_custom_plan;   -- per session/role/function: always replan with real values
-- or per function:
ALTER FUNCTION app.course_revenue(timestamptz, timestamptz) SET plan_cache_mode = force_custom_plan;
```

> 🆚 SQL Server: this is the same problem as **parameter sniffing**, approached from the other side. SQL Server caches the plan built for the first values it sees; PostgreSQL starts with custom plans and may switch to a generic one.

**3. Other rules.**

- Avoid `EXCEPTION` blocks in loops (subtransactions, see 3.7).
- Use `LANGUAGE sql` for simple wrappers so they can be inlined.
- Don't call functions that query tables per row in a big `SELECT` (`SELECT app.course_price(id) FROM huge_table`). Join instead.
- `RETURN QUERY` beats `RETURN NEXT` in a loop.
- Measure:

```sql
ALTER SYSTEM SET track_functions = 'pl';    -- then: SELECT pg_reload_conf();
SELECT funcname, calls, round(total_time::numeric,1) AS total_ms, round(self_time::numeric,1) AS self_ms
FROM pg_stat_user_functions ORDER BY total_time DESC LIMIT 10;

-- See plans of statements *inside* functions
LOAD 'auto_explain';
SET auto_explain.log_min_duration = 0;
SET auto_explain.log_nested_statements = on;
SET auto_explain.log_analyze = on;
SELECT * FROM app.course_revenue(now() - interval '7 days') LIMIT 1;   -- plans go to the server log
```

> [!tip] 💡 Best Practice
> Install the **`plpgsql_check`** extension in dev/CI. It statically checks PL/pgSQL for wrong column names, type mismatches and unused variables, and it can profile functions. PL/pgSQL otherwise only finds these errors when a code path actually runs.

### 3.13 Testing with pgTAP

pgTAP is a unit-testing framework written in SQL. Tests run in a transaction and are rolled back, so the database is never modified.

```bash
# RHEL (PGDG) / Debian
sudo dnf install -y pgtap_17        # or: apt install postgresql-17-pgtap
sudo dnf install -y perl-TAP-Parser-SourceHandler-pgTAP   # provides pg_prove (or: cpan TAP::Parser::SourceHandler::pgTAP)
```

```sql
-- tests/checkout.sql
BEGIN;
CREATE EXTENSION IF NOT EXISTS pgtap;
SELECT plan(6);

SELECT has_table('app', 'orders', 'orders table exists');
SELECT has_function('app', 'checkout', ARRAY['bigint', 'bigint[]']);
SELECT col_not_null('app', 'payments', 'idempotency_key', 'idempotency key is mandatory');

SELECT throws_ok(
    $$SELECT app.checkout(1, ARRAY[]::bigint[])$$,
    'EL001', 'cart is empty', 'empty cart is rejected');

-- Arrange: a fresh user so the test is independent of seed data
INSERT INTO app.users (email, full_name) VALUES ('tap@example.com', 'TAP User');

SELECT lives_ok(
    $$SELECT app.checkout((SELECT id FROM app.users WHERE email = 'tap@example.com'), ARRAY[1,2]::bigint[])$$,
    'checkout works for published courses');

SELECT is(
    (SELECT count(*)::int FROM app.order_items oi JOIN app.orders o ON o.id = oi.order_id
      JOIN app.users u ON u.id = o.user_id WHERE u.email = 'tap@example.com'),
    2, 'two order items created');

SELECT * FROM finish();
ROLLBACK;
```

```bash
pg_prove -h localhost -d elearning -U postgres tests/*.sql
```

> [!tip] 💡 Best Practice
> Run pgTAP in CI against a disposable container with migrations applied (Testcontainers for .NET works well for this). Test **error paths** (`throws_ok`) as thoroughly as happy paths, because that's where database code usually breaks.

### 3.14 PL/pgSQL vs Oracle PL/SQL vs T-SQL

| Topic | PL/pgSQL (PostgreSQL) | PL/SQL (Oracle) | T-SQL (SQL Server) |
|---|---|---|---|
| Block structure | `DECLARE … BEGIN … EXCEPTION … END` inside `$$` string | Same block structure (PL/pgSQL was modelled on it) | Free-form batches; `BEGIN…END` only groups statements |
| Packages | **None**. Use schemas for grouping and GUCs/tables for "package state" | `PACKAGE` spec + body, package variables | None (schemas) |
| Variable declaration | In `DECLARE` section; `%TYPE`, `%ROWTYPE` | Same | `DECLARE @x INT` anywhere |
| Error handling | `EXCEPTION WHEN cond THEN`; `GET STACKED DIAGNOSTICS`; savepoint per block | `EXCEPTION WHEN …`; `SQLCODE`/`SQLERRM` | `BEGIN TRY … END TRY BEGIN CATCH … END CATCH`; `ERROR_NUMBER()` |
| Raising errors | `RAISE EXCEPTION … USING ERRCODE` | `RAISE_APPLICATION_ERROR(-20001, …)` | `THROW 50001, 'msg', 1;` / `RAISERROR` |
| After an error | Transaction is **aborted** until rollback (or caught in a block) | Statement-level rollback, transaction continues | Depends on `XACT_ABORT`; often continues |
| Cursors | Implicit in `FOR`; explicit, `refcursor`, `SCROLL` | Explicit/implicit, `REF CURSOR`, `BULK COLLECT` | `DECLARE CURSOR`, usually avoided |
| Bulk processing | Set-based SQL, arrays, `unnest()` | `FORALL`, `BULK COLLECT` | Set-based SQL, TVPs |
| Returning result sets | `RETURNS TABLE`/`SETOF` + `RETURN QUERY`; refcursor | Pipelined functions, `SYS_REFCURSOR` | Trailing `SELECT` in a proc; table-valued functions |
| Transactions in routines | Only in procedures (`CALL`), not in functions | Anywhere | Anywhere (`BEGIN TRAN` / nested `@@TRANCOUNT`) |
| Autonomous transactions | **Not native**. Workarounds: `dblink`, `pg_background` extension | `PRAGMA AUTONOMOUS_TRANSACTION` | Not native (loopback linked server / table variables survive rollback) |
| Triggers | Row **and** statement level; BEFORE/AFTER/INSTEAD OF; transition tables | Row and statement; compound triggers | **Statement-level only**; `inserted`/`deleted` tables; AFTER/INSTEAD OF |
| Dynamic SQL | `EXECUTE format(…) USING …` | `EXECUTE IMMEDIATE … USING` | `sp_executesql @sql, N'@p int', @p` |
| Temp tables | `CREATE TEMP TABLE` (session-private, catalog churn) | Global temporary tables (definition permanent) | `#temp`, `@table` variables |
| Compilation | Parsed at first call per session; errors found late → use `plpgsql_check` | Compiled at creation; dependent objects invalidated | Deferred name resolution |
| Overloading | Yes (by argument types) | Yes (in packages) | No |
| Default/named params | `p => value` | `p => value` | `@p = value` |
| Other languages | PL/Python, PL/Perl, PL/v8, PL/Rust… | Java | CLR (.NET) |
| String concat / null | `||`, NULL-propagating; `concat()` ignores NULL | `||` treats NULL as '' | `+` (NULL-propagating) / `CONCAT` |

> [!tip] 💡 Best Practice
> When porting T-SQL: replace `@@ROWCOUNT` with `GET DIAGNOSTICS`, `SCOPE_IDENTITY()` with `RETURNING`, `TRY/CATCH` with `EXCEPTION` (used sparingly), temp-table-heavy logic with CTEs, and procedures that return result sets with `RETURNS TABLE` functions.

### 3.15 Level 3 Exercises

1. Write `app.enroll_free(p_user_id, p_course_id)` that enrolls a user only if the course price is 0. Raise `EL020` otherwise, and return `false` if they were already enrolled.
2. Write a `BEFORE INSERT OR UPDATE` trigger on `app.users` that lowercases and trims `full_name` whitespace, and rejects emails without `@` with a custom error.
3. Write a procedure that backfills `app.users.profile->'tier'` (`'vip'` if the user spent > 500 on paid orders, else `'regular'`) in batches of 10,000 rows, committing each batch.
4. Write a function `app.table_row_estimate(p_schema text)` that returns `(table_name, estimated_rows)` for all tables in a schema, using dynamic SQL **safely** (hint: or avoid dynamic SQL entirely!).
5. Rewrite this loop as one statement:
   `FOR r IN SELECT id FROM app.orders WHERE status='pending' AND created_at < now()-interval '1 day' LOOP UPDATE app.orders SET status='cancelled' WHERE id=r.id; END LOOP;`

<details><summary>Solutions</summary>

```sql
-- 1
CREATE OR REPLACE FUNCTION app.enroll_free(p_user_id bigint, p_course_id bigint)
RETURNS boolean LANGUAGE plpgsql AS $$
DECLARE v_price numeric;
BEGIN
    SELECT price INTO STRICT v_price FROM app.courses WHERE id = p_course_id;
    IF v_price <> 0 THEN
        RAISE EXCEPTION 'course % is not free (price %)', p_course_id, v_price USING ERRCODE = 'EL020';
    END IF;
    INSERT INTO app.enrollments (user_id, course_id) VALUES (p_user_id, p_course_id)
    ON CONFLICT DO NOTHING;
    RETURN FOUND;          -- false when ON CONFLICT skipped the insert
EXCEPTION WHEN no_data_found THEN
    RAISE EXCEPTION 'course % does not exist', p_course_id USING ERRCODE = 'EL021';
END $$;

-- 2
CREATE OR REPLACE FUNCTION app.tg_users_normalize() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    NEW.full_name := regexp_replace(trim(NEW.full_name), '\s+', ' ', 'g');
    IF position('@' IN NEW.email) = 0 THEN
        RAISE EXCEPTION 'invalid email: %', NEW.email USING ERRCODE = 'EL030';
    END IF;
    NEW.email := lower(trim(NEW.email));
    RETURN NEW;
END $$;
CREATE TRIGGER trg_05_users_normalize BEFORE INSERT OR UPDATE OF email, full_name ON app.users
FOR EACH ROW EXECUTE FUNCTION app.tg_users_normalize();

-- 3
CREATE OR REPLACE PROCEDURE app.backfill_user_tier(p_batch int DEFAULT 10000)
LANGUAGE plpgsql AS $$
DECLARE v_last bigint := 0; v_max bigint;
BEGIN
    SELECT max(id) INTO v_max FROM app.users;
    WHILE v_last < v_max LOOP
        UPDATE app.users u
        SET profile = u.profile || jsonb_build_object('tier',
              CASE WHEN coalesce(s.spent, 0) > 500 THEN 'vip' ELSE 'regular' END)
        FROM (SELECT id FROM app.users WHERE id > v_last AND id <= v_last + p_batch) b
        LEFT JOIN LATERAL (SELECT sum(total_amount) AS spent FROM app.orders o
                           WHERE o.user_id = b.id AND o.status = 'paid') s ON true
        WHERE u.id = b.id;
        v_last := v_last + p_batch;
        COMMIT;
    END LOOP;
END $$;
CALL app.backfill_user_tier();

-- 4  (no dynamic SQL needed: use the catalog's estimate)
CREATE OR REPLACE FUNCTION app.table_row_estimate(p_schema text)
RETURNS TABLE (table_name text, estimated_rows bigint) LANGUAGE sql STABLE AS $$
    SELECT c.relname::text, c.reltuples::bigint
    FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
    WHERE n.nspname = p_schema AND c.relkind IN ('r','p')
    ORDER BY c.reltuples DESC;
$$;
SELECT * FROM app.table_row_estimate('app');

-- 5
UPDATE app.orders SET status = 'cancelled'
WHERE status = 'pending' AND created_at < now() - interval '1 day';
-- On a huge table, batch it (like exercise 3) to keep transactions short.
```

</details>

---

## Level 4 - Performance and Query Optimization

### 4.1 How the Planner Works

Every query goes through four stages:

```
SQL text ─► Parser ─► Rewriter (views, rules, RLS) ─► Planner/Optimizer ─► Executor
                                                         │
                                       uses: table statistics (pg_statistic),
                                             cost constants, settings (work_mem…),
                                             available indexes
```

The planner is **cost-based**. It enumerates candidate plans (scan methods, join orders, join algorithms) and estimates each one's cost in abstract units:

| Cost parameter | Default | Meaning |
|---|---|---|
| `seq_page_cost` | 1.0 | Read one page sequentially |
| `random_page_cost` | 4.0 | Read one page randomly. **Set it to 1.1–1.5 on SSD/NVMe** |
| `cpu_tuple_cost` | 0.01 | Process one row |
| `cpu_index_tuple_cost` | 0.005 | Process one index entry |
| `cpu_operator_cost` | 0.0025 | Evaluate one operator/function |
| `effective_cache_size` | 4GB | How much data is probably cached (OS + shared_buffers). Higher values favour index scans |

The most important input is **cardinality estimation**: how many rows each step will produce. Almost every bad plan traces back to a **wrong row estimate**, which is why statistics (4.6) matter so much.

For queries joining many tables, exhaustive search becomes too expensive. Above `join_collapse_limit`/`from_collapse_limit` (8), PostgreSQL stops reordering explicit joins, and above `geqo_threshold` (12 tables) it switches to a genetic algorithm.

> 🆚 SQL Server:
> - **No query hints** (`WITH (INDEX(...))`, `OPTION (RECOMPILE)`, `FORCESEEK`) in core PostgreSQL. You influence the planner through statistics, indexes, settings and query shape. The `pg_hint_plan` extension adds hints if you really need them (not available on every managed service).
> - **No server-wide plan cache.** Plans are cached per session for prepared statements and PL/pgSQL only, so there is no "plan cache bloat", but also no Query Store. Use `pg_stat_statements` instead (4.8).

> [!tip] 💡 Best Practice
> When a plan is bad, ask "**where is the estimate wrong, and why?**" before you reach for settings. Fix the statistics or the query shape. Disabling a plan type (`SET enable_nestloop = off`) is a diagnostic tool, not a fix.

### 4.2 EXPLAIN and Reading Plans

```sql
EXPLAIN                                    -- estimated plan only (doesn't run the query)
SELECT * FROM app.orders WHERE user_id = 42;

EXPLAIN (ANALYZE, BUFFERS)                 -- RUNS the query: actual rows, timing, I/O
SELECT o.id, o.total_amount, u.email
FROM app.orders o JOIN app.users u ON u.id = o.user_id
WHERE o.created_at >= now() - interval '1 day' AND o.status = 'paid';

-- Other useful options: VERBOSE, SETTINGS (non-default settings), WAL (WAL generated),
-- FORMAT JSON (for visualisers), SERIALIZE (PG17+, cost of sending output), MEMORY (PG17+, planner memory)
EXPLAIN (ANALYZE, BUFFERS, SETTINGS, WAL, FORMAT TEXT)
SELECT count(*) FROM app.enrollments WHERE course_id = 7;

-- EXPLAIN ANALYZE *executes* DML. Wrap it:
BEGIN;
EXPLAIN (ANALYZE, BUFFERS) UPDATE app.orders SET status = 'cancelled' WHERE id = 1;
ROLLBACK;
```

How to read one node:

```
Index Scan using orders_user_created_idx on orders o  (cost=0.42..85.10 rows=21 width=40)
                                                       (actual time=0.031..0.112 rows=3 loops=1)
  Index Cond: (user_id = 42)
  Buffers: shared hit=7
```

| Field | Meaning |
|---|---|
| `cost=0.42..85.10` | Start-up cost .. total cost (planner units, not ms) |
| `rows=21` | **Estimated** rows |
| `actual ... rows=3 loops=1` | **Real** rows *per loop*. Total = rows × loops |
| `actual time=0.031..0.112` | ms to first row .. ms to last row (per loop) |
| `Buffers: shared hit=7 read=2` | Pages found in shared_buffers / read from OS (page cache or disk) |
| `Rows Removed by Filter: N` | Rows read and then thrown away. Large numbers suggest a missing or poor index |
| `Heap Fetches: N` | Index-only scan had to visit the table (visibility map not up to date) |
| `Sort Method: external merge Disk: 50MB` | Sort spilled to disk → `work_mem` too small, or sorting too much |

Read the plan **inside-out, bottom-up**, and look for the node where **estimated and actual rows diverge by 10× or more**. The problem is usually there.

Scan and join nodes:

| Node | What it does | Good when | Red flag |
|---|---|---|---|
| **Seq Scan** | Reads the whole table | Small tables, or reading a large share of rows | Big table + selective `WHERE` → missing index |
| **Index Scan** | Walks the index, fetches matching heap rows | Few rows, or ordered output needed | Many rows → random I/O storm |
| **Index Only Scan** | Answers from the index alone | Covering index + well-vacuumed table | High `Heap Fetches` |
| **Bitmap Index Scan + Bitmap Heap Scan** | Collects matching TIDs into a bitmap, then reads pages in physical order | Medium selectivity; combining indexes (`BitmapAnd/Or`) | `lossy` blocks → `work_mem` too small |
| **Nested Loop** | For each outer row, probe the inner side | Small outer side + index on inner | Large outer row count (estimate said 1, actual 100k) |
| **Hash Join** | Build hash table of the smaller side, probe with the other | Large unsorted inputs, equality joins | `Batches: 16` = spilled to disk (`work_mem`/`hash_mem_multiplier`) |
| **Merge Join** | Merge two sorted inputs | Both sides already sorted (indexes) or big range joins | Expensive explicit Sorts feeding it |
| **Memoize** (PG14+) | Caches inner results of a nested loop for repeated keys | Many repeated join keys | — |
| **Gather / Gather Merge** | Collects results from parallel workers | Large scans/aggregates | `Workers Launched` < `Planned` → worker shortage |

> [!warning] ⚠️ Production Pitfalls
> - `EXPLAIN ANALYZE` with timing on queries that loop millions of times adds big overhead (clock calls). Use `EXPLAIN (ANALYZE, TIMING OFF)` to get just row counts.
> - The first run reads from disk and the second from cache. Look at `Buffers` (hit vs read), not just timing.
> - Plans for prepared statements (EF Core/Npgsql auto-prepares) can differ from what you see with literals. Use `PREPARE`/`EXPLAIN EXECUTE` or `auto_explain` to see the real one.

> [!tip] 💡 Best Practice
> Always use `EXPLAIN (ANALYZE, BUFFERS)`, and paste the output into explain.dalibo.com or explain.depesz.com. They highlight the slowest nodes and the estimate errors.

### 4.3 Index Types

| Type | Operators / use cases | Example | Notes |
|---|---|---|---|
| **B-tree** (default) | `= < <= > >= BETWEEN IN`, `IS NULL`, `ORDER BY`, `LIKE 'abc%'` (with `C` collation or `text_pattern_ops`) | PKs, FKs, timestamps | Covers 90% of needs. Deduplication of repeated keys (PG13+) |
| **Hash** | `=` only | Very long keys used only for equality | WAL-logged since PG10; rarely better than B-tree |
| **GIN** | "Contains" queries on composite values: `jsonb @> ?`, arrays `&& @>`, full-text `@@`, trigram `LIKE '%x%'` | `profile`, `tags`, `search` | Slower writes (fast-update pending list); big |
| **GiST** | Geometry, ranges (`&&`, `@>`), nearest-neighbour `<->`, `EXCLUDE` constraints, FTS | PostGIS, `tstzrange` bookings | Lossy, balanced tree |
| **SP-GiST** | Non-balanced partitioned data: quadtrees, radix trees; `inet`, text prefixes, points | IP ranges, phone prefixes | Niche |
| **BRIN** | Block-range min/max summaries for **physically ordered** data | `created_at` on append-only logs/events | Tiny (KBs for TBs of data); useless if data isn't correlated with physical order |

```sql
-- GIN for array tag searches
CREATE INDEX courses_tags_gin ON app.courses USING gin (tags);
EXPLAIN SELECT id FROM app.courses WHERE tags @> ARRAY['ai'];

-- GiST for ranges was created implicitly by the EXCLUDE constraint in 1.3

-- BRIN on append-only timestamp
CREATE INDEX audit_log_brin_demo ON app.audit_log USING brin (changed_at) WITH (pages_per_range = 32);

-- Check physical correlation first: close to ±1 → BRIN works
SELECT attname, correlation FROM pg_stats
WHERE schemaname = 'app' AND tablename = 'orders' AND attname IN ('id','created_at');
```

> [!note] About the seed data
> Our seeded `orders.created_at` values are random, so their correlation is near 0 and BRIN would be useless there. In production, rows that are inserted in time order have a correlation close to 1.

> [!tip] 💡 Best Practice
> Default to B-tree. Use GIN for jsonb/arrays/FTS/trigram, GiST for ranges/geometry/exclusion, and BRIN for huge append-only time-series. Always verify with `EXPLAIN` that the index is actually chosen.

### 4.4 Composite, Partial, Expression and Covering Indexes

```sql
-- Composite: column order matters. Rule of thumb: equality columns first, then range/sort columns.
-- Serves: WHERE user_id = ?           WHERE user_id = ? AND created_at > ?
--         WHERE user_id = ? ORDER BY created_at DESC
-- Does NOT serve well: WHERE created_at > ?  (no leading user_id; PG18 "skip scan" can help sometimes)
CREATE INDEX IF NOT EXISTS orders_user_created_idx ON app.orders (user_id, created_at DESC);

-- Partial: index only the rows you query. Smaller, faster, cheaper to maintain.
CREATE INDEX orders_pending_idx ON app.orders (created_at) WHERE status = 'pending';
EXPLAIN SELECT id FROM app.orders WHERE status = 'pending' AND created_at < now() - interval '1 day';

-- Partial UNIQUE: business rule "one active coupon per code", "one primary address per user"
CREATE UNIQUE INDEX users_email_active_uk ON app.users (email) WHERE deleted_at IS NULL;  -- (would replace the plain UNIQUE if deleted users may reuse emails)

-- Expression index: the query must use the SAME expression
CREATE INDEX users_lower_name_idx ON app.users (lower(full_name));
EXPLAIN SELECT id FROM app.users WHERE lower(full_name) = 'user 42';

-- Covering (INCLUDE, PG11+): add non-key columns so the query can be index-only
CREATE INDEX enrollments_course_cover_idx ON app.enrollments (course_id) INCLUDE (progress_pct, completed_at);
VACUUM app.enrollments;   -- update the visibility map
EXPLAIN (ANALYZE, BUFFERS)
SELECT avg(progress_pct), count(completed_at) FROM app.enrollments WHERE course_id = 7;   -- Index Only Scan

-- Build indexes on live tables without blocking writes
CREATE INDEX CONCURRENTLY payments_created_idx ON app.payments (created_at);
```

> 🆚 SQL Server: `INCLUDE` columns, filtered indexes (= partial) and computed-column indexes (= expression indexes) all exist there too. There is **no clustered index** in PostgreSQL: every table is a heap, and every index (including the PK) is secondary. `CLUSTER` reorders a table once and is not maintained afterwards.

> [!warning] ⚠️ Production Pitfalls
> - `CREATE INDEX` (without `CONCURRENTLY`) blocks all **writes** to the table for the duration of the build.
> - `CREATE INDEX CONCURRENTLY` can't run inside a transaction block (most migration tools wrap migrations in one; EF Core needs `suppressTransaction: true` on `migrationBuilder.Sql`). If it fails, it leaves an **INVALID** index behind that still slows down writes. Find these and drop them:
>   `SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;`
> - Partial indexes are used only when the planner can **prove** the query's `WHERE` implies the index predicate. A parameterized `status = $1` won't match `WHERE status = 'pending'` under a generic plan.

> [!tip] 💡 Best Practice
> Design indexes from your **actual query patterns** (`pg_stat_statements` top queries), not from the schema. One well-designed composite index often replaces three single-column ones.

### 4.5 Index-Only Scans and When Indexes Hurt

An index-only scan needs two things: (1) every column the query uses is in the index, and (2) the heap pages are marked **all-visible** in the visibility map, which VACUUM maintains. Otherwise it has to check the heap for visibility (`Heap Fetches`).

Indexes are not free:

| Cost | Why |
|---|---|
| Write amplification | Each `INSERT` (and each non-HOT `UPDATE`) must update **every** index |
| Kills HOT updates | Updating an indexed column prevents HOT (5.10), causing more bloat and WAL |
| Memory pressure | Indexes compete with data for `shared_buffers` |
| Planning time | Many indexes = more plans to consider |
| Vacuum time | Vacuum must scan every index |
| Backup/replication size | More WAL, larger backups |

```sql
-- Unused indexes (since stats reset). Exclude unique/PK; check replicas too (stats are per-node!)
SELECT s.schemaname, s.relname AS table, s.indexrelname AS index,
       pg_size_pretty(pg_relation_size(s.indexrelid)) AS size, s.idx_scan
FROM pg_stat_user_indexes s
JOIN pg_index i ON i.indexrelid = s.indexrelid
WHERE s.idx_scan = 0 AND NOT i.indisunique
ORDER BY pg_relation_size(s.indexrelid) DESC;

-- Duplicate / redundant indexes (same leading columns)
SELECT indrelid::regclass AS table, array_agg(indexrelid::regclass) AS indexes, indkey::text AS columns
FROM pg_index GROUP BY indrelid, indkey HAVING count(*) > 1;
```

> [!warning] ⚠️ Production Pitfalls
> `idx_scan = 0` on the primary doesn't mean "unused" if replicas serve reads. Check **every** node before dropping, and drop with `DROP INDEX CONCURRENTLY`.

> [!tip] 💡 Best Practice
> Review unused and duplicate indexes quarterly. Each index should earn its keep.

### 4.6 Statistics, ANALYZE and Extended Statistics

`ANALYZE` samples each table (300 × `default_statistics_target` rows; default target 100 → 30,000 rows) and stores per-column statistics: null fraction, number of distinct values, **most common values** (MCVs) with frequencies, a histogram and physical correlation.

```sql
SELECT attname, null_frac, n_distinct, most_common_vals, most_common_freqs, correlation
FROM pg_stats
WHERE schemaname = 'app' AND tablename = 'orders' AND attname IN ('status','user_id');

-- n_distinct: positive = absolute count; negative = fraction of rows (-1 = unique)

-- More detailed stats for a skewed column (bigger MCV list + histogram)
ALTER TABLE app.orders ALTER COLUMN user_id SET STATISTICS 1000;
ANALYZE app.orders;

-- Override a badly estimated n_distinct (common on huge tables with skew)
ALTER TABLE app.enrollments ALTER COLUMN course_id SET (n_distinct = 5000);
ANALYZE app.enrollments;

-- When was a table last analyzed? How many changes since?
SELECT relname, last_analyze, last_autoanalyze, n_mod_since_analyze
FROM pg_stat_user_tables WHERE schemaname = 'app';
```

**Extended statistics** fix estimates for **correlated columns**. By default the planner assumes columns are independent, so for `WHERE country = 'EG' AND city = 'Cairo'` it multiplies the two selectivities and badly underestimates.

```sql
-- Demo: level and tags are perfectly correlated in our seed (both derived from g % 5)
EXPLAIN SELECT * FROM app.courses WHERE level = 2 AND tags = ARRAY['dotnet'];   -- estimate too low

CREATE STATISTICS courses_level_tags_stats (dependencies, ndistinct, mcv) ON level, tags FROM app.courses;
ANALYZE app.courses;

EXPLAIN SELECT * FROM app.courses WHERE level = 2 AND tags = ARRAY['dotnet'];   -- estimate now realistic

SELECT statistics_name, attnames, kinds FROM pg_stats_ext WHERE schemaname = 'app';
```

| Extended stat kind | Fixes |
|---|---|
| `dependencies` | Functional dependencies (city → country) for `=` conditions |
| `ndistinct` | `GROUP BY a, b` cardinality estimates |
| `mcv` | Common value **combinations**: the most powerful kind, works with `=`, `<`, `IN` |
| Expressions (PG14+) | Stats on expressions, e.g. `CREATE STATISTICS ... ON (lower(email)) FROM ...` |

> [!warning] ⚠️ Production Pitfalls
> - After `pg_upgrade` (before PG18) and after big bulk loads, **statistics are missing or stale** and plans are terrible until `ANALYZE` runs. Always run `vacuumdb --all --analyze-in-stages` after major upgrades.
> - Autoanalyze triggers at `50 + 10% of rows` changed. On a 1B-row table that's 100M changes, so stats for recent data (e.g. "today's orders") are perpetually stale. Lower `autovacuum_analyze_scale_factor` per table (Level 5).

> [!tip] 💡 Best Practice
> When `EXPLAIN ANALYZE` shows an estimate off by 10×+, check in this order: stale stats → `ANALYZE`; skew → raise `STATISTICS`; correlated predicates → `CREATE STATISTICS`; expressions/JSONB → expression index or generated column (both get stats).

### 4.7 Common Anti-Patterns

**1. N+1 queries from ORMs (EF Core).**

```csharp
// ❌ 1 query for courses + 1 query per course for its instructor (lazy loading, or a loop)
var courses = await db.Courses.Where(c => c.Level == 3).ToListAsync();
foreach (var c in courses) Console.WriteLine((await db.Users.FindAsync(c.InstructorId))!.FullName);

// ✅ Project exactly what you need in one query (a JOIN)
var rows = await db.Courses
    .Where(c => c.Level == 3)
    .Select(c => new { c.Title, Instructor = c.Instructor.FullName })
    .AsNoTracking()
    .ToListAsync();

// ✅ When including several collections, avoid the cartesian explosion
var users = await db.Users.Include(u => u.Orders).Include(u => u.Enrollments)
    .AsSplitQuery().ToListAsync();
```

Detect N+1 in `pg_stat_statements`: look for one query with an enormous `calls` count and a tiny `mean_exec_time`.

**2. Functions or casts on indexed columns.**

```sql
-- ❌ Can't use an index on created_at
SELECT count(*) FROM app.orders WHERE date(created_at) = '2026-06-01';
SELECT count(*) FROM app.orders WHERE created_at::date = '2026-06-01';
-- ✅ Sargable range
SELECT count(*) FROM app.orders
WHERE created_at >= '2026-06-01' AND created_at < '2026-06-02';
```

**3. `OR` across different columns prevents a single index scan.**

```sql
-- Often a Seq Scan or BitmapOr
SELECT id FROM app.users WHERE email = 'user5@example.com' OR full_name = 'User 5';
-- Sometimes much faster:
SELECT id FROM app.users WHERE email = 'user5@example.com'
UNION
SELECT id FROM app.users WHERE full_name = 'User 5';
```

**4. Huge `OFFSET`.** Use keyset pagination (1.10).

**5. `SELECT *`.** It prevents index-only scans, drags TOASTed columns (big jsonb/text) over the network, and breaks when columns are added. Select what you need. In EF Core, that means projections with `.Select()`.

**6. Large `IN (...)` lists built by string concatenation.** Each distinct list length is a new query shape (it pollutes `pg_stat_statements` and the prepared-statement cache). Send an array parameter instead:

```sql
SELECT * FROM app.courses WHERE id = ANY ($1::bigint[]);   -- Npgsql: pass a long[] parameter
```

EF Core with Npgsql already translates `ids.Contains(c.Id)` to `= ANY(@p)`.

**7. Type mismatches that disable indexes.** Comparing `bigint_col = 42.0` (numeric) or `uuid_col = 'text'` with a text parameter can force casts on the column side. Make parameter types match the column types (`NpgsqlDbType`).

**8. `count(*)` to check existence.** Use `EXISTS` (or `.AnyAsync()`), which stops at the first row.

**9. Leading-wildcard `LIKE '%term%'` on B-tree.** Use `pg_trgm` GIN (Level 11) or full-text search.

**10. Missing index on FK columns.** Slow joins, and slow parent deletes (seq scan of the child per deleted row).

> [!tip] 💡 Best Practice
> Turn on EF Core logging of generated SQL in development (`LogTo(Console.WriteLine, LogLevel.Information)` + `EnableSensitiveDataLogging()` locally only), and review the top 20 `pg_stat_statements` entries every sprint.

### 4.8 Finding Slow Queries - pg_stat_statements and auto_explain

`pg_stat_statements` normalises queries (literals → `$1`) and aggregates their execution statistics. It is **the** most important performance extension.

```sql
-- Requires: shared_preload_libraries = 'pg_stat_statements' (restart) + CREATE EXTENSION
-- Top 10 by total time: where the server spends its life
SELECT queryid,
       calls,
       round(total_exec_time::numeric / 1000, 1)       AS total_s,
       round(mean_exec_time::numeric, 2)               AS mean_ms,
       round(stddev_exec_time::numeric, 2)             AS stddev_ms,
       rows,
       round(100 * shared_blks_hit::numeric / nullif(shared_blks_hit + shared_blks_read, 0), 1) AS hit_pct,
       temp_blks_written,
       left(query, 100)                                AS query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;

-- Other views of the same data:
--   ORDER BY mean_exec_time DESC   → individually slow queries
--   ORDER BY calls DESC            → chatty queries (N+1 suspects)
--   ORDER BY temp_blks_written DESC → sorts/hashes spilling to disk (work_mem)
--   ORDER BY shared_blks_read DESC → I/O heavy

SELECT pg_stat_statements_reset();   -- reset after a deploy to measure fresh (PG17+: also per-query reset & stats_since)
```

`auto_explain` logs the **plans** of slow statements automatically, which matters because you can't re-run the exact production query with the exact production data at the exact moment it was slow.

```ini
# postgresql.conf
shared_preload_libraries = 'pg_stat_statements,auto_explain'
auto_explain.log_min_duration = '1s'
auto_explain.log_analyze = on          # actual rows/times (some overhead on every query)
auto_explain.log_buffers = on
auto_explain.log_timing = off          # big reduction in overhead; keeps row counts
auto_explain.log_nested_statements = on
auto_explain.sample_rate = 0.1         # sample 10% of statements to limit overhead on busy systems
```

What's slow **right now**:

```sql
SELECT pid, usename, application_name, client_addr, state,
       wait_event_type, wait_event,
       now() - xact_start  AS xact_age,
       now() - query_start AS query_age,
       left(query, 120)    AS query
FROM pg_stat_activity
WHERE state <> 'idle' AND pid <> pg_backend_pid()
ORDER BY query_start NULLS LAST;
```

> [!tip] 💡 Best Practice
> Set `application_name` in your connection string (`Application Name=orders-api` in Npgsql). It shows up in `pg_stat_activity` and the logs, so you know which service sent a bad query. Track the top `pg_stat_statements` entries on a dashboard (Level 10).

### 4.9 Memory and Planner Tuning

| Setting | What it is | Starting point | Watch out |
|---|---|---|---|
| `shared_buffers` | PG's own page cache | 25% of RAM (up to ~40% for very large RAM) | Restart required; very large values have diminishing returns because the OS cache also caches |
| `effective_cache_size` | Planner's estimate of total cache | 50–75% of RAM | Allocates nothing; too low → avoids index scans |
| `work_mem` | Per **sort/hash operation**, per backend (and per parallel worker) | 4–64 MB for OLTP | Peak ≈ `work_mem × ops per query × active connections` |
| `hash_mem_multiplier` | Hash operations may use `work_mem × this` | 2.0 (default PG15+) | — |
| `maintenance_work_mem` | VACUUM, `CREATE INDEX`, `ALTER TABLE ADD FK` | 512 MB – 2 GB | Multiplied by `autovacuum_max_workers` unless `autovacuum_work_mem` is set |
| `max_parallel_workers_per_gather` | Parallel workers per query node | 2–4 | OLTP: keep low; analytics: higher |
| `random_page_cost` | Random I/O cost | 1.1 (SSD) | Default 4.0 assumes spinning disks |
| `effective_io_concurrency` | Concurrent I/O prefetch for bitmap heap scans | 200 (SSD) | Default 1 (16 in PG18) |
| `jit` | LLVM JIT compilation of expressions | `off` for OLTP | JIT can add 100+ ms of compile time to medium queries |
| `huge_pages` | Use Linux huge pages for shared memory | `try` (configure `vm.nr_hugepages`) | Big win with large `shared_buffers` |

Tune `work_mem` **per workload** rather than globally:

```sql
ALTER ROLE reporting SET work_mem = '256MB';      -- analytics role gets more
SET LOCAL work_mem = '1GB';                       -- one heavy transaction
-- Is it spilling? Check log_temp_files = 0 entries, pg_stat_statements.temp_blks_written,
-- and "Sort Method: external merge" / "Batches > 1" in EXPLAIN ANALYZE.
```

Linux/RHEL host settings that matter for PostgreSQL:

```bash
# /etc/sysctl.d/90-postgresql.conf
vm.swappiness = 1
vm.overcommit_memory = 2            # with vm.overcommit_ratio tuned; prevents OOM-killer surprises
vm.dirty_background_bytes = 67108864
vm.dirty_bytes = 536870912
vm.nr_hugepages = <computed>         # ≈ shared_buffers / 2MB + a margin

# Disable transparent huge pages (THP) — causes latency spikes
# RHEL: tuned profile, e.g.  tuned-adm profile throughput-performance  + a custom profile with transparent_hugepages=never
```

Use **PGTune** (pgtune.leopard.in.ua) for a first configuration: enter RAM, CPUs, storage type and workload (OLTP/web/DW). Then **measure and adjust** using `pg_stat_statements`, temp-file logs and the cache hit ratio.

> [!warning] ⚠️ Production Pitfalls
> - The OOM killer targeting the postmaster's child kills **all** connections: PostgreSQL restarts every backend to protect shared memory. Set `vm.overcommit_memory = 2` and keep `work_mem` sane. On RHEL with systemd, you can also set `OOMScoreAdjust=-1000` for the postmaster in the unit file.
> - Changing `shared_buffers` needs a **restart**. Plan it with a failover (Patroni) rather than downtime.

> [!tip] 💡 Best Practice
> Change one thing at a time, and benchmark with `pgbench` or a replay of real traffic. Keep a short changelog of config changes with the reason and the observed effect.

### 4.10 Level 4 Exercises

1. Find the 5 queries with the highest total time and the 5 most frequently called. Which one would you optimise first, and why?
2. The query `SELECT * FROM app.orders WHERE status = 'pending' ORDER BY created_at LIMIT 50` is slow. Design the best index for it.
3. `EXPLAIN ANALYZE` shows `rows=1` estimated vs `rows=48210` actual on a Nested Loop's outer side. List three possible causes and fixes.
4. Rewrite `WHERE extract(year FROM created_at) = 2025` so it can use an index.
5. Get an Index Only Scan for "average progress per course for course 7", and explain what `Heap Fetches` tells you.

<details><summary>Solutions</summary>

1. Use the queries in 4.8 (`ORDER BY total_exec_time` and `ORDER BY calls`). Optimise by **total time first**, because that is the real load on the server. A 2 ms query called 5M times/day costs more than a 10 s query run twice a day. A huge-call-count query is often an N+1 problem, which is best fixed in the application.

```sql
-- 2  partial index matching both the filter and the sort
CREATE INDEX CONCURRENTLY orders_pending_created_idx ON app.orders (created_at) WHERE status = 'pending';
```

3. (a) Stale stats → `ANALYZE`. (b) Correlated predicates → `CREATE STATISTICS (mcv, dependencies)`. (c) Expressions/JSONB/function results with no stats → expression index or generated column. Also: skew hidden by a generic plan → `plan_cache_mode = force_custom_plan`.

```sql
-- 4
WHERE created_at >= '2025-01-01' AND created_at < '2026-01-01'

-- 5
CREATE INDEX IF NOT EXISTS enrollments_course_cover_idx ON app.enrollments (course_id) INCLUDE (progress_pct);
VACUUM (ANALYZE) app.enrollments;
EXPLAIN (ANALYZE, BUFFERS) SELECT avg(progress_pct) FROM app.enrollments WHERE course_id = 7;
-- Heap Fetches = number of rows whose page wasn't all-visible, so the heap had to be checked.
-- High numbers → table needs vacuuming (visibility map out of date) or is updated too often.
```

</details>

---

## Level 5 - Concurrency, Transactions and Internals

### 5.1 ACID and Transactions

| Property | How PostgreSQL provides it |
|---|---|
| **Atomicity** | A transaction's row versions become visible together at commit (commit status in `pg_xact`), or never |
| **Consistency** | Constraints, triggers and FKs are checked; deferred constraints at commit |
| **Isolation** | MVCC snapshots + locks + SSI (5.3) |
| **Durability** | WAL is flushed to disk at commit (`synchronous_commit = on`) before success is returned |

```sql
BEGIN;                                   -- or START TRANSACTION
UPDATE app.courses SET price = price + 1 WHERE id = 1;
SAVEPOINT before_risky;
UPDATE app.courses SET price = -5 WHERE id = 2;      -- fails the CHECK
ROLLBACK TO SAVEPOINT before_risky;      -- undo only the part after the savepoint
COMMIT;

-- After any error, the transaction is ABORTED until you roll back:
BEGIN;
SELECT 1/0;                              -- ERROR
SELECT 1;                                -- ERROR: current transaction is aborted, commands ignored until end of transaction block
ROLLBACK;
```

> 🆚 SQL Server: PostgreSQL has **no `XACT_ABORT OFF` behaviour**. After an error the entire transaction is unusable until `ROLLBACK` (or `ROLLBACK TO SAVEPOINT`). There are also no nested transactions with `@@TRANCOUNT` semantics; use savepoints.

> [!warning] ⚠️ Production Pitfalls
> **Idle-in-transaction sessions** (an app opened a transaction, then waited on an HTTP call) hold locks and block VACUUM cleanup cluster-wide. Set `idle_in_transaction_session_timeout` (e.g. 60s for app roles) and never do network I/O inside a DB transaction.

> [!tip] 💡 Best Practice
> Keep transactions **short and focused**: read, decide, write, commit. In .NET, scope `await using var tx = await conn.BeginTransactionAsync()` as tightly as possible.

### 5.2 MVCC Internals

PostgreSQL never overwrites a row in place. An `UPDATE` writes a **new row version** (tuple) and marks the old one as expired. Each tuple carries hidden system columns:

| Column | Meaning |
|---|---|
| `xmin` | ID of the transaction that **created** this version |
| `xmax` | ID of the transaction that **deleted/updated** it (0 if alive), or that locked it |
| `ctid` | Physical location `(page, item)`. Changes when the row is updated |

```sql
CREATE TABLE app.mvcc_demo (id int PRIMARY KEY, val text);
INSERT INTO app.mvcc_demo VALUES (1, 'a');

SELECT xmin, xmax, ctid, * FROM app.mvcc_demo;      -- e.g. xmin=1001 xmax=0 ctid=(0,1)
UPDATE app.mvcc_demo SET val = 'b' WHERE id = 1;
SELECT xmin, xmax, ctid, * FROM app.mvcc_demo;      -- new version: xmin=1002, ctid=(0,2)
SELECT txid_current();                              -- your current transaction ID

-- See the dead version physically (pageinspect, superuser)
CREATE EXTENSION IF NOT EXISTS pageinspect;
SELECT lp, t_xmin, t_xmax, t_ctid
FROM heap_page_items(get_raw_page('app.mvcc_demo', 0));
-- lp=1 has t_xmax set (dead to new snapshots), lp=2 is the live version
```

**Visibility rule (simplified):** a tuple is visible to your snapshot if `xmin` committed before your snapshot was taken, **and** `xmax` is empty, or aborted, or not yet committed as of your snapshot.

Consequences:

- **Readers never block writers, and writers never block readers.** Only writers to the *same row* block each other.
- Every `UPDATE`/`DELETE` leaves a **dead tuple** that **VACUUM** must reclaim later (5.9).
- An `UPDATE` touching any indexed column also creates **new index entries** (unless HOT, 5.10).

> 🆚 SQL Server: with RCSI/snapshot isolation, SQL Server keeps old versions in **tempdb's version store** and updates rows in place. PostgreSQL keeps old versions **in the table itself**. That's why VACUUM exists and why "bloat" is a PostgreSQL word. `WITH (NOLOCK)` has no equivalent and no need: plain reads are already non-blocking and consistent.

> [!tip] 💡 Best Practice
> Design for MVCC. Avoid patterns that update the **same row** very frequently (counters, `last_seen_at` on every request); they create dead tuples quickly and serialise writers (see 6.7).

### 5.3 Isolation Levels and Anomalies

| Level | Dirty read | Non-repeatable read | Phantom | Serialization anomaly (write skew) | Notes in PostgreSQL |
|---|---|---|---|---|---|
| Read Uncommitted | ✗ (never in PG) | possible | possible | possible | Behaves exactly like Read Committed |
| **Read Committed** (default) | ✗ | possible | possible | possible | New snapshot **per statement** |
| Repeatable Read | ✗ | ✗ | ✗ (PG is stricter than the standard) | possible | One snapshot **per transaction**; concurrent update → error `40001` |
| Serializable | ✗ | ✗ | ✗ | ✗ | SSI: detects dangerous patterns, aborts one transaction with `40001` |

**Non-repeatable read in Read Committed** (two psql sessions):

```sql
-- Session A                                    -- Session B
BEGIN;
SELECT price FROM app.courses WHERE id = 1;     -- 10.00
                                                UPDATE app.courses SET price = 20 WHERE id = 1;  -- autocommit
SELECT price FROM app.courses WHERE id = 1;     -- 20.00 (changed inside A's transaction!)
COMMIT;
```

**Lost update** (read-modify-write in application code):

```sql
-- A: SELECT progress_pct ... → 40     B: SELECT progress_pct ... → 40
-- A: UPDATE ... SET progress_pct = 40 + 10    B: UPDATE ... SET progress_pct = 40 + 20
-- Final: 60 — A's +10 is lost.
-- Fixes:
UPDATE app.enrollments SET progress_pct = LEAST(100, progress_pct + 10) WHERE user_id = 1 AND course_id = 1;  -- atomic
-- or SELECT ... FOR UPDATE first (5.4), or optimistic concurrency (xmin / version column, Level 11)
```

**Write skew** (only Serializable prevents it). Rule: "a course must always have at least one active instructor assignment":

```sql
CREATE TABLE app.course_instructors (course_id bigint, instructor_id bigint, active boolean, PRIMARY KEY (course_id, instructor_id));
INSERT INTO app.course_instructors VALUES (1, 50, true), (1, 100, true);

-- Session A (REPEATABLE READ)                  -- Session B (REPEATABLE READ)
BEGIN ISOLATION LEVEL REPEATABLE READ;          BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT count(*) FROM app.course_instructors     SELECT count(*) FROM app.course_instructors
 WHERE course_id = 1 AND active;  -- 2            WHERE course_id = 1 AND active;  -- 2
UPDATE app.course_instructors SET active=false  UPDATE app.course_instructors SET active=false
 WHERE course_id=1 AND instructor_id=50;          WHERE course_id=1 AND instructor_id=100;
COMMIT;                                         COMMIT;   -- both succeed → zero active instructors!

-- With ISOLATION LEVEL SERIALIZABLE, the second COMMIT fails:
-- ERROR: could not serialize access due to read/write dependencies among transactions (SQLSTATE 40001)
```

> [!warning] ⚠️ Production Pitfalls
> - Repeatable Read and Serializable **require retry logic** in the application. `40001` is an expected outcome, not a bug. In .NET, Npgsql's `PostgresException.IsTransient` is true for these; EF Core's `EnableRetryOnFailure()` retries whole transactions.
> - Serializable adds predicate-lock tracking overhead and more aborts under contention. Use it for the specific transactions that need it, not as a global default.

> [!tip] 💡 Best Practice
> Stay on **Read Committed** and make each critical operation safe with **atomic statements**, **constraints**, or **explicit row locks**. Reach for Serializable (with retries) when the invariant spans multiple rows and can't be expressed as a constraint.

### 5.4 Row Locks - FOR UPDATE, SKIP LOCKED, NOWAIT

| Lock mode | Blocks | Use |
|---|---|---|
| `FOR UPDATE` | All other row locks and updates/deletes | Read-then-update of the row |
| `FOR NO KEY UPDATE` | Like FOR UPDATE but allows `FOR KEY SHARE` (FK checks) | Plain `UPDATE`s take this; use it for read-then-update that doesn't change keys |
| `FOR SHARE` | Updates/deletes, but allows other `FOR SHARE` | Ensure a row doesn't change while you work |
| `FOR KEY SHARE` | Deletes and key updates | Taken by FK checks on the parent row |

```sql
-- Pessimistic read-modify-write
BEGIN;
SELECT id, status FROM app.orders WHERE id = 100 FOR UPDATE;    -- others wanting this row wait
UPDATE app.orders SET status = 'paid' WHERE id = 100;
COMMIT;

-- Fail fast instead of waiting
SELECT * FROM app.orders WHERE id = 100 FOR UPDATE NOWAIT;     -- ERROR 55P03 if locked

-- Wait at most N
SET lock_timeout = '2s';

-- Skip rows locked by others (queues, 5.8)
SELECT id FROM app.orders WHERE status = 'pending' ORDER BY id LIMIT 10 FOR UPDATE SKIP LOCKED;

-- Lock only one table's rows in a join
SELECT o.id FROM app.orders o JOIN app.users u ON u.id = o.user_id
WHERE o.id = 100 FOR UPDATE OF o;
```

> [!warning] ⚠️ Production Pitfalls
> Row locks are stored **in the tuple header** (`xmax`), not in memory, so locking millions of rows is possible. But `SELECT ... FOR UPDATE` on many rows **writes** to each locked page (WAL + dirty pages), and `FOR SHARE` by multiple transactions creates **MultiXacts**, which have their own wraparound limits (5.11).

> [!tip] 💡 Best Practice
> Prefer `FOR NO KEY UPDATE` over `FOR UPDATE` when you won't change the primary key. It doesn't block FK checks from child inserts (e.g. inserting `order_items` while the order is locked).

### 5.5 Table Lock Levels

Every statement takes a table-level lock. They matter most for DDL.

| Lock | Taken by | Conflicts with |
|---|---|---|
| ACCESS SHARE | `SELECT` | ACCESS EXCLUSIVE only |
| ROW SHARE | `SELECT FOR UPDATE/SHARE` | EXCLUSIVE, ACCESS EXCLUSIVE |
| ROW EXCLUSIVE | `INSERT`, `UPDATE`, `DELETE`, `MERGE` | SHARE and stronger |
| SHARE UPDATE EXCLUSIVE | `VACUUM`, `ANALYZE`, `CREATE INDEX CONCURRENTLY`, `VALIDATE CONSTRAINT`, some `ALTER TABLE` | Itself and stronger (so two of these on one table queue) |
| SHARE | `CREATE INDEX` (non-concurrent) | ROW EXCLUSIVE and stronger → **blocks writes** |
| SHARE ROW EXCLUSIVE | `CREATE TRIGGER`, `ADD FOREIGN KEY` (on both tables) | ROW EXCLUSIVE and stronger |
| EXCLUSIVE | `REFRESH MATERIALIZED VIEW CONCURRENTLY` | Everything except ACCESS SHARE |
| ACCESS EXCLUSIVE | `DROP`, `TRUNCATE`, most `ALTER TABLE`, `VACUUM FULL`, `CLUSTER`, `REFRESH MATERIALIZED VIEW` | **Everything**, including plain `SELECT` |

**The lock queue problem.** Locks are granted in **queue order**. If a long `SELECT` holds ACCESS SHARE and an `ALTER TABLE` waits for ACCESS EXCLUSIVE, **every new `SELECT` queues behind the `ALTER`**. The table is effectively down.

```sql
-- Safe DDL wrapper: give up quickly and retry later instead of stalling the app
SET lock_timeout = '3s';
SET statement_timeout = '15min';
ALTER TABLE app.courses ADD COLUMN subtitle text;
```

> [!tip] 💡 Best Practice
> Every migration in production runs with `lock_timeout` set, plus an automatic retry with backoff. Tools like `pgroll` and `reshape`, or a hand-written retry loop in your deployment pipeline, do this for you.

### 5.6 Advisory Locks

Advisory locks are application-defined locks on an arbitrary 64-bit key. PostgreSQL enforces them but attaches no meaning to them. They are good for "only one instance of this job may run" and for serialising work on a logical entity.

```sql
-- Transaction-scoped: released automatically at COMMIT/ROLLBACK (pooler-safe)
BEGIN;
SELECT pg_advisory_xact_lock(hashtextextended('nightly-billing', 0));   -- waits if taken
-- ... do the job ...
COMMIT;

-- Non-blocking try: true if acquired, false if someone else holds it
SELECT pg_try_advisory_xact_lock(hashtextextended('refresh-mv-course-stats', 0));

-- Per-entity lock with two int keys (namespace, id)
SELECT pg_advisory_xact_lock(42 /* 'user-wallet' namespace */, 1001 /* user id */);

-- Session-scoped (held until unlock or disconnect)
SELECT pg_advisory_lock(12345);
SELECT pg_advisory_unlock(12345);

-- Who holds advisory locks?
SELECT locktype, classid, objid, pid, granted FROM pg_locks WHERE locktype = 'advisory';
```

> [!warning] ⚠️ Production Pitfalls
> **Session-level** advisory locks + PgBouncer in **transaction mode** = locks held by a server connection that another client gets next, or released "randomly". With transaction pooling, use only `pg_advisory_xact_lock`.

> [!tip] 💡 Best Practice
> Use advisory locks for **leader election of cron-like jobs** across multiple app instances (Hangfire/Quartz alternatives), and use `pg_try_*` so that a second instance simply skips instead of piling up.

### 5.7 Deadlocks and Lock Debugging

A deadlock: A locks row 1 and wants row 2; B locks row 2 and wants row 1. After `deadlock_timeout` (default 1s), PostgreSQL detects the cycle and aborts one transaction with `40P01`.

```sql
-- Session A                                        -- Session B
BEGIN;                                              BEGIN;
UPDATE app.courses SET price=price WHERE id=1;      UPDATE app.courses SET price=price WHERE id=2;
UPDATE app.courses SET price=price WHERE id=2;      UPDATE app.courses SET price=price WHERE id=1;
-- waits...                                         -- ERROR: deadlock detected (one of them)
```

The server log (with `log_lock_waits = on`) shows both statements and PIDs.

**Who is blocking whom, right now:**

```sql
SELECT a.pid,
       pg_blocking_pids(a.pid)                AS blocked_by,
       a.usename, a.application_name,
       a.wait_event_type, a.wait_event,
       now() - a.xact_start                   AS xact_age,
       left(a.query, 80)                      AS query
FROM pg_stat_activity a
WHERE cardinality(pg_blocking_pids(a.pid)) > 0;

-- Full blocking tree (root blockers first)
WITH RECURSIVE tree AS (
    SELECT pid, pg_blocking_pids(pid) AS blockers, 1 AS lvl, ARRAY[pid] AS path
    FROM pg_stat_activity
    WHERE cardinality(pg_blocking_pids(pid)) = 0
      AND pid IN (SELECT unnest(pg_blocking_pids(pid)) FROM pg_stat_activity)
  UNION ALL
    SELECT a.pid, pg_blocking_pids(a.pid), t.lvl + 1, t.path || a.pid
    FROM pg_stat_activity a JOIN tree t ON t.pid = ANY (pg_blocking_pids(a.pid))
    WHERE NOT a.pid = ANY (t.path)
)
SELECT repeat('  ', lvl - 1) || t.pid AS pid_tree, a.state, now() - a.xact_start AS xact_age, left(a.query, 60) AS query
FROM tree t JOIN pg_stat_activity a USING (pid)
ORDER BY path;

-- Raw lock view for one table
SELECT l.pid, l.mode, l.granted, a.query
FROM pg_locks l JOIN pg_stat_activity a USING (pid)
WHERE l.relation = 'app.orders'::regclass;
```

> [!warning] ⚠️ Production Pitfalls
> Deadlocks in applications almost always come from **inconsistent lock ordering**: updating rows in different orders in different code paths, or batch updates whose rows arrive in random order.

> [!tip] 💡 Best Practice
> Always lock and update multiple rows in a **deterministic order** (`ORDER BY id` in `SELECT ... FOR UPDATE`, sort IDs in code before batch updates), and treat `40P01` as retryable.

### 5.8 Job Queue with SKIP LOCKED

`FOR UPDATE SKIP LOCKED` turns a table into a reliable, concurrent work queue. Many workers can poll without blocking each other, and a job's lock disappears if its worker crashes (the transaction rolls back).

```sql
CREATE TABLE app.jobs (
    id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    queue        text        NOT NULL DEFAULT 'default',
    payload      jsonb       NOT NULL,
    status       text        NOT NULL DEFAULT 'pending' CHECK (status IN ('pending','running','done','failed')),
    attempts     int         NOT NULL DEFAULT 0,
    max_attempts int         NOT NULL DEFAULT 5,
    run_after    timestamptz NOT NULL DEFAULT now(),
    locked_until timestamptz,
    last_error   text,
    created_at   timestamptz NOT NULL DEFAULT now()
);
-- Small, hot partial index: only jobs that may be picked up
CREATE INDEX jobs_ready_idx ON app.jobs (queue, run_after) WHERE status IN ('pending','running');

INSERT INTO app.jobs (payload) SELECT jsonb_build_object('email_user', g) FROM generate_series(1, 1000) g;

-- Worker: claim up to 10 jobs (short transaction), then process OUTSIDE the transaction
WITH next AS (
    SELECT id FROM app.jobs
    WHERE queue = 'default'
      AND run_after <= now()
      AND (status = 'pending' OR (status = 'running' AND locked_until < now()))   -- reclaim stuck jobs
    ORDER BY run_after, id
    LIMIT 10
    FOR UPDATE SKIP LOCKED
)
UPDATE app.jobs j
SET status = 'running', attempts = attempts + 1, locked_until = now() + interval '5 minutes'
FROM next
WHERE j.id = next.id
RETURNING j.id, j.payload, j.attempts;

-- On success
UPDATE app.jobs SET status = 'done', locked_until = NULL WHERE id = 1;

-- On failure: exponential backoff, or give up
UPDATE app.jobs
SET status = CASE WHEN attempts >= max_attempts THEN 'failed' ELSE 'pending' END,
    run_after = now() + (interval '1 second' * power(2, attempts)),
    last_error = 'SMTP timeout', locked_until = NULL
WHERE id = 2;

-- Wake workers instantly instead of polling every N seconds
NOTIFY jobs_default;      -- workers run: LISTEN jobs_default;  (Npgsql: conn.Notification += ...; await conn.WaitAsync())
```

> [!warning] ⚠️ Production Pitfalls
> - **Don't keep the transaction open while processing** (sending email, calling Paymob). Claim with a "lease" (`locked_until`), commit, process, then mark done. Otherwise long transactions block VACUUM across the whole database.
> - Queue tables churn constantly: many dead tuples. Tune autovacuum aggressively for them (5.9), delete or partition-drop old `done` rows, and keep the "ready" index partial.
> - `LISTEN` needs a dedicated session connection. It doesn't work through PgBouncer in transaction mode.

> [!tip] 💡 Best Practice
> For .NET, mature libraries implement this pattern for you, such as Hangfire.PostgreSql, or MassTransit/Wolverine with PostgreSQL transports. Up to thousands of jobs per second, a PostgreSQL queue avoids running a separate broker. Beyond that, or for fan-out pub/sub, use a real broker fed by the outbox (6.6).

### 5.9 VACUUM, Autovacuum and Bloat

VACUUM:

1. Removes dead tuples and makes their space **reusable** (it doesn't shrink the file, except for empty pages at the end).
2. Updates the **visibility map** (enabling index-only scans) and the **free space map**.
3. **Freezes** old tuples to prevent XID wraparound (5.11).
4. With `ANALYZE`, refreshes statistics.

| Command | Lock | Effect |
|---|---|---|
| `VACUUM t` | SHARE UPDATE EXCLUSIVE (reads/writes continue) | Reclaims space for reuse |
| `VACUUM (ANALYZE, VERBOSE) t` | same | + stats + report |
| `VACUUM (FREEZE) t` | same | Aggressively freezes all tuples |
| `VACUUM FULL t` | **ACCESS EXCLUSIVE** (table offline) | Rewrites table compactly; needs 2× space temporarily |
| `pg_repack` (extension) | Brief locks only | Online equivalent of VACUUM FULL / CLUSTER |

**When autovacuum runs on a table:**

```
vacuum  when  n_dead_tup         > autovacuum_vacuum_threshold (50)  + autovacuum_vacuum_scale_factor (0.2)  × reltuples
analyze when  n_mod_since_analyze > autovacuum_analyze_threshold (50) + autovacuum_analyze_scale_factor (0.1) × reltuples
insert-only (PG13+): n_ins_since_vacuum > autovacuum_vacuum_insert_threshold (1000) + insert_scale_factor (0.2) × reltuples
```

On a 100M-row table, the default waits for **20M dead rows**, which is far too late. Tune big and hot tables individually:

```sql
ALTER TABLE app.orders SET (
    autovacuum_vacuum_scale_factor  = 0.01,     -- 1% instead of 20%
    autovacuum_analyze_scale_factor = 0.005,
    autovacuum_vacuum_cost_limit    = 2000      -- let it work faster on this table
);

ALTER TABLE app.jobs SET (
    autovacuum_vacuum_scale_factor = 0,
    autovacuum_vacuum_threshold    = 1000,      -- vacuum every ~1000 dead rows
    fillfactor = 80
);
```

Global settings that are usually too conservative for modern hardware:

```ini
autovacuum_max_workers = 5                 # default 3 (restart needed before PG18)
autovacuum_naptime = 15s                   # default 1min
autovacuum_vacuum_cost_limit = 2000        # default -1 → vacuum_cost_limit (200): very slow on SSDs
autovacuum_vacuum_cost_delay = 2ms         # default 2ms (PG12+)
maintenance_work_mem / autovacuum_work_mem = 1GB   # PG17's new TidStore uses memory far more efficiently
log_autovacuum_min_duration = 10s
```

**Monitoring:**

```sql
-- Dead tuples and last (auto)vacuum per table
SELECT relname, n_live_tup, n_dead_tup,
       round(100.0 * n_dead_tup / nullif(n_live_tup + n_dead_tup, 0), 1) AS dead_pct,
       last_vacuum, last_autovacuum, autovacuum_count
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC LIMIT 15;

-- Vacuum in progress
SELECT p.pid, p.relid::regclass, p.phase, p.heap_blks_scanned, p.heap_blks_total,
       p.index_vacuum_count, now() - a.xact_start AS running_for
FROM pg_stat_progress_vacuum p JOIN pg_stat_activity a USING (pid);

-- Precise bloat for one table (pgstattuple; reads the whole table — use _approx on big ones)
CREATE EXTENSION IF NOT EXISTS pgstattuple;
SELECT * FROM pgstattuple_approx('app.orders');
```

**What prevents VACUUM from removing dead tuples** — the "xmin horizon". VACUUM can only remove tuples that are dead to **every** possible snapshot. These hold the horizon back for the **whole cluster**:

| Holder | Find it |
|---|---|
| Long-running / idle-in-transaction sessions | `pg_stat_activity` where `backend_xmin` is old |
| Abandoned replication slots | `pg_replication_slots` (`xmin`, `catalog_xmin`, `active = false`) |
| Forgotten prepared transactions | `pg_prepared_xacts` |
| Standby queries with `hot_standby_feedback = on` | `pg_stat_replication.backend_xmin` |

```sql
SELECT 'session' AS src, pid::text AS id, age(backend_xmin) AS xmin_age, now() - xact_start AS dur
FROM pg_stat_activity WHERE backend_xmin IS NOT NULL
UNION ALL
SELECT 'slot', slot_name, age(xmin), NULL FROM pg_replication_slots WHERE xmin IS NOT NULL
UNION ALL
SELECT 'slot_catalog', slot_name, age(catalog_xmin), NULL FROM pg_replication_slots WHERE catalog_xmin IS NOT NULL
UNION ALL
SELECT 'prepared', gid, age(transaction), now() - prepared FROM pg_prepared_xacts
ORDER BY xmin_age DESC NULLS LAST;
```

> [!warning] ⚠️ Production Pitfalls
> - **Never disable autovacuum** "because it uses I/O". The bloat and wraparound that follow are far worse. If it hurts, tune it to run **more often** with smaller chunks.
> - `VACUUM FULL` in business hours takes the table offline. Use `pg_repack`.
> - A cancelled autovacuum (e.g. you ran DDL and it auto-cancelled the vacuum) on a table close to wraparound comes back immediately as a non-cancellable "to prevent wraparound" vacuum.

> [!tip] 💡 Best Practice
> Alert on: dead tuple percentage on large tables, the age of the oldest transaction / xmin horizon, and tables not autovacuumed in N days. Fix the **holders** before tuning thresholds.

### 5.10 HOT Updates and fillfactor

A **HOT (Heap-Only Tuple) update** happens when:

1. No **indexed** column is modified, and
2. The new version fits on the **same page**.

Then **no index entries are written**: the old tuple points to the new one in a chain within the page, and pages can be pruned without a full VACUUM. That is dramatically less write amplification.

```sql
-- HOT ratio per table: low ratio on update-heavy tables = opportunity
SELECT relname, n_tup_upd, n_tup_hot_upd,
       round(100.0 * n_tup_hot_upd / nullif(n_tup_upd, 0), 1) AS hot_pct
FROM pg_stat_user_tables
WHERE n_tup_upd > 0
ORDER BY n_tup_upd DESC;

-- Leave free space on each page so updated versions fit (applies to new pages; rewrite to apply to all)
ALTER TABLE app.enrollments SET (fillfactor = 85);
```

> [!warning] ⚠️ Production Pitfalls
> - Adding an index on a frequently updated column (e.g. `updated_at`, `progress_pct`) **silently disables HOT** for every update of that column, which can multiply WAL and bloat. Before indexing a hot column, check the HOT ratio first.
> - Our `updated_at` trigger changes `updated_at` on every update. That's fine as long as `updated_at` is **not indexed**.

> [!tip] 💡 Best Practice
> For update-heavy tables, use `fillfactor` 70–90, keep frequently updated columns un-indexed, and watch `hot_pct`. PG16+ also tracks `n_tup_newpage_upd` (updates that had to move to another page), which tells you whether fillfactor is too high.

### 5.11 Transaction ID Wraparound

Transaction IDs are **32-bit** (~4.2 billion), compared with modulo-2³² arithmetic. Each XID sees about 2.1 billion XIDs as "past" and 2.1 billion as "future". If an old tuple's `xmin` falls more than 2.1 billion transactions behind, it would suddenly appear to be **in the future**, and the data would become invisible.

To prevent that, VACUUM **freezes** old tuples (marks them "visible to everyone forever"). The safety net is layered:

| `age(datfrozenxid)` | What happens |
|---|---|
| > `autovacuum_freeze_max_age` (200M default) | Anti-wraparound autovacuum is forced on the table, even with autovacuum disabled |
| > `vacuum_failsafe_age` (1.6B, PG14+) | VACUUM enters **failsafe**: skips index cleanup and cost delays, freezing as fast as possible |
| ~40M XIDs left | `WARNING: database "x" must be vacuumed within N transactions` in every session |
| ~3M XIDs left | **The server refuses to assign new XIDs**, so all writes fail with `database is not accepting commands that assign new transaction IDs`. That's an outage |

This has taken down real production systems: Sentry (2015) and Mailchimp's Mandrill (2019) are well-known public post-mortems. The usual root cause is autovacuum unable to finish (long transactions, an abandoned replication slot, an enormous table with throttled vacuum) on a high-write system.

```sql
-- Database-level: how close are we? (percent of the ~2.1B limit)
SELECT datname, age(datfrozenxid) AS xid_age,
       round(100.0 * age(datfrozenxid) / 2147483647, 2) AS pct_to_wraparound
FROM pg_database ORDER BY xid_age DESC;

-- Table-level: which tables need freezing most urgently
SELECT c.oid::regclass AS table_name,
       age(c.relfrozenxid) AS xid_age,
       mxid_age(c.relminmxid) AS multixact_age,
       pg_size_pretty(pg_total_relation_size(c.oid)) AS size
FROM pg_class c
WHERE c.relkind IN ('r','m','t')
ORDER BY age(c.relfrozenxid) DESC
LIMIT 10;
```

**Emergency procedure when warnings appear:**

1. Find and remove what blocks freezing (5.9): kill old sessions, drop abandoned slots, `ROLLBACK PREPARED` orphaned transactions.
2. Run a manual `VACUUM (FREEZE, VERBOSE)` on the oldest tables, biggest age first. Several in parallel on different tables is fine. Set `vacuum_cost_delay = 0` in that session.
3. Do **not** restart the server hoping it helps, because it doesn't. On PG14+ the documentation explicitly advises **against** single-user mode: a plain `VACUUM` still runs after the stop limit and is all you need. Never use `VACUUM FULL` here, because it doesn't help and takes much longer.

> [!warning] ⚠️ Production Pitfalls
> **MultiXact IDs** (created by concurrent `FOR SHARE`/`FOR KEY SHARE` locks, e.g. lots of FK checks on the same parent row) have their **own** wraparound. Monitor `mxid_age(datminmxid)` too.

> [!tip] 💡 Best Practice
> Alert at `age(datfrozenxid)` > 500M (warning) and > 1B (critical). Healthy systems sit well below 300M. Run `vacuumdb --all --freeze --jobs=4` during quiet periods on very high-write systems.

### 5.12 WAL, Checkpoints, TOAST and Page Layout

**WAL (Write-Ahead Log).** Every change is written to WAL *before* the data page is modified on disk. At commit, only the WAL needs to be flushed (sequential I/O). Data pages are written lazily.

```sql
SELECT pg_current_wal_lsn(), pg_walfile_name(pg_current_wal_lsn());     -- position in the log (LSN)
SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), '0/0'));   -- total WAL generated so far

-- WAL generation of one statement
EXPLAIN (ANALYZE, WAL) UPDATE app.courses SET price = price WHERE level = 1;

-- Cluster-wide WAL stats (PG14+)
SELECT wal_records, wal_fpi, pg_size_pretty(wal_bytes) AS wal_bytes FROM pg_stat_wal;
```

**Checkpoints** write all dirty pages to disk so that crash recovery only needs to replay WAL from the last checkpoint. They are triggered by `checkpoint_timeout` (default 5 min) or when WAL reaches `max_wal_size` (default 1 GB).

```sql
-- PG17+: checkpoint stats moved to pg_stat_checkpointer
SELECT num_timed, num_requested, write_time, sync_time, buffers_written FROM pg_stat_checkpointer;
-- PG ≤ 16:
-- SELECT checkpoints_timed, checkpoints_req, buffers_checkpoint, buffers_backend FROM pg_stat_bgwriter;
```

If `num_requested` (forced by WAL volume) is high compared with `num_timed`, `max_wal_size` is too small. Frequent checkpoints mean more I/O, and after each checkpoint the **first change to every page writes a full 8 KB page image** to WAL (`full_page_writes`), which causes WAL spikes.

```ini
checkpoint_timeout = 15min
max_wal_size = 16GB                     # sized so most checkpoints are time-triggered
checkpoint_completion_target = 0.9      # spread writes (default 0.9 since PG14)
wal_compression = zstd                  # PG15+: compresses full-page images (lz4/zstd)
```

`synchronous_commit` levels trade durability for latency:

| Value | Commit returns after | Risk on crash |
|---|---|---|
| `remote_apply` | Applied on sync standby | None (read-your-writes on replica) |
| `on` (default) | WAL flushed locally (+ sync standby flush if configured) | None |
| `remote_write` | Sync standby received WAL (OS cache) | Standby OS crash + primary crash |
| `local` | Local flush only, ignore standbys | Lose on failover |
| `off` | Before flush (≤ 3× `wal_writer_delay`) | Last ~600 ms of commits lost, **no corruption** |

`SET LOCAL synchronous_commit = off` is a legitimate trick for non-critical writes like analytics events or session pings.

**Page layout (8 KB):**

```
┌──────────────────────────────────────── 8192 bytes ────────────────────────────────────────┐
│ PageHeader (24 B) │ ItemId1 ItemId2 ItemId3 ... →        free space        ← ... Tuple3 Tuple2 Tuple1 │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
 Each tuple: header (23 B + null bitmap, padded to 24) + column data (aligned to 8/4/2/1 bytes)
```

Column order affects row size through **alignment padding**. Put 8-byte columns (`bigint`, `timestamptz`, `float8`) first, then 4-byte, then 2-byte, then variable-length ones:

```sql
-- (boolean, bigint, boolean, bigint) wastes 14 bytes per row in padding; (bigint, bigint, boolean, boolean) wastes none
SELECT pg_column_size(ROW(true, 1::bigint, true, 2::bigint)) AS padded,
       pg_column_size(ROW(1::bigint, 2::bigint, true, true)) AS packed;
```

**TOAST (The Oversized-Attribute Storage Technique).** Values that make a row exceed ~2 KB are compressed (`pglz`, or `lz4` in PG14+) and/or moved out-of-line into a hidden TOAST table in 2 KB chunks. Reading a TOASTed column costs extra I/O, which is why `SELECT *` on tables with big `jsonb`/`text` columns is expensive.

```sql
SELECT c.relname, t.relname AS toast_table,
       pg_size_pretty(pg_relation_size(c.reltoastrelid)) AS toast_size
FROM pg_class c JOIN pg_class t ON t.oid = c.reltoastrelid
WHERE c.relnamespace = 'app'::regnamespace AND c.relkind = 'r';

ALTER TABLE app.payments ALTER COLUMN raw_response SET COMPRESSION lz4;   -- PG14+: faster than pglz (affects new values)
-- default_toast_compression = lz4 in postgresql.conf for new tables
```

> [!warning] ⚠️ Production Pitfalls
> - Mass updates right after a checkpoint generate a burst of full-page images, so replicas lag and WAL archiving falls behind. Spread big batch jobs out.
> - `fsync = off` or `full_page_writes = off` risk **unrecoverable corruption** after a power loss. They are only for throw-away bulk loads, never for production.

> [!tip] 💡 Best Practice
> Size `max_wal_size` so checkpoints are mostly timed. Enable `wal_compression`. Use `lz4` TOAST compression. When designing wide tables, order columns by alignment and keep big, rarely read blobs in a separate 1:1 table.

### 5.13 Level 5 Exercises

1. Two sessions run `UPDATE app.enrollments SET progress_pct = progress_pct + 10 WHERE user_id=1 AND course_id=1` at the same time in Read Committed. Is any update lost? Why?
2. Write the query an on-call engineer runs first when "the database is slow and everything is waiting".
3. A table has 50M rows and 15M dead tuples, and autovacuum ran 2 hours ago. Give three possible explanations and how you'd check each.
4. Make the job queue claim jobs for a specific `queue` fairly across priorities: add a `priority smallint` (1 = highest) and adjust the index and claim query.
5. `age(datfrozenxid)` is 1.2B and rising. Write your action plan.

<details><summary>Solutions</summary>

1. No. The second `UPDATE` blocks on the row lock. When the first commits, Read Committed **re-evaluates** the `WHERE` against the newly committed row version and applies `progress_pct + 10` to the **new** value (EvalPlanQual). Lost updates only happen with read-in-app-then-write patterns.

```sql
-- 2
SELECT pid, pg_blocking_pids(pid) AS blocked_by, state, wait_event_type, wait_event,
       now() - xact_start AS xact_age, left(query, 100) AS query
FROM pg_stat_activity
WHERE state <> 'idle' AND pid <> pg_backend_pid()
ORDER BY xact_start NULLS LAST;
-- then the blocking-tree query from 5.7 to find the root blocker
```

3. (a) **xmin horizon held back** by a long transaction, idle-in-transaction session, replication slot, prepared transaction or `hot_standby_feedback` → the holder query in 5.9. (b) **Autovacuum can't keep up** (cost limit too low, too few workers, huge indexes) → `pg_stat_progress_vacuum`, `log_autovacuum_min_duration` output. (c) **Thresholds too high** for a big table (20% = 10M rows) → lower `autovacuum_vacuum_scale_factor` for the table.

```sql
-- 4
ALTER TABLE app.jobs ADD COLUMN priority smallint NOT NULL DEFAULT 5;
DROP INDEX app.jobs_ready_idx;
CREATE INDEX jobs_ready_idx ON app.jobs (queue, priority, run_after) WHERE status IN ('pending','running');
-- claim: ... WHERE queue = $1 AND run_after <= now() AND (...) ORDER BY priority, run_after, id LIMIT 10 FOR UPDATE SKIP LOCKED
-- (To avoid starving low priorities, age the priority: ORDER BY priority - extract(epoch FROM now()-created_at)/3600, ...)
```

5. (1) Page the DBA on-call; this is roughly 900M XIDs from an outage. (2) Find horizon holders (5.9 query) and remove them. (3) Find the oldest tables (5.11 query) and check whether autovacuum is running on them (`pg_stat_progress_vacuum`). (4) Run a manual `VACUUM (FREEZE, VERBOSE)` with `SET vacuum_cost_delay = 0` on the oldest tables, several in parallel. (5) Watch `age(datfrozenxid)` fall. (6) Post-mortem: tune autovacuum (cost limit, workers, per-table freeze settings), add alerts at 500M/1B, and fix whatever held the horizon.

</details>

---

## Level 6 - Production Database Design

### 6.1 Normalization vs Denormalization at Scale

Normalise until it hurts, then denormalise **deliberately**, in ways the database can keep consistent.

| Technique | Use when | Keep it consistent with |
|---|---|---|
| Snapshot values at write time (`order_items.unit_price`) | The value is a **historical fact** (price at purchase) | Nothing: it's intentionally frozen |
| Denormalised counters (`courses.enrollment_count`) | Counting on every page view is too slow | Trigger or same-transaction update (beware hot rows, 6.7) |
| Materialized views / summary tables | Dashboards, reports | Scheduled refresh (2.6) |
| JSONB document columns | Read-mostly aggregates (an order receipt) | Write once at the event |
| Read models / CQRS projections | Very different read and write shapes | Outbox → consumer (6.6) |
| Duplicated `tenant_id` on child tables | Multi-tenancy, partition pruning, RLS | Composite FKs `(tenant_id, parent_id)` |

> [!warning] ⚠️ Production Pitfalls
> Denormalised data maintained **only by application code** drifts. Different services, a manual hotfix or a failed deploy break it. If you denormalise, have the database enforce it (triggers, constraints, generated columns) or schedule a reconciliation job that detects drift.

> [!tip] 💡 Best Practice
> Store **facts** normalised and **derived data** in clearly named, rebuildable structures (`mv_*`, `*_summary`). If you can rebuild it from facts, you can fix it.

### 6.2 Partitioning

Declarative partitioning (PG10+, mature from PG13) splits one logical table into child tables by a key.

| Type | Key | Typical use |
|---|---|---|
| **RANGE** | `created_at` | Time-series, logs, events, orders: drop old months instantly |
| **LIST** | `region`, `tenant_tier` | Data locality, large tenants in their own partitions |
| **HASH** | `user_id` (modulus/remainder) | Spread write load evenly when there's no natural range |

**Benefits:** partition pruning (queries touch only relevant partitions), instant archiving (`DETACH`/`DROP` instead of a giant `DELETE`), smaller per-partition indexes, and per-partition VACUUM.
**Costs:** the PK/UNIQUE constraints must include the partition key, there's planning overhead with thousands of partitions, and queries without the key scan all partitions.

```sql
-- Event log partitioned by month
CREATE TABLE app.events (
    id          bigint GENERATED ALWAYS AS IDENTITY,
    occurred_at timestamptz NOT NULL,
    user_id     bigint,
    type        text        NOT NULL,
    data        jsonb       NOT NULL DEFAULT '{}',
    PRIMARY KEY (id, occurred_at)                 -- must include the partition key
) PARTITION BY RANGE (occurred_at);

-- Partitions: [from, to)
CREATE TABLE app.events_2026_11 PARTITION OF app.events FOR VALUES FROM ('2026-11-01') TO ('2026-12-01');
CREATE TABLE app.events_2026_12 PARTITION OF app.events FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');
CREATE TABLE app.events_2027_01 PARTITION OF app.events FOR VALUES FROM ('2027-01-01') TO ('2027-02-01');
-- Optional catch-all for rows with no matching partition. Trade-off: DETACH ... CONCURRENTLY
-- is not allowed while a DEFAULT partition exists, so this guide leaves it out:
-- CREATE TABLE app.events_default PARTITION OF app.events DEFAULT;

-- An index on the parent is created on every partition (and on future ones)
CREATE INDEX events_user_idx ON app.events (user_id, occurred_at);

INSERT INTO app.events (occurred_at, user_id, type)
SELECT timestamptz '2026-11-01' + random() * interval '90 days', (random() * 1000)::int, 'page_view'
FROM generate_series(1, 100000);

-- Partition pruning: only events_2026_12 is scanned
EXPLAIN SELECT count(*) FROM app.events
WHERE occurred_at >= '2026-12-01' AND occurred_at < '2026-12-15';

-- Archive old data in milliseconds instead of a huge DELETE
ALTER TABLE app.events DETACH PARTITION app.events_2026_11 CONCURRENTLY;   -- PG14+, non-blocking; needs no DEFAULT partition
-- then: pg_dump -t app.events_2026_11 | compress → object storage; then DROP TABLE app.events_2026_11;
```

Creating partitions automatically with **pg_partman**:

```sql
CREATE SCHEMA partman;
CREATE EXTENSION pg_partman SCHEMA partman;

SELECT partman.create_parent(
    p_parent_table => 'app.events',
    p_control      => 'occurred_at',
    p_interval     => '1 month',
    p_premake      => 3);                       -- keep 3 future partitions ready

UPDATE partman.part_config
SET retention = '12 months', retention_keep_table = false    -- auto-drop partitions older than 12 months
WHERE parent_table = 'app.events';

-- Run maintenance regularly (pg_partman's background worker or pg_cron)
SELECT cron.schedule('partman-maintenance', '7 * * * *', $$CALL partman.run_maintenance_proc()$$);
```

The pg_partman 5.x API is shown here. 4.x used `p_type => 'native'`, so check your installed version.

**List and hash examples:**

```sql
CREATE TABLE app.tenant_data (tenant_id int NOT NULL, region text NOT NULL, payload jsonb)
PARTITION BY LIST (region);
CREATE TABLE app.tenant_data_eu PARTITION OF app.tenant_data FOR VALUES IN ('eu-west','eu-central');
CREATE TABLE app.tenant_data_me PARTITION OF app.tenant_data FOR VALUES IN ('me-cairo','me-dubai');

CREATE TABLE app.user_sessions (user_id bigint NOT NULL, token text, last_seen timestamptz)
PARTITION BY HASH (user_id);
CREATE TABLE app.user_sessions_p0 PARTITION OF app.user_sessions FOR VALUES WITH (MODULUS 4, REMAINDER 0);
CREATE TABLE app.user_sessions_p1 PARTITION OF app.user_sessions FOR VALUES WITH (MODULUS 4, REMAINDER 1);
CREATE TABLE app.user_sessions_p2 PARTITION OF app.user_sessions FOR VALUES WITH (MODULUS 4, REMAINDER 2);
CREATE TABLE app.user_sessions_p3 PARTITION OF app.user_sessions FOR VALUES WITH (MODULUS 4, REMAINDER 3);
```

**Converting a big existing table to partitioned with minimal downtime:** create the new partitioned table, attach the **old table as one partition** covering historical ranges (add a matching `CHECK` constraint `NOT VALID` → `VALIDATE` first, so `ATTACH PARTITION` skips the scan), and create new partitions for future data. Then rename tables in one short transaction.

> [!warning] ⚠️ Production Pitfalls
> - **No global unique indexes.** `UNIQUE (email)` on a table partitioned by date is impossible. Enforce such uniqueness in a separate non-partitioned table.
> - Queries that don't filter on the partition key scan **every** partition. With hundreds of partitions, planning time alone can dominate.
> - Rows outside any partition fail with `no partition of relation found for row` if there's no DEFAULT partition. A DEFAULT partition that fills up, though, makes creating new overlapping partitions scan it and lock it. Keep it empty and alert if it isn't. A DEFAULT partition also rules out `DETACH PARTITION ... CONCURRENTLY`, so many teams skip it and rely on pg_partman's premade future partitions instead.
> - `ATTACH PARTITION` on the parent takes a lock that blocks queries against the parent briefly (`SHARE UPDATE EXCLUSIVE` on the parent in PG12+). Use `lock_timeout`.

> [!tip] 💡 Best Practice
> Partition when a table is (or will be) **hundreds of GB**, or when you need **retention by time**. Pick a key that nearly every query filters on, keep partition counts in the **tens to low hundreds**, and automate creation (pg_partman/pg_cron) with an alert if future partitions are missing.

### 6.3 Multi-Tenancy Patterns

| Pattern | Isolation | Ops complexity | Scales to | Best for |
|---|---|---|---|---|
| **Shared schema + `tenant_id`** (+RLS) | Logical (RLS) | Lowest: one schema, one migration | 100k+ tenants | SaaS with many small/medium tenants |
| **Schema per tenant** | Namespace | Medium: N migrations, catalog bloat over ~1–5k schemas | Hundreds–low thousands | Moderate tenant count, per-tenant customisation |
| **Database per tenant** | Strong (separate DBs, can be separate servers) | High: N connection pools, backups, migrations | Tens–hundreds per cluster | Enterprise tenants, compliance, noisy neighbours |
| **Hybrid** | Mixed | High | Any | Shared for the long tail, dedicated DB for whales |

Shared-schema design rules:

```sql
CREATE TABLE app.tenants (
    id   int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name text NOT NULL UNIQUE
);

CREATE TABLE app.t_courses (
    tenant_id int    NOT NULL REFERENCES app.tenants(id),
    id        bigint GENERATED ALWAYS AS IDENTITY,
    title     text   NOT NULL,
    PRIMARY KEY (tenant_id, id)                            -- tenant_id leads every key and index
);

CREATE TABLE app.t_lessons (
    tenant_id int    NOT NULL,
    id        bigint GENERATED ALWAYS AS IDENTITY,
    course_id bigint NOT NULL,
    title     text   NOT NULL,
    PRIMARY KEY (tenant_id, id),
    FOREIGN KEY (tenant_id, course_id) REFERENCES app.t_courses (tenant_id, id)   -- can't cross tenants
);

-- Row-Level Security (details in Level 9)
ALTER TABLE app.t_courses ENABLE ROW LEVEL SECURITY;
ALTER TABLE app.t_courses FORCE ROW LEVEL SECURITY;        -- applies to the table owner too
CREATE POLICY tenant_isolation ON app.t_courses
    USING      (tenant_id = current_setting('app.tenant_id')::int)
    WITH CHECK (tenant_id = current_setting('app.tenant_id')::int);

-- Per request, inside the transaction (pooler-safe):
-- BEGIN; SELECT set_config('app.tenant_id', '7', true); ...queries...; COMMIT;
```

> [!warning] ⚠️ Production Pitfalls
> - Forgetting `tenant_id` in a single query is a **data leak**. RLS turns a forgotten filter into "no rows" instead of "all tenants' rows". Use it as defence in depth even if your ORM adds global query filters (EF Core `HasQueryFilter`).
> - Schema-per-tenant with thousands of schemas bloats `pg_class`/`pg_attribute`, slows `pg_dump`, makes migrations take hours, and fills per-backend catalog caches (memory).
> - One huge tenant can dominate a shared table's statistics, so plans that are good for small tenants are bad for the whale (and the reverse). Consider LIST-partitioning the whale out.

> [!tip] 💡 Best Practice
> Start with **shared schema + `tenant_id` + RLS + composite keys**. It is the most scalable and the easiest to operate, and it maps directly to Citus (Level 7) if you ever need to shard by tenant.

### 6.4 Zero-Downtime Migrations

**Rules of thumb:**

1. Always `SET lock_timeout = '3s'` (or so) and retry, so a migration never queues behind a long query and freezes the table (5.5).
2. Never rewrite a big table under ACCESS EXCLUSIVE. Use the safe alternatives in the table below.
3. Separate **schema change** from **data backfill**, and backfill in batches.
4. Use **expand/contract**: make changes backwards-compatible so old and new app versions can run at the same time during a rolling deploy.

| Change | ❌ Dangerous way | ✅ Safe way |
|---|---|---|
| Add column | `ADD COLUMN x DEFAULT clock_timestamp()` (rewrite) | `ADD COLUMN x` (+ constant default, PG11+), backfill in batches |
| Add NOT NULL | `SET NOT NULL` on a big table (full scan under exclusive lock) | `ADD CHECK (x IS NOT NULL) NOT VALID` → `VALIDATE` → `SET NOT NULL` (PG12+ skips the scan) → drop the check |
| Add FK | `ADD FOREIGN KEY` (validates under a lock that blocks writes on both tables) | `ADD ... NOT VALID` → `VALIDATE CONSTRAINT` |
| Add index | `CREATE INDEX` (blocks writes) | `CREATE INDEX CONCURRENTLY` (outside a transaction) |
| Add unique | `ADD UNIQUE` | `CREATE UNIQUE INDEX CONCURRENTLY` → `ADD CONSTRAINT ... UNIQUE USING INDEX` |
| Change type (int → bigint) | `ALTER COLUMN TYPE` (full rewrite) | New column + sync trigger + batch backfill + swap (below) |
| Rename column | `RENAME` while old app code still runs | Expand/contract: add new column, dual-write, migrate reads, drop old |
| Drop column | Drop while old app code still reads it | Deploy code that ignores it first, then drop |

```sql
-- Safe NOT NULL on a large table
SET lock_timeout = '3s';
ALTER TABLE app.orders ADD CONSTRAINT orders_currency_nn CHECK (currency IS NOT NULL) NOT VALID;
ALTER TABLE app.orders VALIDATE CONSTRAINT orders_currency_nn;    -- SHARE UPDATE EXCLUSIVE: reads+writes continue
ALTER TABLE app.orders ALTER COLUMN currency SET NOT NULL;         -- instant: uses the validated CHECK
ALTER TABLE app.orders DROP CONSTRAINT orders_currency_nn;

-- Safe FK
ALTER TABLE app.payments ADD CONSTRAINT payments_order_fk2 FOREIGN KEY (order_id) REFERENCES app.orders(id) NOT VALID;
ALTER TABLE app.payments VALIDATE CONSTRAINT payments_order_fk2;
ALTER TABLE app.payments DROP CONSTRAINT payments_order_fk2;      -- (demo only: payments already has an FK)
```

**int → bigint without downtime** (the classic "we're at 1.9 billion IDs" emergency):

```sql
-- 1. Expand: new column, kept in sync for new writes
ALTER TABLE app.enrollments ADD COLUMN course_id_new bigint;

CREATE OR REPLACE FUNCTION app.tg_enrollments_sync_course_id() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN NEW.course_id_new := NEW.course_id; RETURN NEW; END $$;
CREATE TRIGGER trg_enrollments_sync BEFORE INSERT OR UPDATE ON app.enrollments
FOR EACH ROW EXECUTE FUNCTION app.tg_enrollments_sync_course_id();

-- 2. Backfill in batches with keyset (run from a procedure or a script loop; commit per batch)
UPDATE app.enrollments e SET course_id_new = e.course_id
FROM (
    SELECT user_id, course_id FROM app.enrollments
    WHERE course_id_new IS NULL
    LIMIT 10000
) b
WHERE e.user_id = b.user_id AND e.course_id = b.course_id;
-- repeat until 0 rows; watch replication lag between batches

-- 3. Build the index/constraints on the new column CONCURRENTLY, validate NOT NULL as above
-- 4. Contract: in one short transaction with lock_timeout: drop the trigger, rename columns, swap the PK
--    (using CREATE UNIQUE INDEX CONCURRENTLY + ALTER TABLE ... ADD CONSTRAINT ... PRIMARY KEY USING INDEX)
-- 5. Deploy code using the new column; drop the old one later
```

A batched backfill driver in bash, with retry on lock timeout:

```bash
#!/usr/bin/env bash
set -euo pipefail
export PGOPTIONS='-c lock_timeout=3s -c statement_timeout=60s'
while :; do
  n=$(psql -X -At -d elearning -c "
    WITH b AS (SELECT ctid FROM app.users WHERE profile->>'tier' IS NULL LIMIT 5000)
    UPDATE app.users u SET profile = u.profile || '{\"tier\":\"regular\"}'
    FROM b WHERE u.ctid = b.ctid
    RETURNING 1" | wc -l) || { echo "retrying after error"; sleep 5; continue; }
  echo "$(date -Is) updated $n"
  [ "$n" -eq 0 ] && break
  sleep 0.5
done
```

> 🆚 EF Core migrations: by default they run in a transaction and generate plain `CREATE INDEX` and `ALTER COLUMN TYPE`. For big tables, write raw SQL in the migration (`migrationBuilder.Sql(..., suppressTransaction: true)` for `CONCURRENTLY`), generate idempotent SQL scripts (`dotnet ef migrations script --idempotent`) and review them, and **never** run `Database.Migrate()` at app start-up in multi-instance production.

> [!warning] ⚠️ Production Pitfalls
> - `ctid`-based batching is fast, but `ctid` changes when a row is updated (and after VACUUM FULL). It's fine within one statement; don't persist ctids between runs.
> - Backfills generate WAL and dead tuples. Throttle them, watch replica lag and autovacuum, and run them at quiet times.

> [!tip] 💡 Best Practice
> Lint migrations in CI. Tools like **squawk** catch `CREATE INDEX` without `CONCURRENTLY`, `SET NOT NULL`, type changes and missing `lock_timeout` before they reach production.

### 6.5 Soft Deletes, Audit Tables and Temporal Data

**Soft deletes:**

```sql
-- Mark instead of delete
UPDATE app.users SET deleted_at = now() WHERE id = 99;

-- Every "live" query filters deleted rows: make it cheap and hard to forget
CREATE INDEX users_live_created_idx ON app.users (created_at) WHERE deleted_at IS NULL;
CREATE OR REPLACE VIEW app.v_live_users AS SELECT * FROM app.users WHERE deleted_at IS NULL;

-- Uniqueness among live rows only (allows re-registration after deletion)
-- CREATE UNIQUE INDEX users_email_live_uk ON app.users (email) WHERE deleted_at IS NULL;
```

| Approach | Pros | Cons |
|---|---|---|
| `deleted_at` column | Simple, easy undo, EF Core `HasQueryFilter` | Every query and unique constraint must account for it; dead data stays in hot tables and indexes |
| Move to `*_archive` table (trigger or `DELETE ... RETURNING` into archive) | Hot tables stay small; constraints stay simple | Undo is harder; FKs to deleted rows must be handled |
| Hard delete + audit log | Cleanest; GDPR-friendly | Recovery only from audit/backups |

**Audit tables.** The generic trigger in 3.10 works well. At scale, **partition `audit_log` by month** and drop old partitions per your retention policy.

**Temporal data (history and validity periods):**

```sql
-- Course price history with non-overlapping validity periods
CREATE TABLE app.course_prices (
    course_id bigint        NOT NULL REFERENCES app.courses(id),
    price     numeric(12,2) NOT NULL,
    valid     tstzrange     NOT NULL,
    EXCLUDE USING gist (course_id WITH =, valid WITH &&)   -- no overlaps per course (btree_gist)
);

INSERT INTO app.course_prices VALUES
 (1, 49.00, tstzrange('2026-01-01', '2026-07-01')),
 (1, 39.00, tstzrange('2026-07-01', NULL));                -- NULL upper bound = "until further notice"

-- Price at any point in time
SELECT price FROM app.course_prices WHERE course_id = 1 AND valid @> timestamptz '2026-03-15';

-- PG18+: SQL-standard temporal keys
-- PRIMARY KEY (course_id, valid WITHOUT OVERLAPS), and FOREIGN KEY ... PERIOD
```

> [!tip] 💡 Best Practice
> Choose a deletion strategy per entity, not per system. Users (GDPR) → anonymise + hard delete. Orders and payments (accounting) → never delete; use status columns. Content → soft delete with a retention job that purges after N days.

### 6.6 Outbox Pattern and Idempotency Keys

**The dual-write problem.** "Save the order **and** publish `OrderPaid` to RabbitMQ/Kafka." If you commit and then the publish fails, the event is lost. If you publish and then the commit fails, you've announced a ghost event.

**The outbox.** Write the event into a table **in the same transaction** as the business change. A relay then publishes it afterwards, at least once.

```sql
CREATE TABLE app.outbox (
    id            bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    aggregate     text        NOT NULL,              -- 'order'
    aggregate_id  text        NOT NULL,              -- '12345'
    event_type    text        NOT NULL,              -- 'OrderPaid'
    payload       jsonb       NOT NULL,
    created_at    timestamptz NOT NULL DEFAULT now(),
    published_at  timestamptz
);
CREATE INDEX outbox_unpublished_idx ON app.outbox (id) WHERE published_at IS NULL;

-- Business transaction: state change + event, atomically
BEGIN;
UPDATE app.orders SET status = 'paid' WHERE id = 500 AND status = 'pending';
INSERT INTO app.outbox (aggregate, aggregate_id, event_type, payload)
VALUES ('order', '500', 'OrderPaid', jsonb_build_object('order_id', 500, 'paid_at', now()));
COMMIT;

-- Relay (background worker): claim a batch, publish, mark — SKIP LOCKED allows several relays
WITH batch AS (
    SELECT id FROM app.outbox
    WHERE published_at IS NULL
    ORDER BY id
    LIMIT 100
    FOR UPDATE SKIP LOCKED
)
SELECT o.* FROM app.outbox o JOIN batch USING (id) ORDER BY o.id;
-- publish to broker... then:
-- UPDATE app.outbox SET published_at = now() WHERE id = ANY($1);   -- and COMMIT
```

Alternatives to polling: **CDC with Debezium** reading the outbox table from logical replication (Level 7). It gives lower latency and needs no polling, and Debezium has a dedicated "outbox event router". .NET libraries (MassTransit, Wolverine, NServiceBus, CAP) also have built-in EF Core/PostgreSQL outboxes.

**Idempotency keys.** Clients and payment providers retry. A request must have the same effect whether it arrives once or five times.

```sql
CREATE TABLE app.idempotency_keys (
    key           uuid        PRIMARY KEY,
    user_id       bigint      NOT NULL,
    request_hash  text        NOT NULL,              -- hash of method+path+body: same key, different body → 422
    status        text        NOT NULL DEFAULT 'processing' CHECK (status IN ('processing','completed')),
    response_code int,
    response_body jsonb,
    created_at    timestamptz NOT NULL DEFAULT now()
);

-- 1. Try to claim the key (atomic)
INSERT INTO app.idempotency_keys (key, user_id, request_hash)
VALUES ('6f1c2b1e-9a4d-4c37-8a0b-3e2f5d6c7b8a', 42, 'sha256:abc')
ON CONFLICT (key) DO NOTHING
RETURNING key;
-- 2a. Row returned → first time: do the work, then in the SAME transaction as the business change:
UPDATE app.idempotency_keys
SET status = 'completed', response_code = 201, response_body = '{"order_id": 501}'
WHERE key = '6f1c2b1e-9a4d-4c37-8a0b-3e2f5d6c7b8a';
-- 2b. No row → existing key: SELECT it.
--     completed → replay stored response; processing → 409 "in progress"; hash differs → 422
```

**Payment webhooks** from Paymob, Stripe and others: deduplicate on the provider's transaction id with a unique constraint (we have `UNIQUE (provider, provider_ref)` on `payments`), and make state transitions **conditional**:

```sql
-- Webhook handler: safe to run any number of times
WITH upsert AS (
    INSERT INTO app.payments (order_id, provider, provider_ref, idempotency_key, amount, status, raw_response)
    VALUES (500, 'paymob', 'pm_987654', gen_random_uuid(), 49.00, 'succeeded', '{"success":true}')
    ON CONFLICT (provider, provider_ref) DO NOTHING
    RETURNING order_id
)
UPDATE app.orders o SET status = 'paid'
FROM upsert u
WHERE o.id = u.order_id AND o.status = 'pending';     -- state machine guard: only pending → paid
```

> [!warning] ⚠️ Production Pitfalls
> - An outbox relay that stops (crashed worker) makes the table grow unboundedly, and consumers silently miss events. Alert on "oldest unpublished event age".
> - At-least-once delivery means **consumers must be idempotent** too (dedupe on event id).
> - Clean up published outbox rows and old idempotency keys (keep them 24h–7d). A partition-per-day plus `DROP` is the cheapest way.

> [!tip] 💡 Best Practice
> For anything involving money: idempotency key on the API, a unique provider reference on the payment, conditional state transitions in SQL (`WHERE status = 'pending'`), and an outbox for downstream effects (email receipt, enrollment, analytics).

### 6.7 Hot Rows and Counters

`UPDATE app.courses SET enrollment_count = enrollment_count + 1 WHERE id = 7` on every enrollment makes all enrollments for that course **serialise on one row lock**. It also produces a dead tuple per increment and, during a launch, a lock queue.

| Technique | How | Trade-off |
|---|---|---|
| Count on read with a good index | `count(*)` using an index-only scan | Fine up to ~100k rows per key |
| **Sharded counter** | N rows per key; increment a random slot; sum on read | N× fewer collisions; read sums N rows |
| **Async aggregation** | Insert events; a job adds them up every few seconds | Eventually consistent |
| Materialized view / summary refresh | 2.6 | Stale by refresh interval |
| Approximate (`reltuples`, HyperLogLog) | Estimates | Not exact |

```sql
CREATE TABLE app.course_counters (
    course_id bigint   NOT NULL,
    slot      smallint NOT NULL,          -- 0..15
    enrolled  bigint   NOT NULL DEFAULT 0,
    PRIMARY KEY (course_id, slot)
) WITH (fillfactor = 70);                 -- room for HOT updates

-- Increment: pick a random slot (16 slots → 16 rows to contend on instead of 1)
INSERT INTO app.course_counters AS c (course_id, slot, enrolled)
VALUES (7, floor(random() * 16)::smallint, 1)
ON CONFLICT (course_id, slot) DO UPDATE SET enrolled = c.enrolled + 1;

-- Read
SELECT sum(enrolled) FROM app.course_counters WHERE course_id = 7;
```

> [!tip] 💡 Best Practice
> Ask "does this number need to be exact **right now**?" Most counters shown in a UI (enrolled students, views, likes) can be seconds stale. Count asynchronously and keep the hot write path free of shared rows.

### 6.8 Very Large Tables

A checklist for tables with billions of rows or terabytes of data:

| Area | Practice |
|---|---|
| Keys | `bigint` everywhere; UUIDv7 rather than v4 for app-generated keys |
| Layout | Partition by time (or tenant); column order for alignment (5.12); large rarely read columns in a side table |
| Indexes | Few and targeted; BRIN for time columns on append-only data; partial indexes for hot subsets |
| Writes | Batch inserts (`COPY`, multi-row `INSERT`), avoid per-row triggers, keep HOT-friendly |
| Deletes | Never mass-`DELETE`: drop or detach partitions |
| Vacuum | Per-table autovacuum settings; watch freeze age per partition; old partitions frozen once and then left alone |
| Counting | No `count(*)` on the whole table; estimates or pre-aggregates |
| Maintenance | `CREATE INDEX CONCURRENTLY` per partition; `pg_repack` for bloat |
| Analytics | Offload to replicas, columnar extensions (Citus columnar, TimescaleDB compression, Hydra), or a warehouse via CDC |
| Scale-out | When one node isn't enough: Citus (Level 7) or application-level sharding |

```sql
-- Fast estimated row count (updated by VACUUM/ANALYZE)
SELECT reltuples::bigint AS estimated_rows FROM pg_class WHERE oid = 'app.orders'::regclass;

-- Size breakdown: heap vs indexes vs TOAST
SELECT pg_size_pretty(pg_relation_size('app.orders'))       AS heap,
       pg_size_pretty(pg_indexes_size('app.orders'))        AS indexes,
       pg_size_pretty(pg_total_relation_size('app.orders')) AS total;
```

> [!warning] ⚠️ Production Pitfalls
> - Adding an index to a 2 TB table with `CONCURRENTLY` can take hours and scans the table twice. Disk I/O and replica lag go up for the whole duration.
> - `pg_dump` of a multi-TB database is not a backup strategy (Level 8). Use physical backups.

> [!tip] 💡 Best Practice
> Plan for scale **before** a table is big. Partitioning, PK type and retention are cheap to decide at creation and very expensive to retrofit.

### 6.9 Level 6 Exercises

1. Design a `page_views` table for 50M rows/day with 90-day retention. Give the DDL and the retention mechanism.
2. Write the migration steps to add a NOT NULL column `country char(2)` (default `'EG'`) to a 500M-row `users` table without downtime.
3. Add a unique constraint on `courses(title, instructor_id)` online.
4. Write the SQL for a webhook handler that marks an order refunded exactly once, even if the webhook is delivered 10 times concurrently.
5. Explain why the outbox relay uses `FOR UPDATE SKIP LOCKED` and what changes if you run 3 relay instances.

<details><summary>Solutions</summary>

```sql
-- 1
CREATE TABLE app.page_views (
    viewed_at timestamptz NOT NULL,
    user_id   bigint,
    course_id bigint,
    path      text NOT NULL
) PARTITION BY RANGE (viewed_at);
CREATE INDEX ON app.page_views USING brin (viewed_at);
CREATE INDEX ON app.page_views (course_id, viewed_at);
-- daily partitions via pg_partman: p_interval => '1 day', retention = '90 days', retention_keep_table = false
-- (no PK: append-only analytics; add one including viewed_at if needed)

-- 2  (PG11+: constant default is metadata-only, so this is instant even on 500M rows)
--    Our users table already has a generated "country" column from 2.9, so this uses country_code.
SET lock_timeout = '3s';
ALTER TABLE app.users ADD COLUMN country_code char(2) DEFAULT 'EG';
ALTER TABLE app.users ADD CONSTRAINT users_country_code_nn CHECK (country_code IS NOT NULL) NOT VALID;
ALTER TABLE app.users VALIDATE CONSTRAINT users_country_code_nn;
ALTER TABLE app.users ALTER COLUMN country_code SET NOT NULL;
ALTER TABLE app.users DROP CONSTRAINT users_country_code_nn;

-- 3  (run outside a transaction)
CREATE UNIQUE INDEX CONCURRENTLY courses_title_instructor_uk ON app.courses (title, instructor_id);
ALTER TABLE app.courses ADD CONSTRAINT courses_title_instructor_uk UNIQUE USING INDEX courses_title_instructor_uk;

-- 4
UPDATE app.orders SET status = 'refunded', updated_at = now()
WHERE id = $1 AND status = 'paid'
RETURNING id;
-- Concurrent duplicates block on the row lock; after the first commits, the others re-check
-- "status = 'paid'" against the new version → 0 rows. Only one side-effect (outbox insert in the
-- same transaction, guarded by "if a row was returned").
```

5. `SKIP LOCKED` lets each relay instance claim a **different** batch without waiting on rows another instance holds. With 3 relays you get parallel throughput, but **global ordering is lost**: events for the same aggregate could be published out of order. If order matters per aggregate, partition the work by `hash(aggregate_id) % 3` per relay, or use Debezium/CDC, which preserves commit order.

</details>

---

## Level 7 - High Availability, Replication and Scaling

### 7.1 Streaming Replication

**Physical streaming replication** ships the primary's WAL to standbys, which replay it byte for byte. Standbys are exact copies of the **whole cluster** (all databases) and can serve read-only queries (*hot standby*).

```
 ┌──────────── Primary ────────────┐   WAL stream (TCP)   ┌──────── Standby ────────┐
 │ backends → WAL → pg_wal/        │ ───── walsender ────► │ walreceiver → pg_wal/   │
 │                                 │                      │ startup process replays │
 │ pg_stat_replication             │ ◄─── feedback ─────── │ read-only queries       │
 └─────────────────────────────────┘                      └─────────────────────────┘
```

**Primary configuration** (most values are already defaults in PG10+):

```ini
# postgresql.conf (primary)
wal_level = replica
max_wal_senders = 10
max_replication_slots = 10
wal_keep_size = 2GB                  # extra WAL kept for standbys without slots
max_slot_wal_keep_size = 50GB        # PG13+: cap WAL retained by slots (protects the disk!)
hot_standby_feedback = off           # on the standby; see conflicts below
```

```sql
-- On the primary
CREATE ROLE replicator WITH REPLICATION LOGIN PASSWORD 'change-me';
```

```text
# pg_hba.conf (primary)
hostssl  replication  replicator  10.0.2.0/24  scram-sha-256
```

**Create the standby** (on the standby host, with the data directory empty and the service stopped):

```bash
sudo -iu postgres
# -X stream      : stream WAL during the backup
# -C -S standby1 : create a physical replication slot named standby1
# -R             : write standby.signal + primary_conninfo into postgresql.auto.conf
# -P             : show progress
/usr/pgsql-17/bin/pg_basebackup -h 10.0.1.10 -U replicator \
  -D /var/lib/pgsql/17/data -X stream -C -S standby1 -R -P
exit
sudo systemctl start postgresql-17
```

```sql
-- On the primary: connected standbys and their lag
SELECT application_name, client_addr, state, sync_state,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn)) AS replay_lag_bytes,
       write_lag, flush_lag, replay_lag
FROM pg_stat_replication;

-- On the standby
SELECT pg_is_in_recovery();                                  -- true
SELECT status, sender_host, last_msg_receipt_time FROM pg_stat_wal_receiver;
SELECT now() - pg_last_xact_replay_timestamp() AS replay_delay;   -- misleading when the primary is idle!
```

**Synchronous replication.** Commits wait until a standby confirms:

```ini
# primary
synchronous_standby_names = 'ANY 1 (standby1, standby2)'    # quorum: any one of the two
synchronous_commit = on                                     # or remote_apply for read-your-writes on standbys
```

| | Asynchronous (default) | Synchronous |
|---|---|---|
| Commit latency | Local fsync only | + network round trip + standby fsync |
| Data loss on primary failure | Possible (whatever wasn't shipped yet) | None, for confirmed commits (RPO = 0) |
| If the standby goes down | Nothing happens | **Writes block** unless another sync candidate is available |
| Typical use | Most systems; DR replicas in other regions | Payments/financial systems; same-region standbys |

**Promotion** (turning a standby into the primary): `SELECT pg_promote();` or `pg_ctl promote`. In practice, let Patroni do it (7.4).

**Hot standby query conflicts.** Replay may need to remove rows that a long standby query still needs. The standby then either **delays replay** (up to `max_standby_streaming_delay`, default 30s) or **cancels the query** (`canceling statement due to conflict with recovery`). `hot_standby_feedback = on` prevents the cancellations by telling the primary not to vacuum those rows, which in turn **bloats the primary**.

> [!warning] ⚠️ Production Pitfalls
> - A single synchronous standby with no quorum alternative: when it dies, **all writes on the primary hang**. Use `ANY 1 (a, b)` with two candidates, or let Patroni manage `synchronous_standby_names`.
> - Long analytics queries on a standby with `hot_standby_feedback = on` cause primary bloat. Use a dedicated analytics replica with a larger `max_standby_streaming_delay`, accepting lag there.
> - Replication isn't a backup: a `DROP TABLE` replicates in milliseconds.

> [!tip] 💡 Best Practice
> Have at least 2 standbys in production: one for HA failover (same region, possibly sync) and one for DR/backups/reporting. Always use slots, **and** cap them with `max_slot_wal_keep_size`.

### 7.2 Replication Slots and Lag Monitoring

A **replication slot** makes the primary keep WAL (and, for logical slots, catalog rows) until the consumer confirms it. Nothing is lost if a standby disconnects, but WAL accumulates **forever** if the consumer never comes back.

```sql
SELECT slot_name, slot_type, active, database,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained_wal,
       wal_status,                     -- reserved / extended / unreserved / lost (PG13+)
       safe_wal_size
FROM pg_replication_slots
ORDER BY pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) DESC;

-- Abandoned slot (consumer decommissioned) → drop it
SELECT pg_drop_replication_slot('old_debezium_slot');
```

**Lag in three dimensions:**

| Metric | Where | Meaning |
|---|---|---|
| `pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn)` | Primary | Bytes the standby still has to replay |
| `write_lag` / `flush_lag` / `replay_lag` | Primary (`pg_stat_replication`) | Time-based lag measured by feedback |
| `now() - pg_last_xact_replay_timestamp()` | Standby | Time since last replayed commit (**grows on an idle primary**) |

**PG17 failover slots.** Logical replication slots can now be synchronised to physical standbys (`failover = true` on the slot/subscription, `sync_replication_slots = on` on the standby). CDC consumers like Debezium can then continue after a failover without a full resync.

> [!warning] ⚠️ Production Pitfalls
> The #1 replication incident is an **inactive slot filling `pg_wal` until the disk is full and the primary stops**, typically after a decommissioned replica or a paused Debezium connector. Always set `max_slot_wal_keep_size` and alert on `active = false` slots and retained WAL > N GB.

> [!tip] 💡 Best Practice
> Alert on replay lag in **bytes and seconds** (> 1 GB or > 60s), on inactive slots, and on `wal_status IN ('unreserved','lost')`. Use a heartbeat table (a tiny `UPDATE` every 10s) so time-based lag is meaningful even when the primary is idle.

### 7.3 Logical Replication and CDC

**Logical replication** decodes WAL into row changes (INSERT/UPDATE/DELETE per table) and applies them on a subscriber, which is an independent, writable database. It can be a different major version, have a different schema or indexes, or contain only some tables.

| | Physical (streaming) | Logical |
|---|---|---|
| Granularity | Whole cluster | Per table (publication), row filters and column lists (PG15+) |
| Target writable? | No (read-only standby) | Yes |
| Cross-major-version | No | **Yes** (zero-downtime upgrades) |
| Replicates DDL | Yes | **No** |
| Replicates sequences | Yes | No (sync manually) |
| Use cases | HA, read replicas, DR | Upgrades, migrations, consolidation, CDC, partial copies |

```sql
-- PUBLISHER (source): wal_level = logical (restart), then:
CREATE PUBLICATION pub_core FOR TABLE app.users, app.courses, app.orders, app.order_items, app.payments;
-- PG15+: row filter + column list. A row filter may only use REPLICA IDENTITY columns (normally the PK)
-- when UPDATE/DELETE are published; otherwise UPDATEs on the source table start FAILING.
-- Filtering on a non-key column is only safe for insert-only publications:
CREATE PUBLICATION pub_eg_signups FOR TABLE app.users (id, email, full_name)
  WHERE (profile->>'country' = 'EG') WITH (publish = 'insert');
-- Tables without a PK need REPLICA IDENTITY for UPDATE/DELETE:
-- ALTER TABLE app.some_table REPLICA IDENTITY FULL;    -- (expensive: whole old row in WAL)

-- SUBSCRIBER (target): create the schema first (pg_dump --schema-only), then:
CREATE SUBSCRIPTION sub_core
  CONNECTION 'host=10.0.1.10 dbname=elearning user=repl_logical password=... sslmode=require'
  PUBLICATION pub_core
  WITH (copy_data = true, streaming = parallel);      -- initial copy + stream large transactions (PG16+: parallel apply)

-- Monitor
SELECT subname, received_lsn, latest_end_lsn, latest_end_time FROM pg_stat_subscription;
SELECT * FROM pg_stat_subscription_stats;              -- apply/sync error counts (PG15+)
```

The publisher's `pg_hba.conf` needs a normal **database** entry for the subscription's role (not `replication`), and the role needs the `REPLICATION` attribute plus `SELECT` on the published tables.

**Version notes:** PG16 can publish from a standby and apply in parallel; PG17 adds `pg_createsubscriber` (convert a physical standby into a logical subscriber, much faster than a fresh copy), failover slots, and `pg_upgrade` that preserves logical slots and subscriptions.

**CDC with Debezium** turns row changes into Kafka events for search indexing, caches, analytics and microservice integration.

```json
{
  "name": "elearning-cdc",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "plugin.name": "pgoutput",
    "database.hostname": "10.0.1.10",
    "database.port": "5432",
    "database.user": "debezium",
    "database.password": "${file:/secrets/db.properties:password}",
    "database.dbname": "elearning",
    "topic.prefix": "elearning",
    "slot.name": "debezium_elearning",
    "publication.name": "pub_core",
    "publication.autocreate.mode": "disabled",
    "table.include.list": "app.orders,app.payments,app.outbox",
    "heartbeat.interval.ms": "10000",
    "snapshot.mode": "initial"
  }
}
```

> [!warning] ⚠️ Production Pitfalls
> - **Conflicts stop replication.** A unique violation on the subscriber halts the apply worker; it retries forever while WAL piles up on the publisher. Read the subscriber logs, then fix the data or skip the transaction (`ALTER SUBSCRIPTION ... SKIP (lsn = ...)`, PG15+).
> - **Row filters can break writes on the publisher.** If a filter uses a column outside the replica identity and the publication includes updates/deletes, every `UPDATE` on that table fails with `cannot update table ... not part of the replica identity`. Test publications in staging with real write traffic.
> - **DDL isn't replicated.** Apply schema changes to the subscriber first (additive changes), then the publisher. Otherwise apply fails on unknown columns.
> - **Sequences aren't replicated** (before sequence-sync support, if your version has it). After cut-over, `setval()` every sequence to max(id) + a margin.
> - A paused Debezium connector = an inactive logical slot = WAL accumulation (7.2). The same `max_slot_wal_keep_size` and alerting apply.

> [!tip] 💡 Best Practice
> Use logical replication for **major-version upgrades with seconds of downtime** (10.6), and Debezium on the outbox table (6.6) for reliable event publishing. Monitor both the publisher's slot and the subscriber's apply errors.

### 7.4 Failover with Patroni, etcd and HAProxy

**Patroni** is the de facto standard for self-managed PostgreSQL HA. A Patroni agent on each node manages its local PostgreSQL. Leadership is held as a key with a TTL in a **DCS** (etcd, Consul or Kubernetes). If the primary's agent stops renewing the key, a replica is promoted. Clients reach the current primary through HAProxy, a VIP or DNS.

```mermaid
flowchart TB
    subgraph Clients
        A1[ASP.NET Core API] --> PGB[PgBouncer]
    end
    PGB --> HAP{{HAProxy<br/>:5000 = primary<br/>:5001 = replicas}}

    subgraph DCS["etcd cluster (3 or 5 nodes)"]
        E1[(etcd1)]
        E2[(etcd2)]
        E3[(etcd3)]
    end

    subgraph N1[node1]
        P1[Patroni :8008] --> PG1[(PostgreSQL<br/>PRIMARY)]
    end
    subgraph N2[node2]
        P2[Patroni :8008] --> PG2[(PostgreSQL<br/>replica)]
    end
    subgraph N3[node3]
        P3[Patroni :8008] --> PG3[(PostgreSQL<br/>replica)]
    end

    HAP -- "GET /primary → 200" --> P1
    HAP -- "GET /replica → 200" --> P2
    HAP -- "GET /replica → 200" --> P3
    P1 <-- leader key + TTL --> DCS
    P2 <--> DCS
    P3 <--> DCS
    PG1 -- streaming replication --> PG2
    PG1 -- streaming replication --> PG3
```

Minimal `patroni.yml` (node1):

```yaml
scope: elearning-cluster
name: node1

restapi:
  listen: 0.0.0.0:8008
  connect_address: 10.0.1.11:8008

etcd3:
  hosts: 10.0.0.21:2379,10.0.0.22:2379,10.0.0.23:2379

bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576        # don't promote a replica more than 1 MB behind
    synchronous_mode: false                 # true → Patroni manages synchronous_standby_names
    postgresql:
      use_pg_rewind: true                   # re-attach the old primary after failover without a full re-clone
      use_slots: true
      parameters:
        wal_level: replica
        hot_standby: "on"
        max_wal_senders: 10
        max_replication_slots: 10
        wal_log_hints: "on"                 # required for pg_rewind (or data checksums)
        max_slot_wal_keep_size: 50GB

postgresql:
  listen: 0.0.0.0:5432
  connect_address: 10.0.1.11:5432
  data_dir: /var/lib/pgsql/17/data
  bin_dir: /usr/pgsql-17/bin
  authentication:
    superuser:   { username: postgres,   password: "..." }
    replication: { username: replicator, password: "..." }

watchdog:
  mode: required                            # Linux softdog: fence a hung primary (prevents split-brain)
  device: /dev/watchdog
```

HAProxy routes by asking Patroni's REST API who is primary:

```text
# /etc/haproxy/haproxy.cfg
listen primary
    bind *:5000
    option httpchk GET /primary
    http-check expect status 200
    default-server inter 3s fall 3 rise 2 on-marked-down shutdown-sessions
    server node1 10.0.1.11:5432 maxconn 500 check port 8008
    server node2 10.0.1.12:5432 maxconn 500 check port 8008
    server node3 10.0.1.13:5432 maxconn 500 check port 8008

listen replicas
    bind *:5001
    balance roundrobin
    option httpchk GET /replica?lag=10MB
    http-check expect status 200
    default-server inter 3s fall 3 rise 2 on-marked-down shutdown-sessions
    server node1 10.0.1.11:5432 check port 8008
    server node2 10.0.1.12:5432 check port 8008
    server node3 10.0.1.13:5432 check port 8008
```

Day-to-day operations:

```bash
patronictl -c /etc/patroni/patroni.yml list                      # cluster state, lag, timeline
patronictl -c /etc/patroni/patroni.yml switchover --leader node1 --candidate node2   # planned, graceful
patronictl -c /etc/patroni/patroni.yml failover                  # unplanned (primary unhealthy)
patronictl -c /etc/patroni/patroni.yml edit-config               # change DCS-managed PG params cluster-wide
patronictl -c /etc/patroni/patroni.yml restart elearning-cluster node2   # rolling restarts
patronictl -c /etc/patroni/patroni.yml reinit elearning-cluster node3    # re-clone a broken replica
patronictl -c /etc/patroni/patroni.yml pause / resume            # maintenance mode: no automatic failover
```

| | Patroni | repmgr | pg_auto_failover | Managed (RDS/Azure) |
|---|---|---|---|---|
| Consensus | External DCS (etcd/Consul/K8s) | None built in (witness node) | Monitor node | Provider |
| Split-brain protection | Strong (DCS leader key + watchdog) | Weaker; needs fencing scripts | Good | Provider |
| Config management | Cluster-wide via DCS | Per node | Per node | Parameter groups |
| Ecosystem | De facto standard; used by Kubernetes operators (Zalando, Crunchy) | Older, simpler | Simple, 2-node friendly | — |

> [!warning] ⚠️ Production Pitfalls
> - etcd needs an **odd number (3/5) of nodes in separate failure domains**. Two etcd nodes are worse than one. Keep etcd on low-latency disks, because slow fsync causes leader-key expiry and spurious failovers.
> - After a failover, connections to the old primary must be **cut** (`on-marked-down shutdown-sessions`), or apps keep writing to a demoted node and get read-only errors.
> - Asynchronous replication + automatic failover = **possible data loss** of the last few transactions. `maximum_lag_on_failover` limits it; `synchronous_mode` eliminates it, at the cost of latency.

> [!tip] 💡 Best Practice
> Rehearse failovers (`switchover`) regularly in staging **and** production during low traffic. An HA setup that has never failed over is an untested hypothesis. Measure how long your apps take to recover, including connection pool refreshes.

### 7.5 Connection Pooling with PgBouncer and Npgsql

**Why:** each PostgreSQL connection is a process (0.2). 20 app pods × 100 pool connections = 2,000 backends, which wastes memory and slows snapshots. **PgBouncer** multiplexes many client connections onto a small number of server connections.

| Mode | Server connection returned to the pool after | Session features work? | Use |
|---|---|---|---|
| `session` | Client disconnects | All | Little benefit except limiting total connections |
| **`transaction`** | Each transaction | **No**: see the list below | **Standard for web apps** |
| `statement` | Each statement | No multi-statement transactions | Rare |

In **transaction mode**, anything that relies on **session state** breaks or leaks between clients:

| Breaks in transaction mode | Safe alternative |
|---|---|
| `SET search_path/timezone/...` | `SET LOCAL` inside the transaction, or `ALTER ROLE ... SET` |
| Session advisory locks | `pg_advisory_xact_lock` |
| `LISTEN` | A dedicated direct connection (bypassing PgBouncer) |
| Temp tables across transactions | Create and drop within one transaction (`ON COMMIT DROP`) |
| `WITH HOLD` cursors | Keyset pagination |
| Protocol-level prepared statements | PgBouncer ≥ **1.21** with `max_prepared_statements` > 0; otherwise disable auto-prepare |

```ini
; /etc/pgbouncer/pgbouncer.ini
[databases]
elearning = host=127.0.0.1 port=5000 dbname=elearning     ; via HAProxy primary port

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 6432
auth_type = scram-sha-256
auth_file = /etc/pgbouncer/userlist.txt                    ; or auth_query against pg_shadow via a lookup function
pool_mode = transaction
max_client_conn = 5000                                    ; client side: cheap
default_pool_size = 40                                    ; server conns per (db,user) pair
reserve_pool_size = 10
max_prepared_statements = 200                             ; PgBouncer 1.21+: named prepared statements in transaction mode
server_reset_query = DISCARD ALL                          ; used in session mode
server_idle_timeout = 300
query_wait_timeout = 30                                   ; fail fast if pool exhausted
ignore_startup_parameters = extra_float_digits,options
```

```bash
psql -p 6432 -U pgbouncer pgbouncer -c "SHOW POOLS;"     # cl_waiting > 0 = clients waiting for a server conn
psql -p 6432 -U pgbouncer pgbouncer -c "SHOW STATS;"
```

**Pool sizing.** Throughput peaks with roughly `(CPU cores × 2) + effective spindles` **active** connections. For a 16-core DB that's ~30–50 active server connections in total, across all pools. More connections means more contention, not more throughput.

**Npgsql (.NET) pooling.** Npgsql has its own client-side pool per connection string:

```csharp
// Program.cs — one NpgsqlDataSource per database (singleton), shared by Dapper and EF Core
var connString =
    "Host=pgbouncer.internal;Port=6432;Database=elearning;Username=app_api;Password=...;" +
    "SSL Mode=Require;" +
    "Application Name=orders-api;" +
    "Maximum Pool Size=50;Minimum Pool Size=0;Connection Idle Lifetime=60;" +
    "Timeout=15;Command Timeout=30;" +
    "No Reset On Close=true;" +          // behind PgBouncer: skip DISCARD ALL on return (PgBouncer handles it)
    "Max Auto Prepare=0;";               // behind PgBouncer < 1.21 (or without max_prepared_statements)

var dataSource = new NpgsqlDataSourceBuilder(connString).Build();
builder.Services.AddSingleton(dataSource);
builder.Services.AddDbContext<AppDbContext>(o => o.UseNpgsql(dataSource));
```

> [!warning] ⚠️ Production Pitfalls
> - Pods × `Maximum Pool Size` must be ≤ PgBouncer's `max_client_conn`, and the sum of PgBouncer server pools must stay below `max_connections` minus a reserve for admins and replication. Do this math **per environment**.
> - `prepared statement "S_1" does not exist` / `already exists` errors = protocol-level prepared statements in transaction mode without PgBouncer 1.21+ support. Upgrade PgBouncer and set `max_prepared_statements`, or disable auto-prepare.
> - Long transactions in transaction mode **pin** a server connection. A few slow requests can exhaust a small pool.

> [!tip] 💡 Best Practice
> Run PgBouncer close to the app (sidecar or per-node) or as a central HA pair behind the load balancer. Keep `default_pool_size` small, set timeouts everywhere (`query_wait_timeout`, Npgsql `Timeout`/`Command Timeout`, PG `statement_timeout`), and monitor `cl_waiting`.

### 7.6 Read Replicas and Read-Write Splitting

```
writes ──► primary ──WAL──► replica1 ◄── reads (reports, searches, catalog pages)
                    └─────► replica2 ◄── reads
```

Npgsql supports multiple hosts and target roles natively:

```csharp
// One multi-host data source; ask for a primary or a standby per operation
var multi = new NpgsqlDataSourceBuilder(
    "Host=node1,node2,node3;Database=elearning;Username=app_api;Password=...;Load Balance Hosts=true")
    .BuildMultiHost();

await using var writeConn = await multi.OpenConnectionAsync(TargetSessionAttributes.Primary);
await using var readConn  = await multi.OpenConnectionAsync(TargetSessionAttributes.PreferStandby);
```

With EF Core, a common approach is two `DbContext` registrations: `AppDbContext` (primary) and `ReadOnlyDbContext` (standby, `QueryTrackingBehavior.NoTracking`).

**Read-after-write consistency.** Replicas lag (typically milliseconds, sometimes minutes). After "user updates profile → redirect → profile page", reading from a replica can show **old** data. Options:

| Strategy | How |
|---|---|
| Read your own writes from the primary | Route a user's reads to the primary for N seconds after they write (sticky flag in session/cookie) |
| LSN-based | After writing, store `pg_current_wal_lsn()`; on the replica check `pg_last_wal_replay_lsn() >= stored_lsn`, else use the primary |
| `synchronous_commit = remote_apply` | Commits wait until applied on sync standbys (latency cost) |
| Only stale-tolerant queries on replicas | Reports, search, public catalog: the simplest rule |

> [!warning] ⚠️ Production Pitfalls
> A replica that falls far behind (long query + conflict delay) serves **very** stale data while still looking healthy. Health checks should include lag, like HAProxy's `/replica?lag=10MB` (7.4).

> [!tip] 💡 Best Practice
> Start by sending only **explicitly stale-tolerant** queries to replicas. Moving "all reads" to replicas creates subtle consistency bugs.

### 7.7 Horizontal Scaling with Citus and Sharding

Before sharding, exhaust the simpler options: query and index tuning, a bigger instance (vertical scaling goes very far: 96+ cores, TBs of RAM), read replicas, partitioning, caching, and archiving cold data.

**Citus** (open-source extension, also Azure Cosmos DB for PostgreSQL) turns PostgreSQL into a distributed database: a **coordinator** routes queries to **worker** nodes holding shards.

```sql
-- On the coordinator (after adding workers with citus_add_node)
CREATE EXTENSION citus;

-- Distribute by tenant: all tables sharing the distribution column are co-located,
-- so joins and foreign keys within a tenant stay on one node
SELECT create_distributed_table('app.t_courses', 'tenant_id');
SELECT create_distributed_table('app.t_lessons', 'tenant_id', colocate_with => 't_courses');

-- Small lookup tables are copied to every node
SELECT create_reference_table('app.tenants');

-- Queries with tenant_id = X route to a single shard (fast, like single-node PG)
SELECT * FROM app.t_lessons WHERE tenant_id = 7 AND course_id = 100;
-- Queries without it fan out to all shards in parallel (good for analytics, costly for OLTP)
```

Sharding strategies (with or without Citus):

| Strategy | Routing | Pros | Cons |
|---|---|---|---|
| **Hash** (`hash(key) % N`) | Deterministic | Even distribution | Resharding moves data; range queries fan out |
| **Range** (by date or id range) | Range lookup | Range scans stay local; easy archiving | Hot spots on the newest range |
| **Directory / lookup** | A table maps key → shard | Flexible: move tenants individually | Lookup service is critical infrastructure |
| **Tenant-based** | tenant → shard (often directory) | Isolation; matches SaaS | Big tenants need special handling |

> [!warning] ⚠️ Production Pitfalls
> Choosing the distribution key is a **one-way door**. Queries that don't include it become scatter-gather, and cross-shard transactions and unique constraints get complicated. Pick the key from your top queries (usually `tenant_id` for SaaS, `user_id` for consumer apps).

> [!tip] 💡 Best Practice
> If you anticipate sharding, design for it now: put `tenant_id`/`user_id` in every table and primary key (6.3), and avoid cross-tenant joins in OLTP paths. Moving to Citus later is then mostly mechanical.

### 7.8 Managed PostgreSQL - What Changes

| Concern | Self-managed (RHEL + Patroni) | AWS RDS / Aurora | Azure Database for PostgreSQL Flexible Server | Google Cloud SQL / AlloyDB |
|---|---|---|---|---|
| Superuser | Yes | No: `rds_superuser` | No: `azure_pg_admin` | No: `cloudsqlsuperuser` |
| OS / file access | Yes | No | No | No |
| Config | `postgresql.conf` | Parameter groups (some static → reboot) | Server parameters | Database flags |
| Extensions | Anything you can install | Allow-listed set | Allow-listed (`azure.extensions`) | Allow-listed |
| HA / failover | Patroni (you run it) | Multi-AZ / Aurora replicas | Zone-redundant HA | Regional HA |
| Backups / PITR | pgBackRest (you run it) | Automated + snapshots | Automated | Automated |
| Pooling | PgBouncer (you run it) | RDS Proxy | **Built-in PgBouncer** (port 6432) | Managed pooling / Auth Proxy |
| Major upgrades | `pg_upgrade` / logical | In-place (downtime) or blue/green deployments | In-place | In-place / DMS |
| Logs | Files + pgBadger | CloudWatch | Azure Monitor / Log Analytics | Cloud Logging |
| Storage | Your disks | EBS (RDS) / distributed log-structured storage (Aurora) | Premium SSD v2 | PD / AlloyDB columnar engine |

What stays **your** job even when managed: schema and index design, query tuning, `pg_stat_statements` reviews, vacuum tuning (yes, Aurora too), connection management, security grants, restore testing, and capacity planning.

> [!warning] ⚠️ Production Pitfalls
> - Aurora is PostgreSQL-**compatible**, not PostgreSQL: storage, replication, some behaviours and extension versions differ. Test there, not just locally.
> - Burstable instance classes (t3/t4g, B-series) run out of CPU credits under sustained load, and performance falls off a cliff. Don't use them for production databases.

> [!tip] 💡 Best Practice
> Managed services remove undifferentiated work (OS patching, backups, failover). Use them unless you need extensions, OS-level control, cost efficiency at large scale, or data residency they can't meet. Many teams self-manage on-prem (RHEL + Patroni + pgBackRest) and use managed services in the cloud.

### 7.9 Level 7 Exercises

1. Write the queries that check, on the primary, whether any standby is more than 100 MB behind, and whether any slot is inactive and retaining more than 5 GB.
2. Your API uses `SET search_path = tenant_42` at the start of each request through PgBouncer in transaction mode, and users report seeing other tenants' data. Explain and fix.
3. Design the connection budget: PG `max_connections = 300`, 3 PgBouncer instances, 30 API pods with Npgsql. Give the settings.
4. A Debezium connector was paused for the weekend and the primary's disk is at 95%. What happened, and what do you do right now and afterwards?
5. When would you choose synchronous replication, and how do you avoid it hurting availability?

<details><summary>Solutions</summary>

```sql
-- 1
SELECT application_name, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn)) AS lag
FROM pg_stat_replication
WHERE pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) > 100 * 1024 * 1024;

SELECT slot_name, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained
FROM pg_replication_slots
WHERE NOT active AND pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) > 5::bigint * 1024 * 1024 * 1024;
```

2. In transaction mode, `SET` changes the **server connection's** session, which is handed to other clients after the transaction ends. Tenant 42's `search_path` leaks to the next request that gets that connection. Fix: `SET LOCAL search_path = ...` (or `set_config('search_path', ..., true)`) **inside** an explicit transaction per request. Better still, use shared schema + RLS (6.3) with `set_config('app.tenant_id', ..., true)`.

3. Example: reserve ~30 for admin, replication and monitoring → 270 for apps. 3 PgBouncers × `default_pool_size = 80` = 240 server connections (≤ 270). Clients: 30 pods × `Maximum Pool Size = 40` = 1,200 → PgBouncer `max_client_conn` ≥ 1,200 split across instances (e.g. 1,000 each for headroom). Set `query_wait_timeout = 15` and Npgsql `Timeout=15` so pool exhaustion fails fast instead of piling up.

4. The paused connector's **logical slot** retained all WAL since Friday. Now: check `pg_replication_slots` for retained WAL; if the connector can't be resumed within minutes, **drop the slot** (`pg_drop_replication_slot`) to free WAL immediately (Debezium will need a re-snapshot), or add disk. Afterwards: set `max_slot_wal_keep_size`, alert on inactive slots and retained WAL, use heartbeats, and add a runbook entry for pausing connectors.

5. When losing even one committed transaction is unacceptable (payments, ledger) **and** a low-latency standby exists in the same region. Avoid availability loss with **quorum** `ANY 1 (s1, s2)` across ≥ 2 standbys, or Patroni `synchronous_mode` (which can fall back as configured), and monitor sync-standby health.

</details>

---

## Level 8 - Backup, Recovery and Disaster Recovery

> [!important] The only backup that counts is one you have **restored**.
> Backups that are never test-restored are a hypothesis, not a guarantee.

### 8.1 Logical vs Physical Backups

| | Logical (`pg_dump`) | Physical (`pg_basebackup`, pgBackRest…) |
|---|---|---|
| What | SQL/data of **one database** (or chosen objects) | Byte copy of the **whole cluster** data directory + WAL |
| Restore granularity | Table, schema or database | Whole cluster (PITR to any second with WAL) |
| Cross-version / cross-arch | Yes (restore into newer PG) | No (same major version, same architecture) |
| Speed for large DBs | Slow (restore rebuilds indexes) | Fast (copy files + replay WAL) |
| Point-in-time recovery | No (snapshot at dump start) | **Yes** (with WAL archiving) |
| Consistent while running | Yes (uses a snapshot) | Yes |
| Typical use | Migrations, dev copies, single-table rescue, small DBs | Production backup and DR |

**pg_dump / pg_restore:**

```bash
# Custom format (compressed, selective restore, parallel restore)
pg_dump -h db1 -U postgres -d elearning -Fc -Z 6 -f elearning_$(date +%F).dump

# Directory format + parallel dump (fastest for big DBs)
pg_dump -h db1 -U postgres -d elearning -Fd -j 8 -f elearning_dir/

# Roles and tablespaces are cluster-wide: pg_dump does NOT include them
pg_dumpall -h db1 -U postgres --globals-only -f globals.sql

# Restore into a new database, in parallel
createdb -h db2 -U postgres elearning_restore
pg_restore -h db2 -U postgres -d elearning_restore -j 8 --no-owner --role=app_owner elearning_dir/

# Rescue ONE table from a dump
pg_restore -l elearning.dump | grep 'TABLE DATA app payments' > toc.list
pg_restore -h db2 -d scratch -L toc.list elearning.dump

# Schema only (for review, migrations, logical replication setup)
pg_dump -d elearning --schema-only --schema=app -f schema.sql
```

**Physical base backup** (built in; pgBackRest in 8.3 is better for production):

```bash
pg_basebackup -h db1 -U replicator -D /backup/base_$(date +%F) -Ft -z -X stream -P --checkpoint=fast

# PG17+: incremental backups (requires summarize_wal = on on the server)
pg_basebackup -D /backup/full_mon -X stream
pg_basebackup -D /backup/incr_tue --incremental=/backup/full_mon/backup_manifest
pg_combinebackup /backup/full_mon /backup/incr_tue -o /restore/data   # synthesize a full backup to restore
```

> [!warning] ⚠️ Production Pitfalls
> - `pg_dump` holds a long-running transaction for the whole dump. On a busy database this **blocks VACUUM cleanup** for hours (5.9). Dump from a replica, or keep dumps small.
> - A dump without `globals.sql` restores into a cluster missing the roles, so ownership and grants fail.

> [!tip] 💡 Best Practice
> Production uses **physical backups + continuous WAL archiving** (PITR). Keep logical dumps as a secondary safety net (e.g. weekly, from a replica) and for single-table rescues.

### 8.2 WAL Archiving and PITR Step by Step

**Point-in-Time Recovery** = a base backup + **every** WAL segment since then, replayed up to a chosen moment ("restore to 14:31:59, just before someone ran `DELETE` without `WHERE`").

**Step 1 — enable archiving** (restart needed for `archive_mode`):

```ini
# postgresql.conf
wal_level = replica
archive_mode = on
archive_command = 'test ! -f /archive/wal/%f && cp %p /archive/wal/%f'   # demo only; use pgBackRest/WAL-G in prod
archive_timeout = 60s          # force a segment switch at least every 60s → RPO ≤ ~1 min on quiet systems
```

```sql
-- Is archiving healthy?
SELECT archived_count, last_archived_wal, last_archived_time,
       failed_count, last_failed_wal, last_failed_time
FROM pg_stat_archiver;
```

**Step 2 — take a base backup:**

```bash
pg_basebackup -h localhost -U postgres -D /backup/base -Ft -z -X stream -P
```

**Step 3 — the disaster (simulation):**

```sql
SELECT now();                        -- note the time, e.g. 2026-12-17 14:31:59+02
DELETE FROM app.payments;            -- oops, no WHERE
SELECT pg_switch_wal();              -- (demo) push the current segment to the archive
```

**Step 4 — restore to a point in time:**

```bash
sudo systemctl stop postgresql-17
sudo -iu postgres
mv /var/lib/pgsql/17/data /var/lib/pgsql/17/data.broken      # keep it until you're sure!
mkdir -m 700 /var/lib/pgsql/17/data
tar -xzf /backup/base/base.tar.gz    -C /var/lib/pgsql/17/data
rm -rf /var/lib/pgsql/17/data/pg_wal/*                        # WAL comes from the archive
mkdir -p /var/lib/pgsql/17/data/pg_wal

cat >> /var/lib/pgsql/17/data/postgresql.auto.conf <<'EOF'
restore_command = 'cp /archive/wal/%f %p'
recovery_target_time = '2026-12-17 14:31:00+02'
recovery_target_action = 'pause'            # inspect before committing to this point
EOF
touch /var/lib/pgsql/17/data/recovery.signal                  # PG12+: signal file instead of recovery.conf
exit
sudo systemctl start postgresql-17
```

**Step 5 — verify, then finish:**

```sql
SELECT pg_is_in_recovery(), pg_last_xact_replay_timestamp();
SELECT count(*) FROM app.payments;        -- data is back?
-- Good → end recovery and open for writes (new timeline):
SELECT pg_wal_replay_resume();            -- with action 'pause' this promotes and ends recovery
-- Not far enough? Stop, adjust recovery_target_time later, restart (you can only move forward).
```

Then remove `recovery_target_*` from `postgresql.auto.conf`, take a **new base backup** (you're on a new timeline), and re-point replicas.

| Recovery target | Use |
|---|---|
| `recovery_target_time` | "Just before 14:32" |
| `recovery_target_xid` | Before a specific transaction (from logs) |
| `recovery_target_lsn` | Exact WAL position |
| `recovery_target_name` | A named restore point created earlier: `SELECT pg_create_restore_point('before_migration_42');` |
| `recovery_target = 'immediate'` | Stop as soon as the backup is consistent |

> [!warning] ⚠️ Production Pitfalls
> - A **failing `archive_command`** makes WAL pile up in `pg_wal` (it's never removed until archived) and eventually fills the disk. Alert on `failed_count` increasing and on `last_archived_time` being older than a few minutes.
> - A gap in the WAL archive = PITR impossible past the gap. Run `pgbackrest check` (or equivalent) regularly.
> - Restoring "in place" over the broken data directory destroys the evidence and your fallback. Restore to a **new** location or host first.

> [!tip] 💡 Best Practice
> Before every risky migration: `SELECT pg_create_restore_point('before_<migration>');`. It costs nothing and gives you an exact, named recovery target.

### 8.3 pgBackRest, Barman and WAL-G

**pgBackRest** is the most widely used production backup tool for self-managed PostgreSQL: parallel, compressed, encrypted, full/differential/incremental backups, multiple repositories (local + S3/Azure/GCS), WAL archiving, delta restore and backup verification.

```ini
# /etc/pgbackrest/pgbackrest.conf
[global]
repo1-path=/var/lib/pgbackrest
repo1-retention-full=2
repo2-type=s3
repo2-s3-bucket=company-pg-backups
repo2-s3-endpoint=s3.eu-central-1.amazonaws.com
repo2-s3-region=eu-central-1
repo2-path=/elearning
repo2-retention-full=4
repo2-cipher-type=aes-256-cbc
repo2-cipher-pass=<from-vault>
compress-type=zst
process-max=4
start-fast=y
archive-async=y
spool-path=/var/spool/pgbackrest

[main]
pg1-path=/var/lib/pgsql/17/data
```

```ini
# postgresql.conf
archive_mode = on
archive_command = 'pgbackrest --stanza=main archive-push %p'
```

```bash
sudo -iu postgres pgbackrest --stanza=main stanza-create
sudo -iu postgres pgbackrest --stanza=main check                 # verifies archiving end-to-end
sudo -iu postgres pgbackrest --stanza=main --type=full backup
sudo -iu postgres pgbackrest --stanza=main --type=diff backup    # changes since last full
sudo -iu postgres pgbackrest --stanza=main --type=incr backup    # changes since last backup
sudo -iu postgres pgbackrest --stanza=main info                  # backups, WAL range, sizes

# PITR restore (service stopped). --delta reuses unchanged files: much faster on big DBs.
sudo -iu postgres pgbackrest --stanza=main --delta \
     --type=time --target="2026-12-17 14:31:00+02" --target-action=promote restore
```

Typical schedule (systemd timers or cron): **full** weekly, **diff** daily, **incr** hourly, with continuous WAL archiving. Run backups **from a standby** (`backup-standby=y`) to offload the primary.

| Tool | Strengths | Consider when |
|---|---|---|
| **pgBackRest** | Feature-complete, fast, parallel, encryption, multiple repos, delta restore, verify | Default choice for VMs/bare metal |
| **Barman** (EDB) | Centralised backup server for many PG clusters, catalog, streaming WAL via `pg_receivewal` | You manage many clusters from one backup host |
| **WAL-G** | Lightweight, cloud-native (S3/GCS/Azure), simple config via env vars, used by many K8s operators | Containers/Kubernetes, object storage-first |
| Built-in `pg_basebackup` + archive | No extra software; PG17 incremental | Small setups, learning |

> [!warning] ⚠️ Production Pitfalls
> Backups stored on the **same host or storage** as the database aren't backups. Keep at least one copy off-site, ideally with object-lock / immutability to protect against ransomware and `rm -rf`.

> [!tip] 💡 Best Practice
> Follow 3-2-1: 3 copies, 2 media/locations, 1 off-site and immutable. Encrypt backups, and keep the encryption key somewhere that **survives the loss of the whole environment** (it is useless if it's only in the vault that burned down).

### 8.4 RPO, RTO and Restore Testing

- **RPO (Recovery Point Objective):** how much data you can afford to lose, as a time window.
- **RTO (Recovery Time Objective):** how long you can afford to be down.

| Strategy | RPO | RTO | Notes |
|---|---|---|---|
| Nightly `pg_dump` | ≤ 24 h | Hours (restore + reindex) | Small, non-critical DBs only |
| Base backup + WAL archive (PITR) | ~ `archive_timeout` (≤ 1 min); 0 with `pg_receivewal --synchronous` | Restore time + WAL replay (can be hours for TBs) | Protects against logical errors (bad DELETE) |
| Async streaming standby + failover | Seconds | Seconds–minutes | Doesn't protect against logical errors |
| Sync standby (quorum) + Patroni | 0 | < 1 min | Combine with PITR for logical errors |
| Delayed standby (`recovery_min_apply_delay = '4h'`) | — | Minutes | "Undo window" for operator mistakes |

**Automated restore test** (run weekly on a scratch host):

```bash
#!/usr/bin/env bash
# restore-test.sh — restore the latest backup to a scratch instance and verify it
set -euo pipefail
STANZA=main
DATA=/var/lib/pgsql/17/restore-test
PORT=55432

systemctl stop postgresql-restore-test 2>/dev/null || true
rm -rf "$DATA" && mkdir -p "$DATA" && chown postgres: "$DATA" && chmod 700 "$DATA"

start=$(date +%s)
sudo -u postgres pgbackrest --stanza=$STANZA --pg1-path="$DATA" \
     --type=immediate --target-action=promote restore
sudo -u postgres /usr/pgsql-17/bin/pg_ctl -D "$DATA" -o "-p $PORT -c archive_mode=off" -w start

# Sanity checks: data is present and recent
sudo -u postgres psql -p $PORT -d elearning -Atc "SELECT count(*) FROM app.orders" 
latest=$(sudo -u postgres psql -p $PORT -d elearning -Atc \
  "SELECT extract(epoch FROM now() - max(created_at))::int FROM app.orders")
sudo -u postgres /usr/pgsql-17/bin/pg_ctl -D "$DATA" -m fast stop

echo "restore took $(( $(date +%s) - start ))s; newest order is ${latest}s old"
[ "$latest" -lt 90000 ] || { echo "RESTORE TOO OLD"; exit 1; }   # alert if data > ~25h old
```

Export the result as a metric (e.g. node_exporter textfile collector): `restore_test_success`, `restore_test_duration_seconds`. Your **measured** restore duration is your real RTO.

> [!tip] 💡 Best Practice
> Also run `pg_amcheck` (PG14+) on the restored copy to detect index and heap corruption, without loading production.

### 8.5 DR Runbook Template

```markdown
# DR Runbook — <cluster name>

## 0. Metadata
- Owner / on-call rotation:            Escalation:
- RPO target:          RTO target:      Last restore test: <date, duration, result>
- Backup tool & repos: pgBackRest repo1 (local), repo2 (S3 eu-central-1, immutable 30d)
- Encryption key location (break-glass): <where, who has access>

## 1. Classify the incident
| Scenario                         | Go to |
|----------------------------------|-------|
| Primary down, replicas healthy   | §2 Failover |
| Data corruption / bad migration  | §3 PITR |
| Accidental DELETE/UPDATE (small) | §4 Single-table rescue |
| Whole site / region lost         | §5 Region DR |

## 2. Failover (Patroni)
1. `patronictl list` — confirm leader is unavailable and replica lag.
2. If automatic failover didn't happen: `patronictl failover --candidate <node>`.
3. Verify writes via HAProxy :5000; verify apps reconnected (error rates, pool metrics).
4. Rebuild the old primary: `patronictl reinit <cluster> <node>` (or let pg_rewind run).

## 3. PITR
1. Stop writes (maintenance mode, scale API to 0, or PgBouncer `PAUSE`).
2. Determine target: time/xid/restore point from logs and the change timeline.
3. Restore to a NEW host/data dir: `pgbackrest restore --type=time --target=... --target-action=pause`.
4. Verify data; compare with the incident timeline; `pg_wal_replay_resume()`.
5. Switch traffic (DNS/HAProxy/Patroni bootstrap from backup); take a fresh full backup.
6. Rebuild replicas from the new primary.

## 4. Single-table rescue
1. Restore PITR to a scratch instance (§3 steps 2–4, scratch host).
2. `pg_dump -t app.<table> --data-only` from scratch → load into a staging table on prod.
3. Merge carefully with `INSERT ... ON CONFLICT` / `UPDATE ... FROM` inside a transaction.

## 5. Region DR
1. Promote DR standby / restore from repo2 in the DR region.
2. Update DNS / connection strings / secrets; scale apps in DR region.
3. Communicate RPO impact (last replayed LSN/time).

## 6. Afterwards
- Timeline, root cause, data loss (if any), follow-ups. Update this runbook.
```

### 8.6 Level 8 Exercises

1. Someone ran `UPDATE app.courses SET price = 0` (no `WHERE`) at 10:15:30. Outline the fastest way to get the correct prices back **without** rolling back the whole database.
2. `pg_stat_archiver.failed_count` is increasing and `pg_wal` is at 80% of the disk. What do you check, in order?
3. Your RTO is 30 minutes and your DB is 4 TB. A full pgBackRest restore takes 3 hours. What do you change?
4. Why doesn't a streaming replica protect you from exercise 1's mistake? What *would*, apart from PITR?

<details><summary>Solutions</summary>

1. PITR-restore a copy to a **scratch** instance at 10:15:00 (`--type=time --target-action=promote`, ideally from a recent backup with `--delta`). Export `id, price` from `app.courses` there, load it into a staging table on production, then `UPDATE app.courses c SET price = s.price FROM staging s WHERE s.id = c.id AND c.price = 0` in a transaction. Check `updated_at` / the audit log for legitimate price changes after 10:15:30 and exclude them.
2. (1) Server log: the actual `archive_command` error (permissions, full archive disk, S3 credentials, network). (2) Run the archive command manually as `postgres` with one segment. (3) Fix the cause, then confirm `last_archived_wal` advances and `pg_wal` shrinks after the next checkpoint. (4) Never delete files from `pg_wal` by hand. If the disk is about to fill, add space first. (5) Afterwards, add alerts on `failed_count` and archive age.
3. Rely on **failover** (Patroni + standby) for most scenarios: seconds of RTO. For PITR scenarios, use `--delta` restores onto a host that already holds a recent copy, more `process-max`, faster local repos, a **delayed standby** for operator errors, and partitioning/archiving to shrink the hot dataset. Then measure again.
4. Replicas apply the bad `UPDATE` within milliseconds. Alternatives: a **delayed standby** (`recovery_min_apply_delay = '1h'`), from which you can pause replay and extract the old data; audit tables / temporal history (6.5); or application-level soft deletes and versioning.

</details>

---

## Level 9 - Security

### 9.1 Roles, Privileges and Least Privilege

Privileges exist at every level: **database** (`CONNECT`, `CREATE`, `TEMP`), **schema** (`USAGE`, `CREATE`), **table** (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN` PG17+), **column** (`SELECT (col)`, `UPDATE (col)`), **sequence** (`USAGE`, `SELECT`, `UPDATE`) and **function** (`EXECUTE`).

A complete least-privilege setup for the example database:

```sql
-- Group roles (NOLOGIN) carry privileges; login roles inherit them
CREATE ROLE app_owner NOLOGIN;     -- owns schema + objects; used by migrations
CREATE ROLE app_rw    NOLOGIN;     -- DML for the application
CREATE ROLE app_ro    NOLOGIN;     -- read-only (reporting, humans)

CREATE ROLE app_api      LOGIN PASSWORD 'change-me' IN ROLE app_rw CONNECTION LIMIT 200;
CREATE ROLE app_migrator LOGIN PASSWORD 'change-me' IN ROLE app_owner;
CREATE ROLE bi_reader    LOGIN PASSWORD 'change-me' IN ROLE app_ro VALID UNTIL '2027-06-30';

-- Lock down the database and schemas
REVOKE ALL ON DATABASE elearning FROM PUBLIC;                       -- by default PUBLIC may CONNECT and create TEMP tables
GRANT CONNECT ON DATABASE elearning TO app_rw, app_ro, app_owner;
REVOKE ALL ON SCHEMA public FROM PUBLIC;
ALTER SCHEMA app OWNER TO app_owner;
GRANT USAGE ON SCHEMA app TO app_rw, app_ro;

-- Existing objects
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA app TO app_rw;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA app TO app_rw;
GRANT SELECT ON ALL TABLES IN SCHEMA app TO app_ro;

-- FUTURE objects created by app_owner (i.e. by migrations) — the step everyone forgets
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
    GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_rw;
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
    GRANT USAGE, SELECT ON SEQUENCES TO app_rw;
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
    GRANT SELECT ON TABLES TO app_ro;
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
    REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC;
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
    GRANT EXECUTE ON FUNCTIONS TO app_rw;

-- Column-level: BI may not see emails
REVOKE SELECT ON app.users FROM app_ro;
GRANT SELECT (id, public_id, full_name, role, created_at) ON app.users TO app_ro;

-- Inspect
\dp app.users
SELECT grantee, privilege_type FROM information_schema.role_table_grants WHERE table_name = 'orders';
```

Useful **predefined roles**:

| Role | Grants |
|---|---|
| `pg_monitor` | Read all monitoring views/stats (for postgres_exporter) |
| `pg_read_all_data` / `pg_write_all_data` (PG14+) | Read/write every table (backup tools, auditors) |
| `pg_signal_backend` | Cancel/terminate other non-superuser sessions |
| `pg_checkpoint` (PG15+) | Run `CHECKPOINT` |
| `pg_use_reserved_connections` (PG16+) | Use slots reserved by `reserved_connections` |
| `pg_create_subscription` (PG16+) | Create logical subscriptions without superuser |
| `pg_maintain` (PG17+) | `VACUUM`, `ANALYZE`, `REINDEX`, `REFRESH MATERIALIZED VIEW`, `CLUSTER`, `LOCK` on all tables |

> 🆚 SQL Server: `ALTER DEFAULT PRIVILEGES` has no direct equivalent (there, schema-level `GRANT` covers future objects). In PostgreSQL, a `GRANT ... ON ALL TABLES` covers **only existing** tables.

> [!warning] ⚠️ Production Pitfalls
> - Default privileges apply only to objects created **by the role named in `FOR ROLE`**. If a developer creates a table as themselves, nobody else can read it. Make migrations run as (or `SET ROLE` to) `app_owner`.
> - Functions are `EXECUTE`-able by **PUBLIC** by default.
> - The application connecting as the owner or a superuser means any SQL injection becomes "drop everything".

> [!tip] 💡 Best Practice
> The application role must not own anything and must not be able to run DDL. Migrations use a separate role. Humans get personal, read-only logins (`VALID UNTIL` for contractors), with write access through an audited break-glass role.

### 9.2 Authentication and TLS

| Method | Use |
|---|---|
| `scram-sha-256` | **Default for passwords** (PG14+ default `password_encryption`) |
| `md5` | Legacy and weak. Deprecated in PG18; migrate away |
| `peer` | Local Unix socket: OS user = DB user (admin access on the host) |
| `cert` | Client TLS certificates (mTLS): strong, no passwords |
| `ldap`, `gss` (Kerberos/AD), `radius` | Central identity for humans |
| `oauth` (PG18+) | OAuth 2.0 bearer tokens via a validator module |
| `trust` | Never on a network-reachable host |
| `reject` | Explicit deny rules |

Migrating from md5 to SCRAM:

```sql
SHOW password_encryption;                           -- must be scram-sha-256
SELECT rolname FROM pg_authid WHERE rolpassword LIKE 'md5%';   -- who still has md5 hashes
-- Reset each password (via \password in psql so it isn't logged in plain text)
\password app_api
-- then change pg_hba.conf lines from md5 to scram-sha-256 and reload
```

**TLS on the server:**

```ini
# postgresql.conf
ssl = on
ssl_cert_file = '/etc/pki/postgresql/server.crt'
ssl_key_file  = '/etc/pki/postgresql/server.key'      # chmod 600, owned by postgres
ssl_ca_file   = '/etc/pki/postgresql/ca.crt'           # for verifying client certs
ssl_min_protocol_version = 'TLSv1.2'
```

```text
# pg_hba.conf — hostssl forces TLS; host would also allow plaintext
hostssl  elearning  app_api   10.0.1.0/24   scram-sha-256
hostssl  elearning  +dba      10.0.9.0/24   cert clientcert=verify-full
hostnossl all       all       0.0.0.0/0     reject
```

```sql
-- Which connections use TLS?
SELECT a.pid, a.usename, a.client_addr, s.ssl, s.version, s.cipher
FROM pg_stat_ssl s JOIN pg_stat_activity a USING (pid)
WHERE a.backend_type = 'client backend';
```

Clients should **verify** the server: `sslmode=verify-full` (libpq) or `SSL Mode=VerifyFull;Root Certificate=/path/ca.crt` (Npgsql). `require` encrypts but doesn't protect against man-in-the-middle.

> [!tip] 💡 Best Practice
> `hostssl` + `scram-sha-256` for apps, `cert` or Kerberos/LDAP for humans, `reject` at the end, plus a host firewall (firewalld) and network ACLs. Rotate certificates with automation (cert-manager, an internal CA via Ansible) and `pg_reload_conf()` to pick them up; no restart needed.

### 9.3 Row-Level Security for Multi-Tenancy

RLS adds a predicate to every query on a table, based on the current role or session settings.

```sql
-- Policies per command; USING filters visible rows, WITH CHECK validates new/updated rows
ALTER TABLE app.t_courses ENABLE ROW LEVEL SECURITY;
ALTER TABLE app.t_courses FORCE ROW LEVEL SECURITY;          -- also applies to the table owner

DROP POLICY IF EXISTS tenant_isolation ON app.t_courses;
CREATE POLICY tenant_isolation ON app.t_courses
    AS PERMISSIVE
    FOR ALL
    TO app_rw
    USING      (tenant_id = (SELECT current_setting('app.tenant_id', true)::int))
    WITH CHECK (tenant_id = (SELECT current_setting('app.tenant_id', true)::int));

-- Support/admin role sees everything, but read-only
CREATE POLICY support_read ON app.t_courses FOR SELECT TO app_ro USING (true);

-- RESTRICTIVE policies are ANDed with permissive ones (e.g. hide archived rows for everyone)
-- CREATE POLICY no_archived ON app.t_courses AS RESTRICTIVE USING (archived_at IS NULL);

GRANT SELECT, INSERT, UPDATE, DELETE ON app.t_courses TO app_rw;
INSERT INTO app.tenants (name) VALUES ('acme'), ('globex');
INSERT INTO app.t_courses (tenant_id, title) VALUES (1, 'Acme SQL'), (2, 'Globex Linux');

-- Test as the app role
SET ROLE app_api;
BEGIN;
SELECT set_config('app.tenant_id', '1', true);
SELECT * FROM app.t_courses;                                  -- only tenant 1
INSERT INTO app.t_courses (tenant_id, title) VALUES (2, 'x');  -- ERROR: violates row-level security policy
ROLLBACK;
RESET ROLE;
```

Who bypasses RLS: **superusers**, roles with `BYPASSRLS`, and the **table owner** unless `FORCE ROW LEVEL SECURITY` is set. Views run with the view owner's rights unless `security_invoker = true` (PG15+).

Setting the tenant per request from ASP.NET Core:

```csharp
// Inside a request-scoped unit of work: transaction-local setting = pooler-safe
await using var conn = await dataSource.OpenConnectionAsync();
await using var tx   = await conn.BeginTransactionAsync();
await using (var cmd = new NpgsqlCommand("SELECT set_config('app.tenant_id', @t, true)", conn, tx))
{
    cmd.Parameters.AddWithValue("t", tenantId.ToString());
    await cmd.ExecuteNonQueryAsync();
}
// ... EF Core: db.Database.UseTransaction(tx) / Dapper queries on conn ...
await tx.CommitAsync();
```

> [!warning] ⚠️ Production Pitfalls
> - **Performance**: policies are just predicates, so they need **indexes leading with `tenant_id`**. Wrapping `current_setting()` in `(SELECT ...)` lets the planner evaluate it once (an InitPlan) instead of per row.
> - With `current_setting('app.tenant_id', true)` and no setting, the value is NULL, the predicate is NULL, and no rows are visible. That's the safe failure mode, but an empty result set can confuse debugging.
> - `pg_dump` run as a non-bypass role silently dumps only the visible rows (it errors unless `--enable-row-security` is given). Run backups as a role with `BYPASSRLS`.

> [!tip] 💡 Best Practice
> Use RLS as **defence in depth** behind the application's tenant filters, and include cross-tenant access attempts in your integration tests (pgTAP `is_empty`, `throws_ok`).

### 9.4 Auditing with pgaudit

`log_statement = 'all'` logs everything, but it misses statements inside functions and dynamic SQL and can't be scoped. **pgaudit** produces structured audit records for compliance (PCI DSS, ISO 27001, SOC 2).

```bash
sudo dnf install -y pgaudit_17         # PGDG package name pattern: pgaudit_<major> (pgaudit17_17 on some older repos)
```

```ini
# postgresql.conf
shared_preload_libraries = 'pg_stat_statements,pgaudit'
pgaudit.log = 'ddl, role, write'       # classes: read, write, function, role, ddl, misc, misc_set, all
pgaudit.log_catalog = off              # skip noise from catalog queries (psql \d etc.)
pgaudit.log_parameter = off            # on = log bind values (may contain PII/secrets!)
pgaudit.log_relation = on              # one entry per table touched
```

```sql
CREATE EXTENSION pgaudit;

-- Object-level auditing: audit every SELECT on payments, by anyone, via a dedicated audit role
CREATE ROLE auditor NOLOGIN;
ALTER SYSTEM SET pgaudit.role = 'auditor';
SELECT pg_reload_conf();
GRANT SELECT ON app.payments TO auditor;          -- "grant" = "audit this access"

-- Per-role session auditing: log everything humans do
ALTER ROLE ezz SET pgaudit.log = 'all';
```

The log lines look like `AUDIT: SESSION,1,1,WRITE,UPDATE,TABLE,app.payments,"UPDATE app.payments SET ...",<not logged>`. Ship them off the host (rsyslog/Fluent Bit → SIEM) so that a DB admin can't quietly edit them.

> [!tip] 💡 Best Practice
> Audit **DDL, role changes and writes** globally; **reads** only on sensitive tables (object audit); and **everything** for human sessions on production. Application roles writing millions of rows per hour with `write` auditing can generate enormous logs, so size log storage accordingly.

### 9.5 Encryption and Secrets

| Layer | Option |
|---|---|
| In transit | TLS (9.2), including replication and PgBouncer ↔ PG (`server_tls_sslmode`) |
| At rest (disk) | LUKS/dm-crypt on RHEL volumes; cloud volume encryption (KMS). Community PostgreSQL has **no built-in TDE**; some distributions add it (e.g. EDB, Percona's `pg_tde`) |
| Backups | pgBackRest `repo-cipher-type=aes-256-cbc`, plus bucket encryption |
| Column level | `pgcrypto`, or better, encrypt in the application |

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto SCHEMA public;

-- Symmetric encryption of a column (key passed as a parameter!)
CREATE TABLE app.user_secrets (user_id bigint PRIMARY KEY REFERENCES app.users(id), national_id bytea);
INSERT INTO app.user_secrets VALUES (1, pgp_sym_encrypt('29001011234567', 'key-from-vault'));
SELECT pgp_sym_decrypt(national_id, 'key-from-vault') FROM app.user_secrets WHERE user_id = 1;

-- Password hashing (if you must do it in the DB; prefer ASP.NET Core Identity's hasher in the app)
SELECT crypt('user-password', gen_salt('bf', 12));
SELECT crypt('user-password', stored_hash) = stored_hash
FROM (SELECT crypt('user-password', gen_salt('bf', 12)) AS stored_hash) s;   -- verify
```

> [!warning] ⚠️ Production Pitfalls
> With `pgcrypto`, the **key travels in the SQL text**. It can end up in `pg_stat_activity`, `pg_stat_statements` (unless parameterised), server logs (`log_min_duration_statement`, errors) and pgaudit logs. Application-side encryption (e.g. .NET Data Protection API or AES-GCM with keys in Azure Key Vault/HashiCorp Vault) keeps keys out of the database entirely.

**Secrets handling:**

- No passwords in connection strings committed to git: use environment variables or secret stores (Kubernetes Secrets + External Secrets Operator, Azure Key Vault, Vault).
- **HashiCorp Vault's database secrets engine** issues **short-lived, per-instance PostgreSQL credentials**, so a leaked password expires in hours.
- `~/.pgpass` with `chmod 600` for scripts and cron jobs on hosts.
- Change passwords with `\password` (psql hashes client-side) rather than `ALTER ROLE ... PASSWORD 'plain'`, which can be logged.

> [!tip] 💡 Best Practice
> Encrypt everything in transit and at rest by default, encrypt specific PII columns in the application, and rotate credentials automatically.

### 9.6 SECURITY DEFINER Hardening and search_path Attacks

**The attack.** Unqualified names are resolved through `search_path`. If an attacker can create objects in a schema that's searched **before** the intended one (or `pg_temp`, which is searched first unless placed explicitly), they can make privileged code call **their** function or read **their** table. This is the CVE-2018-1058 class of problems: for example, a function in `public` with a more specific argument type than the built-in one gets chosen instead.

```sql
-- Vulnerable: SECURITY DEFINER, unqualified names, inherited search_path
CREATE OR REPLACE FUNCTION app.bad_count_admins() RETURNS bigint
LANGUAGE plpgsql SECURITY DEFINER
AS $$ BEGIN RETURN (SELECT count(*) FROM users WHERE role = 'admin'); END $$;   -- which "users"? whichever search_path finds first!
-- An attacker with CREATE on any schema in the caller's search_path (or via pg_temp)
-- can create their own "users" — or an overloaded operator/function — and hijack execution
-- with the function OWNER's privileges.
DROP FUNCTION app.bad_count_admins();
```

**Hardening checklist:**

1. `SET search_path = pg_catalog, pg_temp` on every `SECURITY DEFINER` function (with `pg_temp` **last**), and schema-qualify every object inside it.
2. `REVOKE EXECUTE ... FROM PUBLIC`, then grant only to the roles that need it.
3. Make the owner a **dedicated low-privilege role** with exactly the rights needed, never a superuser.
4. `REVOKE CREATE ON SCHEMA public FROM PUBLIC` (the default since PG15; do it on older clusters).
5. Validate all inputs; never build dynamic SQL from parameters without `format(%I/%L)`/`USING`.
6. Audit regularly:

```sql
-- SECURITY DEFINER functions without a pinned search_path
SELECT p.oid::regprocedure AS function, pg_get_userbyid(p.proowner) AS owner
FROM pg_proc p
JOIN pg_namespace n ON n.oid = p.pronamespace
WHERE p.prosecdef
  AND n.nspname NOT IN ('pg_catalog','information_schema')
  AND NOT EXISTS (SELECT 1 FROM unnest(coalesce(p.proconfig, '{}')) c WHERE c LIKE 'search_path=%');

-- Schemas where non-owners can CREATE
SELECT n.nspname, r.rolname
FROM pg_namespace n CROSS JOIN pg_roles r
WHERE has_schema_privilege(r.oid, n.oid, 'CREATE')
  AND r.rolname NOT IN ('postgres') AND NOT r.rolsuper
  AND n.nspname NOT LIKE 'pg_%' AND n.nspname <> 'information_schema';
```

> [!tip] 💡 Best Practice
> Treat every `SECURITY DEFINER` function like a `sudo` rule: minimal, reviewed, pinned `search_path`, explicit grants, and covered by tests that try to abuse it.

### 9.7 Level 9 Exercises

1. A new table created by a migration is unreadable by the app (`permission denied`). Explain why and give the permanent fix.
2. Write RLS so that students see only their own enrollments, and instructors see enrollments for courses they teach. Assume `app.user_id` is set per transaction.
3. List three places where a password can leak when you run `ALTER ROLE app_api PASSWORD 'x'` and how to avoid it.
4. Harden this function: `CREATE FUNCTION app.reset_progress(uid bigint) RETURNS void LANGUAGE sql SECURITY DEFINER AS $$ UPDATE enrollments SET progress_pct = 0 WHERE user_id = uid $$;`

<details><summary>Solutions</summary>

1. `GRANT ... ON ALL TABLES` only covers tables that existed at grant time, and default privileges only apply to objects created by the role named in `ALTER DEFAULT PRIVILEGES FOR ROLE`. The migration likely ran as a different role. Fix: run migrations as `app_owner` (or `SET ROLE app_owner` in the migration), and set `ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app GRANT ... TO app_rw` (9.1).

```sql
-- 2
ALTER TABLE app.enrollments ENABLE ROW LEVEL SECURITY;
CREATE POLICY student_own ON app.enrollments FOR SELECT TO app_rw
  USING (user_id = (SELECT current_setting('app.user_id', true)::bigint));
CREATE POLICY instructor_courses ON app.enrollments FOR SELECT TO app_rw
  USING (EXISTS (SELECT 1 FROM app.courses c
                 WHERE c.id = enrollments.course_id
                   AND c.instructor_id = (SELECT current_setting('app.user_id', true)::bigint)));
-- Permissive policies are ORed: a row is visible if either applies. Index courses(instructor_id) exists.
```

3. (a) Server log, if `log_statement = 'ddl'/'all'` or the statement errors. (b) `pg_stat_statements` / `pg_stat_activity` query text. (c) psql history file (`~/.psql_history`) and shell history if passed with `-c`. Avoid it with `\password app_api` (hashes client-side and sends only the SCRAM verifier), or by generating the SCRAM verifier offline.

```sql
-- 4
CREATE OR REPLACE FUNCTION app.reset_progress(uid bigint) RETURNS void
LANGUAGE sql SECURITY DEFINER
SET search_path = pg_catalog, pg_temp
AS $$ UPDATE app.enrollments SET progress_pct = 0 WHERE user_id = uid $$;
ALTER FUNCTION app.reset_progress(bigint) OWNER TO app_owner;     -- not a superuser
REVOKE EXECUTE ON FUNCTION app.reset_progress(bigint) FROM PUBLIC;
GRANT EXECUTE ON FUNCTION app.reset_progress(bigint) TO app_rw;
-- Plus: authorise the caller (e.g. compare uid to current_setting('app.user_id')) if users may only reset themselves.
```

</details>

---

## Level 10 - Monitoring and Operations

### 10.1 Key System Views

| View | Answers | Key columns |
|---|---|---|
| `pg_stat_activity` | Who is connected, doing what, waiting on what | `state`, `wait_event_type/wait_event`, `xact_start`, `query_start`, `backend_xmin`, `query` |
| `pg_stat_database` | Per-DB throughput and health | `xact_commit/rollback`, `blks_hit/read`, `deadlocks`, `temp_bytes`, `conflicts`, `checksum_failures` |
| `pg_stat_user_tables` | Per-table access and maintenance | `seq_scan`, `idx_scan`, `n_live_tup/n_dead_tup`, `n_tup_hot_upd`, `last_autovacuum`, `last_autoanalyze` |
| `pg_stat_user_indexes` | Index usage | `idx_scan`, `idx_tup_read` |
| `pg_statio_user_tables` | Cache hits per table | `heap_blks_hit/read`, `idx_blks_hit/read` |
| `pg_stat_bgwriter` / `pg_stat_checkpointer` (PG17+) | Checkpoints and background writes | `num_timed/num_requested`, `buffers_written` |
| `pg_stat_io` (PG16+) | I/O by backend type and context | `reads`, `writes`, `extends`, `hits`, `evictions` |
| `pg_stat_wal` (PG14+) | WAL generation | `wal_records`, `wal_fpi`, `wal_bytes` |
| `pg_stat_replication` / `pg_replication_slots` | Replication health | lag columns, `active`, retained WAL |
| `pg_stat_archiver` | WAL archiving | `failed_count`, `last_archived_time` |
| `pg_stat_progress_*` | Progress of VACUUM, CREATE INDEX, ANALYZE, CLUSTER, COPY, base backup | phase and block counters |
| `pg_locks` | Held and awaited locks | `mode`, `granted`, `relation`, `pid` |
| `pg_wait_events` (PG17+) | Descriptions of every wait event | join to `pg_stat_activity.wait_event` |
| `pg_stat_statements` | Query-level statistics (4.8) | `calls`, `total_exec_time`, `rows`, `shared_blks_*` |

Counters in these views are **cumulative since the last reset** (`stats_reset` column). Monitor their **rate of change** (Prometheus `rate()`), not their absolute values.

> [!tip] 💡 Best Practice
> Create a dedicated monitoring login with `GRANT pg_monitor TO monitoring;`. It can read everything needed without being a superuser.

### 10.2 Diagnostic Queries Cheat Sheet

Copy these into your `.psqlrc` (as `\set` shortcuts) or a runbook repo.

**1. Long-running queries and transactions**

```sql
SELECT pid, usename, application_name, client_addr, state,
       now() - xact_start  AS xact_age,
       now() - query_start AS query_age,
       wait_event_type || ':' || wait_event AS waiting_on,
       left(query, 120) AS query
FROM pg_stat_activity
WHERE backend_type = 'client backend'
  AND state <> 'idle'
  AND (now() - xact_start > interval '1 minute' OR now() - query_start > interval '30 seconds')
ORDER BY xact_start;
```

**2. Idle in transaction (VACUUM blockers, lock holders)**

```sql
SELECT pid, usename, application_name, now() - state_change AS idle_for, left(query, 80) AS last_query
FROM pg_stat_activity
WHERE state IN ('idle in transaction', 'idle in transaction (aborted)')
ORDER BY state_change;
```

**3. Blocking chains** (see 5.7 for the recursive tree)

```sql
SELECT blocked.pid AS blocked_pid, left(blocked.query, 60) AS blocked_query,
       blocker.pid AS blocker_pid, blocker.state AS blocker_state,
       now() - blocker.xact_start AS blocker_xact_age, left(blocker.query, 60) AS blocker_query
FROM pg_stat_activity blocked
JOIN LATERAL unnest(pg_blocking_pids(blocked.pid)) AS b(pid) ON true
JOIN pg_stat_activity blocker ON blocker.pid = b.pid
ORDER BY blocker_xact_age DESC;
```

**4. Connections: usage vs limit, by app and state**

```sql
SELECT count(*) AS total,
       current_setting('max_connections')::int AS max_conn,
       round(100.0 * count(*) / current_setting('max_connections')::int, 1) AS pct_used
FROM pg_stat_activity;

SELECT coalesce(application_name, '?') AS app, usename, state, count(*)
FROM pg_stat_activity
WHERE backend_type = 'client backend'
GROUP BY 1, 2, 3 ORDER BY 4 DESC;
```

**5. Database, table and index sizes**

```sql
SELECT datname, pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database ORDER BY pg_database_size(datname) DESC;

SELECT n.nspname || '.' || c.relname AS table_name,
       pg_size_pretty(pg_total_relation_size(c.oid)) AS total,
       pg_size_pretty(pg_relation_size(c.oid))       AS heap,
       pg_size_pretty(pg_indexes_size(c.oid))        AS indexes,
       pg_size_pretty(pg_total_relation_size(c.oid) - pg_relation_size(c.oid) - pg_indexes_size(c.oid)) AS toast_etc
FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relkind IN ('r','p','m') AND n.nspname NOT IN ('pg_catalog','information_schema')
ORDER BY pg_total_relation_size(c.oid) DESC
LIMIT 20;
```

**6. Bloat estimate**

```sql
-- Quick: dead-tuple share from stats (cheap, approximate)
SELECT relname, n_live_tup, n_dead_tup,
       round(100.0 * n_dead_tup / nullif(n_live_tup + n_dead_tup, 0), 1) AS dead_pct,
       last_autovacuum
FROM pg_stat_user_tables
WHERE n_live_tup + n_dead_tup > 10000
ORDER BY n_dead_tup DESC LIMIT 20;

-- Better: free + dead space from pgstattuple_approx (reads the visibility map + some pages)
SELECT 'app.orders' AS tbl, round(approx_free_percent::numeric, 1) AS free_pct,
       round(dead_tuple_percent::numeric, 1) AS dead_pct,
       pg_size_pretty(approx_free_space + dead_tuple_len) AS reclaimable
FROM pgstattuple_approx('app.orders');

-- Index bloat (B-tree): avg_leaf_density < ~50% suggests REINDEX CONCURRENTLY
SELECT avg_leaf_density, leaf_fragmentation FROM pgstatindex('app.orders_pkey');
```

**7. Unused indexes** (check every node; see 4.5)

```sql
SELECT s.relname AS table_name, s.indexrelname AS index_name,
       pg_size_pretty(pg_relation_size(s.indexrelid)) AS size, s.idx_scan
FROM pg_stat_user_indexes s
JOIN pg_index i ON i.indexrelid = s.indexrelid
WHERE s.idx_scan = 0 AND NOT i.indisunique AND NOT i.indisprimary
ORDER BY pg_relation_size(s.indexrelid) DESC;
```

**8. Missing-index candidates** (large tables read mostly by sequential scans)

```sql
SELECT relname, seq_scan, seq_tup_read, idx_scan,
       round(seq_tup_read::numeric / nullif(seq_scan, 0)) AS avg_rows_per_seq_scan,
       pg_size_pretty(pg_relation_size(relid)) AS size
FROM pg_stat_user_tables
WHERE seq_scan > 0 AND pg_relation_size(relid) > 100 * 1024 * 1024
ORDER BY seq_tup_read DESC LIMIT 15;
-- Then find WHICH queries do it: pg_stat_statements ordered by shared_blks_read, and EXPLAIN them.
```

**9. Cache hit ratio**

```sql
SELECT datname,
       round(100.0 * blks_hit / nullif(blks_hit + blks_read, 0), 2) AS cache_hit_pct
FROM pg_stat_database WHERE datname IS NOT NULL ORDER BY datname;

SELECT relname,
       round(100.0 * heap_blks_hit / nullif(heap_blks_hit + heap_blks_read, 0), 2) AS heap_hit_pct,
       round(100.0 * idx_blks_hit  / nullif(idx_blks_hit  + idx_blks_read, 0), 2)  AS idx_hit_pct
FROM pg_statio_user_tables ORDER BY heap_blks_read DESC LIMIT 10;
-- OLTP target: > 99%. "read" counts OS page cache hits too, so this understates real cache efficiency.
```

**10. Transaction ID wraparound risk**

```sql
SELECT datname, age(datfrozenxid) AS xid_age, mxid_age(datminmxid) AS mxid_age,
       round(100.0 * age(datfrozenxid) / 2000000000, 1) AS pct_of_2b
FROM pg_database ORDER BY xid_age DESC;
```

**11. Replication lag and slots** (see 7.2)

```sql
SELECT application_name, state, sync_state,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn)) AS lag_bytes, replay_lag
FROM pg_stat_replication;

SELECT slot_name, active, wal_status,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained
FROM pg_replication_slots;
```

**12. Autovacuum: running now, and tables overdue**

```sql
SELECT pid, now() - xact_start AS running, left(query, 100) AS what
FROM pg_stat_activity WHERE backend_type = 'autovacuum worker';

SELECT s.relname, s.n_dead_tup,
       current_setting('autovacuum_vacuum_threshold')::int
         + current_setting('autovacuum_vacuum_scale_factor')::float * c.reltuples AS vacuum_trigger_at,
       s.last_autovacuum
FROM pg_stat_user_tables s JOIN pg_class c ON c.oid = s.relid
ORDER BY s.n_dead_tup DESC LIMIT 15;
```

**13. Temp file usage (`work_mem` spills)**

```sql
SELECT datname, temp_files, pg_size_pretty(temp_bytes) AS temp_written FROM pg_stat_database ORDER BY temp_bytes DESC;
```

**14. Top queries** (see 4.8)

```sql
SELECT round(total_exec_time::numeric / 1000) AS total_s, calls, round(mean_exec_time::numeric, 1) AS mean_ms,
       left(regexp_replace(query, '\s+', ' ', 'g'), 100) AS query
FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 15;
```

**15. Invalid indexes** (failed `CREATE INDEX CONCURRENTLY`)

```sql
SELECT indexrelid::regclass AS index_name, indrelid::regclass AS table_name
FROM pg_index WHERE NOT indisvalid;
```

**16. What is everyone waiting on?**

```sql
SELECT wait_event_type, wait_event, count(*)
FROM pg_stat_activity
WHERE state = 'active' AND backend_type = 'client backend'
GROUP BY 1, 2 ORDER BY 3 DESC;
-- Lock:*       → blocking (query 3)
-- LWLock:*     → internal contention (e.g. SubtransSLRU, LockManager with many partitions)
-- IO:DataFileRead → reading from disk (cache too small / missing indexes)
-- Client:ClientRead → waiting for the app (idle in transaction, slow client)
-- NULL         → on CPU
```

> [!tip] 💡 Best Practice
> Don't wait for an incident to learn these. Run them weekly on production, so you know what "normal" looks like for your system.

### 10.3 Prometheus, Grafana and Alerts

**postgres_exporter** (prometheus-community) exposes PostgreSQL statistics as Prometheus metrics.

```sql
CREATE ROLE postgres_exporter LOGIN PASSWORD 'change-me';
GRANT pg_monitor TO postgres_exporter;
```

```bash
# Container
docker run -d --name pg-exporter -p 9187:9187 \
  -e DATA_SOURCE_NAME="postgresql://postgres_exporter:change-me@10.0.1.11:5432/postgres?sslmode=require" \
  quay.io/prometheuscommunity/postgres-exporter \
  --collector.stat_statements --collector.long_running_transactions --collector.database_wraparound

curl -s localhost:9187/metrics | grep -E '^pg_(up|stat_database_numbackends|replication)' | head
```

Run node_exporter next to it (disk, CPU, memory, I/O). Many database incidents are really disk incidents.

Collector names and metric names change between exporter versions. Check your `/metrics` output and adjust the expressions below.

```yaml
# prometheus/rules/postgres.yml
groups:
- name: postgresql
  rules:
  - alert: PostgresDown
    expr: pg_up == 0
    for: 1m
    labels: {severity: critical}
    annotations: {summary: "PostgreSQL {{ $labels.instance }} is down / exporter can't connect"}

  - alert: PostgresTooManyConnections
    expr: sum by (instance) (pg_stat_database_numbackends) / on (instance) pg_settings_max_connections > 0.8
    for: 5m
    labels: {severity: warning}

  - alert: PostgresLongTransaction
    expr: pg_stat_activity_max_tx_duration{state=~"active|idle in transaction"} > 600
    for: 2m
    labels: {severity: warning}
    annotations: {summary: "Transaction open > 10 min on {{ $labels.instance }} (blocks VACUUM)"}

  - alert: PostgresReplicationLag
    expr: pg_replication_lag_seconds > 60
    for: 5m
    labels: {severity: warning}

  - alert: PostgresDeadlocks
    expr: increase(pg_stat_database_deadlocks[10m]) > 5
    labels: {severity: warning}

  - alert: PostgresWalArchiveFailing
    expr: increase(pg_stat_archiver_failed_count[15m]) > 0
    labels: {severity: critical}

  - alert: PostgresXidWraparoundRisk
    expr: pg_database_wraparound_age_datfrozenxid > 1000000000
    labels: {severity: critical}

  - alert: PostgresDiskAlmostFull
    expr: (node_filesystem_avail_bytes{mountpoint=~"/var/lib/pgsql.*"} / node_filesystem_size_bytes{mountpoint=~"/var/lib/pgsql.*"}) < 0.15
    for: 5m
    labels: {severity: critical}

  - alert: PostgresDiskFullIn4h
    expr: predict_linear(node_filesystem_avail_bytes{mountpoint=~"/var/lib/pgsql.*"}[1h], 4 * 3600) < 0
    for: 10m
    labels: {severity: critical}
```

What to put on dashboards (Grafana has community dashboards for postgres_exporter to start from; search grafana.com for "PostgreSQL Database"):

| Panel | Why |
|---|---|
| TPS (commits + rollbacks/s), rollback ratio | Load and error rate |
| Active / idle / idle-in-transaction connections vs max | Pool problems |
| Top queries by total time (`pg_stat_statements`) | Where the time goes |
| Cache hit ratio, `blks_read/s` | Memory pressure |
| Replication lag (bytes and seconds), slot retained WAL | HA/DR health |
| Dead tuples, autovacuum runs, oldest xmin age | Vacuum health |
| XID age | Wraparound |
| Checkpoints (timed vs requested), WAL bytes/s | Write load |
| Temp bytes/s | `work_mem` spills |
| Locks waiting, deadlocks | Contention |
| Disk usage + forecast, I/O latency (node_exporter) | Capacity |

> [!tip] 💡 Best Practice
> Alert on **symptoms that need a human** (down, lag, wraparound, disk forecast, archive failing, long transactions). Everything else goes on dashboards. Alternatives worth knowing: **pgwatch** (PostgreSQL-specific, ready-made dashboards), **Percona PMM**, and **pganalyze** (SaaS, excellent for query/index advice).

### 10.4 Logging and pgBadger

```ini
# postgresql.conf — production logging baseline
logging_collector = on
log_directory = 'log'
log_filename = 'postgresql-%a.log'          # weekday rotation, kept 7 days
log_rotation_age = 1d
log_truncate_on_rotation = on
log_line_prefix = '%m [%p] %q%u@%d app=%a client=%h txid=%x '
log_min_duration_statement = 250ms          # every statement slower than this (with duration)
log_lock_waits = on                         # waits longer than deadlock_timeout (1s)
log_temp_files = 0                          # every temp file (work_mem spills)
log_autovacuum_min_duration = 10s
log_checkpoints = on                        # default on since PG15
log_connections = on                        # noisy with poolers bypassed; useful for audits
log_disconnections = on
log_statement = 'ddl'                       # every DDL
log_min_error_statement = error
```

**pgBadger** turns logs into an HTML report: slowest queries, most frequent queries, lock waits, temp files, checkpoints, errors, connections over time.

```bash
sudo dnf install -y pgbadger
pgbadger --prefix '%m [%p] %q%u@%d app=%a client=%h txid=%x ' \
         -j 4 -o /var/www/reports/pg-$(date +%F).html \
         /var/lib/pgsql/17/data/log/postgresql-*.log

# Incremental daily/weekly reports
pgbadger -I -O /var/www/reports/pgbadger /var/lib/pgsql/17/data/log/postgresql-*.log
```

> [!warning] ⚠️ Production Pitfalls
> - `log_min_duration_statement = 0` on a busy server generates gigabytes per hour and adds I/O latency. Use a threshold, or sample with `log_min_duration_sample` + `log_statement_sample_rate` (PG13+).
> - Logs contain **query parameters**, which means PII and sometimes secrets. Restrict access, and ship them to a secured log platform with retention rules.

> [!tip] 💡 Best Practice
> Ship logs to a central platform (journald/rsyslog → Loki/Elastic/Splunk). Use the `jsonlog` format (`log_destination = 'jsonlog'`, PG15+) for easy parsing.

### 10.5 Incident Runbooks

Each runbook follows: **Symptoms → Triage → Act → Prevent.**

#### Runbook — Database at 100% CPU

1. **Triage**
   ```sql
   -- How many are active, and what are they running?
   SELECT count(*) FILTER (WHERE state = 'active') AS active FROM pg_stat_activity;
   SELECT left(query, 100), count(*) FROM pg_stat_activity WHERE state = 'active' GROUP BY 1 ORDER BY 2 DESC LIMIT 10;
   -- What changed? Compare pg_stat_statements now vs baseline (or reset, wait 5 min, look)
   ```
   Check `top`/`pidstat -u 5` on the host: many `postgres` processes at high CPU → query load; `autovacuum` processes → 10.5 "runaway autovacuum".
2. **Common causes:** a new deploy with a missing index or a plan flip (stats/generic plan), N+1 traffic spikes, a missing `WHERE`, a JIT-heavy reporting query, or a connection storm.
3. **Act:** cancel the worst offenders (`pg_cancel_backend`). Disable or rollback the feature or deploy. Add the missing index `CONCURRENTLY`. `ANALYZE` the affected table. For plan flips, `SET plan_cache_mode = force_custom_plan` for the role as a stopgap.
4. **Prevent:** a review of `pg_stat_statements` after each deploy, `auto_explain`, query timeouts per role, load tests with production-size data.

#### Runbook — Connections exhausted (`FATAL: sorry, too many clients already` / `remaining connection slots are reserved`)

1. **Triage**
   ```sql
   SELECT application_name, state, count(*) FROM pg_stat_activity GROUP BY 1, 2 ORDER BY 3 DESC;
   ```
   You can still connect via `superuser_reserved_connections` (and `reserved_connections`, PG16+).
2. **Common causes:** connection leaks (undisposed `NpgsqlConnection`), pool size × pods > `max_connections`, idle-in-transaction pile-ups, slow queries holding connections longer, autoscaling adding pods.
3. **Act:** terminate idle sessions of the offending app:
   ```sql
   SELECT pg_terminate_backend(pid)
   FROM pg_stat_activity
   WHERE application_name = 'orders-api' AND state = 'idle' AND state_change < now() - interval '5 minutes';
   ```
   Kill idle-in-transaction sessions older than N minutes. Scale down misbehaving pods.
4. **Prevent:** PgBouncer, connection budgeting (7.5), `idle_in_transaction_session_timeout`, `idle_session_timeout` (PG14+) for non-pooled clients, `await using` everywhere in .NET, and an alert at 80% usage.

#### Runbook — Disk full

1. **Triage:** `df -h`, then find what grew:
   ```bash
   du -sh /var/lib/pgsql/17/data/{base,pg_wal,log} 2>/dev/null
   ```
   ```sql
   SELECT slot_name, active, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) FROM pg_replication_slots;
   SELECT failed_count, last_failed_wal, last_failed_time FROM pg_stat_archiver;
   ```
2. **Causes by location:** `pg_wal` → inactive slot, failing archiving, or a huge write burst with long checkpoints; `base` → table bloat, a runaway table, an index build, temp files; `log` → logging too much.
3. **Act** (never `rm` files in `pg_wal` or `base`): drop the inactive slot, fix archiving, delete old **log** files, move or expand the volume (LVM `lvextend -r`). If PostgreSQL has already stopped (PANIC: could not write), free space and start it. It recovers from WAL.
4. **Prevent:** `max_slot_wal_keep_size`, disk forecast alerts (`predict_linear`), separate volumes for `pg_wal` and logs, partition-based retention.

#### Runbook — Replication lag spiking

1. **Triage**
   ```sql
   -- primary
   SELECT application_name, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), sent_lsn))   AS send_lag,
          pg_size_pretty(pg_wal_lsn_diff(sent_lsn, flush_lsn))                               AS network_flush_lag,
          pg_size_pretty(pg_wal_lsn_diff(flush_lsn, replay_lsn))                             AS replay_lag
   FROM pg_stat_replication;
   -- standby: is replay paused or conflicting?
   SELECT pg_is_wal_replay_paused();
   SELECT * FROM pg_stat_database_conflicts WHERE datname = 'elearning';
   ```
2. **Interpretation:** `send_lag` high → primary-side or network bottleneck; `replay_lag` high → the standby can't apply fast enough (I/O, a long query holding back replay under `max_standby_streaming_delay`, or a huge transaction like a bulk delete or index build).
3. **Act:** find and stop the WAL-heavy job on the primary (`pg_stat_statements` by `wal_bytes`, PG13+), cancel the long standby query, and check standby disk I/O latency.
4. **Prevent:** throttle backfills, spread index builds out, give standbys equal hardware, alert on lag in bytes and seconds.

#### Runbook — Runaway autovacuum (high I/O from autovacuum workers)

1. **Triage**
   ```sql
   SELECT p.pid, p.relid::regclass, p.phase, p.heap_blks_scanned, p.heap_blks_total,
          a.query, now() - a.xact_start AS running
   FROM pg_stat_progress_vacuum p JOIN pg_stat_activity a USING (pid);
   ```
   Does the query say `(to prevent wraparound)`? Then **don't cancel it**: it will just restart, and you need it to finish.
2. **Act:** for a non-wraparound vacuum on a hot table during peak hours, you can lower its impact temporarily (`ALTER TABLE ... SET (autovacuum_vacuum_cost_delay = 10)`). It's usually better to let it finish and fix the cause of the huge backlog: thresholds too high, a horizon holder (5.9), a mass update or delete.
3. **Prevent:** smaller, more frequent vacuums (lower scale factors), a proactive `VACUUM (FREEZE)` at night on big append-only tables, and partitioning.

#### Killing queries safely

| Function | Effect | Use first? |
|---|---|---|
| `pg_cancel_backend(pid)` | Cancels the **current query** (like Ctrl+C). The session stays; its transaction is aborted | **Yes** |
| `pg_terminate_backend(pid)` | Ends the **whole session** (SIGTERM). Rolls back its transaction | If cancel doesn't work, or for idle-in-transaction sessions |
| `pg_terminate_backend(pid, 5000)` (PG14+) | Terminate and wait up to 5 s for it to exit | Scripts |
| `kill -9` on a backend | **Never.** The postmaster treats it as a crash and restarts **all** connections | Never |

```sql
-- Cancel all queries from one app running longer than 5 minutes
SELECT pid, pg_cancel_backend(pid)
FROM pg_stat_activity
WHERE application_name = 'reporting' AND state = 'active' AND now() - query_start > interval '5 minutes';
```

A cancelled `UPDATE` of 50M rows **still has to roll back**, but a rollback in PostgreSQL is instant (the dead row versions are cleaned by VACUUM later). That's unlike SQL Server, where rolling back a long transaction can take as long as the transaction did.

### 10.6 Upgrades

| | Minor (17.1 → 17.4) | Major (16 → 17) |
|---|---|---|
| Changes | Bug and security fixes only; same on-disk format | New features; catalog format changes |
| How | Install new packages, restart | `pg_upgrade`, dump/restore, or logical replication |
| Downtime | Restart (seconds) or zero with Patroni rolling restart | Minutes (`pg_upgrade --link`) to seconds (logical) |
| Frequency | Every quarter (release cadence) | Yearly or every other year, before EOL (5 years) |

**Minor upgrade with Patroni (zero downtime):**

```bash
# On each replica first
sudo dnf update -y 'postgresql17*'
patronictl -c /etc/patroni/patroni.yml restart elearning-cluster node2
patronictl -c /etc/patroni/patroni.yml restart elearning-cluster node3
# Then move the leader off the old primary and restart it
patronictl -c /etc/patroni/patroni.yml switchover --leader node1 --candidate node2
sudo dnf update -y 'postgresql17*' && patronictl -c /etc/patroni/patroni.yml restart elearning-cluster node1
```

**Major upgrade with `pg_upgrade --link` (RHEL, 16 → 17):**

```bash
# 0. Prerequisites: same extensions available for 17 (postgis, pgaudit, pg_partman...), backup taken, test on a restored copy!
sudo dnf install -y postgresql17-server postgresql17-contrib <extensions_17>
sudo /usr/pgsql-17/bin/postgresql-17-setup initdb        # same encoding/locale/checksums as the old cluster

# 1. Dry run (old server may be running for --check)
sudo -iu postgres /usr/pgsql-17/bin/pg_upgrade \
  -b /usr/pgsql-16/bin -B /usr/pgsql-17/bin \
  -d /var/lib/pgsql/16/data -D /var/lib/pgsql/17/data \
  --link --check

# 2. Real run (both clusters stopped)
sudo systemctl stop postgresql-16
sudo -iu postgres /usr/pgsql-17/bin/pg_upgrade \
  -b /usr/pgsql-16/bin -B /usr/pgsql-17/bin \
  -d /var/lib/pgsql/16/data -D /var/lib/pgsql/17/data \
  --link --jobs 4

# 3. Copy over config changes (postgresql.conf, pg_hba.conf) to the 17 data dir; start
sudo systemctl enable --now postgresql-17

# 4. Statistics are NOT carried over before PG18 → run immediately
sudo -iu postgres /usr/pgsql-17/bin/vacuumdb --all --analyze-in-stages --jobs 4

# 5. Update extensions in every DB
sudo -iu postgres psql -d elearning -c "ALTER EXTENSION pg_stat_statements UPDATE;"   # etc. (\dx shows versions)
# 6. Rebuild standbys (rsync method from the docs, or fresh pg_basebackup) and take a new full backup.
```

`--link` uses hard links instead of copying, so it takes minutes regardless of size, but **after starting the new cluster you can't go back** to the old one. Keep a backup, or use `--clone` (reflink-capable filesystems like XFS with reflink=1) or `--copy`.

**Near-zero-downtime major upgrade with logical replication:**

1. Build a new PG17 cluster; restore schema only (`pg_dump --schema-only | psql`).
2. `CREATE PUBLICATION ... FOR ALL TABLES` on the old cluster; `CREATE SUBSCRIPTION` on the new one. Wait for the initial copy plus catch-up. (PG17: `pg_createsubscriber` can convert a physical standby instead of copying.)
3. Validate: row counts, checksums of critical tables, application smoke tests against a read-only path.
4. Cut-over: stop writes (PgBouncer `PAUSE`), wait for lag = 0, **sync sequences** (`setval` to max + margin), point PgBouncer/HAProxy at the new cluster, `RESUME`.
5. Keep the old cluster around (optionally with reverse replication) for fallback.

> [!warning] ⚠️ Production Pitfalls
> - **OS upgrades (RHEL 8 → 9) change glibc collations**, which corrupts text indexes silently (0.8). Use logical replication to move between OS versions, or `REINDEX` every text index afterwards, and check `pg_collation_actual_version()`.
> - Major versions change planner behaviour. Run your top `pg_stat_statements` queries through `EXPLAIN` on the new version before cut-over.

> [!tip] 💡 Best Practice
> Stay within **one or two majors** of the latest release, apply minor releases quarterly, and rehearse major upgrades on a restored production copy, timing every step.

### 10.7 Level 10 Exercises

1. Write a single query for an on-call "health snapshot": connections used %, longest transaction age, max replication lag (bytes), oldest XID age, number of waiting sessions.
2. Users report intermittent 30-second timeouts. `pg_stat_activity` shows many sessions with `wait_event = 'ClientRead'` and `state = 'idle in transaction'`. Diagnose.
3. Write the alert expression for "less than 4 hours until the data volume is full".
4. When is `pg_terminate_backend` the right tool rather than `pg_cancel_backend`?

<details><summary>Solutions</summary>

```sql
-- 1
SELECT
  (SELECT round(100.0 * count(*) / current_setting('max_connections')::int, 1) FROM pg_stat_activity) AS conn_pct,
  (SELECT max(now() - xact_start) FROM pg_stat_activity WHERE backend_type = 'client backend') AS longest_xact,
  (SELECT pg_size_pretty(max(pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn))) FROM pg_stat_replication) AS max_repl_lag,
  (SELECT max(age(datfrozenxid)) FROM pg_database) AS oldest_xid_age,
  (SELECT count(*) FROM pg_stat_activity WHERE wait_event_type = 'Lock') AS lock_waiters;
```

2. The application opened transactions and then went off to do something else (HTTP calls, slow processing, or a forgotten commit in an error path) while holding row locks. Other requests block on those locks until their 30s timeout. Find the blockers with query 3 and look at their `application_name` and last query. Short-term: kill the idle-in-transaction sessions, and set `idle_in_transaction_session_timeout`. Fix: don't do I/O inside DB transactions, and make sure every code path commits or disposes.

```yaml
# 3
expr: predict_linear(node_filesystem_avail_bytes{mountpoint="/var/lib/pgsql"}[1h], 4 * 3600) < 0
```

4. When cancelling isn't enough: the session is **idle in transaction** (there's no query to cancel, but it holds locks and the xmin horizon), a cancel was ignored (some code paths only check for interrupts periodically), or you need to free the connection slot itself. Never `kill -9`.

</details>

---

## Level 11 - Ecosystem and Extensions

### 11.1 Extension Basics

```sql
SELECT name, default_version, installed_version, comment
FROM pg_available_extensions ORDER BY name;          -- what the server CAN install

\dx                                                   -- what's installed in this database

CREATE EXTENSION IF NOT EXISTS pg_trgm SCHEMA public;
ALTER EXTENSION pg_trgm UPDATE;                       -- after upgrading the package
DROP EXTENSION pg_trgm;                               -- CASCADE drops dependent objects (indexes!)
```

| Need | Extension | Needs `shared_preload_libraries`? |
|---|---|---|
| Query stats | `pg_stat_statements` | Yes |
| Plan logging | `auto_explain` | Yes (or `session_preload_libraries`) |
| Scheduling | `pg_cron` | Yes |
| Auditing | `pgaudit` | Yes |
| Time-series | `timescaledb` | Yes |
| Fuzzy text | `pg_trgm` | No |
| Geo | `postgis` | No |
| Vectors | `vector` (pgvector) | No |
| Partition management | `pg_partman` | Only for its background worker |
| Online repack | `pg_repack` | No (plus a client binary) |
| Remote tables | `postgres_fdw` | No |

Extensions are **per database**. Packages on RHEL come from PGDG, usually named `<ext>_<major>` (e.g. `pgvector_17`, `pg_cron_17`, `postgis35_17`).

> [!tip] 💡 Best Practice
> Inventory extensions per database (`\dx`) and include them in upgrade planning. A missing extension package for the new major version blocks `pg_upgrade`.

### 11.2 PostGIS

Geospatial types, functions and indexes: the de facto standard GIS database.

```sql
CREATE EXTENSION IF NOT EXISTS postgis;

CREATE TABLE app.training_centers (
    id       bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name     text NOT NULL,
    location geography(Point, 4326) NOT NULL          -- lon/lat on the WGS84 globe; distances in metres
);
CREATE INDEX training_centers_geo_gist ON app.training_centers USING gist (location);

INSERT INTO app.training_centers (name, location) VALUES
 ('Cairo Downtown', ST_SetSRID(ST_MakePoint(31.2357, 30.0444), 4326)::geography),
 ('Smart Village',  ST_SetSRID(ST_MakePoint(31.0170, 30.0710), 4326)::geography),
 ('Alexandria',     ST_SetSRID(ST_MakePoint(29.9187, 31.2001), 4326)::geography);

-- Centers within 30 km of a user (uses the GiST index)
SELECT name, round(ST_Distance(location, me)::numeric / 1000, 1) AS km
FROM app.training_centers, ST_SetSRID(ST_MakePoint(31.20, 30.05), 4326)::geography AS me
WHERE ST_DWithin(location, me, 30000)
ORDER BY km;

-- K-nearest neighbours with the <-> operator (index-assisted ordering)
SELECT name FROM app.training_centers
ORDER BY location <-> ST_SetSRID(ST_MakePoint(31.20, 30.05), 4326)::geography
LIMIT 2;
```

> [!tip] 💡 Best Practice
> Use `geography` for global lat/lon distances in metres, and `geometry` with a projected SRID for heavy local analysis (faster). Always filter with `ST_DWithin`, which is index-assisted, never with `ST_Distance(...) < x`, which isn't.

### 11.3 TimescaleDB

Time-series on PostgreSQL: automatic time partitioning ("hypertables"), native compression, continuous aggregates and retention policies.

```sql
-- shared_preload_libraries = 'timescaledb' (restart), then:
CREATE EXTENSION IF NOT EXISTS timescaledb;

CREATE TABLE app.lesson_progress_events (
    time      timestamptz NOT NULL,
    user_id   bigint      NOT NULL,
    course_id bigint      NOT NULL,
    seconds_watched int   NOT NULL
);
SELECT create_hypertable('app.lesson_progress_events', 'time', chunk_time_interval => interval '1 day');
-- (newer API: SELECT create_hypertable('app.lesson_progress_events', by_range('time', interval '1 day'));)

-- time_bucket: GROUP BY time intervals
SELECT time_bucket('1 hour', time) AS hour, course_id, sum(seconds_watched) / 3600.0 AS hours_watched
FROM app.lesson_progress_events
WHERE time > now() - interval '1 day'
GROUP BY 1, 2 ORDER BY 1;

-- Continuous aggregate: incrementally maintained materialized view
CREATE MATERIALIZED VIEW app.course_watch_daily
WITH (timescaledb.continuous) AS
SELECT time_bucket('1 day', time) AS day, course_id, sum(seconds_watched) AS seconds
FROM app.lesson_progress_events GROUP BY 1, 2;

SELECT add_continuous_aggregate_policy('app.course_watch_daily',
       start_offset => interval '3 days', end_offset => interval '1 hour', schedule_interval => interval '1 hour');

-- Compression (columnar, often 90%+ smaller) and retention
ALTER TABLE app.lesson_progress_events SET (timescaledb.compress, timescaledb.compress_segmentby = 'course_id');
SELECT add_compression_policy('app.lesson_progress_events', interval '7 days');
SELECT add_retention_policy('app.lesson_progress_events', interval '1 year');
```

> [!warning] ⚠️ Production Pitfalls
> TimescaleDB has an Apache-2 core and **TSL-licensed** features (compression, continuous aggregates, policies). Some managed PostgreSQL services ship only the Apache edition or none at all. Check availability before designing around it.

> [!tip] 💡 Best Practice
> If your "time-series" is modest (millions of rows per day) and you only need retention, plain partitioning + BRIN + pg_partman is enough. Use TimescaleDB when you need compression and continuous aggregates at scale.

### 11.4 pgvector

Store embeddings and run similarity search right next to your relational data: semantic course search, recommendations, RAG.

```sql
CREATE EXTENSION IF NOT EXISTS vector;

ALTER TABLE app.courses ADD COLUMN embedding vector(1536);   -- dimension must match your embedding model

-- Approximate nearest-neighbour index (HNSW: better recall/speed trade-off than IVFFlat, no training step)
CREATE INDEX courses_embedding_hnsw ON app.courses
USING hnsw (embedding vector_cosine_ops) WITH (m = 16, ef_construction = 64);

-- Query: the 10 most similar published courses to a query embedding ($1 from the app)
SET hnsw.ef_search = 100;                                   -- recall vs speed (default 40)
SELECT id, title, 1 - (embedding <=> $1) AS cosine_similarity
FROM app.courses
WHERE published_at IS NOT NULL
ORDER BY embedding <=> $1
LIMIT 10;
```

| Operator | Distance | Operator class |
|---|---|---|
| `<->` | Euclidean (L2) | `vector_l2_ops` |
| `<=>` | Cosine distance | `vector_cosine_ops` |
| `<#>` | Negative inner product | `vector_ip_ops` |

> [!warning] ⚠️ Production Pitfalls
> - **Filtered search**: with `WHERE` filters, the HNSW index returns the top-k *before* filtering, so you may get fewer than `LIMIT` rows. pgvector 0.8+ has **iterative index scans** (`SET hnsw.iterative_scan = relaxed_order`). Partial indexes per filter value also help.
> - HNSW builds are memory- and CPU-heavy. Set `maintenance_work_mem` high (several GB) and build with parallel workers. Vectors of 1536 floats are ~6 KB each, so the table gets TOASTed. `halfvec` halves the storage.

> [!tip] 💡 Best Practice
> Keep embeddings in PostgreSQL until you hit tens of millions of vectors with strict latency needs. Transactional consistency and SQL filters/joins next to the vectors are a big win over a separate vector database.

### 11.5 pg_cron

Cron inside the database. It replaces SQL Agent jobs for in-DB maintenance.

```ini
# postgresql.conf
shared_preload_libraries = 'pg_stat_statements,pg_cron'
cron.database_name = 'postgres'          # jobs metadata lives here
cron.timezone = 'UTC'
```

```sql
-- in database "postgres"
CREATE EXTENSION pg_cron;

-- Run in another database
SELECT cron.schedule_in_database('refresh-course-stats', '*/10 * * * *',
       $$REFRESH MATERIALIZED VIEW CONCURRENTLY app.mv_course_stats$$, 'elearning');

SELECT cron.schedule_in_database('purge-failed-orders', '30 2 * * *',
       $$CALL app.purge_failed_orders()$$, 'elearning');

SELECT cron.schedule('cleanup-cron-history', '0 3 * * *',
       $$DELETE FROM cron.job_run_details WHERE end_time < now() - interval '14 days'$$);

-- Monitor
SELECT jobid, jobname, schedule, active FROM cron.job;
SELECT jobid, status, return_message, start_time, end_time
FROM cron.job_run_details ORDER BY start_time DESC LIMIT 20;

SELECT cron.unschedule('purge-failed-orders');
```

> [!warning] ⚠️ Production Pitfalls
> - Jobs run on the **primary**. After a Patroni failover, pg_cron runs on the new primary automatically (the jobs table is replicated), and it doesn't run on replicas. Good, but verify.
> - Overlapping runs: if a job runs longer than its interval, pg_cron doesn't start a second copy of the same job concurrently. A backlog still means your job is too slow.
> - `cron.job_run_details` grows forever unless you clean it up (as above).

> [!tip] 💡 Best Practice
> Use pg_cron for **database-internal** maintenance (refreshes, partition maintenance, purges). Keep application workflows in the application's scheduler, with retries, observability and deploy-time versioning.

### 11.6 pg_trgm

Trigram matching gives you fast `LIKE '%term%'` / `ILIKE`, fuzzy search and typo tolerance.

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm SCHEMA public;

CREATE INDEX courses_title_trgm ON app.courses USING gin (title gin_trgm_ops);

EXPLAIN SELECT id, title FROM app.courses WHERE title ILIKE '%kubernet%';   -- Bitmap Index Scan on courses_title_trgm

-- Fuzzy matching (typos)
SELECT title, similarity(title, 'Postgress Coures') AS sim
FROM app.courses
WHERE title % 'Postgress Coures'                -- similarity above pg_trgm.similarity_threshold (0.3)
ORDER BY sim DESC LIMIT 5;

SELECT word_similarity('kubernetes', 'Course 4 - Kubernetes');   -- best match of a word inside a longer text
```

> [!tip] 💡 Best Practice
> GIN trigram indexes are best for `LIKE`/`ILIKE`/`%`. GiST trigram indexes support ordering by distance (`ORDER BY title <-> 'query'`). Combine trigram (typos, partial words) with full-text search (stemming, ranking) for good search UX.

### 11.7 UUIDs, hstore and postgres_fdw

**UUIDs:**

```sql
SELECT gen_random_uuid();                         -- v4, built in since PG13 (no extension needed)
-- uuid-ossp: legacy extension (uuid_generate_v1/v4); only needed for v1/v3/v5
CREATE EXTENSION IF NOT EXISTS "uuid-ossp" SCHEMA public;
SELECT uuid_generate_v5(uuid_ns_url(), 'https://example.com/course/1');   -- deterministic name-based UUID
-- PG18+: SELECT uuidv7();   -- time-ordered, index-friendly
```

**hstore** is a flat key/value text map that predates `jsonb`. For new designs, use `jsonb`. You'll still meet hstore in legacy schemas:

```sql
CREATE EXTENSION IF NOT EXISTS hstore SCHEMA public;
SELECT 'theme=>dark, lang=>ar'::hstore -> 'lang';
```

**postgres_fdw** queries tables in another PostgreSQL database or server as if they were local. It's the closest thing to SQL Server **linked servers** / cross-database queries.

```sql
CREATE EXTENSION IF NOT EXISTS postgres_fdw SCHEMA public;

CREATE SERVER analytics_srv FOREIGN DATA WRAPPER postgres_fdw
    OPTIONS (host '10.0.3.20', port '5432', dbname 'analytics', fetch_size '10000');

CREATE USER MAPPING FOR app_ro SERVER analytics_srv
    OPTIONS (user 'fdw_reader', password 'change-me');

CREATE SCHEMA IF NOT EXISTS analytics_remote;
IMPORT FOREIGN SCHEMA public LIMIT TO (daily_kpis) FROM SERVER analytics_srv INTO analytics_remote;

-- Joins between local and remote tables; WHERE clauses and (often) aggregates are pushed down
SELECT c.title, k.views
FROM app.courses c JOIN analytics_remote.daily_kpis k ON k.course_id = c.id
WHERE k.day = current_date - 1;
```

> [!warning] ⚠️ Production Pitfalls
> FDW joins can pull **entire remote tables** across the network when push-down isn't possible. Check `EXPLAIN VERBOSE` for the `Remote SQL`. Set `use_remote_estimate 'true'` on the server for better plans.

### 11.8 PostgreSQL from .NET

**Npgsql basics:**

```csharp
// dotnet add package Npgsql
await using var dataSource = NpgsqlDataSource.Create(connString);       // singleton in DI

await using var cmd = dataSource.CreateCommand(
    "SELECT id, title, price FROM app.courses WHERE tags && @tags AND price <= @max ORDER BY price LIMIT 20");
cmd.Parameters.AddWithValue("tags", new[] { "sql", "linux" });           // string[] → text[]
cmd.Parameters.AddWithValue("max", 50m);                               // decimal → numeric
await using var reader = await cmd.ExecuteReaderAsync();
while (await reader.ReadAsync())
    Console.WriteLine($"{reader.GetInt64(0)} {reader.GetString(1)} {reader.GetDecimal(2)}");
```

Type mapping you'll use daily:

| PostgreSQL | .NET | Notes |
|---|---|---|
| `bigint` / `int` / `smallint` | `long` / `int` / `short` | |
| `numeric` | `decimal` | Values beyond `decimal` range throw: keep precision sane |
| `text` / `varchar` / `citext` | `string` | |
| `boolean` | `bool` | |
| `uuid` | `Guid` | |
| `timestamptz` | `DateTime` (**Kind = Utc**) or `DateTimeOffset` (offset 0) | Npgsql 6+ **rejects** non-UTC `DateTime` for timestamptz |
| `timestamp` | `DateTime` (Kind = Unspecified/Local) | |
| `date` / `time` | `DateOnly` / `TimeOnly` | |
| `interval` | `TimeSpan` | |
| `jsonb` | `string`, `JsonDocument`, or POCO (System.Text.Json) | |
| `text[]`, `int[]` | `string[]`, `int[]`, `List<T>` | |
| enum type | C# enum via `MapEnum` | |
| `bytea` | `byte[]` | |
| `inet` | `IPAddress` | |

**EF Core provider specifics** (`Npgsql.EntityFrameworkCore.PostgreSQL`):

```csharp
// Program.cs
var dsBuilder = new NpgsqlDataSourceBuilder(builder.Configuration.GetConnectionString("Elearning"));
var dataSource = dsBuilder.Build();

builder.Services.AddDbContext<AppDbContext>(o => o
    .UseNpgsql(dataSource, npgsql =>
    {
        npgsql.MapEnum<OrderStatus>("order_status", "app");     // EF 9+ style (earlier: also map on the data source)
        npgsql.EnableRetryOnFailure(maxRetryCount: 3);          // retries transient errors incl. 40001/40P01
        npgsql.MigrationsHistoryTable("__ef_migrations", "app");
    })
    .UseSnakeCaseNamingConvention());                           // package EFCore.NamingConventions: OrderItems → order_items

public enum OrderStatus { Pending, Paid, Failed, Refunded, Cancelled }   // maps to 'pending', 'paid', ...

public class Order
{
    public long Id { get; set; }                                // bigint identity (UseIdentityAlwaysColumn())
    public long UserId { get; set; }
    public OrderStatus Status { get; set; }
    public decimal TotalAmount { get; set; }
    public DateTime CreatedAt { get; set; }                     // must be DateTime.UtcNow / Kind=Utc
    [Timestamp] public uint Version { get; set; }               // maps to the xmin system column → optimistic concurrency
}

public class User
{
    public long Id { get; set; }
    public string Email { get; set; } = "";
    public UserProfile Profile { get; set; } = new();           // jsonb via owned type
    public string[] Interests { get; set; } = [];               // text[]
}
public class UserProfile { public string? Country { get; set; } public bool MarketingOptIn { get; set; } }

protected override void OnModelCreating(ModelBuilder b)
{
    b.HasDefaultSchema("app");
    b.Entity<Order>().Property(o => o.Id).UseIdentityAlwaysColumn();
    b.Entity<User>().OwnsOne(u => u.Profile, p => p.ToJson());       // EF 8+: stored as jsonb, queryable
    b.Entity<User>().HasIndex(u => u.Interests).HasMethod("gin");
}
```

Queries that translate well with Npgsql:

```csharp
// Array containment → tags @> / = ANY
var sqlCourses = await db.Courses.Where(c => c.Tags.Contains("sql")).ToListAsync();

// ids.Contains(x) → x = ANY(@ids)   (one parameter, one plan shape)
var some = await db.Courses.Where(c => ids.Contains(c.Id)).ToListAsync();

// JSON property → profile->>'Country'
var egyptians = await db.Users.Where(u => u.Profile.Country == "EG").CountAsync();

// ILIKE
var found = await db.Courses.Where(c => EF.Functions.ILike(c.Title, "%postgres%")).ToListAsync();

// Set-based updates without loading entities (EF 7+) → single UPDATE statement
await db.Orders.Where(o => o.Status == OrderStatus.Pending && o.CreatedAt < cutoff)
               .ExecuteUpdateAsync(s => s.SetProperty(o => o.Status, OrderStatus.Cancelled));
```

**Dapper** for hand-tuned queries:

```csharp
await using var conn = await dataSource.OpenConnectionAsync();
var top = await conn.QueryAsync<(long CourseId, string Title, decimal Revenue)>(
    "SELECT course_id, title, revenue FROM app.course_revenue(@from) LIMIT 10",
    new { from = DateTime.UtcNow.AddDays(-30) });
```

**Bulk insert with binary COPY**, often 10–50× faster than batched `INSERT`s:

```csharp
await using var conn = await dataSource.OpenConnectionAsync();
await using (var writer = await conn.BeginBinaryImportAsync(
    "COPY app.events (occurred_at, user_id, type, data) FROM STDIN (FORMAT BINARY)"))
{
    foreach (var e in events)
    {
        await writer.StartRowAsync();
        await writer.WriteAsync(e.OccurredAt, NpgsqlDbType.TimestampTz);   // DateTime Kind=Utc
        await writer.WriteAsync(e.UserId,     NpgsqlDbType.Bigint);
        await writer.WriteAsync(e.Type,       NpgsqlDbType.Text);
        await writer.WriteAsync(e.DataJson,   NpgsqlDbType.Jsonb);
    }
    await writer.CompleteAsync();      // without this, everything is rolled back
}
```

> [!warning] ⚠️ Production Pitfalls
> - `DateTime.Now` (Local) sent to a `timestamptz` column throws in Npgsql 6+. Use `DateTime.UtcNow` everywhere. `AppContext.SetSwitch("Npgsql.EnableLegacyTimestampBehavior", true)` exists only for migrating old code.
> - EF Core's default naming gives `"OrderItems"` (quoted PascalCase), which forces quotes in every hand-written query. Decide on snake_case **before** the first migration.
> - `EnableRetryOnFailure` + user-initiated transactions requires wrapping the transaction in `db.Database.CreateExecutionStrategy().ExecuteAsync(...)`.

> [!tip] 💡 Best Practice
> Use EF Core for the domain model and CRUD, and Dapper or raw Npgsql for reporting and hot paths. Use `COPY` for bulk loads. Keep a single `NpgsqlDataSource` per database, set `Application Name`, and log slow EF queries (`LogTo` with a duration filter, or rely on `pg_stat_statements`).

### 11.9 Level 11 Exercises

1. Add typo-tolerant course search that combines trigram similarity on the title with full-text rank on title + description.
2. Write the EF Core LINQ for "courses with tag `ai` that the user isn't enrolled in, cheapest first" and predict the SQL.
3. Design a "similar courses" feature with pgvector that only returns published courses at the same `level`. Which index strategy handles the filter well?
4. Schedule a nightly job that detaches `app.events` partitions older than 12 months. Which tools would you combine?

<details><summary>Solutions</summary>

```sql
-- 1
SELECT id, title,
       greatest(similarity(title, $1), 0) * 0.4 + ts_rank_cd(search, websearch_to_tsquery('english', $1)) * 0.6 AS score
FROM app.courses
WHERE title % $1 OR search @@ websearch_to_tsquery('english', $1)
ORDER BY score DESC
LIMIT 20;
-- Indexes: GIN (title gin_trgm_ops) and GIN (search); the OR becomes a BitmapOr of both.
```

```csharp
// 2
var courses = await db.Courses
    .Where(c => c.Tags.Contains("ai") && !db.Enrollments.Any(e => e.UserId == userId && e.CourseId == c.Id))
    .OrderBy(c => c.Price)
    .Select(c => new { c.Id, c.Title, c.Price })
    .ToListAsync();
// ≈ SELECT c.id, c.title, c.price FROM app.courses AS c
//   WHERE 'ai' = ANY (c.tags) AND NOT EXISTS (SELECT 1 FROM app.enrollments AS e WHERE e.user_id = @userId AND e.course_id = c.id)
//   ORDER BY c.price
```

3. Use partial HNSW indexes per level (`CREATE INDEX ... USING hnsw (embedding vector_cosine_ops) WHERE level = 3 AND published_at IS NOT NULL`, one per level, 5 in total), so the filter matches the index exactly. Alternatively use one index with pgvector 0.8 iterative scans (`hnsw.iterative_scan`) and a larger `ef_search`. With few distinct filter values, partial indexes give the best recall and speed.

4. **pg_partman** with `retention = '12 months'` and `retention_keep_table = true` (detach only), with `run_maintenance_proc()` scheduled by **pg_cron**. Then an external job (systemd timer) dumps the detached tables to object storage with `pg_dump -t` and drops them, alerting on failure.

</details>

---

## Appendices

### Appendix A - Master Cheat Sheet

**psql**

```text
\l  \c db  \dn  \dt s.*  \d+ t  \di+  \dv  \dm  \df+  \dx  \du  \dp t  \sf fn  \ef fn
\x auto  \timing on  \e  \i file.sql  \o out.txt  \watch 2  \gexec  \gset  \conninfo  \password  \errverbose
\copy t FROM 'f.csv' CSV HEADER        \copy (SELECT ...) TO 'out.csv' CSV HEADER
psql -X -v ON_ERROR_STOP=1 --single-transaction -f migration.sql
```

**SQL essentials**

```sql
-- Upsert
INSERT INTO t (k, v) VALUES ($1, $2) ON CONFLICT (k) DO UPDATE SET v = EXCLUDED.v RETURNING *;
-- Update/delete with join
UPDATE t SET x = s.x FROM s WHERE s.id = t.id;          DELETE FROM t USING s WHERE s.id = t.id;
-- Keyset pagination
SELECT * FROM t WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT 20;
-- Top-N per group
SELECT DISTINCT ON (g) * FROM t ORDER BY g, created_at DESC;
SELECT * FROM groups g CROSS JOIN LATERAL (SELECT * FROM t WHERE t.g = g.id ORDER BY created_at DESC LIMIT 3) x;
-- Conditional aggregates
SELECT count(*) FILTER (WHERE status = 'paid'), sum(amount) FILTER (WHERE status = 'paid') FROM orders;
-- Windows
SELECT *, row_number() OVER (PARTITION BY g ORDER BY ts DESC), sum(x) OVER (ORDER BY ts ROWS UNBOUNDED PRECEDING) FROM t;
-- Recursive
WITH RECURSIVE r AS (SELECT * FROM n WHERE parent_id IS NULL UNION ALL SELECT n.* FROM n JOIN r ON n.parent_id = r.id) SELECT * FROM r;
-- JSONB
SELECT doc->>'k', doc #>> '{a,b}' FROM t WHERE doc @> '{"k":"v"}';   UPDATE t SET doc = jsonb_set(doc, '{a}', '1');
-- Arrays
SELECT * FROM t WHERE tags && ARRAY['a','b'];   SELECT unnest(tags) FROM t;   WHERE id = ANY($1::bigint[])
-- Date ranges (sargable)
WHERE created_at >= date '2026-01-01' AND created_at < date '2026-02-01'
-- Safe DDL
SET lock_timeout = '3s'; CREATE INDEX CONCURRENTLY ...; ALTER TABLE ... ADD CONSTRAINT ... NOT VALID; ... VALIDATE CONSTRAINT ...;
-- Plans
EXPLAIN (ANALYZE, BUFFERS) SELECT ...;   BEGIN; EXPLAIN ANALYZE UPDATE ...; ROLLBACK;
```

**PL/pgSQL skeletons**

```sql
CREATE OR REPLACE FUNCTION s.fn(p_id bigint, p_opt text DEFAULT NULL)
RETURNS TABLE (id bigint, name text)
LANGUAGE plpgsql STABLE
AS $$
DECLARE
    v_count int;
BEGIN
    IF p_id IS NULL THEN
        RAISE EXCEPTION 'p_id required' USING ERRCODE = 'EL100';
    END IF;
    RETURN QUERY SELECT t.id, t.name FROM s.t t WHERE t.owner_id = p_id;
    GET DIAGNOSTICS v_count = ROW_COUNT;
    RAISE NOTICE 'returned % rows', v_count;
EXCEPTION
    WHEN unique_violation THEN RAISE NOTICE 'dup';
END $$;

CREATE OR REPLACE PROCEDURE s.batch_job(p_batch int DEFAULT 5000)
LANGUAGE plpgsql AS $$
DECLARE n int;
BEGIN
    LOOP
        DELETE FROM s.t WHERE ctid IN (SELECT ctid FROM s.t WHERE expired LIMIT p_batch);
        GET DIAGNOSTICS n = ROW_COUNT;
        COMMIT;
        EXIT WHEN n < p_batch;
    END LOOP;
END $$;

CREATE OR REPLACE FUNCTION s.tg_fn() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    NEW.updated_at := now();      -- BEFORE ROW: modify NEW and RETURN NEW
    RETURN NEW;
END $$;
CREATE TRIGGER trg_t_updated BEFORE UPDATE ON s.t FOR EACH ROW EXECUTE FUNCTION s.tg_fn();

-- Dynamic SQL
EXECUTE format('SELECT count(*) FROM %I.%I WHERE %I = $1', p_schema, p_table, p_col) INTO v_count USING p_val;
```

### Appendix B - SQL Server to PostgreSQL Migration Cheat Sheet

| SQL Server (T-SQL) | PostgreSQL |
|---|---|
| `INT IDENTITY(1,1)` | `int GENERATED ALWAYS AS IDENTITY` (prefer `bigint`) |
| `NEWID()` / `NEWSEQUENTIALID()` | `gen_random_uuid()` / `uuidv7()` (PG18) or app-generated v7 |
| `UNIQUEIDENTIFIER` | `uuid` |
| `NVARCHAR(n)` / `NVARCHAR(MAX)` | `varchar(n)` / `text` (UTF-8 database) |
| `DATETIME2` / `DATETIMEOFFSET` | `timestamp` / `timestamptz` |
| `BIT` | `boolean` |
| `MONEY` / `DECIMAL(p,s)` | `numeric(p,s)` |
| `VARBINARY(MAX)` | `bytea` |
| `TOP (n)` | `LIMIT n` / `FETCH FIRST n ROWS ONLY` |
| `OFFSET x ROWS FETCH NEXT n ROWS ONLY` | Same, or `LIMIT n OFFSET x` |
| `ISNULL(a, b)` | `COALESCE(a, b)` |
| `GETDATE()` / `SYSUTCDATETIME()` | `now()` (transaction start) / `clock_timestamp()` (actual time) |
| `DATEADD(day, 1, d)` | `d + interval '1 day'` |
| `DATEDIFF(day, a, b)` | `b::date - a::date` or `extract(epoch FROM b - a)` |
| `CONVERT(varchar, d, 23)` | `to_char(d, 'YYYY-MM-DD')` |
| `LEN(s)` | `length(s)` (`LEN` ignores trailing spaces; `length` doesn't) |
| `CHARINDEX(x, s)` | `position(x IN s)` / `strpos(s, x)` |
| `a + b` (strings) | `a || b` / `concat(a, b)` |
| `STRING_AGG(x, ',') WITHIN GROUP (ORDER BY y)` | `string_agg(x, ',' ORDER BY y)` |
| `STRING_SPLIT(s, ',')` | `unnest(string_to_array(s, ','))` / `regexp_split_to_table` |
| `IIF(c, a, b)` | `CASE WHEN c THEN a ELSE b END` |
| `CROSS APPLY` / `OUTER APPLY` | `CROSS JOIN LATERAL` / `LEFT JOIN LATERAL ... ON true` |
| `MERGE` (with `HOLDLOCK` for upserts) | `INSERT ... ON CONFLICT` (upserts), `MERGE` (PG15+) for sync |
| `OUTPUT INSERTED.*` | `RETURNING *` |
| `SCOPE_IDENTITY()` | `RETURNING id` |
| `@@ROWCOUNT` | `GET DIAGNOSTICS v = ROW_COUNT` (PL/pgSQL) / command tag |
| `#temp` / `@table` | `CREATE TEMP TABLE` / CTE / arrays |
| `WITH (NOLOCK)` | Not needed: MVCC readers don't block |
| `SET TRANSACTION ISOLATION LEVEL SNAPSHOT` | `REPEATABLE READ` |
| `READ_COMMITTED_SNAPSHOT ON` | Default behaviour |
| `BEGIN TRY ... END CATCH` | `BEGIN ... EXCEPTION WHEN ... END` |
| `THROW 50001, 'msg', 1` | `RAISE EXCEPTION 'msg' USING ERRCODE = 'P0001'` |
| `EXEC sp_executesql @sql, ...` | `EXECUTE format(...) USING ...` |
| Stored proc returning result set | `RETURNS TABLE` function: `SELECT * FROM fn()` |
| Table-valued function | `RETURNS TABLE` / `RETURNS SETOF` |
| `sys.dm_exec_requests` / `sp_who2` | `pg_stat_activity` |
| `sys.dm_exec_query_stats` / Query Store | `pg_stat_statements` |
| `sys.dm_db_index_usage_stats` | `pg_stat_user_indexes` |
| SQL Agent | `pg_cron` / systemd timers |
| Linked server | `postgres_fdw` (and other FDWs) |
| `db.schema.table` cross-DB | Not supported: schemas or `postgres_fdw` |
| Clustered index | None (heap + secondary indexes; `CLUSTER` is one-off) |
| Filtered index | Partial index (`WHERE ...`) |
| Indexed view | Materialized view (manual refresh) |
| Always On AG | Streaming replication + Patroni |
| Log shipping | WAL archiving + standby `restore_command` |
| `BACKUP DATABASE` / `RESTORE ... STOPAT` | pgBackRest / `pg_basebackup` + PITR `recovery_target_time` |
| `DBCC CHECKDB` | `pg_amcheck`, data checksums |
| `UPDATE STATISTICS` | `ANALYZE` |
| Index rebuild/reorganize | `REINDEX CONCURRENTLY` / `pg_repack` |
| Case-insensitive collation (default) | `citext`, `ILIKE`, ICU nondeterministic collation |
| `sa` | `postgres` superuser (don't use it for apps) |
| Windows auth | `gss` (Kerberos/AD), `ldap`, `cert` |
| SSMS | psql, pgAdmin, DBeaver, DataGrip |

Migration tooling: **pgloader** (schema + data from SQL Server), **AWS SCT/DMS**, **Azure Database Migration Service**, or Babelfish for Aurora PostgreSQL (T-SQL wire compatibility) as a bridge.

### Appendix C - Production Readiness Checklist

**Configuration**
- [ ] Current minor version; major version not near EOL
- [ ] `shared_buffers`, `effective_cache_size`, `work_mem`, `maintenance_work_mem` sized for the host
- [ ] `random_page_cost` / `effective_io_concurrency` tuned for SSD
- [ ] `max_wal_size` sized for mostly timed checkpoints; `wal_compression` on
- [ ] Data checksums enabled
- [ ] Timeouts: `statement_timeout` (per role), `idle_in_transaction_session_timeout`, `lock_timeout` in migrations
- [ ] `pg_stat_statements` (+ `auto_explain`) loaded
- [ ] Autovacuum tuned (workers, cost limit, per-table thresholds for big/hot tables)
- [ ] Host: THP off, `vm.swappiness=1`, overcommit settings, huge pages, XFS, separate volume(s) for data and WAL
- [ ] Collation provider chosen deliberately (ICU/builtin/C) and its version tracked

**Backups and DR**
- [ ] Physical backups (pgBackRest/WAL-G) + continuous WAL archiving
- [ ] At least one off-site, immutable, encrypted copy
- [ ] Automated restore test weekly, with measured RTO
- [ ] PITR rehearsed; DR runbook written and reviewed
- [ ] Backup and archive freshness alerts

**High availability**
- [ ] Patroni (or managed HA) with 3+ node DCS in separate failure domains
- [ ] ≥ 2 standbys; slots capped by `max_slot_wal_keep_size`
- [ ] Switchover rehearsed; application reconnect behaviour verified
- [ ] Connection pooling (PgBouncer) with a documented connection budget

**Monitoring**
- [ ] postgres_exporter + node_exporter + dashboards
- [ ] Alerts: down, connections > 80%, replication lag, inactive slots, XID age, long transactions, disk forecast, archive failures, deadlocks
- [ ] Logging baseline (slow queries, locks, temp files, autovacuum, checkpoints, DDL) shipped centrally
- [ ] Weekly review of `pg_stat_statements` top queries

**Security**
- [ ] `scram-sha-256` everywhere; no `trust`; `hostssl` only; `reject` catch-all
- [ ] TLS with verified certificates (`verify-full` on clients)
- [ ] Separate owner / app / read-only roles; default privileges set; app role owns nothing
- [ ] `REVOKE` on `PUBLIC` (database CONNECT, schema public, function EXECUTE)
- [ ] SECURITY DEFINER functions pinned with `search_path`
- [ ] RLS for multi-tenant tables (if applicable)
- [ ] pgaudit for DDL/role/write + human sessions
- [ ] Secrets in a vault; credentials rotated; no passwords in logs or git
- [ ] Encryption at rest (volume) and for backups

**Schema and application**
- [ ] `bigint` keys; FKs indexed; constraints for business rules
- [ ] `timestamptz` everywhere; UTC in the application
- [ ] Migrations reviewed and linted (squawk), with `lock_timeout` and `CONCURRENTLY`
- [ ] Partitioning/retention plan for tables expected to exceed ~100 GB
- [ ] Idempotency + outbox for payment and integration flows
- [ ] `Application Name` set per service; retry policy for `40001`/`40P01`

### Appendix D - Interview Questions

**Junior**

<details><summary>1. What's the difference between <code>timestamp</code> and <code>timestamptz</code>?</summary>

`timestamptz` stores an absolute instant (internally UTC) and converts to and from the session time zone on input and output. `timestamp` stores a wall-clock value with no time zone, and any offset in the input is discarded. Use `timestamptz` for events.
</details>

<details><summary>2. What does <code>RETURNING</code> do?</summary>

It returns rows affected by `INSERT/UPDATE/DELETE/MERGE`, like `OUTPUT` in SQL Server. You avoid a second round-trip, and it's race-free.
</details>

<details><summary>3. Why does <code>NOT IN (subquery)</code> sometimes return nothing?</summary>

If the subquery returns any NULL, `x NOT IN (..., NULL)` evaluates to NULL (unknown) for every row. Use `NOT EXISTS`.
</details>

<details><summary>4. What is a schema, and what is <code>search_path</code>?</summary>

A schema is a namespace inside a database. `search_path` is the ordered list of schemas used to resolve unqualified names.
</details>

<details><summary>5. IDENTITY vs SERIAL?</summary>

Both use sequences. IDENTITY is SQL-standard, ties the sequence to the column properly, and `GENERATED ALWAYS` blocks accidental manual values. SERIAL is the legacy shorthand.
</details>

**Mid-level**

<details><summary>6. Explain MVCC and why VACUUM exists.</summary>

Updates and deletes create new row versions and mark old ones dead (`xmin`/`xmax`). Snapshots decide which versions each transaction sees, so readers and writers don't block each other. Dead versions stay in the table until VACUUM removes them and marks the space reusable. VACUUM also freezes old XIDs to prevent wraparound and maintains the visibility map.
</details>

<details><summary>7. When would the planner choose a sequential scan even though an index exists?</summary>

When the query returns a large fraction of the table, the table is small, statistics are stale or misleading, the predicate isn't sargable (function on the column, type mismatch), or the cost settings favour sequential I/O (`random_page_cost` too high).
</details>

<details><summary>8. What is a partial index? Give a real use.</summary>

An index with a `WHERE` predicate covering only some rows: e.g. `ON orders (created_at) WHERE status = 'pending'` for a queue of pending orders, or a unique index on `email WHERE deleted_at IS NULL`.
</details>

<details><summary>9. <code>ON CONFLICT</code> vs <code>MERGE</code>?</summary>

`ON CONFLICT` is an atomic, concurrency-safe single-table upsert based on a unique index. `MERGE` (PG15+) handles multiple match/no-match branches, including deletes, but under concurrency it can still raise unique violations. Use `ON CONFLICT` for upserts and `MERGE` for batch synchronisation.
</details>

<details><summary>10. How do you add an index to a busy 500 GB table?</summary>

`CREATE INDEX CONCURRENTLY` outside a transaction, with `lock_timeout` set; monitor `pg_stat_progress_create_index` and replica lag; afterwards check for INVALID indexes and drop and retry if the build failed.
</details>

<details><summary>11. What is <code>FOR UPDATE SKIP LOCKED</code> used for?</summary>

Queue consumers: each worker locks and claims rows that nobody else has locked, without waiting, so many workers can process a table-based queue concurrently.
</details>

<details><summary>12. Function vs procedure in PostgreSQL?</summary>

Functions are called in queries and return values or sets; they run inside the caller's transaction and can't commit. Procedures are invoked with `CALL`, return nothing (except OUT params), and can `COMMIT`/`ROLLBACK` when called at top level, which makes them good for batch jobs.
</details>

**Senior / DBA**

<details><summary>13. Explain transaction ID wraparound and how to prevent an outage.</summary>

XIDs are 32-bit and compared circularly. Tuples older than about 2 billion transactions would appear to be in the future, so VACUUM must freeze them. If freezing can't keep up (long transactions, stale slots, throttled autovacuum on huge tables), PostgreSQL forces anti-wraparound vacuums and eventually stops assigning XIDs, so all writes fail. Prevent it by monitoring `age(datfrozenxid)`, removing xmin horizon holders, tuning autovacuum, and running proactive freezes.
</details>

<details><summary>14. A query got 50× slower after a deploy with no code change to it. How do you investigate?</summary>

Compare `pg_stat_statements` before and after. Capture the current plan (`auto_explain` or `EXPLAIN (ANALYZE, BUFFERS)` with production parameters) and compare it with the old plan. Look for estimate vs actual mismatches. Check statistics freshness (`last_analyze`, `n_mod_since_analyze`), a generic-plan flip (`plan_cache_mode`), data growth or skew, a dropped or invalid index, changed settings, and bloat. Fix the root cause (`ANALYZE`, extended statistics, index, query shape) rather than forcing plans.
</details>

<details><summary>15. How do you design zero-downtime schema changes?</summary>

Expand/contract with backward-compatible steps; `lock_timeout` + retries; `CONCURRENTLY` index operations; `NOT VALID` + `VALIDATE` constraints; the CHECK-then-`SET NOT NULL` trick; batched backfills that watch replica lag; new column + trigger + swap for type changes; linting migrations in CI; never running migrations at app start-up across replicas.
</details>

<details><summary>16. Async vs sync replication: what are the trade-offs, and how does Patroni avoid split-brain?</summary>

Async: lower latency, possible loss of recent commits on failover. Sync: RPO 0, at the cost of commit latency and write availability if sync standbys disappear (mitigate with quorum `ANY n`). Patroni holds a leader key with a TTL in a consensus store (etcd/Consul/K8s); only the key holder runs as primary. A node that can't renew the key demotes itself, and the watchdog fences a hung node.
</details>

<details><summary>17. Why can PgBouncer transaction mode break applications?</summary>

Server connections are shared between clients per transaction, so session state leaks or disappears: `SET`, session advisory locks, `LISTEN`, temp tables, `WITH HOLD` cursors, and protocol-level prepared statements (fixed in PgBouncer 1.21+ with `max_prepared_statements`). Use transaction-scoped alternatives.
</details>

<details><summary>18. How would you implement multi-tenant isolation that survives a developer forgetting a WHERE clause?</summary>

Shared schema with `tenant_id` in every table and PK, composite FKs, and RLS policies on `current_setting('app.tenant_id')` set per transaction with `set_config(..., true)`. Add `FORCE ROW LEVEL SECURITY`, make sure the app role has no `BYPASSRLS` and isn't the table owner, index on `tenant_id`, and include cross-tenant tests.
</details>

<details><summary>19. Your primary's disk is filling with WAL. Walk through the diagnosis.</summary>

Check `pg_replication_slots` (inactive or lagging slot retaining WAL), `pg_stat_archiver` (failing `archive_command`), checkpoint frequency and `max_wal_size`, `wal_keep_size`, and any huge write job. Fix the cause (drop the stale slot, repair archiving); never delete WAL files manually. Prevent it with `max_slot_wal_keep_size` and alerts.
</details>

<details><summary>20. When would you choose partitioning, and what are its costs?</summary>

For very large tables with a dominant filter key (usually time), for cheap retention (detach/drop), and to keep indexes and vacuum per partition small. Costs: the partition key must be in the PK/unique constraints, there are no global unique indexes, queries without the key scan every partition, planning overhead with many partitions, and partition maintenance needs automating.
</details>

<details><summary>21. Explain HOT updates and how you'd improve the HOT ratio.</summary>

Heap-Only Tuple updates happen when no indexed column changes and the new version fits on the same page. No index entries are written, and pages can be pruned without vacuum. Improve the ratio by lowering `fillfactor`, removing indexes on frequently updated columns, and avoiding updates of indexed columns when values haven't changed.
</details>

<details><summary>22. How do you upgrade a 2 TB database from PG16 to PG17 with minimal downtime?</summary>

Option A: `pg_upgrade --link` (minutes of downtime) after rehearsing on a restored copy, then `vacuumdb --analyze-in-stages`, update extensions, and rebuild standbys. Option B: logical replication to a new PG17 cluster (or `pg_createsubscriber` from a standby), validate, then cut over with a PgBouncer pause, sequence sync and a DNS or pooler switch: seconds of downtime, with the old cluster kept for fallback. Watch out for OS collation changes if the host OS changes too.
</details>

### Appendix E - Learning Path and Resources

**Suggested path (about 12 weeks alongside work):**

| Weeks | Focus | Practise with |
|---|---|---|
| 1–2 | Levels 0–2 | Build the schema, write 50 queries against it, master psql |
| 3–4 | Level 3 | Port two T-SQL procedures from your projects to PL/pgSQL with pgTAP tests |
| 5–6 | Levels 4–5 | `pg_stat_statements` on a real app; fix 5 slow queries; reproduce locks/deadlocks in two terminals |
| 7–8 | Levels 6–7 | Partition a table; build a 3-node Patroni lab (VMs/containers) + PgBouncer + HAProxy; practise switchovers |
| 9–10 | Levels 8–10 | pgBackRest + PITR drill; Prometheus/Grafana; walk through every runbook in the lab |
| 11–12 | Level 11 + appendices | pgvector/pg_trgm search feature in .NET; interview questions; a production readiness review of a real system |

**Official documentation** (bookmark these chapters):
- PostgreSQL docs — https://www.postgresql.org/docs/current/ (especially *Concurrency Control*, *Performance Tips*, *Routine Database Maintenance*, *Backup and Restore*, *High Availability*, *PL/pgSQL*, *Server Configuration*)
- Release notes for each major version — https://www.postgresql.org/docs/release/
- PostgreSQL Wiki — https://wiki.postgresql.org/ (*Don't Do This*, *Lock Monitoring*, *Tuning Your PostgreSQL Server*)

**Books:**
- *PostgreSQL 14 Internals* — Egor Rogov (Postgres Professional; free PDF): MVCC, buffers, WAL, locks, planner in depth
- *The Art of PostgreSQL* — Dimitri Fontaine: SQL for application developers
- *PostgreSQL Query Optimization* — Dombrovskaya, Novikov, Bailliekova: plan reading and tuning
- *Mastering PostgreSQL* (latest edition) — Hans-Jürgen Schönig: administration and operations
- *SQL Performance Explained* / https://use-the-index-luke.com — Markus Winand: indexing fundamentals

**Blogs and newsletters:**
- Postgres Weekly (newsletter), Planet PostgreSQL (aggregator)
- Cybertec blog (Laurenz Albe, Hans-Jürgen Schönig), depesz.com, Crunchy Data blog, pganalyze blog ("5mins of Postgres"), EDB blog, Haki Benita's blog, pgMustard blog
- Tool docs: Patroni, pgBackRest, PgBouncer, Npgsql (https://www.npgsql.org/doc/), EF Core Npgsql provider

**Tools to install in your lab:**
pgbench (load testing), pgBadger, explain.dalibo.com, pg_repack, plpgsql_check, pgTAP, squawk (migration linting), pgwatch or PMM, Testcontainers for .NET.

---

*End of guide. Keep the example database around: every level builds on it, and every runbook is worth practising there before you need it in production.*
