---
name: gc2-runtime-sdk
description: Runtime application guidance for GC2 BaaS using @mapcentia/gc2-sdk, including SDK client initialization, GraphQL/JSON-RPC/SQL method selection, HTTP fallback boundaries, and frontend tooling defaults.
---

# Runtime SDK Rules

Use this skill for JS/TS runtime application work.

## Hard rules

- Use `@mapcentia/gc2-sdk` for runtime access.
- Do not use direct REST calls in runtime app code.
- If SDK lacks needed functionality, implement a documented fallback in `src/baas/http.ts`.

## Query method selection

Choose in this order:

1. GraphQL (`Gql`) for straightforward CRUD, filtering, pagination, nested relations.
2. JSON-RPC (`createApi<T>()` or `Rpc`) for reusable complex SQL (joins, CTEs, aggregations).
3. SQL (`Sql` and `createSqlBuilder`) as last resort for runtime-dynamic queries.

## SDK bootstrap

Create shared clients in `src/baas/client.ts`.

Prefer exports:

- `Sql`
- `Rpc`
- `Gql`
- `createApi`
- `createSqlBuilder`
- `CodeFlow`, `PasswordFlow`, `GuestFlow`, `SignUp` (by runtime context, see `gc2-auth-model`)

### Common mistakes

**404 on `<the app's own address>/api/v4/sql` right after the first login** (for example `POST http://localhost:5173/api/v4/sql → 404`, `CentiaApiError: Unexpected status 404`). It goes away after a page reload.

- Cause: in `@mapcentia/gc2-sdk` 0.3.17 and earlier, a client created without arguments (`new Sql()`, `new Rpc()`, `new Gql()`, `createApi()`, ...) reads the host once in its constructor. The host is only stored when a login completes, so a client created at module level before the first login keeps an empty host and sends relative requests to the app's own origin.
- Fixed in 0.3.18: the host is looked up on every call, so module-level clients work. A call made before any login throws `HostNotSetError` instead of sending the request.
- On 0.3.17 and earlier: upgrade, or create the client at call time (`new Sql().exec(...)`), or pass an explicit client: `new Sql(createCentiaClient({ baseUrl, auth }))`.

## GraphQL notes

Auto-generated naming conventions by table:

- Select: `get[TableName]`
- Insert: `insert[TableName]`
- Update: `update[TableName]`
- Delete: `delete[TableName]`

Filtering operators:

- Comparison: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `in`, `like`, `ilike`
- Logical: `and`, `or`, `not`

## SQL builder pattern

Prefer typed SQL builder for dynamic conditions:

```ts
const b = createSqlBuilder(schema);
let req = b.table("logs").select(["id", "message"]);
if (level) req = req.andWhere({ level });
if (since) req = req.andWhere({ created_at: { gte: since } });
const rows = (await sql.exec(req.toSql())).data;
```

## HTTP fallback layer

File: `src/baas/http.ts`

Rules:

- Centralize headers.
- Use typed payloads.
- Prevent token leakage.
- Add source comments for each fallback endpoint.

Comment template:

```ts
// Fallback to HTTP: not supported in @mapcentia/gc2-sdk yet
// Source: https://gc2.io/docs/...
```

## Web app defaults when scaffolding

Use these defaults only if project has no existing conventions:

- Package manager: `pnpm`. If `pnpm` is not on the system (`command -v pnpm` finds nothing), fall back to `npm` silently: do not ask, do not mention it as a problem, and do not install `pnpm` (no `npm i -g pnpm`, no `corepack enable`). Use the `npm` equivalents (`npm install`, `npm install <pkg>`, `npm run <script>`, `npm create vite@latest`) from then on.
- Build tool: `Vite`
- Framework: React + TypeScript
- Styling: Tailwind CSS
- Routing: React Router

Do not mix package managers: once a project is on `npm` (or already has a lockfile from another manager), stay on it.

## Code quality

- Prefer TypeScript strict mode.
- Centralize schema and table names.
- Avoid magic strings.
- Handle API errors explicitly.
