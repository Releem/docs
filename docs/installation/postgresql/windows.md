---
id: windows
slug: /installation/postgresql/windows
title: Install Releem for PostgreSQL on Windows
---

# Install Releem for PostgreSQL on Windows

Install the Releem Agent manually on a Windows x64 server that runs PostgreSQL 15–18 on the same host. The Agent collects metrics and query data. Apply PostgreSQL configuration recommendations manually.

## Prerequisites

- Open 64-bit Windows PowerShell as Administrator and make sure `psql.exe` is available in `PATH`.
- Have a PostgreSQL administrator account, a Releem API key, and the name of the Windows service for the PostgreSQL instance you want to monitor.
- Make sure your PostgreSQL installation includes `pg_stat_statements`. If it needs to be added to the preload list, plan a maintenance window to restart PostgreSQL. Back up the active configuration files before editing them.

## Manual installation {#manual-installation}

### 1. Create the monitoring account

Open `psql` as a PostgreSQL administrator and connect to the `postgres` database on the target instance. Follow the [baseline monitoring role](/supported-databases/postgresql/required-permissions#baseline-monitoring-role) instructions to create `releem` and set its SCRAM password with `\password`. Grant [query read access](/supported-databases/postgresql/required-permissions#query-and-schema-capabilities). If the role already exists, review its password and grants before you reuse it.

From PowerShell, connect as `releem` using the same loopback address, port, and SSL setting that the Agent will use. Change `5432` here and in `releem.conf` if the instance uses a different port.

```powershell
psql "host=127.0.0.1 port=5432 dbname=postgres user=releem sslmode=disable"
```

If the connection fails because no suitable authentication rule matches, run `SHOW hba_file;` as a PostgreSQL administrator. Follow the [loopback rule instructions](/supported-databases/postgresql/required-permissions#restrict-pg_hbaconf) to update the active `pg_hba.conf`, then try a new connection.

### 2. Enable query collection {#enable-query-collection}

In the administrator's `psql` session, check whether the module is available and find the active configuration and effective settings.

```sql
SELECT name FROM pg_available_extensions WHERE name = 'pg_stat_statements';
SHOW config_file;
SHOW shared_preload_libraries;
SHOW compute_query_id;
```

If the query returns no row, add the `pg_stat_statements` module for your PostgreSQL installation before editing the preload list. Open the file returned by `SHOW config_file;` in an elevated editor. Add `pg_stat_statements` to `shared_preload_libraries` if it is missing. The example below preserves an existing `auto_explain` entry.

```ini
shared_preload_libraries = 'auto_explain, pg_stat_statements'
```

If `compute_query_id` is `off`, set it to `auto`. If you changed only `compute_query_id`, run `SELECT pg_reload_conf();` and reconnect to verify the new value. If you changed `shared_preload_libraries`, restart the intended PostgreSQL service during your maintenance window. Find the service and replace `[POSTGRESQL_SERVICE_NAME]` with its exact name.

```powershell
Get-Service -Name 'postgresql*'
Restart-Service -Name '[POSTGRESQL_SERVICE_NAME]'
```

Reconnect to `postgres` as a PostgreSQL administrator. Confirm the effective preload list includes `pg_stat_statements` and `compute_query_id` is `auto` or `on`. Create the extension in `postgres`, which the Agent uses for its statistics connection.

```sql
SHOW shared_preload_libraries;
SHOW compute_query_id;
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

Reconnect as `releem` and confirm you can read the view.

```sql
SELECT count(*) FROM pg_stat_statements;
```

### 3. Download and configure the Agent

In elevated PowerShell, create the directories and download the Agent executable and its update script. Use this procedure for a fresh Agent installation. If the command finds an existing `releem.conf`, review and back up that configuration before making changes.

```powershell
$agentDir = 'C:\Program Files\ReleemAgent'
$dataDir = 'C:\ProgramData\ReleemAgent'
$confDir = Join-Path $dataDir 'conf.d'
$conf = Join-Path $dataDir 'releem.conf'
$agent = Join-Path $agentDir 'releem-agent.exe'
$updater = Join-Path $agentDir 'releem.ps1'

if ((Test-Path -LiteralPath $conf) -or (Get-Service -Name 'releem-agent' -ErrorAction SilentlyContinue)) {
    throw 'An existing Releem configuration or service was found. Review it before installing.'
}

New-Item -ItemType Directory -Force -Path $agentDir, $confDir -ErrorAction Stop | Out-Null
Invoke-WebRequest -UseBasicParsing -ErrorAction Stop `
    -Uri 'https://releem.s3.us-east-1.amazonaws.com/v2/releem-agent.exe' `
    -OutFile $agent
Invoke-WebRequest -UseBasicParsing -ErrorAction Stop `
    -Uri 'https://releem.s3.us-east-1.amazonaws.com/v2/releem.ps1' `
    -OutFile $updater

New-Item -ItemType File -Path $conf -ErrorAction Stop | Out-Null
icacls $conf /inheritance:r /grant:r '*S-1-5-18:(R)' '*S-1-5-32-544:(M)'
if ($LASTEXITCODE -ne 0) { throw 'Could not restrict releem.conf permissions' }
notepad.exe $conf
```

Add the following to `releem.conf`. Replace the bracketed placeholders with your API key and monitoring password. Save the file as UTF-8 without BOM.

```ini
apikey="[RELEEM_API_KEY]"
instance_type="local"
releem_cnf_dir="C:/ProgramData/ReleemAgent/conf.d"

pg_host="127.0.0.1"
pg_port="5432"
pg_user="releem"
pg_password="[POSTGRESQL_PASSWORD]"
pg_ssl_mode=false

interval_seconds=60
query_optimization=true
```

The Agent selects PostgreSQL when `pg_user` and `pg_password` are set. After saving, run `icacls $conf` and confirm that only `SYSTEM` and the local Administrators group have access before you start the Agent. See [Agent configuration](/installation/manage-the-releem-agent/configuration) for the connection settings.

### 4. Install and start the Windows service

In the same elevated PowerShell session, run the Agent once, then install and start its Windows service.

```powershell
& $agent -f
if ($LASTEXITCODE -ne 0) { throw 'Initial Releem Agent run failed' }

& $agent install
if ($LASTEXITCODE -ne 0) { throw 'Service installation failed' }

& $agent start
if ($LASTEXITCODE -ne 0) { throw 'Service startup failed' }

Get-Service -Name 'releem-agent'
```

### 5. Schedule automatic Agent updates

After the Agent service is running, register `ReleemAgentUpdate` in the same elevated PowerShell session. The task runs as `SYSTEM` at midnight local time. `releem.ps1 -Update` checks for a newer release and restarts the Agent service when it installs an update. It leaves `releem.conf` and the PostgreSQL service untouched.

```powershell
$powerShell = Join-Path $env:SystemRoot 'System32\WindowsPowerShell\v1.0\powershell.exe'
$action = New-ScheduledTaskAction -Execute $powerShell `
    -Argument ('-NoProfile -NonInteractive -File "{0}" -Update' -f $updater)
$trigger = New-ScheduledTaskTrigger -Daily -At '00:00'
$principal = New-ScheduledTaskPrincipal -UserId 'SYSTEM' -LogonType ServiceAccount

Register-ScheduledTask -TaskName 'ReleemAgentUpdate' `
    -Action $action -Trigger $trigger -Principal $principal -ErrorAction Stop
```

## Expected result

The `releem-agent` service is **Running**, the Dashboard shows **Agent Status: Connected**, and current metrics and query data appear as PostgreSQL handles queries.

## Verify the installation

1. Confirm the Agent service is running and the Dashboard shows a current data timestamp or recently updated metrics.
2. Run a query in a monitored database. Confirm new query data in [Query Analytics](/dashboard/query-analytics) after the Agent collects it.
3. In a maintenance window, run `Start-ScheduledTask -TaskName 'ReleemAgentUpdate'`. If a newer release is available, this updates the Agent immediately.
4. After the task finishes, confirm `LastTaskResult` is `0` and the Agent service is still **Running**.

   ```powershell
   Get-ScheduledTaskInfo -TaskName 'ReleemAgentUpdate'
   Get-Service -Name 'releem-agent'
   ```

## Troubleshooting

- If **PostgreSQL fails to restart**, check its log, restore the configuration backup, and restart the same PostgreSQL service. Confirm the database accepts connections before you retry.
- If **the Agent does not connect**, review the output from `& $agent -f`, check access to `releem.conf`, and retest the loopback connection as `releem`. If the service was installed but failed to start, retry the start command after fixing the reported issue.
- If **query data is missing**, check that `pg_stat_statements` is in the effective preload list and that `releem` can query the view in `postgres`. Confirm `compute_query_id` is `auto` or `on` and `query_optimization=true` is set in `releem.conf`.
- If **the update task fails**, check `C:\ProgramData\ReleemAgent\releem-mysqlconfigurer.log` for the error. Check that the task can run the script under your Windows PowerShell execution policy before retrying.
