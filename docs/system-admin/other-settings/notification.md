# Notification and Alert Settings

:::tip

If you are using TapData Cloud, notification messages and configuration entry points are located at the top right of the page. You can set notification rules and alert recipients.

:::

TapData lets you configure alert rules and notification channels under **Alert Settings**, review alert status and delivery logs in **Alert Center**, and connect external platforms through webhooks.

:::note

Starting in TapData 4.25.0, the legacy **Notification Settings** page in TapData Enterprise has been retired and consolidated into **Alert Settings** (visiting the legacy route redirects to **Alert Settings**). Alert and notification history is now unified under **Alert Center** (**Notifications** and **Alerts**) in the left navigation bar.

:::

## <span id="mail-alert">Alert Settings</span>

After logging into the TapData platform, click ![setting_icon](../../images/setting_icon.png) > **Alert Settings** in the top-right corner to configure alert rules, enable switches, **Sending Interval**, and delivery channels (**System Notification** and **Email Notification**) for tasks, nodes, data source monitoring, data validation, and engines.

![Alert Settings](../../images/alert_settings.png)

:::tip

- To update alert rules or recipients for multiple tasks, use the task list. See [Manage Data Replication Tasks](../../data-replication/manage-task.md) or [Manage Data Transformation Tasks](../../data-transformation/manage-task.md).
- To configure per-task recipients for data validation tasks, see [Validate Data Quality](../../operational-data-hub/fdm-layer/validate-data-quality.md).
- For a practical example of email alert setup, see [Send Alerts via Mail](../../case-practices/best-practice/alert-via-qqmail.md).

:::

You can also click **Custom Mail Template** in the top-right corner of the page to customize email subjects and body content.

![Customize Email Template](../../images/alter_email_templates.png)

The subject and body support insertable variables such as `{taskName}` (task name), task description, `{errorTime}` (error time), and `{errorLog}` (error log). You can quickly insert them by clicking the variable names at the bottom of the page.

## Alert Center

Open **Alert Center** in the left navigation bar to inspect **Notifications** and **Alerts** and track each alert from trigger and delivery to recovery or manual closure. You can also click the bell icon in the top-right corner to mark unread notifications as read or jump to all notifications and **Audit Logs**.

### Alerts

Open **Alert Center** > **Alerts** to review alert events across the platform:

![Alerts](../../images/alert_center_alerts.png)

- **Summary cards and filters**: Summary cards at the top track **Alarming**, **Critical/Emergency**, **New Today**, and **Recovered Today** counts. Filter the list by **Alert status** (**All statuses**, **Alerting**, **Recovered**, **Closed**), **Alert Level**, **Object Type**, **Notified**, time range, or task/object name.
- **Alert Details**: Click **Details** on a row to open the **Alert Details** drawer, view **Overview**, **Related Object**, and **Notification Overview** (including email and in-app message delivery counts), and jump directly using **Open Task Monitor**, **Open Alarm Settings**, or **View Notifications**.

  ![Alert Details](../../images/alert_center_alert_detail.png)

- **Read vs. Recovered vs. Closed**:
  - **Read / Unread** tracks whether you have viewed a notification record and does not alter the alert status.
  - **Recovered** indicates that TapData detected the underlying condition has cleared automatically.
  - **Closed** indicates that an authorized user manually stopped tracking the alert and **does not mean the underlying issue has recovered**. Closing an alert is recorded in [Audit Logs](../operation-log.md).

:::tip

In role-based permissions, viewing **Alerts** no longer grants **Close** permission automatically; administrators can grant or revoke **Close** separately under [Manage Roles](../manage-role.md). In addition, re-running a legacy task version may clear archived alert events; when that occurs, notification details explain why and disable the jump link.

:::

### Notifications

Open **Alert Center** > **Notifications** (the default entry when expanding **Alert Center**) to view notification delivery records grouped by alert:

![Notifications](../../images/alert_center_notifications.png)

- **Filter and mark read status**: Switch between the **All**, **Unread**, and **Failed** tabs, filter by time range, **Alert Level**, **Channel** (**In-app message** / **Email**), **Delivery Status**, **Read Status**, or **Recipient**, and select rows to **Mark as read**, **Mark as unread**, or **Mark all as read**.
- **Per-recipient delivery breakdown**: Click **Details** to open the **Notification Details** drawer, review per-batch **Deliveries** showing each channel and recipient's status and failure or skip reason, and jump via **Go to Task** or **View Alert**.

  ![Notification Details](../../images/alert_center_notification_detail.png)

- **Isolated single-recipient failures**: When a delivery batch includes multiple email recipients and the mail server rejects an individual address, TapData marks that address as failed in **Deliveries** without blocking delivery to the remaining valid recipients.

## Webhook Alerts

With the Webhook alert feature (located under **Webhook Alerts** below **Alert Settings** in the settings menu), you can integrate with your alert platform or third-party systems by providing a service URL. Configuring or toggling Webhook alerts requires the **Alert Settings** menu permission.

![Webhook Settings](../../images/webhook_settings.png)
