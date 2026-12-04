---
name: gc2-types-formats
description: PostgreSQL and PostGIS type guidance for GC2 BaaS, including SQL parameter casts, type_hints, type_formats, and supported output formats for SQL and JSON-RPC responses.
---

# Types and Formats

Use this skill for SQL typing, RPC type hints, and output format decisions.

## SQL type system baseline

Use PostgreSQL types (including PostGIS-enabled environments).

Common groups:

- Numeric: `smallint`, `integer`, `bigint`, `numeric`, `real`, `double precision`
- Character: `varchar(n)`, `char(n)`, `text`
- Boolean: `boolean`
- JSON: `json`, `jsonb`
- Date/time: `date`, `time`, `timetz`, `timestamp`, `timestamptz`, `interval`
- Range: `int4range`, `int8range`, `numrange`, `daterange`, `tsrange`, `tstzrange`
- Arrays: append `[]` (for example `integer[]`, `text[]`)

## SQL parameter syntax

GC2 uses **PDO-style named parameters** (`:name`). Positional placeholders (`$1`, `$2`, …) are NOT supported and fail with `SQLSTATE[HY093]: Invalid parameter number`.

Pass a single-object `params` array where keys match the placeholder names:

```json
{
  "q": "SELECT * FROM schema.relation WHERE id = :id AND code = :code",
  "params": [{ "id": 42, "code": "A1" }]
}
```

Always cast parameters when types are ambiguous or for JSON-RPC type inference:

```sql
SELECT :name::text, :age::integer, :joined::date
```

## type_hints

Use `type_hints` when server-side inference is ambiguous.

Example:

```json
{ "date": "timestamptz", "days": "integer" }
```

## type_formats

Use `type_formats` to format temporal output columns.

Example:

```json
{ "date": "D M d Y", "time": "H:i:s T" }
```

## Output formats (SQL and JSON-RPC)

Supported through `output_format`:

- Standard: `json`, `geojson`, `csv`, `excel`, `ogr/[format]`
- `csv` and `excel` come **without the geometry columns** unless `geo_format` is set: `wkt` or `geojson` (SQL request field). The other formats always carry geometry as GeoJSON. Older backends accepted `geo_format` and ignored it.
- Streaming: `ndjson`, `ccsv`

Rules:

- Standard formats are single-response and capped at 100000 rows.
- Streaming formats have no row cap and are suitable for large exports/pipelines.
- Default format is `json` with `schema` and `data` fields.