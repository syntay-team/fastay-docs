---
title: "Changelog"
sidebar_position: 100
---

# Changelog

All notable changes to Fastay are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.1] - 2026-01-24

### Breaking Changes

- **`createApp` now returns `{ app, server }`** instead of the Express app.
  Code that did `const app = await createApp(...)` must be updated to
  `const { app, server } = await createApp(...)`. This affects tests,
  mounting into an existing Express app, and anything that called
  `app.listen` on the return value.

- **`mode: "test"` no longer calls `server.listen`.** In `"test"` mode,
  `createApp` resolves immediately with the Express app ready for
  `supertest`. If a test needs a real listening server, start it
  explicitly with `server.listen(0)` and read the port from
  `server.address()`. The server now starts listening only after all
  routes and handlers are registered.

- **`enableCors` moved out of `expressOptions`** and is now a top-level
  option of `createApp`. Configurations that used
  `expressOptions: { enableCors: { ... } }` no longer enable CORS and
  do not throw, which makes this a silent breaking change.

- **Health check moved under `baseRoute`.** The built-in health check
  now lives at `${baseRoute}/health` (default `/api/health`) instead
  of a fixed `/health`. Load balancer and probe configurations that
  point to `/health` must be updated. A project route at
  `src/api/health/route.ts` is shadowed by the built-in handler; use a
  different path (for example, `/api/status`) for a richer payload.

- **`X-Powered-By` is now `Syntay Engine`** and the `powered` option
  actually controls the header. `powered: true` (default) sets
  `Syntay Engine`; `powered: false` removes the header. Code or tests
  relying on the previous `Express` value must be updated.

- **Middleware matching rules changed:**
  - Declaration order is execution order, same as Express.
  - Exact routes match only their own path. `"/api/admin"` does not
    apply to `/api/admin/users`; use `"/api/admin/*"` to cover the
    whole prefix.
  - Wildcard routes must end with `*` and use prefix match.
  - Trailing slashes are normalized, so `/a/` and `/a` are equivalent.
  - `*` in the middle of a route (for example, `"/api/*/admin"`) now
    throws at boot instead of being silently ignored.

- **`RequestCookies` are flushed on `res.end`**, and `delete(name)`
  reuses the `path` and `domain` from the original `set`. Cookies set
  during a request are now always sent; deleting a cookie with a path
  different from the one used in `set` now works as expected.

- **Middleware validation only runs in development.** In production,
  `wrapMiddleware` does not validate that a middleware calls `next()`
  or returns a value. A middleware that stalls the pipeline will no
  longer fail at boot in production.

- **`res.headersSent` is checked before responding.** `wrapHandler`
  returns early if the response has already started, avoiding
  double-send errors. Handlers that write to `res` and also return a
  value now have the return ignored instead of throwing.

- **Prisma 8 compatibility.** The generated client import is no longer
  `@prisma/client` when `generator client` defines `output`. Import
  from the `output` path instead (for example,
  `../generated/prisma/client`). Connection pooling moved out of the
  `datasources` block and into the driver adapter
  (`@prisma/adapter-pg`, `@prisma/adapter-better-sqlite3`, and so on).

### Added

- Built-in health check at `${baseRoute}/health` returning `{"ok":true}`.
  Registered before project routes, so it always wins on `/api/health`.
- Typed `req.cookies` (`RequestCookies`) with `get`, `has`, `all`,
  `set`, `delete`, `clear`, `setCookies`, and `applyToResponse`.
- Built-in `req.formData()` backed by Busboy, returning a
  browser-compatible object (`get`, `getAll`, `has`, `append`, `set`,
  `delete`, `entries`, `raw`) with a Fastay `File` class
  (`name`, `type`, `size`, `buffer`, `arrayBuffer()`).
- Richer `FastayResponse` shape: `status`, `body`, `headers`,
  `cookies`, `redirect`, `file`, `stream`, `raw`, `static`.
- Catch-all route segments with `[...name]`, mapped to `*name` in
  Express. Parameter names are sanitized (`[user-id]` becomes
  `:user_id`).
- `ALL` and `ANY` exports in route files, mapped to `router.all`.
  A `default` export is treated as a GET handler.
- `expressOptions.trustProxy`, `expressOptions.locals`, and
  `expressOptions.views` are now honored. `locals` are copied into
  `res.locals` per request. `views` are resolved from the app's cwd via
  `createRequire` anchored to the app's `package.json`.
- `expressOptions.errorHandler` accepts a custom global error handler.
  Without it, Fastay uses a default JSON handler that includes a
  `detail` field in development.

### Changed

- `port` default is now `5000` (previously matched Express's `3000`).
- `apiDir` default depends on mode: `dist/api` in production,
  `src/api` otherwise.
- Auto-loaded middlewares are read from `dist/middlewares` in production
  and `src/middlewares` in development.
- A handler that returns `undefined` (or `return;`) produces
  `204 No Content`. `return null` still produces `200` with a `null`
  JSON body.
- CORS is handled by a single deduplicated handler instead of multiple
  code paths.

### Fixed

- CORS headers are no longer duplicated.
- `RequestCookies` are flushed on `res.end`, so cookies set during a
  request are always sent.
- `RequestCookies.delete` reuses the `path` and `domain` from the
  original `set`, so deletion works for cookies with specific paths.
- View engines are resolved from the app's cwd, so engines installed in
  the app (not in Fastay) are found.
- `expressOptions.locals` are copied into `res.locals` per request, so
  they are available even in handlers that do not go through
  middleware.
- The server starts listening only after routes and handlers are
  registered.
- `wrapHandler` returns early when `res.headersSent`, avoiding
  double-send errors.
- Middleware validation runs only in development, so a valid
  production middleware is never rejected by the source check.
- `loadFastayMiddlewares` reuses `createMiddleware`, so auto-loaded
  middlewares go through the same wrapper as user-registered ones.
- The `Request` type is imported via a relative path, fixing resolution
  in some setups.
- `*` in the middle of a middleware route is rejected at boot with a
  clear error instead of being silently ignored.

## [1.0.0] - 2025-12-25

Initial public release.
