---
title: "Middleware API"
description: "Official API reference for Fastay's middleware system, including type definitions, registration patterns, and execution rules."
---

# Middleware API

Fastay's middleware system intercepts and processes HTTP requests before they reach route handlers. This reference documents the middleware contract, matching rules, and execution order.

## Type Definitions

### Middleware Function

```typescript
/**
 * Fastay middleware function signature.
 */
type Middleware = (
  request: Request,
  response: Response,
  next: Next,
) => Promise<void> | void;
```

### Next Function

```typescript
/**
 * Continues execution to the next middleware or route handler.
 */
type Next = () => void;
```

### Error Middleware

```typescript
/**
 * Error-handling middleware. Register it via expressOptions.errorHandler.
 */
type ErrorMiddleware = (
  error: Error,
  request: Request,
  response: Response,
  next: Next,
) => Promise<void> | void;
```

### Middleware Map

```typescript
/**
 * Keys are route patterns, values are middleware arrays.
 */
type MiddlewareMap = Record<string, Middleware[]>;
```

## Registration

### Via createApp

```typescript
import { createApp } from "@syntay/fastay";
import { auth, adminOnly, logger } from "./middlewares";

await createApp({
  apiDir: "./src/api",
  baseRoute: "/api",
  middlewares: {
    "/api/users": [auth],
    "/api/admin/*": [auth, adminOnly],
    "/api/*": [logger],
  },
});
```

### Via createMiddleware

`createMiddleware` is the loader used by Fastay's auto-discovery. Export the result from `src/middlewares/middleware.ts`; Fastay registers it during boot.

```typescript
import { createMiddleware } from "@syntay/fastay";

export const middleware = createMiddleware({
  "/api/hello": [helloMiddleware],
  "/api/whoami": [bad],

  // Each dashboard level has its own guard, no inheritance
  "/api/dashboard/user": [userAuth],
  "/api/dashboard/*": [dashboardAuth],
  "/api/dashboard/user/profile": [profileAuth],
});
```

`createMiddleware` returns a function `(app) => void`, not a `MiddlewareMap`. Fastay calls it during boot; you do not call `app.use` yourself.

## Path Matching

Matching is **exact by default**. Wildcards are explicit.

| Pattern        | Matches                                       | Does not match   |
| -------------- | --------------------------------------------- | ---------------- |
| `/api/users`   | `/api/users`, `/api/users/`                   | `/api/users/123` |
| `/api/users/*` | `/api/users`, `/api/users/`, `/api/users/123` | `/other`         |
| `/api/*/admin` | rejected at boot                              | —                |

Rules:

- **Exact match** — a pattern without `*` matches only its own path (and the trailing-slash variant).
- **Wildcard suffix** — a pattern ending in `/*` matches the base path and everything below it.
- **`*` must be at the end** — `"/api/*/admin"` throws at boot.
- **Trailing slashes are normalized** — `"/api/users/"` and `"/api/users"` are equivalent.

### No inheritance by default

`"/api/dashboard"` does **not** run for `/api/dashboard/user`. If you want a guard to run for every path under a prefix, use an explicit wildcard:

```typescript
createMiddleware({
  "/api/dashboard/*": [dashboardAuth], // runs for /api/dashboard and below
  "/api/dashboard/user": [userAuth], // runs only for /api/dashboard/user
  "/api/dashboard/user/profile": [profileAuth], // runs only for /api/dashboard/user/profile
});
```

For `GET /api/dashboard/user/profile`, the execution order is:

1. `dashboardAuth` (wildcard, matches the prefix)
2. `userAuth` (exact, does not match `/api/dashboard/user/profile`)
3. `profileAuth` (exact, matches)

`userAuth` is skipped because its pattern is exact and does not cover the profile path. This is the intended behavior: each level declares its own guard.

## Execution Order

For a single request, middleware runs in this order:

1. Cookies middleware (creates `request.cookies`).
2. CORS handler (if `enableCors` is set).
3. `formDataMiddleware`.
4. Fastay `middlewares` from `createApp`.
5. Auto-loaded `src/middlewares/middleware.ts`.
6. Health check route (`${baseRoute}/health`).
7. Body parsers (`express.json`, `express.urlencoded`).
8. Static folders (in order).
9. `expressOptions.middlewares`.
10. `X-Powered-By` middleware.
11. Route handler.

Within a `middlewares` map, entries run in **declaration order** (the order of keys in the object). There is no implicit specificity sorting: the first declared pattern that matches runs first.

### Example execution flow

```typescript
export const middleware = createMiddleware({
  "/api/dashboard/*": [dashboardAuth], // declared first, runs first
  "/api/dashboard/user": [userAuth], // declared second
  "/api/dashboard/user/profile": [profileAuth], // declared third
});
```

Request `GET /api/dashboard/user/profile`:

- `dashboardAuth` runs (wildcard match).
- `userAuth` does not run (exact match on `/api/dashboard/user`, request is `/api/dashboard/user/profile`).
- `profileAuth` runs (exact match).

Request `GET /api/dashboard/user`:

- `dashboardAuth` runs.
- `userAuth` runs.
- `profileAuth` does not run.

Request `GET /api/dashboard/settings`:

- `dashboardAuth` runs.
- No exact match.

To change the order, change the declaration order. Declaring `"/api/dashboard/user/profile"` first makes `profileAuth` run before `dashboardAuth`.

## Middleware Context

### Request object

Middleware receives the Fastay `Request`. You may attach properties (for example `request.user = ...`), but Fastay does not type or validate them. Use TypeScript module augmentation if you want type safety:

```typescript
declare global {
  namespace Express {
    interface Request {
      user?: { id: string; role: string };
    }
  }
}
```

### Response object

Middleware receives the Fastay `Response`. You may set headers, status, and send the body directly.

### Next function

- `next()` — continue to the next middleware or the route handler.
- `next(err)` — skip to the error handler.
- `next("route")` — Express semantics; not commonly needed in Fastay because matching is exact by default.

If you send a response, do not call `next()`:

```typescript
export async function authMiddleware(
  request: Request,
  response: Response,
  next: Next,
) {
  const token = request.headers.authorization?.split(" ")[1];
  if (!token) {
    return response.status(401).json({ error: "Authentication required" });
  }
  next();
}
```

## Error Handling Middleware

Fastay supports a single global error handler via `expressOptions.errorHandler`. It must respond to the request; Fastay does not install a fallback after it.

```typescript
await createApp({
  expressOptions: {
    errorHandler: (error, request, response, next) => {
      response.status(500).json({ error: error.message });
    },
  },
});
```

To pass an error from a middleware, call `next(err)`. Fastay's `wrapMiddleware` catches thrown errors and forwards them with `next(err)`, unless the response has already started.

```typescript
export async function authMiddleware(
  request: Request,
  response: Response,
  next: Next,
) {
  try {
    const user = await verifyToken(request.headers.authorization);
    request.user = user;
    next();
  } catch (error) {
    next(error);
  }
}
```

## Built-in Examples

### Authentication

```typescript
import { Request, Response, Next } from "@syntay/fastay";
import jwt from "jsonwebtoken";

export async function auth(request: Request, response: Response, next: Next) {
  const header = request.headers.authorization;
  if (!header?.startsWith("Bearer ")) {
    return response.status(401).json({ error: "Authentication required" });
  }

  try {
    request.user = jwt.verify(header.slice(7), process.env.JWT_SECRET!);
    next();
  } catch {
    return response.status(401).json({ error: "Invalid token" });
  }
}
```

### Request logger

```typescript
import { Request, Response, Next } from "@syntay/fastay";

export async function logger(request: Request, response: Response, next: Next) {
  const startedAt = Date.now();

  response.on("finish", () => {
    const elapsed = Date.now() - startedAt;
    console.log(
      `${request.method} ${request.path} ${response.statusCode} ${elapsed}ms`,
    );
  });

  next();
}
```

### No-op middleware

```typescript
import { Request, Response, Next } from "@syntay/fastay";

export async function helloMiddleware(
  _request: Request,
  _response: Response,
  next: Next,
) {
  console.log("Hello from middleware!");
  next();
}
```

## Express Compatibility

Express middleware works through `expressOptions.middlewares`:

```typescript
import cors from "cors";
import helmet from "helmet";

await createApp({
  expressOptions: {
    middlewares: [cors(), helmet()],
  },
});
```

Fastay middleware and Express middleware coexist, but they run at different points in the chain (see Execution Order). Fastay middleware receives the Fastay `Request` and `Response`, which extend the Express ones.

## Development-only validation

`createMiddleware` validates the source of each middleware in development. If a middleware neither calls `next()` nor returns, Fastay throws a `FastayMiddlewareError` at boot with the formatted source. This check is skipped in production because bundlers minify middleware names, which makes source inspection unreliable.

## Contract guarantees

Fastay guarantees:

1. **Execution order** — as documented above.
2. **Matching rules** — exact by default, wildcard only with a trailing `*`.
3. **Declaration order** — middleware in a map runs in key order.
4. **Error propagation** — `next(err)` and thrown errors reach the error handler, unless the response has started.
5. **Express compatibility** — Express middleware works through `expressOptions.middlewares`.

Fastay does not guarantee:

1. **Type safety of custom request properties** — use module augmentation.
2. **Composition utilities** — compose middleware manually if needed.
3. **Performance characteristics** — no execution-time guarantees.
4. **Recovery from middleware errors** — errors may terminate the request if no handler responds.

## Migration notes

If you are upgrading from an earlier Fastay version:

- `app.use(route, ...)` prefix matching is gone. `"/api/dashboard"` no longer matches `/api/dashboard/user`. Use `"/api/dashboard/*"` if you want prefix behavior.
- `"/"` no longer means "all routes". It matches only the root path. Use `"/*"` for all routes.
- Trailing slashes are normalized. `"/api/users/"` and `"/api/users"` are equivalent.
- `*` in the middle of a pattern throws at boot.

## See Also

- [createApp](./create-app.md)
- [Request Object](./request-object.md)
- [Response Object](./response-object.md)
- [Routing](../core-concepts/routing.md)
