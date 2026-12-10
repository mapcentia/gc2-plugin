---
name: gc2-auth-model
description: Authentication policy for GC2 BaaS across browser, backend, CLI, and provisioning contexts, including required SDK flows and environment variable usage. Also the token-exchange grant (RFC 8693) on postOauth: swapping a token from the server's external OpenID provider (e.g. Keycloak) for GC2 tokens — subject_token, subject_token_type, the database/superuser claims, and its invalid_grant / unsupported_grant_type / temporarily_unavailable errors.
---

# Auth Model Policy

Use this skill whenever authentication is implemented or reviewed.

## Identify runtime context

Determine one of:

- browser app (SPA/frontend)
- server/backend/CLI
- provisioning script

## Browser apps

Use SDK OAuth PKCE flow only.

Required SDK classes:

- `CodeFlow` for sign-in/sign-out/callback handling
- `SignUp` for signup redirect flow

Forbidden:

- `GC2_ACCESS_TOKEN` in frontend code
- service tokens in browser app code
- manual OAuth implementation
- provisioning API calls from browser runtime

## Public (anonymous) access without sign-in

When an app must call the API before any user has signed in, use the **guest token flow**: SDK class `GuestFlow` (`POST /api/v4/oauth/guest`; MCP tool `postGuest`).

```ts
import { GuestFlow } from '@mapcentia/gc2-sdk'
const flow = new GuestFlow({ host, clientId, database, clientSecret? })
await flow.signIn()  // stores access/refresh tokens; Sql/Rpc/Gql now run as the default user
flow.signOut()       // clears tokens
```

- Body: `database`, `client_id`, and `client_secret` only when the OAuth client is confidential (public clients omit it).
- No `Authorization` header. Returns the normal OAuth response (`access_token`, `refresh_token`, `token_type: bearer`, `expires_in`), refreshable with the standard refresh flow.
- The token is issued for the database's **default user** (`default_user=true`, see `gc2-privileges`) and carries exactly that user's privileges — the same identity anonymous OGC/OWS requests get.
- Prerequisites: a default user must exist on the database (otherwise 404 `NO_DEFAULT_USER_FOUND`) and an OAuth client must be registered (`postClient`); unknown client → 401 `invalid_grant`, wrong secret → 401 `invalid_client`.
- Use it for read-only/public UIs and for token-only endpoints (GraphQL, RPC, and the token routes of SQL/Feature/Search) that need a bearer even for public data. Where a token-less route exists (below), prefer it: no OAuth client or default user is needed. Never grant the default user write or admin privileges to make a guest app "work".
- In browsers use a **public** client so no secret ships in the bundle; switch to `CodeFlow` once the user signs in.
- Errors are thrown as plain `Error` with status and response body, like the other auth flows — not `CentiaApiError`. `GuestFlow` ships in `@mapcentia/gc2-sdk` 0.3.0+ (0.2.14+ under the old `@centia-io/sdk` name).

### Token-less routes (no sign-in at all)

Newer backends (local GeoCloud2 `master` as of 2026-12-03, not deployed; SDK 0.3.15+) answer some requests with **no token**. The database is in the path, the caller is anonymous — not the default user — and **a token sent along is not looked at**. What is allowed follows each layer's `authentication` level (`gc2-privileges`): `Write` = anyone reads, `None` = anyone reads and writes, `Read/write` = `403` `AUTHENTICATION_REQUIRED`.

| Need | MCP tool / route | Skill |
|---|---|---|
| Server settings (base layers, OIDC sign-in, client keys) | `getOptions` — `/api/v4/options` | `gc2-map-styling` |
| Map view of a schema | `getMapPublic` — `/api/v4/map/database/{database}/schema/{schema}` | `gc2-map-styling` |
| Layer metadata | `getMetaDataPublic` — `/api/v4/meta/database/{database}/{query}` | `gc2-privileges` |
| SQL (read; write on `None` layers) | `postSqlNoToken` — `/api/v4/sql/database/{database}` | below |
| Features by key (read; write on `None` layers) | `*FeaturePublic` — `/api/v4/features/database/{database}/...` | `gc2-feature` |
| Full-text search | `searchPublic`, `searchPostPublic` — `/api/v4/search/database/{database}/...` | `gc2-search` |
| One public key/value entry | `getKeyvaluePublic` — `/api/v4/keyvalue/database/{database}/{key}` | `gc2-keyvalue` |
| Published Vidi configuration | `getPublicConfiguration` | `gc2-configurations` |

`postSqlNoToken` runs the statements anonymously and follows each relation's authentication level, like the token-less Features route and anonymous WFS-T: `None` can be **read and written** (`INSERT`/`UPDATE`/`DELETE` answer `200`), `Write` can be read only, `Read/write` neither. A refusal is `403` with message `Forbidden` and no `errorCode`; unknown database → `404` `DATABASE_NOT_FOUND`. **It is not a read-only route**: a layer set to `None` is open to anonymous SQL writes from anyone who knows the database name, so only use `None` where that is intended and keep everything else on `Write` or `Read/write`. It **no longer runs as the database's default user** — what the default user has been granted is not open here, and no default user is needed (older backends answered `404` `NO_DEFAULT_USER_FOUND` without one). For default-user privileges use the guest token.

## Token exchange: signed in at an external OpenID provider

When the GC2 server is configured with an external OpenID provider (e.g. Keycloak) and the app **already holds a token from that provider**, exchange it for GC2 tokens — no browser round trip, no password, no GC2 session. `POST /api/v4/oauth` (MCP tool `postOauth`), RFC 8693:

```json
{
  "grant_type": "urn:ietf:params:oauth:grant-type:token-exchange",
  "subject_token": "<JWT from the provider>",
  "subject_token_type": "urn:ietf:params:oauth:token-type:id_token",
  "client_id": "<GC2 OAuth client>",
  "database": "mydb"
}
```

- `subject_token_type` is `urn:ietf:params:oauth:token-type:id_token` or `...:access_token`. `client_id` is a **GC2** OAuth client (`postClient`) in the database; add `client_secret` when that client is confidential.
- The response is the normal OAuth response plus `issued_token_type: "urn:ietf:params:oauth:token-type:access_token"`. The refresh token works with the standard refresh grant and keeps `email` and `properties`.
- What the provider token must carry:

| Claim | Use |
|---|---|
| `database` | Comma list of databases the user may sign in to, or `*` for any. Without it nothing is allowed |
| `superuser` | Comma list of databases (or `*`) the user may sign in to **as owner** |
| `preferred_username` | Required. The sub-user's name is derived from it |
| `email` | Needed to create the sub-user at the first login; also used to find the user again |
| `gc2_properties` | Object stored on the user and put in the token as `properties`; replaced when the claim changes, left alone when it is absent |

- `database` in the body may be left out only when the `database` claim names exactly one database (with `*` or several it must be sent).
- **Sub-user by default.** The sub-user is created at the first exchange and found again afterwards. `"superuser": true` signs in as the database owner instead and is refused unless the `superuser` claim covers the database — never send it to make a call "work".
- The server accepts tokens issued to its own provider client(s) and to the provider clients it lists as trusted; a token of any other provider client is refused. Which sub-user privileges and groups follow from the claims is server configuration, not part of the request.
- Errors use the OAuth shape `{"error", "error_description"}`:

| Status / `error` | Cause |
|---|---|
| `400 unsupported_grant_type` | No OpenID provider is configured on the server |
| `400 invalid_request` | `subject_token`, a supported `subject_token_type` or `client_id` is missing; `database` is missing and the claim does not name exactly one; the database name is not valid |
| `400 invalid_grant` | The provider token is expired, wrongly signed or from a client the server does not trust; the claims do not allow the database, or not as owner; no `email` to create the user |
| `401 invalid_client` | Unknown GC2 client, or its secret is missing or wrong |
| `502 temporarily_unavailable` | The OpenID provider cannot be reached |

- Availability: GeoCloud2 branch `feat/openid-login-v4` as of 2026-12-10 — **not merged, not deployed**. Older servers reject the grant name in input validation: `400 INPUT_VALIDATION_ERROR` (JSON, not the OAuth error shape). The `postOauth` tool has the fields from `@mapcentia/gc2-mcp-server` 1.2.24+. No SDK flow class for it is known here; until one exists, this one call is an OpenAPI-defined HTTP call (`gc2-openapi-docs`).
- The provider token is a credential: never log it or put it in a URL. In a browser use a **public** GC2 client.

## Server and CLI

Allowed methods:

- `PasswordFlow`
- `GC2_ACCESS_TOKEN` for MCP/HTTP fallback

Typical use:

- provisioning
- admin/service-to-service operations
- CLI tools

## Provisioning scripts

Provisioning runs server-side only.

Allowed:

- access token
- `PasswordFlow`
- MCP tools
- OpenAPI calls

Forbidden:

- browser auth flows

## Responsibility matrix

- Browser app: `CodeFlow`
- Browser signup: `SignUp`
- Browser/public access before sign-in: `GuestFlow`
- Already signed in at the server's external OpenID provider: token exchange on `postOauth`
- Backend app: `PasswordFlow`
- Provisioning: `PasswordFlow` or access token
- CLI: `PasswordFlow`

## Environment variables

Server/provisioning:

- `GC2_HOST`
- `GC2_CLIENT_ID`
- `GC2_CLIENT_SECRET`
- `GC2_USERNAME`
- `GC2_PASSWORD`
- `GC2_DATABASE`
- optional: `GC2_ACCESS_TOKEN`

Browser (Vite):

- `VITE_GC2_HOST`
- `VITE_GC2_CLIENT_ID`
- `VITE_GC2_DATABASE`

Never commit secrets. Keep `.env.example` with placeholders.