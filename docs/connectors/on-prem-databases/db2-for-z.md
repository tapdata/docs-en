---
pdkId: db2z
---

# Db2 for z/OS

import Content from '../../reuse-content/_enterprise-features.md';

<Content />

Db2 for z/OS is a relational database that runs on IBM Z mainframes. TapData connects to Db2 for z/OS over DDF using the IBM JCC (Type 4) driver for schema discovery, full snapshot reads, and target writes, and pairs with **Db2LogReader** deployed on z/OS (using Db2 IFCID 0306) to capture committed incremental changes in real time.

```mdx-code-block
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
```

## Supported Versions and Architecture

| Category | Description |
| --- | --- |
| Version | IBM Db2 for z/OS 12, 13 |
| Architecture | No restriction (real-time CDC does not support Data Sharing) |

## Supported Data Types

| Category | Db2 Data Types | Notes |
| --- | --- | --- |
| Integer | SMALLINT, INTEGER, BIGINT | - |
| Exact numeric | DECIMAL, NUMERIC | Target precision and scale must be at least as large as the source |
| Floating-point | REAL, FLOAT, DOUBLE | Validate boundary values against your target type mapping |
| Decimal floating-point | DECFLOAT | Full load only; CDC decoding and target writes are not supported |
| String and graphic | CHAR, VARCHAR, LONG VARCHAR, GRAPHIC, VARGRAPHIC, LONG VARGRAPHIC | Decoded by column CCSID; use CCSID `1208` for Chinese or multilingual text |
| Binary | BINARY, VARBINARY, FOR BIT DATA | CCSID `65535` is read and written as raw bytes without character conversion |
| Date and time | DATE, TIME, TIMESTAMP, TIMESTAMP WITH TIME ZONE | Fractional precision above 9 digits (10–12) is not supported in CDC decoding |
| Large object (LOB) | CLOB, DBCLOB, BLOB | 64 MiB per-value limit in full load; CDC requires **LOB locator lookup** and a primary key, and outputs `NULL` for DELETE and UPDATE before-images |
| Other | XML, ROWID | `XML` supports full load only (64 MiB limit); CDC outputs explicit `ROWID` columns only, and `GENERATED ALWAYS` columns cannot be written explicitly on targets |

## Supported Sync Operations

- **DML**: INSERT, UPDATE, DELETE
- **DDL**:
  - **Source capture**: Add column, alter column attributes, drop table (other schema changes are emitted as unknown DDL events and handled according to your task DDL policy)
  - **Target apply**: Create table, clear table, drop table (only for tables owned by the JDBC account), create index, add column, rename column, alter column attributes (automatic `DROP COLUMN` materialization requiring tablespace REORG is not supported)
- **Views**: Full load only; CDC is not supported (default schema discovery enumerates base tables only; to sync views, select **Custom** under **Include Tables** in connection **Advanced** settings and list the view names explicitly)

:::tip

- As a target, TapData converts insert conflicts to updates (UPSERT-like behavior) by default. Clearing a target table always uses `DELETE FROM` and never implicitly executes `TRUNCATE` or `DROP TABLE`.
- Source DDL takes effect only after the transaction commits. Even if your task DDL policy is set to ignore DDL, the source JDBC account still needs `SELECT` on `SYSIBM.SYSOBDS` so TapData can decode subsequent log records.

:::

## Limitations and Considerations

- Only relational tables and views are supported. TapData does not directly read z/OS sequential datasets, PDS/PDSE, VSAM, IMS, or CICS data.
- TapData nodes require two independent network paths: Db2 DDF (for metadata, full load, and target writes) and the **Db2LogReader** listener on z/OS (for real-time CDC). Prepare and verify network access and permissions for both paths separately.
- The connector bundles the IBM JCC driver, but you must upload a matching z/OS client activation license JAR from your licensed IBM Db2 Connect distribution. Fix Pack licenses often expire after a 90-day trial and are not suitable for long-term production use.
- Real-time CDC reads active logs from a single Db2 member and does not promise archive log scanning. When starting from a specific timestamp, the start time must fall within the currently readable active log range; the actual start position may be slightly earlier and replay a small number of events, so configure idempotent target writes (such as primary-key upserts).
- IFCID 0306 log records carry LOB locators rather than raw LOB bytes. When **LOB locator lookup** is enabled, the connector queries the source base table by primary key after the source transaction commits and before delivering the event downstream (if another update occurs before the lookup, the newer value may be returned). If lookup is disabled and a log record references a LOB, the task fails and keeps its checkpoint instead of silently dropping data.
- Character data is decoded using column-level CCSIDs; use CCSID `1208` for Chinese or Unicode data. The connection **Timezone** setting converts temporal values only and does not adjust host clocks. If incremental lag stays consistently offset, see [Clock Skew Troubleshooting](../../case-practices/best-practice/db2-for-z-log-reader.md#persistent-cdc-lag-offset-clock-sync-check).

## Prerequisites

Before connecting Db2 for z/OS in TapData, prepare your IBM JCC client license and grant the required Db2 account privileges. For real-time incremental sync (CDC), also deploy [Db2LogReader](../../case-practices/best-practice/db2-for-z-log-reader.md) on the z/OS host.

### Prepare the JCC Client License

Obtain a compatible Db2 for z/OS license JAR (such as `db2jcc_license_cisuz.jar`) from your licensed IBM Db2 Connect activation kit or installation media. Db2 Connect 12.1 and later may use different license filenames, so do not rely on the filename alone to verify validity. TapData stages the uploaded license per connector instance and cleans it up when the instance stops—no global `CLASSPATH` setup is required.

If Db2LogReader is already installed on z/OS, you can run `./ifi-reader jcc` to locate, validate, and copy the license file from your local Db2 installation directory. For details, see [Common Management Commands](../../case-practices/best-practice/db2-for-z-log-reader.md#common-management-commands).

### As a Source

1. Confirm with your Db2 administrator that DDF is running, and obtain the **DDF Host**, **DDF Port**, **Db2 Location (DDF Location)** (distinct from SSID or a regular Database name; you can verify it after connecting via `SELECT CURRENT SERVER FROM SYSIBM.SYSDUMMY1`), and **Table Schema (Creator)**.

2. Grant the JDBC account DDF access, `EXECUTE` on the target JCC Package Collection (default `NULLID`), and minimal catalog and table privileges for your sync mode (replace `<SCHEMA>`, `<TABLE>`, and `<JDBC_AUTHID>` with actual values):

   ```mdx-code-block
   <Tabs className="unique-tabs">
   <TabItem value="Full Data Sync" default>
   ```

   ```sql
   -- Grant catalog read privileges for discovering tables, columns, indexes, and pending DDL
   GRANT SELECT ON TABLE SYSIBM.SYSTABLES TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSCOLUMNS TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSDATATYPES TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSINDEXES TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSKEYS TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSPENDINGDDL TO <JDBC_AUTHID>;

   -- Grant read privilege on source tables
   GRANT SELECT ON TABLE <SCHEMA>.<TABLE> TO <JDBC_AUTHID>;
   ```

   </TabItem>
   <TabItem value="Incremental Data Sync">

   In addition to the **Full Data Sync** privileges, complete the following steps:

   1. Enable `DATA CAPTURE CHANGES` (DCC) on each source table:

      ```sql
      ALTER TABLE <SCHEMA>.<TABLE> DATA CAPTURE CHANGES;
      ```

      :::tip

      To let TapData enable `DATA CAPTURE CHANGES` automatically when an incremental task starts, grant `ALTER` on the source tables to the JDBC account and keep **Auto-enable table CDC** enabled on the source node. If your change-control policy requires DBA approval for `ALTER TABLE`, have a DBA run the statement in advance and turn off **Auto-enable table CDC**.

      :::

   2. Grant additional catalog privileges for CDC metadata and historical row layouts:

      ```sql
      -- Query tablespace physical identifiers during CDC startup
      GRANT SELECT ON TABLE SYSIBM.SYSTABLESPACE TO <JDBC_AUTHID>;

      -- Query historical row descriptors for tables that have undergone schema changes
      GRANT SELECT ON TABLE SYSIBM.SYSOBDS TO <JDBC_AUTHID>;
      ```

   3. Deploy and start **Db2LogReader** on the z/OS host. The JDBC account (`<JDBC_AUTHID>`) and the Db2LogReader Worker identity (`ZOS_USER` / `<READER_AUTHID>`) are two separate authorization IDs. Have your Db2 administrator grant the required IFI privileges (`MONITOR2`, IFI Plan execution, and access to Db2 load libraries) to the Reader identity separately:

      ```sql
      -- Grant IFI read privilege to the Db2LogReader Worker identity (separate from the JDBC account)
      GRANT MONITOR2 TO <READER_AUTHID>;
      ```

      For full deployment and verification instructions, see [Deploy Db2 for z/OS Log Reader Service](../../case-practices/best-practice/db2-for-z-log-reader.md).

   </TabItem>
   </Tabs>

### As a Target

1. Confirm the target **DDF Host**, **DDF Port**, **Db2 Location (DDF Location)**, and target **Table Schema (Creator)** with your Db2 administrator, and verify that the target JDBC account has DDF access and `EXECUTE` on the selected JCC Package Collection (default `NULLID`).

2. Grant catalog read, table write, and object management privileges as required by your task (replace `<SCHEMA>`, `<TABLE>`, `<TARGET_DATABASE>`, `<TABLESPACE>`, and `<JDBC_AUTHID>` with actual values):

   ```sql
   -- Grant catalog read privileges for loading target schemas and validating physical models
   GRANT SELECT ON TABLE SYSIBM.SYSTABLES TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSCOLUMNS TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSDATATYPES TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSINDEXES TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSKEYS TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSPENDINGDDL TO <JDBC_AUTHID>;

   -- Grant target DML privileges (SELECT is also required for UPDATE/DELETE predicate columns)
   GRANT INSERT, UPDATE, DELETE, SELECT ON TABLE <SCHEMA>.<TABLE> TO <JDBC_AUTHID>;

   -- Grant database privileges if TapData creates target tables automatically
   -- If Database is left blank to use Db2 implicit storage, consult your DBA about default database grants (such as DSNDB04)
   -- Note: TapData generates explicitly qualified CREATE TABLE "<SCHEMA>"."<TABLE>" statements.
   -- Under Db2 for z/OS authorization rules, if <SCHEMA> differs from <JDBC_AUTHID>, creating tables also requires
   -- matching authorization ID/role or database/system authority (such as DBADM or DBCTRL). Confirm with your DBA.
   GRANT CREATETAB, CREATETS ON DATABASE <TARGET_DATABASE> TO <JDBC_AUTHID>;

   -- Required if Default Table Space or LOB Table Space is explicitly specified
   GRANT USE OF TABLESPACE <TARGET_DATABASE>.<TABLESPACE> TO <JDBC_AUTHID>;

   -- Required for creating secondary or unique indexes (primary keys are created with the table;
   -- creating indexes via a role or implicit qualification may also require CREATEIN on the schema)
   GRANT INDEX ON TABLE <SCHEMA>.<TABLE> TO <JDBC_AUTHID>;

   -- Required for applying column DDL changes (add, rename, or alter column)
   -- Note: Applying DROP TABLE requires table ownership or DBA-approved higher authority.
   -- Automatic DROP COLUMN materialization requiring tablespace REORG is not supported; plan manually with your DBA.
   GRANT ALTER ON TABLE <SCHEMA>.<TABLE> TO <JDBC_AUTHID>;
   ```

### Enable TLS/SSL (Optional)

If Db2 DDF requires TLS/SSL encryption, obtain the Db2 server certificate or CA certificate (PEM format) from your security administrator. When creating the connection, enable **Use SSL**, upload **SSL Certificate (PEM)**, and enter **SSL Certificate Password** (used to protect the Java truststore generated by the connector).

## Connect to Db2 for z/OS

1. Log in to the TapData platform.
2. In the left navigation bar, click **Connections**.
3. Click **Create** on the right side of the page.
4. Search for and select **Db2 for Z**.
5. Configure the connection fields as follows:

   <img src={require('../../images/db2_for_z_connection.png').default} alt="Db2 for z/OS connection example" width="440" />

   - **Connection Settings**
     - **Name**: Enter a unique, descriptive name for the connection.
     - **Type**: Select **Source&Target**, **Source**, or **Target**.
     - **DDF Host**: Enter the Db2 DDF hostname or IP address reachable from TapData nodes.
     - **DDF Port**: Enter the Db2 DDF TCP port. Default: `446`.
     - **Db2 Location (DDF Location)**: Enter the DDF Location of the Db2 subsystem (not `DB2_SSID`, a schema, or a regular database name).
     - **Table Schema (Creator)**: Enter the source or target table Schema / Creator name.
     - **User**, **Password**: Enter the Db2 credentials with the required privileges (see [As a Source](#as-a-source) or [As a Target](#as-a-target)).
     - **Select CDC Reader From The List**: Enabled by default. Configure based on your use case:
       - **CDC Reader**: For real-time CDC, select the registered Reader instance matching the current Db2 Location (requires [Db2LogReader deployment](../../case-practices/best-practice/db2-for-z-log-reader.md)). For full-load-only or target-only connections, keep the switch enabled and leave **CDC Reader** blank (do not turn off the switch, or the connection test will attempt to reach the manual port).
       - **CDC Reader Port**: Used only when **Select CDC Reader From The List** is turned off (manual mode). Default: `9443`. Manual mode reuses **DDF Host**, so that host and port must route to the Reader listener; otherwise, use automatic registration.
       - **Reader Client ID** / **Reader Client Secret**: Required as a pair in manual mode. Run `./ifi-reader access-key` on z/OS to retrieve them (requires starting Manager once with `TM_ENDPOINTS` configured; see [Link the Reader in TapData](../../case-practices/best-practice/db2-for-z-log-reader.md#link-the-reader-in-tapdata)).
     - **JDBC/SQLJ Client License File**: Required. Upload the IBM Db2 for z/OS activation license JAR (see [Prepare the JCC Client License](#prepare-the-jcc-client-license)).
     - **JDBC Package Collection (Collection ID)**: Optional. Default: `NULLID`. Change only if your site binds a custom JDBC Package Collection.
     - **Database**: Optional and blank by default. Specify only when writing to a target database with a DBA-assigned physical Database (not the DDF Location). Leave blank for source-only connections.

   - **Advanced**
     - **Db2 Connection Setup Timeout (seconds)**: Maximum wait time to establish a Db2 connection. Default: `30`.
     - **Maximum Wait for Db2 Response (seconds)**: Maximum wait time for Db2 to return data after connecting. Default: `300` (`0` disables the limit).
     - **Additional Connection Parameters**: Extra JDBC parameters, separated by `&`. Default: `useUnicode=yes&characterEncoding=UTF-8`. Supports `useUnicode`, `characterEncoding`, and `socksNonProxyHosts` (for example, `socksNonProxyHosts=host|*.domain`; CIDR notation is not supported).
     - **Default Table Space**: Optional and blank by default. Used for target table creation; requires **Database** to be set and the tablespace to exist with `USE` granted.
     - **LOB Table Space**: Optional and blank by default. Used when explicitly placing target LOB auxiliary objects; requires **Database** (Db2 manages XML storage automatically).
     - **Use SSL**: Disabled by default. Enable if DDF requires TLS/SSL, then upload **SSL Certificate (PEM)** and set **SSL Certificate Password** (see [Enable TLS/SSL](#enable-tlsssl-optional)).
     - **Timezone**: Blank by default (no conversion; preserves original wall-clock values of timezone-naive date/time columns). When a timezone is selected, the connector reads the Db2 session timezone at startup to convert values (startup fails if the session timezone cannot be read or parsed).
     - **CDC Log Caching**: Enables [shared log mining](../../operational-data-hub/advanced/share-mining.md) so multiple tasks share one incremental log stream, reducing load on the source database. Requires selecting external storage when enabled.
     - **Include Tables**: Default is **All** (loads base tables only). Select **Custom** to specify tables or views to include, separated by commas (`,`).
     - **Exclude Tables**: Enable to exclude specific tables, separated by commas (`,`).
     - **Agent Settings**: Default is automatic platform assignment; you can also assign a specific Agent manually.
     - **Model Load Time**: Refreshes schemas hourly when the source has fewer than 10,000 models, or daily at the configured time when it has more than 10,000 models.
     - **Enable Heartbeat Table**: Available when **Type** is **Source&Target** or **Source**. TapData creates and periodically updates `_tapdata_heartbeat_table` in the source database to monitor connection and task health (requires create-table and write privileges on the source; keep disabled for read-only source accounts). The heartbeat task starts automatically once a sync task using this connection starts.

6. Click **Test**, and once all checks pass, click **Save**.

   :::tip

   Connection testing validates the JCC license, DDF connectivity, a `SYSIBM.SYSDUMMY1` health query, and (when configured) CDC Reader connectivity. After saving, run schema discovery and validate full load, CDC, and target writes on a small set of test tables.

   :::

## Node Advanced Features

When configuring a data replication or transformation task with Db2 for z/OS as the source node, you can adjust the following parameters under **Advanced** > **Data Source**:

![Db2 for z/OS node advanced settings](../../images/db2_for_z_node_advanced_settings.png)

| Setting | Default | Description |
| --- | --- | --- |
| **SQL Execution Timeout (seconds)** | `0` | Limits execution time for supported data-read, row-count, and metadata SQL statements (`0` disables the limit). This is not a network socket timeout and does not cover every SQL statement; configure connection and response timeouts under connection **Advanced** settings. |
| **Auto-enable table CDC** | Enabled | Automatically runs `ALTER TABLE ... DATA CAPTURE CHANGES` on source tables before incremental sync starts (requires table-level `ALTER` privilege). Turn off if a DBA enables DCC in advance. |
| **Maximum Wait for CDC Log Data (seconds)** | `30` | Maximum wait time for a single CDC log read request. Increase based on network latency and task SLA if idle periods trigger read timeouts. |
| **LOB locator lookup** | Disabled | Queries the source base table in batches by primary key after a source transaction commits and before delivering the event downstream to populate INSERT/UPDATE LOB after-values (requires a primary key and increases source query load). |

## Common Questions

- **Q: Why does connection testing or a task fail with error `-4230` or SQLSTATE `42968`?**

  **A:** The JCC client license is missing, invalid, expired, or mismatched with the Db2 for z/OS driver version. Contact your license administrator to obtain and upload a valid z/OS activation license JAR (changing credentials or network settings will not resolve this error).

- **Q: How do I troubleshoot a DDF connection failure?**

  **A:** Have your Db2 administrator check the DDF status, hostname and port, firewall routing, DDF Location (verify with `SELECT CURRENT SERVER FROM SYSIBM.SYSDUMMY1`), credentials, and `EXECUTE` privileges on the configured JCC Package Collection.

- **Q: Why does schema discovery fail even though the connection test passed?**

  **A:** Verify the spelling and case of **Table Schema (Creator)** (unquoted Db2 identifiers default to uppercase) and confirm that the JDBC account has `SELECT` privileges on the required `SYSIBM` catalog tables. See [As a Source](#as-a-source).

- **Q: Why is the CDC Reader list empty when creating a connection?**

  **A:** Confirm that Db2LogReader is running on z/OS, can reach TapData Manager, and is registered with the same source identity as **Db2 Location (DDF Location)**. Run `./ifi-reader status` and `./ifi-reader list-members` in the z/OS installation directory. See [Troubleshooting](../../case-practices/best-practice/db2-for-z-log-reader.md#troubleshooting).

- **Q: Full load succeeds, but CDC receives no events or fails to start. What should I check?**

  **A:** Confirm that `DATA CAPTURE CHANGES` is enabled on the source tables (or that **Auto-enable table CDC** is enabled with `ALTER` granted), that committed transactions exist on the source, and that Db2LogReader connectivity and IFI privileges (such as `MONITOR2`) are properly configured.

- **Q: Why do Chinese or non-ASCII characters appear garbled after sync?**

  **A:** Character columns are decoded according to their column-level CCSID. Have your DBA verify the column CCSID (for example, EBCDIC 37 vs. UTF-8 1208), `HEX(column)`, and standalone JCC query output to confirm the source bytes were written correctly. Use CCSID `1208` for Chinese columns.

- **Q: Why are LOB columns `NULL` in CDC events, or why does the task fail on LOB changes?**

  **A:** IFCID 0306 log records do not contain raw LOB bytes. `NULL` in DELETE events and UPDATE before-images is an expected boundary. To sync LOB after-values on INSERT and UPDATE, ensure source tables have a primary key and enable **LOB locator lookup** on the source node.

## Related Documentation

- [Deploy Db2 for z/OS Log Reader Service](../../case-practices/best-practice/db2-for-z-log-reader.md)
