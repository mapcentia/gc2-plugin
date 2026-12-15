---
name: gc2-provisioning
description: Provisioning and schema lifecycle guidance for GC2 BaaS, including schema/table/column/index/constraint operations, migration structure, SQL API limits, and destructive-change safety.
---

# Provisioning Rules

Use this skill for schema changes, migrations, seed data, and platform setup.

## Scope

Provisioning includes:

- schemas
- tables
- columns
- indexes
- constraints
- policies
- relations
- relation metadata (titles, descriptions, tags, field aliases; the free-form `properties` follow the fieldsets/fields from `getMetaConfig` — built-ins merged with server-configured custom ones, custom wins per `fieldsetName`)
- seed data
- migrations

Provisioning is not runtime logic.

## Hard rules

- Preferred execution order: MCP tools, then OpenAPI, then docs-backed endpoints.
- Runtime app code must never call provisioning endpoints.
- Schema changes happen only in provisioning/codegen flows.

## Listing schemas and tables efficiently

`getSchema` with `namesOnly=true` returns just names + `_table_count` (tables + views) and is much faster than the full listing — use it to enumerate schemas, then fetch a single schema's tables only when needed. Likewise `getTable` with `namesOnly=true` lists a schema's tables as name + the read-only catalog facts (`_type`, `_events`, `_column_count`) in one catalog query — then `getTable` on one table for its full definition. The `_`-prefixed fields are read-only (server-computed) and always present, also without `namesOnly`; never send them in write bodies.

## Column value lists in metadata (`fields.<column>.properties`)

On the metadata resource (`getMetaData` / `patchMetaData`, and the token-less `getMetaDataPublic`), each column under `relations["schema.table"].fields` has its own `properties`: the values a client offers when the column is edited or filtered. It is **not** the relation's free-form `properties`.

| Form | Meaning |
|---|---|
| `null` | Not set. Send `null` to clear |
| `"*"` | All distinct values of the column |
| `["a", "b"]` | A fixed list of values |
| `{"Label": "value"}` | Label => value |
| `{"_rel": "schema.table", "_value": "column", "_text": "column"}` | Lookup in another relation |

```json
{"relations": {"my_schema.poi": {"fields": {"category": {"properties": ["cafe", "shop"]}}}}}
```

- GET returns one of the same forms; PATCH accepts all of them. Any other string, a number or a boolean → `400 INPUT_VALIDATION_ERROR`.
- The four forms are on GeoCloud2 local `master` as of 2026-12-10, not deployed. **Older servers** (production until then) accept only an object on PATCH — a list, `"*"` and `null` answer `400` — and return `null` for a stored `"*"`. Send the field only when it is to be changed; do not round-trip it.
- The `patchMetaData` tool offers the four forms from `@mapcentia/gc2-mcp-server` 1.2.24+.

## Relation title, abstract, group and tags in metadata

`patchMetaData` sets `title`, `abstract`, `group` and `tags` on a relation (`relations["schema.table"]`).

- **Reuse before inventing:** `getMetaValues` (`GET /api/v4/meta-values`, token required) returns `{ "groups": [...], "tags": [...] }` — the groups and tags in use across every schema of the database, each value once, sorted, no empty values. Call it before setting `group` or `tags` and reuse an existing spelling: groups are stored as written, so `Roads` and `roads` are two groups. A tag may contain a comma.
- The lists include names from schemas the caller has no privileges in; treat them as suggestions, not as a list of what the caller can read.
- **Clearing:** send `null` for `title`, `abstract` or `group` (takes the relation out of its group), and `null` or `[]` for `tags`. `sort_id` has no empty value, `properties` is merged key by key, and `elasticsearch` is cleared with `{}` (`gc2-search`).
- Both are on GeoCloud2 local `master` as of 2026-12-14, not deployed. **Older servers** have no `/api/v4/meta-values` and silently ignore a `null` for these four fields — the old value stays, so read back with `getMetaData` after clearing.
- The `getMetaValues` tool and the nullable fields on `patchMetaData` are in `@mapcentia/gc2-mcp-server` 1.2.25+.

## PATCH returns 303 See Other

All provisioning PATCH endpoints return `303 See Other` with a `Location` header pointing to the updated resource. HTTP clients that automatically follow redirects will receive an unexpected `200 OK` from the subsequent GET instead of the expected `303`.

External clients **must** disable automatic redirect-following:

- `fetch`: `{ redirect: 'manual' }` in `RequestInit`
- `axios`: `{ maxRedirects: 0 }` (catch the resulting error)
- `curl`: omit the `-L` flag
- Postman: disable "Automatically follow redirects" in Settings

The SDK already handles this via `redirect: 'manual'` in all fetch calls.

## SQL dialect and API limits

- SQL dialect is PostgreSQL with PostGIS enabled.
- SQL API accepts only: `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`.
- DDL and transaction control are not accepted by SQL API; use provisioning tools.

## Provisioning output structure

Store artifacts in:

- `provision/`
- `migrations/`
- `schema/plan.json`
- `schema/plan.md`

Example runners:

```sh
npx tsx provision/apply.ts
npx tsx migrations/001_create_tables.ts
```

## Safety for destructive operations

Before destructive operations, present:

- method
- MCP tool or endpoint
- purpose

Proceed only with explicit user confirmation.

Destructive includes:

- `DROP TABLE`
- `TRUNCATE`
- column deletion
- policy overwrite
- `DELETE` without safe filter
- `deleteTable`, `deleteColumn`, `deleteSchema`, `deleteConstraint`, `deleteIndex`

## Project structure target

```txt
src/
  baas/
    client.ts
    http.ts
    types.ts
  features/

provision/
schema/
migrations/
docs/

.env.example
openapi/
vendor/
```