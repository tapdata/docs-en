# Aliyun ADB PostgreSQL



Please follow the instructions below to successfully add and use Aliyun ADB PostgreSQL database in TapData.

## Supported Versions

6.0

## As a Source

```sql
GRANT SELECT ON ALL TABLES IN SCHEMA <schemaname> TO <username>;
```

The above is a basic setting of permissions. Actual scenarios may be more complex.

## As a Target

```sql
GRANT INSERT, UPDATE, DELETE, TRUNCATE ON ALL TABLES IN SCHEMA <schemaname> TO <username>;
```

The above is a basic setting of permissions. Actual scenarios may be more complex.

## Node Advanced Features

When using Aliyun ADB PostgreSQL as a target node in a data replication or transformation task, you can configure **Cascade truncate** (**disabled by default**). When disabled, clearing the target table runs `TRUNCATE` without `CASCADE` and fails if another table references it by foreign key, preventing accidental deletion of child tables written by other tasks. When enabled, TapData runs `TRUNCATE ... CASCADE`, which also empties all child tables referencing the target table by foreign key. Use with caution.