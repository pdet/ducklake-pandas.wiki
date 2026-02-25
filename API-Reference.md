# API Reference

All functions are importable from `ducklake_pandas`:

```python
from ducklake_pandas import read_ducklake, write_ducklake, DuckLakeCatalog  # etc.
```

---

## Reading

### `read_ducklake`

```python
read_ducklake(
    metadata_path: str,
    table: str,
    *,
    schema: str = "main",
    columns: list[str] | None = None,
    snapshot_version: int | None = None,
    snapshot_time: str | None = None,
    data_path: str | None = None,
) -> pd.DataFrame
```

Read a DuckLake table into a Pandas DataFrame.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `metadata_path` | `str` | required | Catalog path (`.ducklake`/`.db`) or PostgreSQL connection string |
| `table` | `str` | required | Table name |
| `schema` | `str` | `"main"` | Schema name |
| `columns` | `list[str] \| None` | `None` | Columns to select (None = all) |
| `snapshot_version` | `int \| None` | `None` | Read at specific snapshot version |
| `snapshot_time` | `str \| None` | `None` | Read at specific timestamp (ISO format string) |
| `data_path` | `str \| None` | `None` | Override the catalog's data path |

**Returns:** `pd.DataFrame`

**Raises:** `ValueError` if both `snapshot_version` and `snapshot_time` are specified, or table/snapshot not found.

---

## Writing

### `write_ducklake`

```python
write_ducklake(
    df: pd.DataFrame,
    metadata_path: str,
    table: str,
    *,
    schema: str = "main",
    mode: str = "error",
    data_path: str | None = None,
    data_inlining_row_limit: int = 0,
    author: str | None = None,
    commit_message: str | None = None,
) -> None
```

Write a DataFrame to a DuckLake table.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `df` | `pd.DataFrame` | required | Data to write |
| `metadata_path` | `str` | required | Catalog path or PostgreSQL connection string |
| `table` | `str` | required | Table name |
| `schema` | `str` | `"main"` | Schema name |
| `mode` | `str` | `"error"` | `"error"` (fail if exists), `"append"`, or `"overwrite"` |
| `data_path` | `str \| None` | `None` | Override data path |
| `data_inlining_row_limit` | `int` | `0` | Max rows to inline in catalog (0 = disabled) |
| `author` | `str \| None` | `None` | Author recorded in snapshot |
| `commit_message` | `str \| None` | `None` | Commit message recorded in snapshot |

---

### `delete_ducklake`

```python
delete_ducklake(
    metadata_path: str,
    table: str,
    predicate: Callable[[pd.DataFrame], pd.Series],
    *,
    schema: str = "main",
    data_path: str | None = None,
    data_inlining_row_limit: int = 0,
    author: str | None = None,
    commit_message: str | None = None,
) -> int
```

Delete rows matching a predicate. Creates Iceberg-compatible position-delete files. For inlined data, sets `end_snapshot` on matching rows. If no rows match, no snapshot is created.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `predicate` | `Callable[[DataFrame], Series[bool]]` | required | Function that takes a DataFrame and returns a boolean Series — rows where `True` are deleted |

**Returns:** `int` — number of rows deleted.

---

### `update_ducklake`

```python
update_ducklake(
    metadata_path: str,
    table: str,
    updates: dict[str, Any],
    predicate: Callable[[pd.DataFrame], pd.Series],
    *,
    schema: str = "main",
    data_path: str | None = None,
    data_inlining_row_limit: int = 0,
    author: str | None = None,
    commit_message: str | None = None,
) -> int
```

Atomically delete old rows and insert updated rows in a single snapshot.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `updates` | `dict[str, Any]` | required | Column → new value mapping. Values can be literals or `Callable[[DataFrame], Series]` for computed updates |
| `predicate` | `Callable[[DataFrame], Series[bool]]` | required | Rows where `True` are updated |

**Returns:** `int` — number of rows updated.

---

### `merge_ducklake`

```python
merge_ducklake(
    metadata_path: str,
    table: str,
    source_df: pd.DataFrame,
    on: str | list[str],
    *,
    when_matched_update: dict[str, Any] | bool | None = None,
    when_not_matched_insert: bool = True,
    schema: str = "main",
    data_path: str | None = None,
    data_inlining_row_limit: int = 0,
    author: str | None = None,
    commit_message: str | None = None,
) -> tuple[int, int]
```

Merge (upsert) a source DataFrame into a target table. Implemented as delete + insert in a single snapshot.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `source_df` | `pd.DataFrame` | required | Source data |
| `on` | `str \| list[str]` | required | Join key column(s) |
| `when_matched_update` | `dict \| bool \| None` | `None` | `None` = no update, `True` = replace with source, `dict` = specific column updates |
| `when_not_matched_insert` | `bool` | `True` | Insert unmatched source rows |

**Returns:** `tuple[int, int]` — `(rows_updated, rows_inserted)`.

---

### `create_table_as_ducklake`

```python
create_table_as_ducklake(
    df: pd.DataFrame,
    metadata_path: str,
    table: str,
    *,
    schema: str = "main",
    data_path: str | None = None,
    data_inlining_row_limit: int = 0,
    author: str | None = None,
    commit_message: str | None = None,
) -> int
```

Create a new table and insert data in a single snapshot (equivalent to `CREATE TABLE AS SELECT`). Schema is inferred from the DataFrame.

**Returns:** `int` — the new snapshot ID.

**Raises:** `ValueError` if table already exists.

---

## DDL

### `create_ducklake_table`

```python
create_ducklake_table(
    metadata_path: str,
    table: str,
    schema_dict: dict[str, str] | None = None,
    *,
    df: pd.DataFrame | None = None,
    schema: str = "main",
    data_path: str | None = None,
    data_inlining_row_limit: int = 0,
    author: str | None = None,
    commit_message: str | None = None,
) -> int
```

Create a new table. Provide either `schema_dict` (mapping column names to DuckDB type strings like `"int64"`, `"varchar"`, `"timestamp"`) for an empty table, or `df` to create a table with data inferred from the DataFrame.

**Returns:** `int` — table_id (empty table) or snapshot_id (with data).

---

### `alter_ducklake_add_column`

```python
alter_ducklake_add_column(
    metadata_path: str,
    table: str,
    column_name: str,
    dtype: str,
    *,
    default: Any = None,
    schema: str = "main",
    data_path: str | None = None,
    author: str | None = None,
    commit_message: str | None = None,
) -> None
```

Add a column. The `dtype` parameter is a DuckDB type string (e.g., `"varchar"`, `"int64"`, `"boolean"`). Existing rows get `NULL` (or `default` if specified).

---

### `alter_ducklake_drop_column`

```python
alter_ducklake_drop_column(
    metadata_path: str,
    table: str,
    column_name: str,
    *,
    schema: str = "main",
    data_path: str | None = None,
    author: str | None = None,
    commit_message: str | None = None,
) -> None
```

Drop a column from a table. Sets `end_snapshot` on the column definition.

---

### `alter_ducklake_rename_column`

```python
alter_ducklake_rename_column(
    metadata_path: str,
    table: str,
    old_column_name: str,
    new_column_name: str,
    *,
    schema: str = "main",
    data_path: str | None = None,
    author: str | None = None,
    commit_message: str | None = None,
) -> None
```

Rename a column. Creates a `ducklake_name_mapping` entry so old Parquet files are read correctly.

---

### `alter_ducklake_set_partitioned_by`

```python
alter_ducklake_set_partitioned_by(
    metadata_path: str,
    table: str,
    column_names: list[str],
    *,
    schema: str = "main",
    data_path: str | None = None,
    author: str | None = None,
    commit_message: str | None = None,
) -> None
```

Set identity-transform partitioning. Future inserts write one Parquet file per unique partition value combination using Hive-style directory layout.

---

### `drop_ducklake_table`

```python
drop_ducklake_table(
    metadata_path: str,
    table: str,
    *,
    schema: str = "main",
    data_path: str | None = None,
    author: str | None = None,
    commit_message: str | None = None,
) -> None
```

---

### `rename_ducklake_table`

```python
rename_ducklake_table(
    metadata_path: str,
    old_table: str,
    new_table: str,
    *,
    schema: str = "main",
    data_path: str | None = None,
    author: str | None = None,
    commit_message: str | None = None,
) -> None
```

---

### `create_ducklake_schema`

```python
create_ducklake_schema(
    metadata_path: str,
    schema_name: str,
    *,
    data_path: str | None = None,
    author: str | None = None,
    commit_message: str | None = None,
) -> int
```

**Returns:** `int` — the schema_id.

---

### `drop_ducklake_schema`

```python
drop_ducklake_schema(
    metadata_path: str,
    schema_name: str,
    *,
    cascade: bool = False,
    data_path: str | None = None,
    author: str | None = None,
    commit_message: str | None = None,
) -> None
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `cascade` | `bool` | `False` | If `True`, drop all tables first. If `False`, raise if schema has tables. |

---

### `create_ducklake_view`

```python
create_ducklake_view(
    metadata_path: str,
    view_name: str,
    sql: str,
    *,
    schema: str = "main",
    or_replace: bool = False,
    column_aliases: str = "",
    data_path: str | None = None,
    author: str | None = None,
    commit_message: str | None = None,
) -> int
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `sql` | `str` | required | SQL definition of the view |
| `or_replace` | `bool` | `False` | Replace existing view with same name |

**Returns:** `int` — the view_id.

---

### `drop_ducklake_view`

```python
drop_ducklake_view(
    metadata_path: str,
    view_name: str,
    *,
    schema: str = "main",
    data_path: str | None = None,
    author: str | None = None,
    commit_message: str | None = None,
) -> None
```

---

## Maintenance

### `expire_snapshots`

```python
expire_snapshots(
    metadata_path: str,
    *,
    older_than_snapshot: int | None = None,
    keep_last_n: int | None = None,
    data_path: str | None = None,
) -> int
```

Expire old snapshots and clean up associated metadata (snapshot_changes, data files, delete files, stats, and partition value entries whose `end_snapshot` falls in the expired range).

Metadata-only — call `vacuum_ducklake` afterwards to delete orphaned Parquet files.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `older_than_snapshot` | `int \| None` | `None` | Expire snapshots with `id < value` |
| `keep_last_n` | `int \| None` | `None` | Keep N most recent, expire rest |

Cannot combine both parameters.

**Returns:** `int` — number of snapshots expired.

---

### `vacuum_ducklake`

```python
vacuum_ducklake(
    metadata_path: str,
    *,
    data_path: str | None = None,
) -> int
```

Delete orphaned `.parquet` files not referenced by any `ducklake_data_file` or `ducklake_delete_file` entry. Run `expire_snapshots` first.

**Returns:** `int` — number of files deleted.

---

## Catalog Inspection: `DuckLakeCatalog`

```python
class DuckLakeCatalog:
    def __init__(self, path: str | Path, *, data_path: str | Path | None = None): ...
```

Can be used as a context manager. All methods return `pd.DataFrame` unless noted otherwise.

### `snapshots()`

List all snapshots. Columns: `snapshot_id` (int), `snapshot_time` (str), `schema_version` (int).

### `current_snapshot()`

Latest snapshot ID.

**Returns:** `int` (not a DataFrame).

### `list_schemas(snapshot_version=None)`

All schemas. Columns: `schema_id` (int), `schema_name` (str).

### `list_tables(schema="main", snapshot_version=None)`

Tables in a schema. Columns: `table_id` (int), `table_name` (str).

### `table_info(schema="main")`

Per-table storage stats. Columns: `table_name`, `table_id`, `file_count`, `file_size_bytes`, `delete_file_count`, `delete_row_count`.

### `list_files(table, schema="main", snapshot_version=None)`

Data and delete files. Columns: `data_file` (str), `data_file_size_bytes` (int), `delete_file` (str or None), `delete_row_count` (int or None).

### `options()`

Catalog key-value options. Columns: `key` (str), `value` (str).

### `settings()`

Backend type and data path. Columns: `catalog_type` (str), `data_path` (str).

### `table_insertions(table, start_version, end_version, schema="main")`

Rows inserted between two snapshot versions. Returns DataFrame with `snapshot_id` column plus all table columns.

### `table_deletions(table, start_version, end_version, schema="main")`

Rows deleted between two snapshot versions.

### `table_changes(table, start_version, end_version, schema="main")`

Combined insertions and deletions with columns: `snapshot_id`, `change_type` (`"insert"`, `"delete"`, `"update_preimage"`, `"update_postimage"`), plus all table columns.
