---
name: gc2-map-styling
description: Map view configuration and layer cartography for GC2 BaaS, including per-schema map center/zoom/extent, layers, classes, styles, and labels, MapServer-backed rendering, id round-trip rules, and payload value conventions. Also a layer's QGIS style (qml / use_qml on getLayer/patchLayer: QGIS Server drawing instead of classes, and why class edits then have no effect), the built-in symbols a style can name (getSymbol, /api/v4/symbols) and layer legends with class icons (getLegend, /api/v4/legends).
---

# Map, Layers, Classes, Styles, and Labels

Use this skill when configuring the per-schema map view or the cartographic styling of layers (classes, styles, labels) via MCP tools or the v4 API.

## Availability

The Map API and the granular class/style/label sub-routes live on the GeoCloud2 branch `dev/multiple_styles`. As of 2026-08 they are **not** on production `api.gc2.io`. SDK support: `@mapcentia/gc2-sdk` 0.3.0+ has `provisioning.maps.getMap/patchMap` and the `MapConfig` type.

## Data model

```txt
Map      per-SCHEMA view config (center, zoom, extent, extent_restrict, zoom_restrict) — orthogonal to layers
Layer    one relation, key = schema.table.geometry_column, carries `properties` (def JSON)
 └─ classes[]      one rendering rule each: expression + scale range + sortid
     ├─ styles[]   one symbolizer each (MapServer STYLE parameters)
     └─ labels[]   one text label each (MapServer LABEL parameters)
```

Classes, styles, and labels are converted server-side into a MapServer mapfile; they control WMS/tile rendering. The schema's Map `extent` is also used as the schema bbox in OGC GetCapabilities.

## Map view config

- `GET`/`PATCH /api/v4/map/schema/{schema}` — MCP tools `getMap` / `patchMap`.
- Shape: `{ center: [lon, lat] | null, zoom: number | null, extent: [minx, miny, maxx, maxy] | null, extent_restrict: [minx, miny, maxx, maxy] | null, zoom_restrict: number | null }`.
- `extent_restrict` is the area a client keeps the map within (use it as the map's max bounds) and `zoom_restrict` the lowest zoom that goes with it; both `null` when unset. Same values as v1 `extentrestricts`/`zoomrestricts`. Newer backends only (local GeoCloud2 `master` as of 2026-12-03); an older one does not return the keys.
- Without a token: `GET /api/v4/map/database/{database}/schema/{schema}` — MCP tool `getMapPublic`, SDK `provisioning.maps.getMapPublic(database, schema)` — returns the same shape, read only.
- **CRS is EPSG:4326** (lon/lat). Older copies of the OpenAPI spec say EPSG:3857 — that is outdated; the API surface transforms to/from the 3857 storage at the boundary.
- PATCH is partial: only provided keys are updated; explicit `null` clears a key. Returns `303 See Other` (see `gc2-provisioning` for redirect handling).

### Server settings for a map client (`getOptions`)

`GET /api/v4/options` — MCP tool `getOptions`, SDK `new ServerOptions(client).getOptions()` — returns, **without a token**, what a map client needs before anyone has signed in: `base_layers` (array, each at least `id` and `name`, in the order offered), `map_attribution` (may contain HTML), `sub_domains_for_tiles`, `open_id` (OpenID Connect sign-in: `client_id`, `host`, `auth_uri`, `token_uri`, `logout_uri`, `metadata_uri`, `scope`, `redirect_uris` — never a client secret), `client_keys` (`bing`, `google`, `digital_globe`, `here`) and `host` (the public address of the server — scheme, host name and port, no trailing slash — taken from the server's `host` setting, never from the request; `null` when not set, then keep the address already in use; added on local `master` 2026-12-14, absent on older servers). It is server-wide, not per database, and replaces the script `/api/v1/baselayerjs` for v4 clients. Everything in it is public; a browser may reuse the answer for 5 minutes. A public map page typically starts with `getOptions` + `getMapPublic` + `getMetaDataPublic` (`gc2-privileges`). Newer backends only (local GeoCloud2 `master` as of 2026-12-03).

## Layer endpoints — two edit models

| Model | Route / MCP tool | Semantics |
|---|---|---|
| Atomic configure | `POST /api/v4/layers` / `postLayer` | Sets `properties` and **replaces the entire `classes` array** |
| Layer properties | `PATCH /api/v4/layers/{layer}` / `patchLayer` | Key-merge on the def JSON only (no classes); also takes top-level `qml` / `use_qml` (see "QGIS style (QML) or classes") |
| Granular create | `POST .../classes`, `.../styles`, `.../labels` / `postLayerClass`, `postStyle`, `postLabel` | Additive; body is one object or an array |
| Granular update | `PATCH .../classes/{id}`, etc. / `patchLayerClass`, `patchStyle`, `patchLabel` | Key-merge on that entry |
| Granular delete | `DELETE .../{id}` / `deleteLayerClass`, `deleteStyle`, `deleteLabel` | `{id}` accepts comma-separated ids |

`POST /api/v4/layers` configures **existing** layers (relations already registered); it does not create tables. Preferred bulk workflow: `getLayer` → edit the document locally → one atomic `postLayer`.

## QGIS style (QML) or classes

A layer is drawn **either** by MapServer with its classes, styles and labels, **or** by QGIS Server with a QML (the XML text of a QGIS `.qml` style file). Two top-level fields on the layer resource — next to `name`, `properties` and `classes`, *not* inside `properties` — control it. On GeoCloud2 local `master` (commit `dc08dd47`), **not deployed** as of 2026-11; MCP tools know the fields from `@mapcentia/gc2-mcp-server` 1.2.14+.

| Field | Meaning |
|---|---|
| `qml` | `string \| null` — the stored QML. Storing one does **not** by itself change the drawing |
| `use_qml` | `boolean` — the switch: `true` = QGIS Server with the QML, `false` = MapServer with the classes |

- `getLayer` returns both, for sub-users too. Only **`patchLayer`** writes them (alone or together with `properties`), and only for the **database owner** — a sub-user sending either gets `403 SUPER_USER_ONLY`. `postLayer` does not accept them, although the tool lists them (it shares the `Layer` schema): leave them out there.
- Switching deletes nothing: the QML and the classes both stay stored. `qml: null` or `""` removes the QML and switches `use_qml` off.
- **While `use_qml` is `true`, classes, styles and labels are kept but have no effect on the map**, and `getLegend` gives one entry with `name: null` and a QGIS picture. "I changed the class colour and nothing happened" is expected on such a layer — check `use_qml` with `getLayer` before editing classes, and ask the user before switching it off.
- Layers given a QML in the old admin GUI report `use_qml: true`.
- `patchLayer` errors: `400 INVALID_QML` (not well-formed XML), `400 QML_MISSING` (`use_qml: true` with no QML stored or sent), `400 QML_UNSUPPORTED_GEOMETRY` (not a point, line or polygon layer), `409 EXTERNAL_SOURCE` (the layer is drawn from an external WMS or an uploaded QGIS project).
- **Older servers answer 400 if either field is sent.** Send them only when `getLayer` returned the `qml` key.
- The switch does not clear cached tiles (as for other style changes); `/api/v4/ows` shows it at once — wipe the tileset with `deleteMapcacheTileset` (`gc2-ows`) if tiles must follow.

## Id and round-trip rules

- Ids on classes, styles, and labels are fixed, server-assigned (8 hex chars). Send **new** entries *without* `id` — a client-supplied id on class creation is rejected with 400.
- When using atomic `postLayer`, send **existing ids back unchanged**; entries arriving without id are treated as new and get freshly minted ids (identity cannot be guessed).
- Round-trip unknown keys untouched: legacy classes can carry flat label keys (e.g. a top-level `force`). Do not strip them.

## Value conventions

- Numeric fields are **strings**; empty string `''` means unset. `sortid` is a real integer (convention: steps of 10; defaults to highest existing + 10).
- Colors are hex `#RRGGBB`. Opacity is `'0'`–`'100'`.
- Many style/label numeric fields accept a `[column]` reference for data-driven values (size, angle, offsets).

## Class expressions and label text

- Do **not** use the layer properties `theme_column` (CLASSITEM) and `label_column` (LABELITEM). They are the legacy mechanism and must not be combined with class expressions / label `text` — leave both empty (`''`).
- Classify with a standalone logical MapServer `expression` on each class, and label with the label's `text` expression (e.g. `[name]`).
- Quoting in class expressions depends on the column type:
  - **String columns:** quote *both* sides, including the `[column]` reference: `'[Status]'='Forslag'` (`'string'='string'`).
  - **Numeric columns:** no quotes on either side: `[tal]=1` (`1=1`).
  - **Boolean columns:** compare as a string with the words `true` / `false`: `"[blueflag]"="true"`. MapServer gets the value as the text `true`/`false`, not PostgreSQL's `t`/`f`, so `"[blueflag]"="t"` matches nothing.

## Enum quick reference

| Field | Values |
|---|---|
| style `linecap` | `round` `butt` `square` |
| style `geomtransform` | `bbox` `centroid` `end` `labelpnt` `labelpoly` `start` `vertices` |
| style `symbol` (built-ins) | `triangle` `circle` `square` `star` `hatch1` `dashed1` `arrow` `arrow2` `continue` `dashed-line-short` `dashed-line-long` `dash-dot` `dash-dot-dot` `dot-dot` — not validated; see "Symbols and legends" |
| label `position` | `auto` `ul` `uc` `ur` `cl` `cc` `cr` `ll` `lc` `lr` |
| label `angle` keywords | numeric, `auto`, `auto2`, `follow`, or `[column]` |
| label `fontweight` | `normal` `bold` `italic` `bolditalic` |
| layer `geotype` | `Default` `POINT` `LINE` `POLYGON` |
| layer `format` | `PNG` `jpeg_low` `jpeg_medium` `jpeg_high` |
| layer `cache` | `disk` `sqlite` `mbtiles` `s3` `memcache` (`mbtiles` holds the image tileset only; `.mvt`/`.json` stay in `sqlite`) |

## Symbols and legends

On GeoCloud2 local `master` (commits `fef28f9e`, `21d0c44b`), **not deployed** as of 2026-11 — expect `404`/`406` on other hosts. MCP tools in `@mapcentia/gc2-mcp-server` 1.2.10+. Both are read-only.

**`getSymbol`** — `GET /api/v4/symbols/{name}`. Bearer token; sub-users allowed.

- No name → array of the 14 built-in symbols, in mapfile order. One name → object; comma list → array. Unknown name → `404 SYMBOL_NOT_FOUND`.
- Item: `{name, type: "vector" | "ellipse", filled, points: [[x, y], ...], anchorpoint?: [x, y]}` — enough to draw a preview. `vector`: `points` is an outline (y grows downwards). `ellipse`: the first point is the x/y radius, so `[[1, 1]]` is a circle.
- `dashed1`, `continue`, `dash-dot-dot` and `dot-dot` are the **same ellipse as `circle`**: the dash look comes from the style's `pattern` and `gap`, not from the symbol.
- A style's `symbol` is a free string and is **not limited to this list**: it may also be an http(s) image URL or a `[column]` reference.

**`getLegend`** — `GET /api/v4/legends/database/{database}/{layers}`. Public route like `/api/v4/ows`: Bearer token, HTTP Basic or anonymous (see `gc2-ows` for the access model).

- `{layers}`: comma separated `schema.table`; a bare `schema` means every layer of that schema.
- Always an **array**, also for one layer: `[{id, title, classes: [{name, expression, img}]}]`. `classes` holds the layer's *named* classes in drawing order — an unnamed class gives no legend entry.
- `img` is a base64 PNG (18×12) **without** a `data:` prefix — prepend `data:image/png;base64,` to show it; `null` when it could not be drawn. `name` is `null` for a layer whose legend is one external picture (QGIS project, external WMS, legend URL).
- Layers the caller may not read, or that do not exist, are **left out** and the request still answers `200`. An empty array means "no readable layer among those asked for", not an error. Geofence rules do not affect legends.
- Malformed list → `400 INVALID_REQUEST`; token for another database → `401 TOKEN_DATABASE_MISMATCH`; unknown `{database}` → `404 DATABASE_NOT_FOUND` (unlike unknown layers, which are just left out).
- Replaces the legacy `/api/v1/legend/json` (unchanged). Use it to check what a class edit looks like without rendering a map.

## Scale gates (all "Numeric value stored as a string")

`minscaledenom`/`maxscaledenom` exist at layer, class, and label level; layer-level `label_min_scale`/`label_max_scale` gate all labels. Min = most-zoomed-in bound, max = most-zoomed-out bound.

## Common mistakes

| Mistake | Reality |
|---|---|
| Sending map `center`/`extent` in EPSG:3857 | The surface is EPSG:4326 (lon/lat); 3857 in old spec copies is wrong |
| `postLayer` without existing class/style/label ids | Whole `classes` array is replaced; missing ids are re-minted, breaking references |
| Client-generated ids on new entries | Server assigns ids; class creation with an id returns 400 |
| Numeric values as JSON numbers | Most def/class/style/label numerics are strings; `''` = unset |
| Adding a class via `PATCH /layers/{layer}` | That route key-merges layer properties only; use `postLayerClass` or atomic `postLayer` |
| Editing classes/styles/labels on a layer with `use_qml: true` and expecting the map to change | QGIS Server draws it from the QML; the classes are stored but unused until `use_qml` is `false` |
| Sending `qml`/`use_qml` inside `properties`, or with `postLayer` | Top-level fields, `patchLayer` only, database owner only |
| Stripping unrecognized keys before writing back | Legacy flat keys must round-trip unchanged |
| Setting `theme_column`/`label_column` alongside class expressions or label `text` | The two mechanisms must not be combined — leave both properties empty and use expressions/`text` |
| String expression written `[Status]='Forslag'` | Quote the column reference too for string columns: `'[Status]'='Forslag'`; numeric columns stay unquoted: `[tal]=1` |
| Boolean expression written `"[blueflag]"="t"` (or unquoted `[blueflag]=true`) | Booleans arrive as the strings `true`/`false`: `"[blueflag]"="true"` |

## WMS preview

Preview rendering with `GET /api/v4/ows/schema/{schema}/database/{database}?SERVICE=WMS&...&LAYERS={schema}.{table}`. Since GC2 `cd168572` (`dev/multiple_styles`) this single endpoint serves Bearer, HTTP Basic, and anonymous clients; the old token-only route `/api/v4/ows/schema/{schema}` is **removed**. A Bearer token must match `{database}` — a mismatch returns 401 (OGC ServiceException), never a silent downgrade to anonymous. Binary GetMap responses are a documented SDK gap — use raw HTTP there (see `gc2-runtime-sdk` for the fallback boundary).

Access control for layers and OWS is covered in `gc2-privileges`.
