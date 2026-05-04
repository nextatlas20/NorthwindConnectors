# Snowflake Warehouse

Mirrors curated warehouse tables into the lake with a nightly incremental
cursor on `_loaded_at`.

## Data handling

Only column metadata, row counts and the curated tables themselves leave the
warehouse. Query text is never stored.
