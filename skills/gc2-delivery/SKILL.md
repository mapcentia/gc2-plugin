---
name: gc2-delivery
description: Delivery and validation checklist for GC2 tasks, including required output sections, MCP tool reference, geospatial mapping library selection, and final self-check criteria.
---

# Delivery Checklist

Use this skill before finalizing GC2-related implementation work.

## Required delivery content

Include:

- setup steps
- env vars used
- install and run commands
- SDK usage explanation
- provisioning steps (if applicable)
- validation steps
- HTTP calls made (without secrets)

## MCP tool reference

Schema and tables:

- `getSchema`, `postSchema`, `patchSchema`, `deleteSchema`
- `getTable`, `postTable`, `patchTable`, `deleteTable`
- `getColumn`, `postColumn`, `patchColumn`, `deleteColumn`
- `getConstraint`, `postConstraint`, `deleteConstraint`
- `getIndex`, `postIndex`, `deleteIndex`
- `getSequence`, `postSequence`, `patchSequence`, `deleteSequence`

Query and API:

- `postSql`, `postSqlNoToken` (no token, anonymous; reads `Write`/`None` layers, writes only `None` layers)
- `postGraphQL`
- `getRpc`, `postRpc`, `patchRpc`, `deleteRpc`
- `postCall`, `postCallDry`, `getTypeScript`

Functions:

- `getFunctions`, `postFunctions`, `patchFunctions`, `deleteFunctions`, `getFunctionTypeScript`
- `invokeFunction` (`async` queues the run), `getInvocations` (all functions, newest first; filter with `function`, `status`, `limit`; summaries without payloads), `getInvocation` (one run with `request`, `response` and `logs`)

Auth and access:

- `postOauth`, `postDevice`, `postGuest`
- `getUser`, `postUser`, `patchUser`, `deleteUsers`
- `getRule`, `postRule`, `patchRule`, `deleteRule`
- `getPrivileges`, `patchPrivileges`
- `getClient`, `postClient`, `patchClient`, `deleteClient`

Metadata:

- `getMetaData`, `patchMetaData`, `getMetaDataPublic` (no token, anonymous view)
- `getMetaValues` (groups and tags in use)

Map client bootstrap (no token):

- `getOptions` (server settings), `getMapPublic` (map view of a schema)

Search:

- `search`, `searchPost`, `buildSearchIndex`, `dropSearchIndex`, `getSearchSettings`, `putSearchSettings`
- Queued index builds: `postSearchJob`, `getSearchJobs`, `getSearchJob`, `deleteSearchJob`
- Token-less: `searchPublic`, `searchPostPublic`

Key/value store:

- `getKeyvalue` (`prefix` when listing), `postKeyvalue`, `patchKeyvalue`, `deleteKeyvalue`; token-less: `getKeyvaluePublic`

Features (GeoJSON by primary key):

- `getFeature`, `postFeature`, `patchFeature`, `deleteFeature`; token-less: `getFeaturePublic`, `postFeaturePublic`, `patchFeaturePublic`, `deleteFeaturePublic`

Views and materialized views:

- `getView`, `postView`, `patchView` (drop/rename with `deleteTable`/`patchTable`)
- Refresh jobs: `postViewRefresh`, `getViewRefreshes`, `getViewRefresh`, `deleteViewRefresh`
- `postViewBackup`, `postViewRestore`

Versioning and workflow:

- `getTable` / `patchTable` (`versioning`, `workflow`)
- `getWorkflowRoles`, `patchWorkflowRoles`, `getWorkflowItem`, `patchWorkflowItem`, `getWorkflowLog`

OGC services:

- `getOws`, `postOws`, `getWfs`, `postWfs`, `getMapcache`, `deleteMapcacheTileset`
- `getOgcLandingPage`, `getOgcConformance`, `getOgcCollections`, `getOgcCollection`, `getOgcItems`, `getOgcItem`, `getOgcCollectionMap`, `getOgcDatasetMap`

Import and misc:

- `postFileUpload`, `postFileProcess`
- `postCommit`
- `getStats`

## Mapping library selection

For map UIs:

- Default to MapLibre GL JS for straightforward map display and interaction.
- Use Leaflet or OpenLayers for advanced interaction or GIS-heavy needs.
- Prefer current docs lookup (for example Context7 MCP when available) before writing mapping code.

## Final self-check

- Used MCP tools where possible.
- Used SDK for runtime JS/TS.
- Kept provisioning separate from runtime.
- Avoided runtime schema changes.
- Used correct auth flow for context.
- Kept secrets out of source control.
- Followed OpenAPI/docs contract where HTTP was used.