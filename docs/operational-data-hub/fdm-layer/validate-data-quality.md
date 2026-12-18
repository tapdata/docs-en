# Validate Data Quality

Tapdata’s data validation feature helps you ensure data integrity throughout your real-time pipelines. Built on robust in-house technology, it verifies that your replicated data remains consistent between source and target, helping you meet strict production-quality requirements. This guide explains how to configure and manage data validation tasks.

## Background

Maintaining trust in your data is critical—especially when delivering real-time insights or meeting strict compliance requirements. Tapdata’s CDC-powered pipelines deliver high-quality replication to the Platform Cache (FDM Layer), while built-in validation tools ensure your data remains consistent, reliable, and fully traceable at every step.

Tapdata provides a flexible data validation framework that helps you:

- Confidently verify record counts and field-level accuracy between your source systems and the Platform Cache (FDM Layer)
- Quickly detect and analyze discrepancies to support real-time operations
- Configure alerts and outputs to fit your team’s workflow

Whether you’re managing a single replication job or hundreds of pipelines across teams, Tapdata’s validation features give you complete confidence in your data integrity.

## Limitation

Data validation is **not supported** for queue-based sources like Kafka.

## Configure a Validation Task

1. Log in to TapData Platform.

2. In the left sidebar, select **Data Validation**.

3. On the validation page, click the button in the top-right corner to choose your validation type:

   - **Task Consistency Validation**: Use this to validate data consistency for a specific replication task between your source and FDM layer.
   - **Any Table Data Validation**: Use this option to validate data between any two tables you have access to in Tapdata, even if they aren’t linked to a specific replication task. This is useful for ad hoc checks or legacy system comparisons.

4. In the setup page, complete the following fields:

   ![Setting validation Task](../../images/check_data_settings.png)

   - **Choose Task**: Select the replication task you want to validate. Tasks created when syncing to the FDM layer follow the naming pattern `TableName_Clone_To_FDM_<random_suffix>`.
      Tip: You can also see the linked task by clicking the table name within the FDM layer view.
   - **Validation Name**: Enter a meaningful name for your validation task that reflects the business context.
   - **Type**: Choose the validation method that matches your needs:
     - **Count Validation**: Compares row counts only. Fastest, but doesn’t show detailed differences.
     - **All Fields Validation**: Compares all fields row by row. Shows all differences but is slower.
     - **Related Fields Validation**: Compares only key fields that have sortable indexes. Medium speed, good for partial checks.
     - **Hash Validation**: Computes and compares hashes between source and target tables. Faster than row-by-row but only supported for homogeneous data sources.
     - **Custom Query Validation**: Available only for **Any Table Data Validation**. Uses read-only queries to specify the source and target comparison scope, compares fields by single or composite result keys, and supports per-column numeric tolerances. See [Configure Custom Query Validation](#configure-custom-query-validation).
   - **Advanced Configuration (Optional)**: Click **Advanced Settings** to customize:
     - **Result Output**: Choose whether to output all mismatched records or only those missing in the source.
     - **Validation Frequency**: By default, validation runs once. You can schedule repeated validations with a start time, end time, and interval.
     - **Validation Task Alert**: Under **Advanced Configuration**, **Validation task alert** and **Validation alert recipients** let you set task-level notification channels (**System Notification**, **Mail Notification**) and recipients (**Use system default recipients** or **Custom recipients** by **User Groups**, **Users**, or **Emails**; click **View details** to inspect resolved email counts and sources). New **Task Consistency Validation** tasks inherit the linked replication or transformation task's recipients by default, while new **Any Table Data Validation** tasks default to system recipients (switch back to **Use system default recipients** to restore defaults). Execution errors and data differences in the same validation run can trigger notifications independently.

       ![Configure validation alert recipients](../../images/verify_data_alert_receivers.png)
     - **Number of Saved Errors**: Set the maximum number of inconsistent records to save (default is 100, max 10,000). Recommended to use higher limits for better traceability.
     - **Table Configuration**: By default, Tapdata automatically loads the source and target tables from your replication or development task. You can enable **Data Filtering** to validate only a subset of data with custom SQL or aggregation queries. Advanced users can also add **custom JavaScript validation logic**.

5. Click **Save** to add the validation task to your list.
    Then, in the task list, click **Run** next to your new validation task to start validation.

## Manage Validation Results

Click **Result** for a validation task to view its results. If the results show inconsistencies, click **Download** to export the details.

For **Related Fields Validation** or **Hash Validation**, the results page can offer **Data Correction** to repair differences directly and **Generate Recovery SQL** to create SQL for manual repair.

The following example shows results for **Related Fields Validation**.

![Example results for Related Fields Validation](../../images/check_data_result_en.png)

For **Full Table Value Validation** or **Key Field Value Validation**, you can also click **Diff Validation** in the top-right corner to re-run validation only on the previously identified differences, confirming whether they have been resolved.

## Configure Custom Query Validation

To compare multi-table joins, aggregated outputs, or filtered subsets, create an **Any Table Data Validation** task and set **Type** to **Custom Query Validation**.

1. **Write and test source and target queries**:
   - Select **Source Connection** and **Target Connection**, then enter read-only queries under **Read-only SQL**. For example, to compare two order-line rows on PostgreSQL (`ord`, `line`, `amt`, `memo`) where `amt` on row 1 differs by `0.06`:
     - **Source Read-only SQL**:
       ```sql
       SELECT 7 AS ord, 1 AS line, CAST(100.00 AS numeric(12,2)) AS amt, 'A' AS memo
       UNION ALL
       SELECT 7, 2, 100.00, 'B'
       ```
     - **Target Read-only SQL**:
       ```sql
       SELECT 7 AS ord, 1 AS line, CAST(100.06 AS numeric(12,2)) AS amt, 'A' AS memo
       UNION ALL
       SELECT 7, 2, 100.00, 'B'
       ```
   - For relational databases, the read-only SQL statement is passed through to the connector as written. You can set **Query timezone (blank uses connection settings)**, **Timeout per side (seconds)** (default `600`, range `1`–`3600`), **Maximum rows per side** (default `1000`, range `1`–`10000`), and **Ignore column name case** (selected by default).

     ![Custom Query Validation SQL configuration](../../images/verify_data_custom_query.png)

   - For **MongoDB** connections, the editor switches to **Collection** and **MongoDB query (JSON pipeline)**. Enter a read-only JSON aggregation pipeline array (for example, place filter criteria inside a `$match` stage). Shell commands such as `db.collection.find(...)` and JavaScript are not supported. Click **Help** on the right to view supported pipeline stages and operators.

     ![MongoDB aggregation pipeline help](../../images/verify_data_mongo_help.png)

   - Click **Test query** to preview returned columns and verify that both queries run (previews up to 20 rows and does not verify key uniqueness or full result size; re-test after modifying the connection, query, collection, time zone, or column-name case policy).

   :::tip

   During an actual validation run, if either query returns more rows than **Maximum rows per side** (up to `10000`), the validation fails with an error rather than truncating to the first N rows. For larger result sets, narrow each query with a `WHERE` filter, split the check by time or business range, or aggregate in the query before comparing.

   :::

2. **Configure field mappings and result keys**:
   - Under **Field mappings**, set **Source Field Name**, **Target Field Name**, and **Field role** (**Result key**, **Comparison value**, or **Explicitly ignored**). Without a result key, each side may return at most one row. Multi-row results require a unique single or composite result key, every output column must be mapped or explicitly ignored, and at least one comparison column must remain.
   - Following the example above, set `ord` and `line` as a composite **Result key**, and set `amt` and `memo` as **Comparison value** (the screenshot also configures an **Absolute tolerance** of `0.05` on `amt`).

     ![Custom Query Validation field mappings and tolerance](../../images/verify_data_field_mapping.png)

3. **(Optional) Configure numeric tolerance**:
   - You can set **Absolute tolerance** or **Relative tolerance** per finite numeric **Comparison value** column (enter relative tolerance as a ratio, such as `0.01` for `1%`; scientific notation is supported).
   - **Matching rule**: two values match when `|source - target| ≤ max(absolute_tolerance, relative_tolerance × max(|source|, |target|))`.
   - **Example**: with **Absolute tolerance** set to `0.05` on `amt`, source `100.00` matches target values from `99.95` to `100.05`; target `100.06` differs by `0.06` and is reported as a field value difference.
   - **Notes**: leaving tolerance blank uses exact comparison (`NULL` and empty strings are treated as different). Tolerance cannot be set on **Result key** or **Explicitly ignored** columns; result keys always match exact values.

4. **Run and view validation results and matched samples**:
   - Save and run the validation task. After execution finishes, open the details page to inspect **Query execution summary**, summary counts, and field differences grouped by result key.
   - You can also inspect **Results from this comparison** (shows up to 10 matched rows by default, paired by result key with `Exact match` or tolerance match status). If any matched sample row is omitted due to payload size limits, the page displays a notice while all query rows still participate in validation.
   - For the example above, `{"ord":7,"line":2}` matches on `amt` and `memo` under **Results from this comparison**, while `{"ord":7,"line":1}` (`"100.00"` vs `"100.06"`) exceeds the `0.05` tolerance and appears in the difference table below.

     ![Custom Query Validation results](../../images/verify_data_custom_query_result.png)

## FAQ

**Q: Why might my validation task fail or report differences?**
A: See our troubleshooting guide here: [Data Validation FAQs](https://docs.tapdata.net/faq/data-pipeline#check-data).

