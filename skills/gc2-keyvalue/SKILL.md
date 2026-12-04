---
name: gc2-keyvalue
description: Use when storing or reading small JSON state (app settings, feature flags, user preferences, drafts, snapshots) in the GC2 BaaS key/value store, or when working with /api/v4/keyvalue endpoints, the Keyvalue SDK class, keys, owner/public flags, paths projection, the prefix filter when listing, or reading a public key without a token (/api/v4/keyvalue/database/{database}/{key}, getKeyvaluePublic).
---

# Key/Value Store

Use this skill for the v4 Keyvalue API (`/api/v4/keyvalue/{key}`): per-database storage of arbitrary JSON under globally unique keys, with an owner/public access model.

## Availability

Lives on the GeoCloud2 branch `dev/multiple_styles` (commits `2213a099`, `3897be13`) and requires the v3 migration run (`GET /api/v3/admin/migrations` adds `owner`/`public` columns to `settings.key_value`). As of 2026-08 it is **not** confirmed on production `api.gc2.io` — assume dev-only. SDK support: `@mapcentia/gc2-sdk` 0.3.0+ (0.2.10+ under the old `@centia-io/sdk` name). The legacy v2 `/api/v2/keyvalue` is unchanged and separate.

## Endpoints and semantics

Token routes (Bearer JWT on every request; one public key can be read without a token, see below). Keys are **globally unique per database** — no schema namespacing, no format rules (SDK URL-encodes).

| Operation | Route / MCP tool | Result |
|---|---|---|
| List all visible keys | `GET /api/v4/keyvalue` / `getKeyvalue` (no key); optional `?prefix=` keeps keys that start with the text | `200`, **plain JSON array** of entries (no wrapper) |
| Get one key | `GET /api/v4/keyvalue/{key}` | `200` entry; `404` `KEY_NOT_FOUND` if absent/not visible |
| Create | `POST .../{key}`, body `{value, public?}` / `postKeyvalue` | `201` + `Location`; `409` `KEY_EXISTS` if key exists |
| Update value and/or public | `PATCH .../{key}`, body `{value?, public?}` / `patchKeyvalue` | `303 See Other` + `Location` (see `gc2-provisioning`) |
| Delete | `DELETE .../{key}` / `deleteKeyvalue` | `204`; `404` if absent/not owned |
| Get one **public** key without a token | `GET /api/v4/keyvalue/database/{database}/{key}` / `getKeyvaluePublic` (`paths` works) | `200` entry; `404` `KEY_NOT_FOUND` if absent **or private**; `404` `DATABASE_NOT_FOUND` |

Entry shape: `{id: int, key, value: <decoded JSON>, owner: string|null, public: bool}`. `value` is arbitrary JSON, required on POST — the spec declares `type: object`, but the server applies no type check, so scalars and arrays round-trip too. There is **no PUT/upsert**: create with POST, update with PATCH (on unknown state: POST, fall back to PATCH on 409). The `201`/`303` bodies are empty; their `Location` is `/api/v4/keyvalue/{key}` — GET it to read the entry back.

## Access model

- `owner` is **always set server-side from the JWT uid** — never send it in the body; ownership never changes.
- Super user: full CRUD on every key. Sub-user: reads own keys + `public: true` keys; creates/updates/deletes **only own** keys (violations surface as `404`, not `403`).
- Legacy rows with `owner IS NULL` are treated as public and super-owned: everyone reads, only the super user modifies.

## Reading without a token (`getKeyvaluePublic`)

`GET /api/v4/keyvalue/database/{database}/{key}` answers in the shape of the token route, for keys with `public: true` (and legacy keys without an owner). A private key is `404` `KEY_NOT_FOUND`, exactly like a missing one. **Keys cannot be listed without a token** and nothing can be written. A token sent along is not looked at, so the MCP tool shows what an anonymous caller gets. Use it for app settings a public page reads before sign-in: create the key with `public: true` (`postKeyvalue`/`patchKeyvalue`). Local GeoCloud2 `master` as of 2026-12-03, not deployed; MCP tool after `@mapcentia/gc2-mcp-server` 1.2.14, SDK 0.3.15+.

## `paths` projection (GET single key only)

`GET .../{key}?paths=user.name,active` returns only the named sub-trees: comma separates paths, dot navigates; the result `value` is keyed by the path strings, e.g. `{"value": {"user.name": "Alice", "active": true}}`. Empty path or segment → `400` `INVALID_PATHS`.

## `prefix` (list only)

`GET /api/v4/keyvalue?prefix=state_snapshot_` lists only the keys that **start with** the text — plain text, not a pattern (no `%`/`*` wildcards). There is still **no `like`/`filter`** (v2 only); anything beyond a prefix is filtered client-side. Same availability as `getKeyvaluePublic`; an older server ignores the parameter and returns every visible key.

## SDK (0.3.0+)

Standalone class, explicit-client pattern: `new Keyvalue(client.http)`. Methods `getKeyvalue()` (list) / `getKeyvalue<T>(key)` / `getKeyvalue(key, paths)` / `postKeyvalue<T>(key, {value, public?})` / `patchKeyvalue<T>(key, {value?, public?})` / `deleteKeyvalue(key)`; from 0.3.15 also `getKeyvalue({prefix})` (filtered list) and `getKeyvaluePublic<T>(database, key, paths?)` (no credentials sent); errors are `CentiaApiError` (`.status`/`.code`). Types: `KeyvalueEntry<T>`, `KeyvalueProjection`.

## Common mistakes

| Mistake | Reality |
|---|---|
| Assuming production availability | dev/multiple_styles + migration required; not confirmed on api.gc2.io |
| PUT or POST to overwrite an existing key | No upsert; POST on existing key → `409` — use PATCH |
| Sending `owner` in the body | Owner comes from the JWT; body allows only `value` and `public` |
| `like=`/`filter=` query params on v4 | v2-only; v4 has `prefix` (starts-with, plain text) — anything else is filtered client-side |
| Listing keys without a token | Not possible; `getKeyvaluePublic` reads one named public key |
| Reading `404` from `getKeyvaluePublic` as "the key is missing" | A private key answers the same `404` — check `public` with the token route |
| Expecting `200` from PATCH | Returns `303 See Other` — disable auto-redirect |
| Expecting `403` when touching another user's key | Non-owned rows are invisible to writes → `404 KEY_NOT_FOUND` |
| Writing Vidi configurations (`configuration_*` keys) through keyvalue | Rows created here get an owner and are invisible to the Configurations API — use `gc2-configurations` |
| Using `@centia-io/sdk` <= 0.2.9 for Keyvalue | The `Keyvalue` class ships in `@mapcentia/gc2-sdk` 0.3.0+ (and `@centia-io/sdk` 0.2.10+) |
