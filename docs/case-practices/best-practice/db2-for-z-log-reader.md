# Deploy Db2 for z/OS Log Reader Service

import Content from '../../reuse-content/_enterprise-features.md';

<Content />

**Db2LogReader** is a log reader service deployed on the **z/OS host** where your target Db2 subsystem runs. It reads active logs through the native Db2 IFI (`IFCID 0306`) interface and delivers committed incremental changes to the TapData [Db2 for z/OS](../../connectors/on-prem-databases/db2-for-z.md) connector. This guide walks through setup, installation, and linking the Reader in TapData first, followed by day-2 operations, upgrades, uninstallation, and troubleshooting.

## Architecture and Components

TapData syncs Db2 for z/OS over two independent paths: schema discovery, full snapshot reads, target writes, and optional LOB lookups connect directly to Db2 over JDBC (DDF), while real-time incremental changes are read by Db2LogReader on z/OS and delivered to the TapData connector.

![Db2LogReader architecture](../../images/db2_for_z_log_reader_architecture.png)

The Db2LogReader release package includes three core components:

| Component | Description |
| --- | --- |
| `DB2LOGR` (Manager) | Long-running USS daemon that registers with TapData Manager, reports status and heartbeats, and manages log reader jobs, listening ports, and recovery state. |
| `TAP306RD` (Worker) | IFCID 0306 log reader executed as a JES job. Manager submits, reuses, and stops it on demand—you do not need to submit JCL manually. |
| `ifi-reader` | Unified USS CLI for auto-discovery, deployment, validation, start/stop control, log viewing, APF checks, and extracting the JCC license. |

## Limitations and Security Boundaries

- Captures active logs in real time from a single-member Db2 for z/OS 12 or 13 subsystem. Data Sharing multi-member architectures are not supported, and archive log scanning is not guaranteed. Schema discovery, full load, target writes, and optional LOB lookups still run over DDF/JDBC through the [Db2 for z/OS connector](../../connectors/on-prem-databases/db2-for-z.md).
- Multiple TapData CDC tasks targeting the same Db2 Location automatically share the underlying Reader while maintaining independent checkpoints and table filters—no per-table deployment is needed.
- Both the native Manager listener and outbound registration/heartbeats to TapData Manager (TM) currently use plain HTTP (`http://`), and Bearer credentials for `TM_ENDPOINTS` travel over that HTTP link. Do not assume port `9443` implies TLS, and do not rewrite URLs to `https://` to enable TLS. Always deploy Db2LogReader in a controlled private network, VPN, or firewall-isolated zone. If your security policy strictly requires HTTPS-only transport, consult your deployment owner for an approved secure access solution.
- Reader data and management endpoints require Bearer Token authentication and disallow anonymous access. Manager generates and persists the Client ID, Client Secret, and signing keys automatically; restrict service identity and config files (such as `manager.env`) to the service account (`ZOS_USER`) only, and never place them in shared directories or plain-text tickets.

## Prerequisites

Before deploying, coordinate with your **z/OS administrator**, **Db2 administrator**, and **Network / TapData administrator** to verify the following requirements:

| Area | Role | Requirements |
| --- | --- | --- |
| z/OS account, tools, and storage | z/OS Administrator | 1. Provision a dedicated non-privileged account `ZOS_USER` (must not be UID 0) with read/write access to dedicated USS install and runtime directories, plus JES submit, query, and cancel permissions.<br/>2. Verify ZOAU tools are available: `opercmd`, `procwhence`, `dcat`, `dls`, and `apfadm` (plus `dtouch` and `drm` if auto-creating the Reader Load PDSE).<br/>3. Reserve sufficient zFS space and user quota for the dedicated install and runtime directories. Do not point the install directory to the user's home root. |
| Reader load library and APF | z/OS Administrator | Prepare a dedicated Load PDSE for `TAP306RD` (distinct from Db2's `SDSNLOAD`) and authorize it in the dynamic APF list. Deployment checks and attempts to add the entry automatically; if the deploy user lacks APF authority, have your z/OS administrator authorize it. |
| Db2 subsystem and IFI privileges | Db2 Administrator | 1. Confirm the active `SSID`, `DDF Location`, IFI Plan, and startup libraries `SDSNEXIT`/`SDSNLOAD` (auto-discovered in single-subsystem environments).<br/>2. The JDBC account and the Reader Worker identity (`ZOS_USER`) are separate authorization IDs. Grant `MONITOR2` (for example, `GRANT MONITOR2 TO <READER_AUTHID>;`), IFI Plan `EXECUTE`, and access to Db2 startup libraries to the Db2 auth ID mapped to `ZOS_USER`.<br/>3. If no existing Plan is specified, the installer can auto-create the default managed Plan (`TAP306P`, configured via `DB2_MANAGED_IFI_PLAN`) when JES submit, Db2 BIND, and catalog write privileges are available. In restricted sites, have a DBA pre-bind an approved Plan and specify `DB2_IFI_PLAN`. |
| Bidirectional network and ports | Network / TapData Administrator | 1. The z/OS host can reach `TM_ENDPOINTS` (`http://`) for registration and heartbeats.<br/>2. TapData connector nodes can reach `ADVERTISE_IP:ADVERTISE_PORT` (`ADVERTISE_IP` must be an IP bound on a local z/OS network interface). |

## Install and Start

1. [Contact TapData](../../appendix/support.md) to obtain the z/OS Db2LogReader release package, **upload it to a controlled USS directory on the z/OS host running the target Db2 subsystem, and extract it** (for example, `/u/db2rdr/ifi306-package`—do not upload to the TapData server, and do not extract directly into the user's home root or final install directory).

2. In the extracted package root (the directory containing `package/`), copy and edit `install.env` using plain `KEY=VALUE` lines (no quotes around values, no inline comments; never put passwords, private keys, TM tokens, or shell commands in the file, and restrict read access to `ZOS_USER`):

   ```ini
   # Placeholder values below — replace with your site values (no quotes or inline comments)
   ZOS_USER=DB2RDR
   ADVERTISE_IP=<ZOS_LOCAL_BIND_IP>
   ADVERTISE_PORT=9443
   TM_ENDPOINTS=http://<TAPDATA_MANAGER_HOST>:8080/api
   INSTALL_DIR=/u/db2rdr/db2logreader-ifi0306

   # Leave blank to auto-discover; set explicitly if multiple candidates exist or discovery is restricted
   DB2_SSID=
   DB2_IFI_PLAN=
   DB2_SDSNEXIT=
   DB2_SDSNLOAD=
   ZOS_READER_LOAD_LIBRARY=
   ```

   Key configuration parameters:

   | Parameter | Required / Default | Description |
   | --- | --- | --- |
   | `ZOS_USER` | Required | Dedicated non-privileged z/OS service account. |
   | `ADVERTISE_IP` | Required | Local z/OS interface IP that Manager binds to and advertises to TapData. Must be reachable from TapData nodes (do not use `localhost` or an external NAT IP not bound locally). |
   | `ADVERTISE_PORT` | Required (example `9443`) | Manager HTTP listening port. Verify the port is free and allowed by the firewall. |
   | `TM_ENDPOINTS` | Required for auto-registration or first-time manual credential generation | TapData Manager `http://` URLs. Group nodes of the same TM cluster in braces, such as `{http://tm1:8080/api,http://tm2:8080/api}`; separate distinct logical TMs with commas. **Even for manual linking, configure this and start Manager once before running `access-key`** (see [Link the Reader in TapData](#link-the-reader-in-tapdata)). Leaving it blank without pre-seeded credentials runs Reader offline without generating credentials. |
   | `AGENT_NAME` / `AGENT_ID` | Optional (auto-generated) | Auto-generates an instance name and UUID when left blank. Preserve existing values during migration or reinstallation, and never run two Managers with the same identity simultaneously. |
   | `INSTALL_DIR` | Recommended | Dedicated installation directory. Do not use the user's home root or store unrelated files here. |
   | `ZOS_LOG_PATH` | Optional (defaults to install dir) | Absolute USS path for logs, state, and runtime data. Include this path in disk monitoring. |
   | `DB2_SSID` | Optional (auto-discovered) | Target active Db2 subsystem ID (set explicitly when multiple subsystems coexist). |
   | `DB2_IFI_PLAN` | Optional | Pre-authorized IFI Plan name. When blank, the installer probes existing plans and creates the default managed Plan (`TAP306P`) if needed. |
   | `DB2_MANAGED_IFI_PLAN` | Optional (default `TAP306P`) | Change only when no existing Plan is available and your DBA approves auto-binding a custom managed Plan name. |
   | `DB2_SDSNEXIT` / `DB2_SDSNLOAD` | Optional (auto-discovered) | MVS startup load libraries of the active Db2 subsystem (not USS paths and not the Reader load library). |
   | `ZOS_READER_LOAD_LIBRARY` | Optional (auto-selected/created) | Dedicated Load PDSE for `TAP306RD`. When blank, reuses the unique `ZOS_USER.*` library containing `TAP306RD`, or creates `<ZOS_USER>.TAP306.LOAD`; requires explicit selection if multiple candidates exist. |
   | `ZOS_WORKER_KIND` | Current release: `JES` | Keep `JES` so Manager schedules JES Worker jobs. Do not switch to `USS` from older examples. |

3. (Optional) Run auto-discovery first to inspect the active Db2 subsystem, startup libraries (`SDSNEXIT`/`SDSNLOAD`), BSDS datasets, DDF Location, and available IFI Plan:

   ```bash
   ./package/ifi-reader -f install.env discover
   ```

   :::tip

   `discover` only probes and fills in missing values in `install.env`; it does not install or start the service. If multiple active Db2 subsystems or candidate libraries exist, it lists them for administrator selection.

   :::

4. Deploy and start the service:

   ```bash
   ./package/ifi-reader -f install.env deploy
   ```

   `deploy` runs discovery, validates the configuration, prepares the Reader Load PDSE, copies `TAP306RD`, verifies/adds dynamic APF, generates runtime configs and JCL templates, and installs and starts Manager.

5. Change into the installation directory and verify the deployment:

   ```bash
   cd /u/db2rdr/db2logreader-ifi0306
   ./ifi-reader validate
   ./ifi-reader status
   ./ifi-reader logs --tail 200
   ```

   Confirm `status` reports Manager running with strategy `IFCID_0306` and Worker mode `JES`. Note that `running` only confirms the Manager process is online—it does not verify Worker IFI access. After linking the datasource in TapData, run a test CDC task and inspect logs to confirm the JES Worker connects to Db2/Plan and the TapData connector authenticates successfully.

   :::tip Dynamic APF persistence

   `deploy` and `install` check and attempt to add the dynamic APF entry automatically, so you do not need to run `./ifi-reader apf` immediately after a clean deployment. However, the installer does not edit persistent system APF members (such as `PROGxx`), so retention across IPL depends on your site APF policy. If APF becomes invalid after an IPL or volume change, have your z/OS administrator run `./ifi-reader apf`.

   :::

## Link the Reader in TapData

After deployment, create or edit your [Db2 for z/OS](../../connectors/on-prem-databases/db2-for-z.md#connect-to-db2-for-zos) connection in TapData and link the Reader:

- **Auto-discovery (recommended)**: Once `TM_ENDPOINTS` is reachable and registration succeeds, the Reader appears automatically in the **CDC Reader** dropdown. Verify that the selected Reader's source identity matches **Db2 Location (DDF Location)**.
- **Manual linking**: If network policy prevents automatic registration, retrieve the client credentials from the z/OS installation directory:

  ```bash
  ./ifi-reader access-key
  ```

  In TapData, turn off **Select CDC Reader From The List**, enter the **CDC Reader Port** matching `ADVERTISE_PORT`, and enter the output `ClientId` and `ClientSecret` into **Reader Client ID** and **Reader Client Secret**. Note the following prerequisites for manual mode:
  - **Network routing**: Manual mode reuses **DDF Host** as the Reader host address. Beyond co-locating Reader with Db2, the actual **DDF Host** and **CDC Reader Port** used by the connector must route to the Reader Manager listener. Manual credentials do not replace network reachability; if VIPs, multiple NICs, or NAT prevent routing to Reader, use auto-discovery instead.
  - **First-time credential generation**: Before running `access-key` for the first time, start Manager once with `TM_ENDPOINTS` configured so credentials are generated and persisted (even if TM is temporarily unreachable at startup, Manager still generates credentials and retries registration in the background). Without `TM_ENDPOINTS` or pre-seeded credentials, Reader runs offline and `access-key` reports credentials unavailable.

## Day-2 Operations

### Common Management Commands

After installation, run `./ifi-reader` from your dedicated installation directory (run `./package/ifi-reader -f install.env ...` from the extracted release package root for first-time install or upgrades):

| Command | Description |
| --- | --- |
| `./ifi-reader -h` / `--help` | Display supported commands and option syntax (there is no separate `help` subcommand). |
| `./package/ifi-reader -f install.env discover` | Probe active Db2 subsystem, load libraries, BSDS, DDF Location, and IFI Plan and write back missing values without installing or starting (also available as `./ifi-reader discover` after installation). |
| `./package/ifi-reader -f install.env install` | Install or upgrade binaries and runtime configs without starting Manager (stop running instances cleanly before replacing files). |
| `./package/ifi-reader -f install.env deploy` | Run discovery, validation, install/upgrade, dynamic APF verification, and start Manager (automatically stops the running Manager first during upgrades). |
| `./ifi-reader status` | Show Manager status, PID, strategy, Worker mode, and key paths (`running` indicates process liveness only, not IFI verification). |
| `./ifi-reader validate` | Validate configuration files, installed binaries, and runtime prerequisites; run before restarts or during troubleshooting. |
| `./ifi-reader start` / `stop` / `restart` | Start, cleanly stop, or restart Manager (stopping Manager handles its managed JES Workers cleanly). |
| `./ifi-reader logs [--tail N] [--follow]` | View Manager, Worker, state, and audit logs (shows the last 80 lines per log by default). |
| `./ifi-reader apf` | Re-verify and add the dynamic APF entry for the dedicated Reader load library (requires system authorization). |
| `./ifi-reader jcc [-o <dir>]` | Search the local Db2 installation directory (default `/usr/lpp/db2`, override with `DB2_JCC_INSTALL_ROOT`) for a valid license alongside a readable `db2jcc4.jar`, and copy it as `db2jcc_license_cisuz.jar` for connector upload (outputs to the current directory by default; `-o` target must exist and be writable). |
| `./ifi-reader access-key` | Print the current Reader `ClientId` and `ClientSecret` (sensitive credentials; requires starting Manager once with `TM_ENDPOINTS` first). |
| `./ifi-reader list-members` | List configured TapData Manager endpoint groups and registration/connection status. |
| `./ifi-reader add-member [-accessCode <CODE>] [-publicKeyPath <PEM>] <TM URL...>` | Dynamically add a TapData Manager endpoint group at runtime without restarting. Pass `-accessCode` or `-publicKeyPath` if provided by your TapData administrator; multiple URLs in one call form a single logical TM cluster. |
| `./ifi-reader remove-member <TM URL...>` | Remove one or more retired TapData Manager URLs from the configuration. |

Common global and high-risk options:

| Option | Applies To | Description |
| --- | --- | --- |
| `-f <file>` / `--config <file>` | General | Specify the config file path. Defaults to `$DB2LOGREADER_CONFIG`, then `agent.env` alongside the binary (or `install.env` in an unpacked package for `discover`/`install`/`deploy`). |
| `--timeout <seconds>` | `add-member` / `remove-member` | Timeout waiting for membership changes to take effect. Default: `30`. |
| `--reset-raw` | `deploy` / `install` | **High risk**: Discards the existing IFCID 0306 raw stream instead of continuing it, destroying history required by existing consumers. **Never use for routine cleanup**; use only in an approved maintenance window after confirming history is no longer needed and stopping Manager and Workers cleanly. |

### Capacity Management and Proxy Settings

- **Disk, quota, and retention defaults**: By default, runtime files live under `ZOS_LOG_PATH` (defaults to the install directory), raw segments under `$ZOS_LOG_PATH/r.d` (override with `ZOS_CDC_RAW_PATH`), and capture files under `$ZOS_LOG_PATH/captures` (override with `ZOS_CDC_CAPTURE_ROOT`). Monitor filesystem usage and user quota regularly:

  ```bash
  df -k /u/db2rdr/db2logreader-ifi0306
  du -sk /u/db2rdr/db2logreader-ifi0306 /u/db2rdr/db2logreader-ifi0306/r.d /u/db2rdr/db2logreader-ifi0306/captures
  ```

  Key default capacity behaviors:
  - **Segments and auto-budget**: Default segment size is `64 MiB`. Setting `ZOS_CDC_RAW_RETAIN_BYTES=0` or `ZOS_CDC_RAW_MAX_BYTES=0` **does not mean unlimited disk usage**—the service auto-calculates an upper budget of ~`70%` of filesystem capacity minus the safety reserve (at least `2` segments or `5%` of filesystem capacity, whichever is larger), and remains subject to z/OS user quotas.
  - **Low-space protection**: The default cleanup policy is `alert` (emits alerts when safe pruning is blocked without silently dropping slow consumers). When free space drops below reserve, Reader pauses new reads while preserving its checkpoint; if space remains low past the pause limit (default `1800` seconds), it exits cleanly with return code `40` and does not auto-restart. **Never delete raw, state, or checkpoint files to free space**—expand disk/quota or relocate the runtime directory with your z/OS administrator, then run `./ifi-reader start`.
- **Proxies and load balancers**: If traffic passes through a proxy or load balancer, disable gzip compression and response buffering for binary streaming responses (`application/vnd.tapdata.ifi0306.v2`, `application/octet-stream`), and set idle timeouts higher than the heartbeat and callback intervals.

### Upgrade

1. Upload the new release package to a controlled directory on z/OS and extract it. Back up and verify the following items before upgrading:
   - Stable Manager identity (`AGENT_ID`/`AGENT_NAME`) and generated client credentials;
   - Db2 subsystem (`DB2_SSID`), IFI Plan, Db2 startup libraries (`SDSNEXIT`/`SDSNLOAD`), and Reader APF load library;
   - Configuration files (`install.env`, `agent.env`, `manager.env`), checkpoints, raw streams, and Manager state/audit logs;
   - Pre- and post-upgrade version numbers, JES spool, and Reader stdout/stderr.
2. From the extracted package root (containing `package/` and `install.env`), run `./package/ifi-reader -f install.env deploy`. The installer stops the existing Manager cleanly, updates binaries, and restarts while preserving identity, credentials, and state.
3. Change into `INSTALL_DIR`, run `./ifi-reader validate` and `./ifi-reader status`, and run a test CDC task to verify handshake, committed event delivery, and checkpoint advancement.

:::caution

Never reuse checkpoints or raw streams from one Db2 source identity on a different Db2 source identity.

:::

### Uninstall

Run the standalone uninstall script from the release package with an explicit dedicated install directory (replace the example paths below with your actual paths):

```bash
/u/db2rdr/ifi306-package/ifi-reader-uninstall.sh --install-dir /u/db2rdr/db2logreader-ifi0306
```

The script checks for running Manager and JES Worker instances and prompts for interactive confirmation before stopping services, canceling Reader jobs, and removing binaries, JCL, raw streams, checkpoints, runtime state, and temporary files (config files, regular logs, Reader stdout/stderr, and audit logs are preserved). If confirmation is declined or the command runs in a non-interactive environment, uninstallation is canceled without deleting any files. Back up any needed raw/checkpoint or state data beforehand, never run it on a directory containing unrelated files, and never use uninstall as a substitute for restart.

## Troubleshooting

### Persistent CDC Lag Offset (Clock Sync Check)

If CDC lag stays consistently too high, too low, or negative, it may reflect clock skew between the TapData engine host and z/OS / Db2 rather than real Reader backlog.

1. Within the same time window, capture UTC timestamps on both the TapData engine host and z/OS USS (repeat 2–3 times to distinguish fixed offset from drift):

   ```bash
   date -u '+%Y-%m-%dT%H:%M:%SZ'
   ```

2. If you suspect Db2 subsystem time differs from USS time, have your DBA check Db2 `CURRENT TIMESTAMP` and `CURRENT TIMEZONE` and convert to UTC for comparison.
3. If skew is confirmed, align the hosts using your site's standard time source (such as NTP or STP). Do not adjust the connector **Timezone** setting or edit CDC checkpoints to compensate for host clock skew.

### Common Issues

| Symptom / Signal | Possible Cause | Recommended Action |
| --- | --- | --- |
| `status` shows `stopped` | Manager is not running, or startup validation/encoding check failed | Run `./ifi-reader validate` and `./ifi-reader logs --tail 200`, fix reported issues, then run `./ifi-reader start`. |
| Manager running, but connector cannot connect | Network unreachable, firewall block, mismatched credentials, or unreachable `ADVERTISE_IP` | Verify `ADVERTISE_IP:ADVERTISE_PORT`, TapData-to-z/OS routing and firewall rules, `TM_ENDPOINTS`, and Reader credentials. |
| Reader job exits quickly or fails to become ready | JES/JCL error, missing APF authorization, invalid Db2 load library, or insufficient IFI Plan / `MONITOR2` privileges | Collect the JES Job ID, full JES spool, and `./ifi-reader logs`; have z/OS and Db2 admins verify APF (`./ifi-reader apf`) and IFI grants. |
| `RAW_WRITE_PAUSED`, `RAW_WRITE_ABANDONED` (RC `40`), or low disk space | Runtime directory or user quota fell below reserve, pausing reads or exiting after the 1800 s limit | Check actual paths and user quotas with `df -k` and `du -sk`, expand or relocate the runtime directory, verify source logs still cover the checkpoint, then run `./ifi-reader start` (re-initialize if logs expired). **Never delete raw or checkpoint files**. |
| `RETENTION_BLOCKED` or `RAW_PRUNE_FLOOR_STALE` | A slow consumer is blocking safe pruning, or Manager's prune floor expired | Locate and recover the lagging consumer (or expand storage), or restore Manager health if the floor is stale. Do not delete files manually or skip slow consumers. |
| `CAPABILITIES ... replay_floor=missing` | Reader cannot prove a safe replay/history floor; some recovery and safe-pruning features are inactive | Check BSDS discovery, time anchors, and readable Db2 active log range; do not delete stream files or advance offsets manually. |
| Historical start timestamp rejected / out of range | Requested start time precedes the readable active log range (real-time path does not guarantee archive log scans) | Confirm active log coverage with your DBA and either start from an available position or run a fresh full load. |
| TM status `Offline` or stale | Network interruption between z/OS and TapData Manager, or incorrect URL | Check `TM_ENDPOINTS` (`http://`), routing, firewall rules, `./ifi-reader list-members`, and Manager logs; Manager retries automatically once connectivity returns. |
| Log shows `agent config line has no equals sign` | Config file format or character encoding error | Ensure the file uses strict `KEY=VALUE` format without broken lines or mixed encodings, then run `validate` and restart. |

:::tip

When escalating to TapData Support, collect the TapData task/connection ID, Db2 Location and SSID, `./ifi-reader status` and log output, JES Job ID and full spool, error codes, and timestamps. Redact passwords, Reader Secrets, and other sensitive values before sharing logs.

:::
