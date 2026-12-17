# Lakebase Profiler (Migration Assessment): What the SQL Server Data Collector Does


## Overview

The assessment script (`customer_sqlserver_assessment.ps1`) collects metadata about your Microsoft SQL Server instance: its version and edition, configuration, the shape of its schema, the T-SQL features your code relies on, and high-level workload statistics. Databricks uses this to estimate how much work it will take to migrate to Lakebase (PostgreSQL) and to size the target environment.

Moving from SQL Server to Lakebase is a bigger change than moving from PostgreSQL, because the SQL dialect, data types, collations and feature set are all different. So this script looks for the things that drive conversion effort: T-SQL constructs in your code (counted, never copied), case-insensitive collations, data types with no PostgreSQL equivalent, Enterprise-only features, cross-database references, SQL Agent jobs, CLR, Service Broker and replication.

The script does not copy your table data, does not read query text or the source code of procedures, functions, views or triggers, and does not change your databases. One optional step (the PostgreSQL size estimate, described below) samples rows on the server to measure average value sizes; only per-table totals leave the server. You can turn it off with `-NoSizeEstimate`.

## How it protects your database

**Catalog queries only.** Every query is a SELECT against SQL Server's catalog views (`sys.*`), dynamic management views (`sys.dm_*`) or msdb history tables. No DDL, no DML, no DBCC and no configuration changes.

**Read-only by design.** SQL Server has no session setting that forces a connection to be read-only the way PostgreSQL does, so the guarantee comes from the script itself: it only ever issues SELECT statements. For the strongest guarantee, run it with a login that has only the read permissions listed under Requirements.

**Bounded queries.** Each query has a 5-minute timeout. The optional size estimate gets up to 30 minutes per database, because it touches every table.

**Light footprint.** It opens one connection for instance-level data (about 30 queries), then one connection per database (about 35 queries each), and closes each when done. The connection is labelled "Lakebase Toolkit assessment collector" so your DBA can see it. If a connection fails with a temporary error (for example an Azure SQL serverless database waking from auto-pause, a busy or reconfiguring service, or a dropped network connection), the script retries up to 6 times, 15 seconds apart. Errors that mean the login has no access to a database are not retried.

**No passwords on the command line.** There is no `-Password` parameter. Passwords come from an environment variable, a secure prompt, Windows authentication or a Microsoft Entra ID token.

**About the optional size estimate:** To predict how big your data will be in PostgreSQL, the script samples up to 200,000 rows per table (using `TABLESAMPLE` and `READ UNCOMMITTED`, so it does not block your workload) and averages the byte size of each column on the server. It works in temporary `#tables` in tempdb, which it creates and drops itself. Nothing is written outside tempdb, and only per-table averages and the estimated sizes come back, never an actual value. It needs SQL Server 2019 or later (or Azure SQL) and read access to the tables (`db_datareader`). Tables protected by row-level security or dynamic data masking can't be measured by sampling as the login sees them; for those the script falls back to SQL Server's own row size and adds a note (an RLS exemption or `UNMASK` permission gives measured widths). Skip the whole step with `-NoSizeEstimate`.

## What is collected

### Instance level

| Category | Details |
|---|---|
| Version and edition | Full version string, product version and update level, edition, engine type (on-premises, Azure SQL Database, Managed Instance), server collation |
| Server identity | Server name, machine name, instance name and default data file path |
| Host and hardware | Host operating system, CPU count, memory, virtualization type and server start time |
| Configuration | About 30 server settings of migration interest (CLR, `xp_cmdshell`, max memory, parallelism, Database Mail, PolyBase, cross-database ownership chaining, and more) |
| Databases | Names, state, compatibility level, collation, recovery model, isolation settings and feature flags (CDC, encryption, Service Broker, replication). Data and log sizes, and tempdb file layout. |
| Logins | Login names, type, disabled flag, default database and language, password policy flags. No passwords or password hashes. |
| Server roles | Which logins belong to which server roles |
| Linked servers | Names, product and provider, and their options. No remote host names and no linked login mappings. |
| Server triggers | Names, type and status |
| SQL Agent jobs | Job names, owner, category, enabled flag, step count, step types, target databases, schedule type and last run outcome. No job step commands. |
| Backups | Last 30 days of backups per database: count, type, last backup time, average size and duration |
| High availability | Availability groups (replica and database counts, synchronous and readable replicas), database mirroring and log shipping status |
| Replication | Which databases publish, subscribe, distribute or use CDC |
| Workload | Curated performance counters (batch requests, transactions, compilations, cache hit ratio, deadlocks), derived per-second rates, overall read/write ratio, and the top 30 wait types |
| Connections | Session counts grouped by status, client driver, program name and database. No host names, login names or query text. |
| Query statistics | Top 50 statements by CPU: a query hash, the owning object's name, and execution counts and timings. No query text. |
| Azure SQL only | Service tier and objective, elastic pool, and the last hour of CPU, IO and memory use |

### Per database

| Category | Details |
|---|---|
| Database settings | Compatibility level, collation, recovery model, isolation settings, ANSI settings, Query Store, temporal and in-memory settings, and database-scoped configuration |
| Files | Logical file names, filegroups, sizes, growth settings and space used |
| Schemas | Schema names, owner and counts of tables, views, procedures and functions in each |
| Object counts | Counts of every object type, including sequences, table types, plan guides, CLR assemblies, full-text indexes and partition functions |
| Tables | Schema and table names, approximate row count, data, index and LOB sizes, and migration flags (heap, primary key, columnstore, identity, rowversion, computed or sparse columns, compression, change tracking, CDC, temporal, in-memory, graph, ledger, FileTable) |
| Columns | A full column inventory: schema, table and column names, data type, length and precision, collation, nullability, identity and computed flags, default and computed-column expressions, and whether the column is encrypted or masked |
| Types and collations | How many columns use each data type and each collation (including how many sit in unique indexes), plus user-defined types and where they are used |
| Indexes | Index names, type, uniqueness, filter expression, fill factor, column counts, compression and partitioning |
| Constraints | Foreign keys (tables referenced, cascade rules, trusted/disabled flags) and CHECK constraints including their expressions |
| Partitioning | Partition schemes and functions, partition counts and boundary counts. No boundary values. |
| Identity and sequences | Seed, increment and current values for identity columns and sequences |
| Synonyms | Names and the object each synonym points to (which can include another database or linked server name) |
| Code objects | For each procedure, function, view and trigger: name, type, dates, length and line count, whether it is encrypted, parameter counts and CLR assembly. No source code. |
| T-SQL constructs | For each code object, how many times about 120 T-SQL features appear (cursors, dynamic SQL, temp tables, MERGE, TRY/CATCH, NOLOCK, OPENQUERY, `xp_cmdshell`, XML and JSON functions, and so on). The count is calculated on the server; the code itself never leaves. |
| Dependencies | References from code to other databases, linked servers, or objects that cannot be resolved |
| Triggers | Trigger names, table, type (AFTER or INSTEAD OF), status and the events they fire on |
| Features with no PostgreSQL equivalent | CLR assemblies, XML schema collections, full-text indexes, Service Broker object counts, PolyBase external data sources, and Enterprise-only features in use |
| Security | Database user names, type, authentication type, default schema, role memberships and orphaned-user flag. Counts of row-level security policies, encryption keys, certificates, audit specifications and application roles. No secrets. |
| Table usage | Top 500 tables by activity since the last restart: seeks, scans, lookups, updates and last-used times |
| Query statistics | Top 50 statements in this database by CPU (hash, object name and counters only) and Query Store status |
| PostgreSQL size estimate (optional) | Per table: row count, rows sampled, current SQL Server size and the estimated PostgreSQL heap, TOAST and index sizes, with notes where the estimate could not be measured |

## What is not collected

- Table row data. The optional size estimate reads sampled rows on the server but only per-table averages leave it.
- SQL query text
- Source code of stored procedures, functions, views or triggers
- SQL Agent job step commands
- Passwords or password hashes
- Linked server host names, connection strings or login mappings
- Credentials behind external data sources (only whether one exists)
- Partition boundary values
- Client host names or login names of connected sessions

## Things to review before sending

The bundle contains object names and some definitions. Unlike the PostgreSQL collector, it includes column names and the server's own name. Before you send it, check whether any of the following are sensitive in your environment:

- Server name, machine name, instance name and default data file path
- Database, schema, table, column, index, constraint, trigger and code object names
- Login, database user, role and SQL Agent job names, and job owners
- Column default and computed-column expressions, CHECK constraint expressions and filtered-index expressions, which may contain literal values
- Synonym targets and dependency lists, which can name other databases and linked servers
- Application program names in the connection snapshot
- Logical file names and filegroup names

Every file in the bundle is plain CSV, text or JSON, so you can open and review all of it. If something needs to be removed, talk to your Databricks Solution Architect first so the assessment still works.

## Requirements

- PowerShell 7+ on Windows, Linux or macOS. The SQL client ships with .NET, so there is nothing else to install.
  > **Known issue (v1.7): Windows PowerShell 5.1 does not run the script.** The file is saved as UTF-8 without a byte-order mark, so 5.1 misreads its non-ASCII characters and fails with a parse error at line 131. Once that is fixed, it stops at line 1797, because `$IsWindows` does not exist in 5.1. Until a fixed version is released, use PowerShell 7 (`pwsh`), which is a free install on Windows servers.
- Network access from that machine to SQL Server (TCP 1433 by default)
- A login with the following permissions (the script degrades gracefully: anything it cannot read becomes an error stub and that check is marked "not collected"):

```sql
GRANT VIEW SERVER STATE TO assessor;
GRANT VIEW ANY DEFINITION TO assessor;
GRANT VIEW ANY DATABASE TO assessor;
-- In each database to assess:
USE <db>; CREATE USER assessor FOR LOGIN assessor;
-- For the size estimate (skip with -NoSizeEstimate):
ALTER ROLE db_datareader ADD MEMBER assessor;
-- Optional, for SQL Agent jobs, log shipping and backup history:
USE msdb; CREATE USER assessor FOR LOGIN assessor;
GRANT SELECT ON msdb.dbo.sysjobs TO assessor;
GRANT SELECT ON msdb.dbo.sysjobsteps TO assessor;
GRANT SELECT ON msdb.dbo.sysjobschedules TO assessor;
GRANT SELECT ON msdb.dbo.sysschedules TO assessor;
GRANT SELECT ON msdb.dbo.sysjobhistory TO assessor;
GRANT SELECT ON msdb.dbo.syscategories TO assessor;
GRANT SELECT ON msdb.dbo.log_shipping_primary_databases TO assessor;
```

> **Known issue (v1.7):** the script's `-Help` lists only `ALTER ROLE SQLAgentReaderRole ADD MEMBER assessor` for SQL Agent data, and says the direct grants are needed only on Managed Instance. The role is not enough on any edition, because the queries read the msdb tables directly. Tested on SQL Server 2022: with the role alone, `agent_jobs.csv` and `log_shipping.csv` fail with permission denied (error 229). Use the `GRANT SELECT` statements above.

- On Azure SQL Database: a database user with `VIEW DATABASE STATE` and `VIEW DEFINITION` in the database you assess. On Azure SQL Managed Instance, use the same msdb `GRANT SELECT` statements as above.
- System databases are never assessed: master, model, msdb, tempdb, rdsadmin, SSISDB, DWConfiguration, DWDiagnostics, DWQueue, ReportServer and ReportServerTempDB.

## Running it

```powershell
$env:MSSQL_PWD = 'your_password'
.\customer_sqlserver_assessment.ps1 -Server your-host -User assessor -DbType on-prem
```

Other ways to sign in: `-IntegratedSecurity` (Windows authentication), `-Credential` (`Get-Credential`) for a secure prompt (passing `-User` without `MSSQL_PWD` also prompts), or `-AccessToken` (or the `MSSQL_ACCESS_TOKEN` environment variable) for Microsoft Entra ID on Azure SQL. On Linux or macOS, run it with `pwsh`. Run `.\customer_sqlserver_assessment.ps1 -Help` for all options, including examples for on-premises SQL Server, Azure SQL Database, Azure SQL Managed Instance, Amazon RDS and Google Cloud SQL, and the other options: `-IncludeDatabases` and `-ExcludeDatabases` (choose databases), `-DbType` (source platform hint; does not change what is collected), `-OutputDir` (where the bundle is written), `-NoSizeEstimate`, `-NoEncrypt` (unencrypted connection for older servers) and `-TrustServerCertificate` (self-signed certificates). A raw `-ConnectionString` is also accepted, but anything in it, including a password, is visible in the process list while the script starts. Passwords are never accepted on the command line.

## Output

| File | Send it? |
|---|---|
| `sqlserver_assessment_<timestamp>.zip` | Yes. Upload it to the Lakebase Toolkit or send it to your Databricks Solution Architect. |
| `sqlserver_assessment_<timestamp>.debug.log` (only created if errors occurred) | No. It holds the server's raw error messages for your own troubleshooting. |

> **Known issue (v1.7): ZIP paths on Windows PowerShell 5.1.** `Compress-Archive` in Windows PowerShell 5.1 writes backslashes in the ZIP's paths (`sqlserver_assessment_<timestamp>\databases\...`). On macOS or Linux, `unzip` warns and creates folders without permissions; fix them with `chmod -R u+rwX <folder>`. ZIPs created by PowerShell 7 on Windows have not been tested for this.

If some checks fail, for example because of missing permissions, the bundle's `error.log` records which checks were affected and why. It contains only fixed messages written by the script, no database output. When a check fails, its file is replaced by a short ERROR stub that records only the cause (for example permission denied, missing object, timeout or connection) and the error number, never the server's message. When a check does not apply to your platform (for example SQL Agent jobs on Azure SQL Database, or log shipping on Managed Instance), its file holds a NOT_APPLICABLE note instead, so the report shows "none" rather than "not collected". The server's raw messages go only to the debug log beside the bundle, never inside it.
