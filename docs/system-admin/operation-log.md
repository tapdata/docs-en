# Audit Logs and Operation Log

import Content from '../reuse-content/_enterprise-and-cloud-features.md';

<Content />

TapData logs key user and system actions for security auditing and troubleshooting. Select the tab for your edition below.

```mdx-code-block
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
```

```mdx-code-block
<Tabs className="unique-tabs">
<TabItem value="TapData Enterprise (Audit Logs)" default>
```

In TapData Enterprise, legacy Operation Audit has been upgraded to **Audit Logs**, supporting multi-criteria filtering, redacted change details, and permission-controlled CSV exports.

![Audit Logs](../images/audit_log_list.png)

## View and Search Audit Logs

1. Log in to the TapData platform.
2. In the left navigation bar, select **System** > **Audit Logs** (or jump there from the top-right notification bell popover).
3. By default, the list displays **Time**, **Event type**, **Operator**, **Source**, **Source IP**, **Action**, **Object**, and **Outcome** (sign-in, sign-out, and session expiration events are included).
4. Filter records using the query bar at the top:
   - **Time range**: **Quick range** defaults to **Last 7 days** and supports switching to **Today**, **Last 24 hours**, or a **Custom** range with second-level precision.
   - **Filter criteria**: Filter by **Keyword**, **Event type**, or **Result**, or click **More filters** to narrow by **Source** (UI / API / system task), **Operator**, **Source IP**, **Action**, or **Object**.
   - **Apply and reset**: After changing criteria, click **Search** (or press Enter) to run the query; active filters appear as removable tags. Click **Reset** to restore the default 7-day range, or **Refresh** to reload with the current filters.

## Details, CSV Export, and Credential Masking

- **Audit details drawer**: Click **Details** on a record to open the **Audit details** drawer and view **Event ID**, **Operation ID**, operator name and ID, **Change details** (sensitive fields such as passwords, keys, and certificates show only set, replaced, or cleared rather than their values), and **Operation timeline**. Legacy records missing structured fields are marked accordingly.

  ![Audit details](../images/audit_log_detail.png)

- **Credential protection**:
  - Audit entries and details never record plaintext user access codes, API client secrets, database passwords, or private key contents.
  - Regular list and detail queries mask user access codes and API client secrets by default; viewing or copying credentials requires permission and is recorded in the audit log.
- **Export CSV**: Users granted the separate **Export audit logs** permission under [Manage Roles](manage-role.md) can click **Export CSV** in the upper-right corner to export records matching the active filters.
- **Retention period**: Administrators can adjust [Audit Log Retention Days](other-settings/system-settings.md#log-settings) (`30`–`3650` days, default `90`) under **⚙** > **System Settings** > **Log**.

</TabItem>

<TabItem value="TapData Cloud (Operation Log)">

TapData Cloud uses the operation log to record user actions while using the system. You can view the recent activity log and filter the action log by applying the filter.

## Procedure

1. Log in to TapData Platform as a system administrator.

2. In the left navigation panel, click **Operation log**.

   On this page, you can view the username, operation time, operation object, operation type, and description for each action log. The list can be filtered to quickly locate specific action logs.

   ![](../images/operation_log_en.png)

</TabItem>
</Tabs>
