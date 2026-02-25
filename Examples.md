# Examples

All examples assume the catalog has been initialized by DuckDB:

```python
import duckdb
con = duckdb.connect()
con.execute("INSTALL ducklake; LOAD ducklake")
con.execute("ATTACH 'ducklake:sqlite:catalog.ducklake' AS lake (DATA_PATH 'data/')")
con.close()
```

---

## Reading Data

### Basic Read

```python
import pandas as pd
from ducklake_pandas import read_ducklake

# Full table read
df = read_ducklake("catalog.ducklake", "users")

# Select specific columns
df = read_ducklake("catalog.ducklake", "users", columns=["id", "name"])
```

### Time Travel

```python
# By snapshot version
df_v3 = read_ducklake("catalog.ducklake", "users", snapshot_version=3)

# By timestamp
df_old = read_ducklake("catalog.ducklake", "users", snapshot_time="2025-06-15T10:00:00")

# Compare two snapshots
old = read_ducklake("catalog.ducklake", "users", snapshot_version=1)
new = read_ducklake("catalog.ducklake", "users")
new_rows = new[~new["id"].isin(old["id"])]  # rows added since v1
```

### Non-default Schema

```python
df = read_ducklake("catalog.ducklake", "events", schema="analytics")
```

---

## Writing Data

### Create and Populate (error mode)

```python
from ducklake_pandas import write_ducklake

df = pd.DataFrame({
    "id": [1, 2, 3],
    "name": ["Alice", "Bob", "Carol"],
    "score": [95.5, 87.3, 92.1],
})

# Creates the table; fails if it already exists
write_ducklake(df, "catalog.ducklake", "students", mode="error")
```

### Append

```python
new_rows = pd.DataFrame({
    "id": [4, 5],
    "name": ["Dave", "Eve"],
    "score": [88.0, 91.5],
})

# Creates table if missing, appends if exists
write_ducklake(new_rows, "catalog.ducklake", "students", mode="append")
```

### Overwrite

```python
replacement = pd.DataFrame({
    "id": [1, 2],
    "name": ["Alice Updated", "Bob Updated"],
    "score": [99.0, 99.0],
})

# Replaces all data (deletes old rows, inserts new)
write_ducklake(replacement, "catalog.ducklake", "students", mode="overwrite")
```

### With Commit Metadata

```python
write_ducklake(
    df, "catalog.ducklake", "users",
    mode="append",
    author="etl-pipeline",
    commit_message="Nightly user sync from CRM"
)
```

---

## Data Inlining

```python
# Small inserts stored in catalog instead of Parquet files
small_batch = pd.DataFrame({"id": [100], "name": ["Zara"], "score": [95.0]})
write_ducklake(
    small_batch, "catalog.ducklake", "students",
    mode="append",
    data_inlining_row_limit=20  # inline if ≤ 20 rows
)

# Larger insert triggers flush of inlined data + new data to Parquet
big_batch = pd.DataFrame({
    "id": list(range(101, 150)),
    "name": [f"Student_{i}" for i in range(101, 150)],
    "score": [80.0 + i % 20 for i in range(49)],
})
write_ducklake(
    big_batch, "catalog.ducklake", "students",
    mode="append",
    data_inlining_row_limit=20  # 49 rows > 20, writes Parquet + flushes inlined
)
```

---

## Deletes

```python
from ducklake_pandas import delete_ducklake

# Delete rows matching a predicate (callable: DataFrame -> Series[bool])
deleted_count = delete_ducklake(
    "catalog.ducklake", "students",
    lambda df: df["score"] < 60.0
)
print(f"Deleted {deleted_count} rows")

# Delete with compound predicates
deleted = delete_ducklake(
    "catalog.ducklake", "events",
    lambda df: (df["region"] == "test") & (df["ts"] < "2025-01-01")
)
```

---

## Updates

```python
from ducklake_pandas import update_ducklake

# Update with literal values
updated = update_ducklake(
    "catalog.ducklake", "students",
    updates={"score": 100.0},
    predicate=lambda df: df["name"] == "Alice"
)

# Update with computed values (callable: DataFrame -> Series)
updated = update_ducklake(
    "catalog.ducklake", "events",
    updates={"amount": lambda df: df["amount"] * 1.1},
    predicate=lambda df: df["region"] == "us"
)
```

---

## Merge (Upsert)

```python
from ducklake_pandas import merge_ducklake

source = pd.DataFrame({
    "id": [1, 2, 999],
    "name": ["Alice v2", "Bob v2", "NewPerson"],
    "score": [100.0, 95.0, 88.0],
})

# Update matched, insert unmatched
rows_updated, rows_inserted = merge_ducklake(
    "catalog.ducklake", "students",
    source, on="id",
    when_matched_update=True,
    when_not_matched_insert=True,
)
print(f"Updated: {rows_updated}, Inserted: {rows_inserted}")

# Update only specific columns on match
rows_updated, rows_inserted = merge_ducklake(
    "catalog.ducklake", "students",
    source, on="id",
    when_matched_update={"score": 99.0},  # only update score
    when_not_matched_insert=True,
)

# Composite key
merge_ducklake(
    "catalog.ducklake", "events",
    source_events, on=["user_id", "event_date"],
    when_matched_update=True,
)
```

---

## CREATE TABLE AS

```python
from ducklake_pandas import create_table_as_ducklake

# Create table with data in a single snapshot
summary = pd.DataFrame({
    "region": ["us", "eu", "apac"],
    "total_sales": [1_000_000, 750_000, 500_000],
})
snapshot_id = create_table_as_ducklake(summary, "catalog.ducklake", "sales_summary")
```

---

## DDL: Table Management

```python
from ducklake_pandas import (
    create_ducklake_table,
    drop_ducklake_table,
    rename_ducklake_table,
)

# Create empty table (uses DuckDB type strings)
create_ducklake_table("catalog.ducklake", "logs", {
    "ts": "timestamp",
    "level": "varchar",
    "message": "varchar",
})

# Rename
rename_ducklake_table("catalog.ducklake", "logs", "event_logs")

# Drop
drop_ducklake_table("catalog.ducklake", "event_logs")
```

---

## DDL: Column Management

```python
from ducklake_pandas import (
    alter_ducklake_add_column,
    alter_ducklake_drop_column,
    alter_ducklake_rename_column,
)

# Add column (existing rows get NULL) — dtype is a DuckDB type string
alter_ducklake_add_column("catalog.ducklake", "users", "email", "varchar")

# Add column with default
alter_ducklake_add_column("catalog.ducklake", "users", "active", "boolean", default=True)

# Rename column
alter_ducklake_rename_column("catalog.ducklake", "users", "email", "contact_email")

# Drop column
alter_ducklake_drop_column("catalog.ducklake", "users", "contact_email")
```

---

## DDL: Schema Management

```python
from ducklake_pandas import create_ducklake_schema, drop_ducklake_schema

# Create schema
create_ducklake_schema("catalog.ducklake", "analytics")

# Create table in custom schema
create_ducklake_table("catalog.ducklake", "metrics", {
    "ts": "timestamp",
    "value": "float64",
}, schema="analytics")

# Drop schema (must be empty)
drop_ducklake_schema("catalog.ducklake", "analytics")

# Drop schema with all tables
drop_ducklake_schema("catalog.ducklake", "analytics", cascade=True)
```

---

## Partitioning

```python
from ducklake_pandas import alter_ducklake_set_partitioned_by, write_ducklake, read_ducklake

# Set partitioning on existing table
alter_ducklake_set_partitioned_by("catalog.ducklake", "events", ["region"])

# Subsequent inserts create partitioned Parquet files
events = pd.DataFrame({
    "region": ["us", "us", "eu", "eu", "apac"],
    "user_id": [1, 2, 3, 4, 5],
    "amount": [100.0, 200.0, 150.0, 300.0, 250.0],
})
write_ducklake(events, "catalog.ducklake", "events", mode="append")
# Creates: data/events/region=us/xxx.parquet, data/events/region=eu/xxx.parquet, etc.

# Reads automatically prune partitions based on file metadata
df = read_ducklake("catalog.ducklake", "events")
us_orders = df[df["region"] == "us"]
```

---

## Views

```python
from ducklake_pandas import create_ducklake_view, drop_ducklake_view

# Create a view
create_ducklake_view(
    "catalog.ducklake", "active_users",
    "SELECT * FROM users WHERE active = true"
)

# Replace existing view
create_ducklake_view(
    "catalog.ducklake", "active_users",
    "SELECT id, name FROM users WHERE active = true AND score > 80",
    or_replace=True
)

# Drop view
drop_ducklake_view("catalog.ducklake", "active_users")
```

> **Note:** Views are metadata-only in DuckLake. ducklake-pandas creates/drops view definitions; querying views requires DuckDB.

---

## Change Data Feed

```python
from ducklake_pandas import DuckLakeCatalog

catalog = DuckLakeCatalog("catalog.ducklake")

# Rows inserted between snapshot 1 and 5
insertions = catalog.table_insertions("users", start_version=1, end_version=5)

# Rows deleted between snapshot 1 and 5
deletions = catalog.table_deletions("users", start_version=1, end_version=5)

# Combined changes with change_type column
changes = catalog.table_changes("users", start_version=1, end_version=5)
print(changes[changes["change_type"] == "insert"])
print(changes[changes["change_type"] == "delete"])
```

---

## Catalog Inspection

```python
from ducklake_pandas import DuckLakeCatalog

catalog = DuckLakeCatalog("catalog.ducklake")

# Snapshot history
print(catalog.snapshots())

# Current snapshot (returns int)
print(catalog.current_snapshot())

# Schemas and tables
print(catalog.list_schemas())
print(catalog.list_tables())
print(catalog.list_tables(schema="analytics"))

# Table storage info
print(catalog.table_info())

# File listing
print(catalog.list_files("users"))

# Catalog settings
print(catalog.options())
print(catalog.settings())
```

---

## Maintenance

```python
from ducklake_pandas import expire_snapshots, vacuum_ducklake

# Step 1: Expire old snapshots (metadata cleanup)
expired = expire_snapshots("catalog.ducklake", keep_last_n=5)
print(f"Expired {expired} snapshots")

# Step 2: Delete orphaned Parquet files (disk cleanup)
deleted = vacuum_ducklake("catalog.ducklake")
print(f"Deleted {deleted} orphaned files")
```

---

## PostgreSQL Backend

```python
PG = "postgresql://user:pass@localhost:5432/mydb"

# All functions work the same way
df = read_ducklake(PG, "users")
write_ducklake(df, PG, "users", mode="append")
delete_ducklake(PG, "users", lambda df: df["id"] == 1)

catalog = DuckLakeCatalog(PG)
print(catalog.snapshots())
```

---

## Full Pipeline Example

```python
import pandas as pd
from ducklake_pandas import (
    write_ducklake,
    read_ducklake,
    alter_ducklake_set_partitioned_by,
    merge_ducklake,
    expire_snapshots,
    vacuum_ducklake,
    DuckLakeCatalog,
)

CATALOG = "catalog.ducklake"

# 1. Initial load
orders = pd.DataFrame({
    "order_id": [1, 2, 3, 4, 5],
    "customer": ["Alice", "Bob", "Carol", "Alice", "Dave"],
    "amount": [100.0, 250.0, 75.0, 300.0, 150.0],
    "region": ["us", "eu", "us", "us", "apac"],
})
write_ducklake(orders, CATALOG, "orders", mode="error")

# 2. Set up partitioning
alter_ducklake_set_partitioned_by(CATALOG, "orders", ["region"])

# 3. Daily incremental merge
daily_orders = pd.DataFrame({
    "order_id": [3, 6],
    "customer": ["Carol", "Eve"],
    "amount": [80.0, 200.0],  # order 3 updated, order 6 is new
    "region": ["us", "eu"],
})
updated, inserted = merge_ducklake(
    CATALOG, "orders", daily_orders, on="order_id",
    when_matched_update=True,
    when_not_matched_insert=True,
)

# 4. Query data
df = read_ducklake(CATALOG, "orders")
us_total = df[df["region"] == "us"]["amount"].sum()

# 5. Inspect changes
catalog = DuckLakeCatalog(CATALOG)
changes = catalog.table_changes("orders", start_version=1, end_version=catalog.current_snapshot())

# 6. Maintenance
expire_snapshots(CATALOG, keep_last_n=10)
vacuum_ducklake(CATALOG)
```
