---
name: gc2-search
description: Use when adding or debugging full-text search over a table or view in GC2 BaaS — typeahead/autocomplete, "search as you type", OpenSearch/Elasticsearch, /api/v4/schemas/{schema}/tables/{table}/search, /api/v4/search/settings, the search/searchPost/buildSearchIndex/dropSearchIndex/getSearchSettings/putSearchSettings tools, queued index builds for large relations (/api/v4/search/jobs, postSearchJob/getSearchJob/getSearchJobs/deleteSearchJob), token-less search (/api/v4/search/database/{database}/..., searchPublic/searchPostPublic), the Search SDK class, per-column mapping (elasticsearchtype, analyzer, search_analyzer) in Meta, or INDEX_NOT_FOUND / INDEX_BUILD_ERROR / SEARCH_ERROR / NOT_OWNER / JOB_ACTIVE / JOB_NOT_FOUND / AUTHENTICATION_REQUIRED errors.
---

# Search (OpenSearch index per relation)

Use this skill for the v4 Search API: each table or view can have an OpenSearch index, built from its rows on request and queried with the OpenSearch `_search` syntax. The index is **a copy, not a live view** — it holds the rows as they were at the last build.

## Availability

Typed MCP tools ship in `@mapcentia/gc2-mcp-server` **1.2.7+** (generated from `centia-api.json`); SDK support is `@mapcentia/gc2-sdk` **0.3.5+** (`Search` class). Whether the API is deployed on a given server — including production `api.gc2.io` — is not confirmed here: a `404` on `/api/v4/search/settings` means the server does not have it. Search index jobs and token-less search are newer: local GeoCloud2 `master` as of 2026-12-03, not deployed (the job worker's cron line needs a new image); MCP tools after `@mapcentia/gc2-mcp-server` 1.2.14, SDK `@mapcentia/gc2-sdk` 0.3.15+.

## Endpoints

Bearer token on every request on these routes (anonymous search has its own route, see "Search without a token"). Searching is open to sub-users with **read access to the relation**; building, dropping, the mapping and the analysis settings are for the **database owner only** (`403` `NOT_OWNER`).

| Operation | Route / MCP tool | Result |
|---|---|---|
| Search by query string | `GET /api/v4/schemas/{schema}/tables/{table}/search` / `search` | `200` OpenSearch response |
| Search by query DSL | `POST` same route, body = `_search` body / `searchPost` | `200` OpenSearch response |
| (Re)build the index | `PUT` same route, **no body** / `buildSearchIndex` | `200` `{index, message, errors, errors_in}` |
| Drop the index | `DELETE` same route / `dropSearchIndex` | `200` `{index, dropped}` — the table is untouched |
| Queue a build (large relations) | `POST /api/v4/search/jobs` / `postSearchJob` | `202` job(s) — see "Search index jobs" |
| Search without a token | `GET`/`POST /api/v4/search/database/{database}/schemas/{schema}/tables/{table}` / `searchPublic`, `searchPostPublic` | `200` OpenSearch response |
| Read analysis settings | `GET /api/v4/search/settings` / `getSearchSettings` | `200` `{analysis: {...}}` (the default when none is set) |
| Set analysis settings | `PUT /api/v4/search/settings`, body `{analysis: {...}}` / `putSearchSettings` | `200`, echoes the stored block |

`{table}` takes a table **or a view**. The index is named `<database>_<schema>_<table>`.

## Building the index

`buildSearchIndex` drops any existing index, creates it with the database's analysis settings and a mapping derived from the columns, bulk indexes every row and refreshes — so it is **searchable as soon as the call returns**. It is synchronous — the build happens inside the request: a large relation takes minutes, and the build runs to the end even if the client stops waiting. **For a large relation queue a job instead** (next section): the old index keeps answering until the new one is complete.

- The relation **must have a primary key** (a view: a `gid` column) — it becomes `_id`; otherwise `400` `INDEX_BUILD_ERROR`.
- A build that fails leaves **no index** (searches then answer `404` `INDEX_NOT_FOUND`, never partial results). A relation without rows gives an empty index.
- `409` `JOB_ACTIVE`: a search index job for the relation is queued or running — wait for it or cancel it.
- Check `errors` on the result: `true` means the index exists but some documents failed, listed in `errors_in`. Show `message` ("Indexed N documents") to the user either way.
- Rebuild after the data changes, after a mapping change and after an analysis change — none of them reach an existing index on their own.

## Search index jobs (large relations)

`postSearchJob` queues a build and answers `202` at once; a worker builds the new index **beside the live one** and switches over when every row is in. Searches are answered by the old index meanwhile, and a job that fails or is cancelled leaves search as it was. Database owner only (`403` `SUPER_USER_ONLY`).

| Operation | Route / MCP tool | Result |
|---|---|---|
| Queue | `POST /api/v4/search/jobs`, body `{schema, table}` or an array of them / `postSearchJob` (argument `requestBody`) | `202` job (object for an object, array for an array) |
| List | `GET /api/v4/search/jobs` / `getSearchJobs` — optional `status`, `schema`, `table` filters | `200` array, newest first |
| Get | `GET /api/v4/search/jobs/{uuid}` / `getSearchJob` — one uuid or a comma list | `200` object, or array for a list; `404` `JOB_NOT_FOUND` |
| Cancel | `DELETE /api/v4/search/jobs/{uuid}` / `deleteSearchJob` — comma list allowed | `204` if pending (cancelled outright) or already finished; `202` if running — the worker stops it |

- Job: `uuid`, `schema`, `table`, `index`, `status` (`pending`, `running`, `succeeded`, `failed`, `cancelled`), `indexed` (rows sent so far; the total once succeeded), `errors`/`errors_in` (rejected documents, at most 100), `error` (why it failed), `stale` (running but no heartbeat for 10 minutes — the worker is gone), `created`/`started`/`finished`, `_links.self`.
- **Poll `getSearchJob` until `status` is `succeeded` or `failed`**; show `indexed` as progress. After a `202` cancel the job is not stopped yet — poll until `cancelled`.
- One job per relation at a time: `409` `JOB_ACTIVE`. In an array request every relation is checked before any job is queued (`404` `TABLE_NOT_FOUND`, `400` `INDEX_BUILD_ERROR` for no primary key, `400` `INVALID_REQUEST` for a malformed body).
- Rows changed while a job runs may be missing from the new index.
- A job stuck in `pending` means no worker is running on the server (it is started from cron) — a server-side matter, not something to retry.

## Search without a token

`searchPublic` / `searchPostPublic` are `search` / `searchPost` for anonymous callers: same query, body and answer, with the **database in the path** (`/api/v4/search/database/{database}/schemas/{schema}/tables/{table}`).

- The relation must be readable by anyone: layer authentication `Write` or `None` (`gc2-privileges`); `Read/write` → `403` `AUTHENTICATION_REQUIRED`.
- A geofence deny or limit rule for everyone (`*`) refuses the search with `403` `GEOFENCE_RULES_APPLY` — the index cannot apply a row filter.
- `404`: `DATABASE_NOT_FOUND`, `TABLE_NOT_FOUND` or `INDEX_NOT_FOUND`.
- **A token sent to this route is not looked at**: the MCP tools answer as an anonymous caller even though the server is logged in. Building and dropping stay on the token route.
- Use it for a typeahead in a public map/app without the guest-token flow.

## Documents and field names

Rows are indexed as GeoJSON-like documents: `_source` is `{properties: {<column>: value, ...}, geometry: ...}`. **Every attribute is addressed as `properties.<column>`** — in `q`, in the DSL, in `sort` and in `_source` filters. A bare column name matches nothing.

## Searching

`search` passes the query string to OpenSearch URI search unaltered, so any `_search` URI parameter works: `q` (Lucene syntax), `size` (default 10), `from`, `sort` (`properties.name.keyword:asc`), `_source` (comma list, or `false`), `default_operator` (`AND`/`OR`), `df`. With no parameters every document matches.

`searchPost` passes the body to `_search` unaltered: `query`, `size`, `from`, `sort`, `_source`, `aggs`, `highlight`, and anything else OpenSearch accepts.

```json
{"query": {"match": {"properties.name": "Findme"}}, "sort": [{"properties.name.keyword": "asc"}], "size": 20}
```

The response is the raw OpenSearch one: `hits.total.value`, `hits.hits[]` with `_id`, `_score`, `_source`, and `aggregations` when the query has `aggs`. `_score` is `null` when sorting on something other than the score.

- **`default_operator` and `df` are only valid together with `q`.** Sent alone, OpenSearch answers `400` ("contains unrecognized parameter") — leave them out for a match-all.
- Sort and aggregate text on the **`.keyword`** sub-field (`properties.name.keyword`), not on the text field itself.
- `403` on a search comes in two kinds for sub-users. `INSUFFICIENT_PRIVILEGES`: no read access to the relation (see `gc2-privileges`). `GEOFENCE_RULES_APPLY`: a deny or limit rule applies to the user, and search is refused outright rather than filtered — **retrying gives the same answer**, so tell the user search is unavailable for that table.
- `404` `INDEX_NOT_FOUND` means the relation exists but **no index has been built** — build it (owner) rather than treating it as a missing table. A sub-user cannot build it: to them search is simply not available.
- `400` `SEARCH_ERROR` is a query OpenSearch rejected; its message says why.

## Per-column mapping

The build derives each column's mapping from its PostgreSQL type: text → `text` with a `keyword` sub-field, integers → `integer`/`long`, decimals → `float`/`double`, dates → `date`, point geometry → `geo_point`, other geometry → `geo_shape`. Overrides are laid on top; they live in the relation's Meta, in `elasticsearch`, keyed by column name.

Read them with `getMetaData` (`relations["schema.table"].elasticsearch` — absent when there are none; `.fields` lists the columns) and write them with `patchMetaData`:

```json
{"relations": {"my_schema.poi": {"elasticsearch": {
  "name": {"elasticsearchtype": "text", "analyzer": "auto_complete_analyzer", "search_analyzer": "auto_complete_search_analyzer"},
  "category": {"elasticsearchtype": "keyword"}
}}}}
```

Per-column keys, all optional — leave out what is unset: `elasticsearchtype` (`text`, `keyword`, `integer`, `long`, `float`, `double`, `boolean`, `date`, `geo_point`, `geo_shape`, `ip`), `analyzer` and `search_analyzer` (text only), `index` (boolean; `false` = not searchable), `format` (dates), `null_value`, `fielddata` (boolean), `normalizer`, and `fields` (multi-fields).

- **PATCH replaces the relation's whole `elasticsearch` block.** Always send every column that has overrides, not just the one you changed — the others are lost otherwise. Read, modify, write back.
- Reset one column by sending the block without it; clear everything with `"elasticsearch": {}`.
- Setting `fields` replaces the automatic `keyword` sub-field, so `.keyword` disappears unless you include it yourself (`{"keyword": {"type": "keyword", "ignore_above": 256}}`).
- Old overrides from the v2 GUI may carry `id`, `column` and `type`; the build ignores them — keep them when round-tripping. Their `elasticsearchtype: "string"` and non-boolean `index` values are invalid in current OpenSearch: use `text`/`keyword` and `true`/`false`.
- `patchMetaData` answers `303` with a `Location` header (see `gc2-provisioning`).

## Analysis settings and autocomplete

`getSearchSettings` returns the per-database `settings.analysis` block (`analyzer`, `tokenizer`, `filter`, `char_filter`, `normalizer`). `putSearchSettings` **replaces it wholesale** — read it, add to it, write it all back — and it applies only to indexes built afterwards. A body without an `analysis` object is `400` `INVALID_DATA`.

An analyzer named in a mapping must exist: either a key in `analysis.analyzer` or an OpenSearch built-in (`standard`, `simple`, `whitespace`, `keyword`, `stop`, language analyzers such as `danish` and `english`). An unknown one fails the build with `400` `INDEX_BUILD_ERROR`.

The default block ships `auto_complete_analyzer` (index time, edge n-grams) and `auto_complete_search_analyzer` (search time). Prefix search — "Fin" finding "Findme" — is those two on a text column, then a rebuild:

1. `patchMetaData` with `analyzer: "auto_complete_analyzer"` and `search_analyzer: "auto_complete_search_analyzer"` on the column (plus every other override already there).
2. `buildSearchIndex`.
3. `search` with `q=properties.name:Fin`.

## SDK (0.3.5+)

Explicit-client pattern: `new Search(client)` with a `createCentiaClient(...)` instance, or `new Search(adminClient.http)`. Methods mirror the tools: `search(schema, table, params?)`, `searchPost(schema, table, body)`, `buildSearchIndex(schema, table)`, `dropSearchIndex(schema, table)`, `getSearchSettings()`, `putSearchSettings({analysis})`. From 0.3.15: `searchPublic(database, schema, table, params?)` and `searchPostPublic(database, schema, table, body)` (no credentials sent), and the jobs — `postSearchJob({schema, table} | [...])`, `getSearchJobs({status?, schema?, table?})`, `getSearchJob(uuid | uuids[])`, `deleteSearchJob(uuid | uuids[])` (resolves to `null` on `204`, the stopping info on `202`). Type the hits with `SearchSource<{name: string}>`: `searchPost<SearchSource<Row>>(...)` gives `hit._source.properties.name`. Mapping overrides go through `adminClient.provisioning.metadata.patchMetaData`.

Errors are `CentiaApiError`. The API sends the machine-readable code as `errorCode` next to a numeric `code`; from 0.3.5 the SDK exposes it as `error.code` (`"INDEX_NOT_FOUND"`), and the raw body is in `error.details`.

## Common mistakes

| Mistake | Reality |
|---|---|
| Querying `name:foo` | Attributes live under `properties.` — `properties.name:foo` |
| Expecting new rows to be searchable | The index is a copy; rebuild after data changes |
| Changing a mapping or analyzer and searching again | Nothing changes until `buildSearchIndex` runs |
| Reading `404` `INDEX_NOT_FOUND` as a missing table | The relation exists; its index has not been built |
| PATCHing only the column you changed | PATCH replaces the whole `elasticsearch` block — send every column with overrides |
| PUTting one new analyzer to `/search/settings` | The block is replaced wholesale; read, extend, write back |
| Sending `default_operator` without `q` | OpenSearch rejects it (`400`); only send it with a query string |
| Sorting on a text field | Sort on `properties.<column>.keyword` |
| Setting `fields` and still using `.keyword` | `fields` replaces the automatic sub-field; include `keyword` yourself |
| Polling for `buildSearchIndex` to finish | That build is synchronous; the index is searchable when `PUT` returns. Only jobs (`postSearchJob`) are polled |
| Rebuilding a large relation with `buildSearchIndex` | It drops the live index first and takes minutes; queue `postSearchJob` — the old index answers until the switch |
| Treating `202` from `postSearchJob` as "indexed" | It is only queued; poll `getSearchJob` for `succeeded` |
| Passing `schema`/`table` as top-level arguments to the `postSearchJob` tool | The body is one object or an array: pass it as `requestBody` |
| Expecting `searchPublic` to act as the logged-in user | The token is ignored; a `Read/write` relation answers `403` `AUTHENTICATION_REQUIRED` — use `search` |
| Building an index on a relation without a primary key | `400` `INDEX_BUILD_ERROR` — add a primary key first (a view needs a `gid` column) |
| Retrying a search that answered `403` `GEOFENCE_RULES_APPLY` | An access rule covers the user; search is refused, not filtered — the answer will not change |
| Having a sub-user build or drop | Owner only: `403` `NOT_OWNER`. Sub-users can search relations they can read |
