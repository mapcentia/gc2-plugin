---
name: gc2-views
description: Use when creating, listing or redefining database views or materialized views in GC2 BaaS, or refreshing a materialized view — /api/v4/schemas/{schema}/views, /api/v4/views/refreshes, the getView/postView/patchView and postViewRefresh/getViewRefresh/getViewRefreshes/deleteViewRefresh tools, "the materialized view is empty / cannot be read", REFRESH MATERIALIZED VIEW (CONCURRENTLY), or VIEW_NOT_FOUND / INVALID_DEFINITION / RELATION_EXISTS / MATERIALIZED_VIEW_NOT_REPLACEABLE / NOT_MATERIALIZED / JOB_ACTIVE / JOB_NOT_FOUND errors.
---

# Views and materialized views

Use this skill for the v4 View API: create views and materialized views from a `SELECT`, read and replace their definitions, and refresh materialized views through background jobs. This is **provisioning** (see `gc2-provisioning`) — runtime app code reads a view like any table and must not create one.

## Availability

Local GeoCloud2 `master` as of 2026-12-04 (commit `7c2c1b83`), not pushed and not deployed. MCP tools ship in `@mapcentia/gc2-mcp-server` after 1.2.14. A server without this build answers `404` on the routes. Refresh jobs are run by a cron worker on the server.

**Database owner only**: every route answers `403` `SUPER_USER_ONLY` to a sub-user.

## Views of a schema

| Operation | Route / MCP tool | Result |
|---|---|---|
| Get one, several or all | `GET /api/v4/schemas/{schema}/views[/{view}]` / `getView` — `view` is one name or a comma list; omitted = all, by name | `200`: **one name → object; a list or no name → array**; `404` `VIEW_NOT_FOUND` (unknown schema, or a name that is not a view in it) |
| Create | `POST /api/v4/schemas/{schema}/views`, body = one object or an array / `postView` (argument `requestBody`) | `201` + `Location`; `400` `INVALID_NAME`, `INVALID_DEFINITION`, `INPUT_VALIDATION_ERROR`; `409` `RELATION_EXISTS` |
| Replace the definition | `PATCH /api/v4/schemas/{schema}/views/{view}`, body `{definition}` / `patchView` | `303` + `Location`; `400` `INVALID_DEFINITION`; `404` `VIEW_NOT_FOUND`; `409` `MATERIALIZED_VIEW_NOT_REPLACEABLE` |

View shape: `{name, definition, materialized, populated, _links: {self, table}}`.

- `name`: without schema; letters, digits and underscore, at most 63 characters, not starting with a digit — else `400` `INVALID_NAME`.
- `definition`: **one `SELECT`**, schema-qualify the relations in it (`SELECT gid, name FROM my_schema.my_table`). A second statement is refused, and whatever PostgreSQL rejects comes back as `400` `INVALID_DEFINITION` with PostgreSQL's message. On read it is the definition as PostgreSQL stores it, not the text that was sent.
- `materialized`: boolean, default `false`, **set on create only**.
- `populated` (read-only): `null` for a plain view; for a materialized view `false` until its first refresh has run.
- An array is created **in the order given and in one transaction**: a later view may select from an earlier one, and one failure creates none.
- `patchView` is `CREATE OR REPLACE VIEW`: the new `SELECT` must **keep the existing columns** (same names, types and order); new columns go at the end. Anything else is `400` `INVALID_DEFINITION` — drop and create again instead.
- A **materialized view cannot be redefined** (`409` `MATERIALIZED_VIEW_NOT_REPLACEABLE`): drop it with `deleteTable` and create it again, then refresh.

### What is not here

There is no delete and no rename on these routes. A view is also a relation in the Table API (`_links.table`): **drop with `deleteTable`, rename and comment with `patchTable`**, columns with the column tools, privileges with `patchPrivileges`, layer settings and styling as for any table (`gc2-provisioning`, `gc2-privileges`, `gc2-map-styling`). Dropping a view is a destructive operation under `gc2-rules` — confirm first, and check whether other views select from it.

`postViewBackup` / `postViewRestore` (`/api/v4/views/backup`, `/restore`) are a different, older feature: they store and recreate the view definitions of whole schemas, e.g. around a table rebuild.

## Materialized views: create, refresh, then read

**A materialized view is always created without data.** Until a refresh job has succeeded it cannot be read at all — SQL, WMS and WFS fail on it. The flow is always:

1. `postView` with `materialized: true`.
2. `postViewRefresh` with `{schema, view}`.
3. Poll `getViewRefresh` until `status` is `succeeded` (or `failed` — read `error`).
4. Only then query it, style it or hand it to a client.

Later refreshes are how new data in the underlying tables reaches the view: it is a stored copy, not a live view.

## Refresh jobs

| Operation | Route / MCP tool | Result |
|---|---|---|
| Queue | `POST /api/v4/views/refreshes`, body `{schema, view, concurrently?}` or an array / `postViewRefresh` (argument `requestBody`) | `202` + `Location`, body the job (object) or jobs (array); `404` `VIEW_NOT_FOUND`; `400` `NOT_MATERIALIZED`; `409` `JOB_ACTIVE` |
| Get | `GET /api/v4/views/refreshes/{uuid}` / `getViewRefresh` — one uuid or a comma list | `200` object, or array for a list; `404` `JOB_NOT_FOUND`; `400` `INVALID_REQUEST` (not a uuid) |
| List | `GET /api/v4/views/refreshes` / `getViewRefreshes` — optional `status`, `schema`, `view` | `200` array, newest first; unknown `status` → `400` `INVALID_REQUEST` |
| Cancel | `DELETE /api/v4/views/refreshes/{uuid}` / `deleteViewRefresh` — comma list allowed | `204` cancelled or already finished; `202` a running refresh is being stopped |

Job shape: `uuid`, `schema`, `view`, `concurrently`, `status` (`pending`, `running`, `succeeded`, `failed`, `cancelled`), `stale`, `error`, `username`, `host`, `created`, `started`, `finished`, `heartbeat`, `cancel_requested`, `_links: {self, view}`.

- A refresh can take hours, so the POST only queues it. The cron worker picks a job up **within about a minute** — `pending` for that long is normal.
- **One queued or running refresh per view** (`409` `JOB_ACTIVE`). A list is queued as a whole or not at all.
- `concurrently: true` refreshes without blocking readers (`REFRESH MATERIALIZED VIEW CONCURRENTLY`). PostgreSQL requires a **unique index on the view** and a view that **already holds data** — so the **first refresh cannot be concurrent**. A job that asks for it anyway is queued and then ends `failed` with PostgreSQL's reason in `error`.
- Without `concurrently` the view is locked for reads while the refresh runs.
- `stale: true` is a running job not heard from for five minutes; after ten it is failed with `error` "stale: no heartbeat from <host>". `error` is otherwise PostgreSQL's message or "worker stopped".
- Cancel: a pending job is cancelled at once; a running one is stopped by its run within seconds (`202` — poll until `cancelled`) and **the view keeps the data it had**. A finished job is left as it is; the job row is kept.
- Finished jobs are kept for 30 days by default.

To refresh on a schedule, queue `postViewRefresh` from whatever drives the data change; there is no built-in cron for refreshes in this API.

## Common mistakes

| Mistake | Reality |
|---|---|
| Reading a materialized view right after `postView` | It is created without data and cannot be read; queue `postViewRefresh` and wait for `succeeded` |
| Treating `202` from `postViewRefresh` as "refreshed" | It is only queued; poll `getViewRefresh` |
| `concurrently: true` on the first refresh, or without a unique index | The job ends `failed`; run a plain refresh first and add a unique index |
| Passing `name`/`definition` (or `schema`/`view`) as top-level arguments to `postView` / `postViewRefresh` | The body is one object or an array: pass it as `requestBody` |
| Looking for `deleteView` or a rename on the view routes | Use `deleteTable` / `patchTable` on the same name |
| `patchView` on a materialized view | `409` `MATERIALIZED_VIEW_NOT_REPLACEABLE` — drop, create, refresh |
| `patchView` that drops, renames or retypes a column | `400` `INVALID_DEFINITION` — `CREATE OR REPLACE VIEW` only appends columns |
| Sending two statements, or DDL, as `definition` | One `SELECT` only |
| Expecting one response shape from `getView` / `getViewRefresh` | One name/uuid → object; a comma list (or no name) → array |
| Calling the old `getViews` tool | It never existed in the backend and is gone; use `getView` without a name |
| Having a sub-user create or refresh a view | Owner only: `403` `SUPER_USER_ONLY` |
| Creating views from runtime app code | Provisioning only (`gc2-rules`) |
