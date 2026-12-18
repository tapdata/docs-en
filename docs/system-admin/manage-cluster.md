# Manage Clusters


Through the Cluster Management page, you can view the running status of all components within the current cluster, the number of external connections established, and other information. It also supports management operations.

## Procedure

1. Log in to TapData Platform as a system administrator.

2. In the left navigation bar, select **System** > **Cluster**. The default view is **Cluster View**, where you can see the operational status and connection information of each component.

   You can also start/stop, and restart services. Note that stopping and restarting operations will affect the normal operation of related services, so please operate during maintenance windows or during business off-peak periods.

   ![Cluster Management](../images/manage_cluster_1.png)

3. On this page, choose the following operations according to business needs.

    * Click ![](../images/process_monitor_icon.png) to download the thread resource usage details of the current engine, in JSON format.

    * Click ![](../images/data_source_monitor_icon.png) to download the data source usage details of the current engine, in JSON format.

    * Click ![](../images/cluster_setting_icon.png) to adjust the server name and switch the network card display information.

      :::tip

      Switching the network card display information only changes the IP address display under the server on the Cluster Management page and will not affect functional operation.

      :::

    * Click ![](../images/cluster_add_icon.png) to add custom service monitoring.

4. Click **Component View** in the upper right corner, and the page will display the status information of components by category. Additionally, you can assign different tags to multiple synchronization governance services (Agents). These tags can then be specified when configuring data synchronization or transformation tasks.

    ![Components View](../images/components.png)
    
5. If you have deployed the [Raw Log Parsing Service](../case-practices/best-practice/raw-logs-solution.md), you can click **Log Mining Monitor** to view the resource usage (such as CPU, memory, etc.) of the server where the service is running. This helps you gain a comprehensive understanding of the service’s operational status.

## View Node System Trends on Dashboard

On the **Dashboard** page, the **System Trends** section displays **Throughput (events/sec)** and **API Requests (req/sec)** charts. You can filter the charts by **All nodes** or select a specific node, and switch between quick intervals (`5 minutes`, `1 hour`, `24 hours`, `7 days`) or a **Custom** range of up to 7 days.

![Filter System Trends by node](../images/dashboard_system_trends.png)

:::tip

- Node metrics are attributed to the node where each sample was recorded. Moving a task to another node later does not rewrite its historical attribution, and older samples without node attribution are not backfilled.
- The charts distinguish periods with missing sample coverage from zero throughput, and reflect node-level throughput and API request trends rather than exact per-task CPU or memory accounting.

:::