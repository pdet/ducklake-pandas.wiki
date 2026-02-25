# ducklake-pandas

A pure-Python [Pandas](https://pandas.pydata.org/) integration for [DuckLake](https://ducklake.select/) catalogs — both read and write.

Reads and writes DuckLake metadata directly from SQLite or PostgreSQL (no DuckDB runtime dependency) and scans the underlying Parquet data files through Pandas' native Parquet reader. You get column projection, file pruning via column statistics, and all Pandas optimizations out of the box.

> **This project is a proof of concept.** It was written by [Claude Code](https://docs.anthropic.com/en/docs/build-with-claude/claude-code/overview) (Anthropic's AI coding agent). It is not intended for production use.

## Quick Links

| Page | Description |
|------|-------------|
| [[Architecture]] | Module structure, data flow, metadata schema |
| [[API Reference]] | Complete function signatures and parameters |
| [[Configuration]] | Backends, inlining, partitioning, catalog options |
| [[Examples]] | Code examples for every feature |
| [[DuckDB Interop]] | Cross-tool patterns, column mapping, interop matrix |

## Installation

```bash
pip install ducklake-pandas

# With PostgreSQL support
pip install ducklake-pandas[postgres]
```

**Dependencies:**
- `pandas >= 2.0` and `pyarrow >= 12.0` (runtime dependencies)
- `sqlite3` (Python stdlib — for SQLite catalogs)
- `psycopg2` (optional — for PostgreSQL catalogs)

## Quick Start

### Reading

```python
import pandas as pd
from ducklake_pandas import read_ducklake

# Read a table into a DataFrame
df = read_ducklake("catalog.ducklake", "my_table")

# Select specific columns
df = read_ducklake("catalog.ducklake", "my_table", columns=["x", "y"])

# Time travel
df = read_ducklake("catalog.ducklake", "my_table", snapshot_version=3)
```

### Writing

```python
from ducklake_pandas import write_ducklake

df = pd.DataFrame({"id": [1, 2, 3], "name": ["Alice", "Bob", "Carol"]})
write_ducklake(df, "catalog.ducklake", "users", mode="append")
```

### DDL

```python
from ducklake_pandas import create_ducklake_table, alter_ducklake_add_column

create_ducklake_table("catalog.ducklake", "events", {"ts": "timestamp", "value": "float64"})
alter_ducklake_add_column("catalog.ducklake", "events", "region", "varchar")
```

### Catalog Inspection

```python
from ducklake_pandas import DuckLakeCatalog

catalog = DuckLakeCatalog("catalog.ducklake")
catalog.snapshots()
catalog.table_info()
catalog.table_changes("users", start_version=1, end_version=5)
```

## Feature Summary

### Read Path
- Eager reads via `read_ducklake()` returning `pd.DataFrame`
- Column projection and file pruning via column statistics
- Time travel by snapshot version or timestamp
- Iceberg-compatible positional delete file handling
- Schema evolution (ADD/DROP/RENAME COLUMN)
- Inlined data reads (small tables stored in catalog metadata)
- Partition pruning for identity-transform partitions

### Write Path
- INSERT (append, overwrite, error-on-exists)
- DELETE (predicate-based with position-delete files)
- UPDATE (atomic delete + insert)
- MERGE (upsert with configurable matched/unmatched behavior)
- CREATE TABLE AS (single-snapshot table + data)
- Data inlining (small inserts stored in catalog metadata)
- Partitioned writes (Hive-style directory layout)

### DDL
- CREATE/DROP TABLE, CREATE/DROP SCHEMA
- ADD/DROP/RENAME COLUMN
- SET PARTITIONED BY
- CREATE/DROP VIEW with OR REPLACE
- RENAME TABLE

### Catalog Inspection
- Snapshot history, change data feed
- Per-table storage statistics
- File listing, schema/table enumeration

### Maintenance
- `expire_snapshots` — metadata cleanup
- `vacuum_ducklake` — orphaned Parquet file deletion

### Backends
- SQLite (zero-dependency, via Python stdlib)
- PostgreSQL (via psycopg2)
- Full DuckDB interoperability
