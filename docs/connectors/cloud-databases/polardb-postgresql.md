# PolarDB PostgreSQL



Please follow the instructions below to successfully add and use PolarDB PostgreSQL databases in TapData Cloud.

## Supported Version

PolarDB PostgreSQL 11

## Prerequisites

### Authorize Database Account (as a source)

```sql
GRANT SELECT ON ALL TABLES IN SCHEMA <schemaname> TO <username>;
```

### Authorize Database Account (as a target)

```sql
GRANT INSERT, UPDATE, DELETE, TRUNCATE ON ALL TABLES IN SCHEMA <schemaname> TO <username>;
```

:::tip

The above are just basic permission settings. The actual scenarios might be more complex.

:::


Please replace `<schemaname>` and `<username>` with the appropriate schema name and username in your actual configuration.

## Node Advanced Features

When using PolarDB PostgreSQL as a target node in a data replication or transformation task, you can configure **Cascade truncate** (**disabled by default**). When disabled, clearing the target table runs `TRUNCATE` without `CASCADE` and fails if another table references it by foreign key, preventing accidental deletion of child tables written by other tasks. When enabled, TapData runs `TRUNCATE ... CASCADE`, which also empties all child tables referencing the target table by foreign key. Use with caution.