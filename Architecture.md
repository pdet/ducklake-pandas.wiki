# Architecture

## Module Map

```
src/ducklake_pandas/
├── __init__.py        Public API — all 20+ functions and DuckLakeCatalog class
├── _backend.py        Backend adapters (SQLite, PostgreSQL)
├── _catalog.py        Metadata reader — snapshots, tables, columns, files, stats
├── _catalog_api.py    DuckLakeCatalog inspection class (change data feed, etc.)
├── _dataset.py        Dataset reader — bridges DuckLake → Pandas DataFrames
├── _schema.py         Type mapping: DuckDB ↔ Pandas (bidirectional)
├── _stats.py          Column statistics for file pruning
└── _writer.py         Catalog writer — tables, data, DDL, views, maintenance
```

## Data Flow

### Read Path

```
User calls read_ducklake("catalog.ducklake", "users")
    │
    ▼
__init__.py: Creates DuckLakeDataset, calls ds.read()
    │
    ▼
_dataset.py: DuckLakeDataset
    │
    ├── schema()        → reads column definitions from catalog
    └── read()          → builds and returns pd.DataFrame
        │
        ├── _catalog.py reads: snapshots, tables, columns, data files,
        │   delete files, partition values, column stats, inlined data
        │
        ├── _stats.py: converts DuckLake min/max stats → statistics DataFrame
        │
        ├── _schema.py: maps DuckDB types → Pandas types (recursive for
        │   LIST, STRUCT, MAP hierarchies)
        │
        └── Reads Parquet files via pd.read_parquet(), applies delete files,
            handles column renames, normalizes struct evolution
    │
    ▼
Returns pd.DataFrame with all requested data
```

### Write Path

```
User calls write_ducklake(df, "catalog.ducklake", "users", mode="append")
    │
    ▼
__init__.py: Creates DuckLakeCatalogWriter context manager
    │
    ▼
_writer.py: DuckLakeCatalogWriter
    │
    ├── _get_latest_snapshot()   → reads current catalog state
    ├── _create_new_snapshot()   → allocates snapshot_id, increments counters
    ├── _write_parquet_file()    → writes data to Parquet, records in catalog
    │   ├── Computes column-level min/max statistics
    │   ├── Handles partitioned writes (one file per partition value combo)
    │   └── Handles data inlining (stores rows in SQL instead of Parquet)
    └── Records snapshot_changes for change data feed
    │
    ▼
_backend.py: executes SQL against SQLite or PostgreSQL
```

## Backend Adapters

The `_backend.py` module provides a unified interface for both backends:

### SQLiteBackend
- Uses Python's built-in `sqlite3`
- `connect()` opens read-only (`?mode=ro` URI)
- `connect_writable()` opens read-write
- Placeholder: `?`
- Booleans: accepts Python `True`/`False` (stored as `1`/`0`)

### PostgreSQLBackend
- Uses `psycopg2` (optional dependency)
- `_PsycopgConnectionWrapper` provides sqlite3-compatible `.execute()` interface
- Read connections: `readonly=True, autocommit=True`
- Write connections: `autocommit=False` (caller manages transactions)
- Placeholder: `%s`
- Booleans: requires native `BOOLEAN` type

### Auto-detection
`create_backend(path)` detects the backend from the connection string:
- Starts with `postgresql://` or `postgres://` → PostgreSQL
- Contains `host=` or `dbname=` (libpq key-value) → PostgreSQL
- Everything else → SQLite file path

## DuckLake Metadata Schema

The catalog database (SQLite or PostgreSQL) contains these tables, all created by DuckDB's DuckLake extension during catalog initialization:

### Core Tables

| Table | Purpose |
|-------|---------|
| `ducklake_snapshot` | Snapshot history — `snapshot_id`, `schema_version`, `snapshot_time` |
| `ducklake_snapshot_changes` | Per-snapshot change log — which tables/schemas were affected |
| `ducklake_table` | Table registry — `table_id`, `table_name`, `schema_id`, `begin/end_snapshot` |
| `ducklake_schema` | Schema registry — `schema_id`, `schema_name`, `begin/end_snapshot` |
| `ducklake_column` | Column definitions — `column_id`, `column_name`, `column_type`, `parent_column` |

### Data Files

| Table | Purpose |
|-------|---------|
| `ducklake_data_file` | Parquet data files — `file_id`, `file_name`, `row_count`, `file_size_bytes` |
| `ducklake_delete_file` | Position-delete files — references rows to exclude from data files |
| `ducklake_file_column_statistics` | Per-column min/max stats per file — enables file pruning |
| `ducklake_partition_column` | Partition key definitions — which columns are partition keys |
| `ducklake_file_partition_value` | Per-file partition values — enables partition pruning |

### Data Inlining

| Table | Purpose |
|-------|---------|
| `ducklake_inlined_data_tables` | Registry of tables using inlined storage |
| `ducklake_inlined_data_{table_id}_{schema_version}` | Dynamic tables containing inlined row data with `row_id`, `begin_snapshot`, `end_snapshot`, plus data columns |

### Views

| Table | Purpose |
|-------|---------|
| `ducklake_view` | View definitions — `view_id`, `view_name`, `sql`, `schema_id`, `begin/end_snapshot` |

### Catalog Metadata

| Table | Purpose |
|-------|---------|
| `ducklake_catalog` | Global counters — `next_catalog_id`, `next_file_id` |
| `ducklake_name_mapping` | Tracks column renames for Parquet file reconciliation |
| `ducklake_options` | Key-value catalog options |
| `ducklake_tag` | Snapshot tags/labels |

## Dataset Reader

The core of the read path is `DuckLakeDataset` in `_dataset.py`. It reads DuckLake metadata from the catalog and constructs a `pd.DataFrame` by reading Parquet data files, applying delete files, and handling schema evolution.

### Key Methods

**`schema()`** — Returns the Pandas schema for the table at the requested snapshot. Walks the column hierarchy to resolve compound types (LIST, STRUCT, MAP).

**`read()`** — Main entry point. Resolves the snapshot, finds data files/delete files, reads Parquet files via `pd.read_parquet()`, applies positional deletes, handles column renames across schema versions, and normalizes struct field evolution.

### Column Rename Handling

When `ALTER TABLE RENAME COLUMN` is used, old Parquet files still have the old physical column name. The rename logic:

1. `_has_renames()` checks if any column_id has multiple distinct names
2. If renames exist, files are grouped by their physical column names via `_group_files_by_rename_map()`
3. Each group is read separately, old-name groups get `.rename()` applied
4. Groups are concatenated into the final DataFrame

### Struct Field Evolution

When struct fields are added, dropped, or renamed via schema evolution, old Parquet files retain the original struct layout. The `_normalize_struct_columns()` function:

1. Detects struct columns with field mismatches between Parquet and current schema
2. Uses snapshot boundary detection to identify renamed fields
3. Normalizes each struct value to match the current schema (adding missing fields as `None`, renaming old fields)

## Column Mapping: `map_by_name`

DuckLake supports multiple column mapping strategies. ducklake-pandas uses `map_by_name` exclusively, which means:

- Parquet files are matched to catalog columns **by column name** (not by field_id)
- This eliminates the need for custom Parquet field_id metadata
- Column renames are tracked in `ducklake_name_mapping` — when reading old files, the dataset knows to look for the old column name

## Schema Evolution

Schema evolution is tracked through snapshot-versioned column definitions:

- **ADD COLUMN**: New `column_id` with `begin_snapshot = current`. Old Parquet files don't have this column — missing columns are filled with `null`.
- **DROP COLUMN**: `end_snapshot` set on the column. Column is excluded from schema at newer snapshots.
- **RENAME COLUMN**: Old column gets `end_snapshot`, new entry created with new name. A `ducklake_name_mapping` entry records old→new for reading old Parquet files.

## Constraints

- Catalog must be initialized by DuckDB first (ducklake-pandas doesn't create the metadata tables)
- Only identity-transform partitioning is supported (no year/month/day/bucket transforms)
- `map_by_name` column mapping only (no field_id-based mapping)
- No concurrent write safety (single-writer assumption)
- PostgreSQL catalogs require `psycopg2` (not `asyncpg` or other drivers)
