---
name: gc2-file-import
description: Two-step GC2 file import workflow using MCP tools, covering upload, processing options, validation mode, geospatial projection settings, and supported input formats (GeoJSON, Shapefile, GeoPackage, GML, CSV, Parquet/GeoParquet, MapInfo TAB).
---

# File Import Workflow

Use this skill for importing tabular or geospatial files into GC2.

## Hard rule

Use MCP tools first:

1. `postFileUpload`
2. `postFileProcess`

Do not call raw HTTP import endpoints unless MCP is unavailable.

## Step 1: Upload

Call `postFileUpload` and capture returned file id/name.

## Step 2: Process

Call `postFileProcess` with uploaded file and target schema.

Key options:

- `import`: `false` for validation-only, `true` to commit
- `append`: append to existing table
- `truncate`: clear table before append
- `timestamp`: add timestamp column
- `s_srs` and `t_srs`: source/target projection fallback
- `p_multi`: promote single to multipart geometries
- `x_possible_names` and `y_possible_names`: CSV lon/lat hints

## Validation flow

Run with `import: false`, inspect response, then rerun with `import: true`.

## Supported formats

- GeoJSON (`.geojson`)
- Shapefile zip (`.zip` with sidecar files)
- GeoPackage (`.gpkg`)
- GML (`.gml`)
- CSV (`.csv`)
- Parquet and GeoParquet (`.parquet`)
- MapInfo TAB (`.zip` with the `.tab`, `.dat`, `.map` and `.id` files)

## Parquet and GeoParquet

A `.parquet` file is uploaded and processed like any other: `postFileUpload`, then `postFileProcess` (validate with `import: false` first).

- **GeoParquet** (a Parquet file with `geo` metadata) imports as a spatial layer. The file carries its own CRS, so `s_srs` is normally not needed — it is only the fallback for a file without projection information. The dry run reports what was found: `driver: "Parquet"`, `type` (e.g. `point`), `authStr` (e.g. `EPSG:25832`), `featureCount`.
- **Plain Parquet** (no geometry column) imports as an attribute table: the dry run shows an empty `type` and `authStr: "-"`. `x_possible_names` / `y_possible_names` are **CSV only** — lon/lat columns in a Parquet file are not turned into points. Import the table and build the geometry in SQL afterwards (`ST_SetSRID(ST_MakePoint(lon, lat), 4326)`), or convert the file to GeoParquet first.
- One file is one layer, named after the file unless `table_name` is given. A partitioned dataset (a directory of files) is not one upload: import the first file, then the rest with `append: true` into the same `table_name`.
- Upload the `.parquet` itself, not zipped.
- It depends on the server's GDAL having the Parquet driver (seen on the GeoCloud2 dev image, GDAL 3.12, 2026-12-04). On a server without it the dry run does not come back with `driver: "Parquet"` — then convert to GeoPackage before uploading. Not checked on production `api.gc2.io`.
- To get GeoParquet **out** of GC2, see `gc2-snapshots`; a snapshot file can be imported back this way.

## MapInfo TAB

A TAB table is a set of files (`.tab`, `.dat`, `.map`, `.id`, often `.ind`), like a Shapefile: **zip the whole set and upload the zip**. A `.tab` uploaded on its own fails in the dry run with `error: "Open() failed for ….dat"`.

- The dry run reports `driver: "MapInfo File"`, the geometry `type` and `featureCount`; the layer is named after the `.tab` file.
- **Check `authStr`.** A TAB file describes its projection in MapInfo's own terms, and the dry run often shows `hasWkt: true` with `authStr: "-"` — the projection is known but no EPSG code was recognised. `t_srs` is the fallback target used when no code is available (default `EPSG:4326`), so **set `t_srs` to the EPSG code the table should have** (e.g. `EPSG:25832`) and check the SRID of the imported layer before relying on it.
- A zip with several TAB sets is several layers; `table_name` only works for a single one.
- A TAB table without map objects (no `.map`) imports as an attribute table.
- MapInfo interchange files (`.mif`/`.mid`) in a zip are **not** picked up (the dry run returns an empty list): convert them to TAB or GeoPackage first.
- Text is read as UTF-8 with a LATIN1 fallback; garbled `æøå` means the table uses another charset — convert it first.
- Seen on the GeoCloud2 dev image (GDAL 3.12, 2026-12-04); not checked on production `api.gc2.io`.

## Typical imported table shape

- primary key `gid`
- geometry column `the_geom`
- GiST index on `the_geom`
- inferred field types
- one default class, so the new layer draws in WMS straight away (newer backends): points a `circle` of size 10, polygons a fill and an outline, lines a width of 1, each in a random colour. A layer of mixed geometry gets no class, and appending to an existing table changes no styling. Restyle with `gc2-map-styling`.
