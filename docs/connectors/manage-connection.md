# Manage Connection


TapData saves the connection information for each database using a connection, allowing you to reference it directly when creating data replication/development tasks. This eliminates the need for repetitive configuration and improves the convenience of operation and maintenance. 

This article provides a guide on the common operations for managing connections.

## Procedure

1. Log in to TapData Platform.

2. In the left navigation panel, click **Connections**.

3. Select the actions you want to perform.

   ![](../images/manage_connections.png)

   * **Filter connections**: You can quickly filter connections based on their status, connection type, database type, or search by connection name.
   * **Connection test**: You can test the validity of a connection to check if it is functioning properly. If any abnormalities are found, you can troubleshoot the issue by following the prompts in the dialog box.
   * **Load Schema**: Manually loads database schema information.
   * **Edit**: Modify the name and configuration information of the connection.
   * **Copy**: Quickly clone a connection with the same configuration based on the specified connection.
   * **Delete**: If you no longer need a connection, you can delete it, but keep in mind that it cannot be recovered.

## Create a Connection

Click **Create** in the top-right corner of **Connections** to open the **Choose Data Source Type** dialog. Available options depend on your TapData edition:

![Choose Data Source Type in TapData Enterprise](../images/create_connection_enterprise.png)

- **TapData Enterprise (on-premises)**: Opens the **Recommend** category by default (with left-hand categories **Select All**, **Recommend**, **Database**, **SaaS**, **File**, and **My Data Source**) and lists connectors registered in your environment.
- **TapData Community / TapData Cloud**: Displays the online connector catalog where you can browse, install, and update connectors directly (paid-connector limits still apply in Community Edition), showing card-level download/registration progress and failure details. Before registering a downloaded connector, TapData automatically verifies the `.sha256` checksum published by the configured repository.

## Batch Agent Settings and Task Conflict Handling

You can set the **Agent Settings** policy across one or more connections in bulk and resolve any conflicts with existing tasks before saving.

### Agent Allocation Policies

| Policy | Description | Best For |
| --- | --- | --- |
| **Platform automatic allocation** | Schedules tasks automatically across available Agents based on node status and load | General environments without strict network isolation |
| **User specified manually** | Restricts the connection to one or more manually selected Agent nodes | Isolated hosts or local-file paths accessible only from specific Agents |
| **Assign by tag** | Restricts the connection to Agent nodes carrying specific tags | High-availability groups pinned to a specific network segment |

Task-level Agent selections and connection-level Agent policies are independent. When saving or starting a task, TapData validates that the intersection of allowed Agents between the task and its connections is non-empty.

### Batch Configuration Steps

![Batch Agent Settings](../images/batch_agent_settings.png)

1. On **Connections**, select one or more connections and click **Batch operations** > **Batch Agent Settings** in the bottom bar (you can also update **Agent Settings** on a single connection's edit page).
2. In the **Batch Agent Settings** dialog, choose **Platform automatic allocation**, **User specified manually**, or **Assign by tag**, then confirm.
3. **Resolve task conflicts (if any)**:
   - If the new policy conflicts with tasks using those connections, TapData displays a list of conflicting tasks.
   - Select editable inactive tasks in the list and batch-reassign them to a valid Agent, tag, or platform automatic allocation within their allowed intersection.
   - Save the task changes to run an automatic re-check (or click **Check again**), then save the connection policy.

:::tip

TapData saves task adjustments before applying the connection policy, validates changes against both current and pending connection settings, and never stops or restarts running tasks automatically. If any conflicting task is running, stop it manually first before reassigning or re-checking.

:::





