---
title: "Middleware"
---

# Middleware System

Fastay middleware intercepts HTTP requests before they reach route handlers. Use it for authentication, logging, validation, rate limiting, and CORS.

## What is middleware

A middleware function sits between the request and the route handler. It can:

- Inspect the request.
- Modify the request or the response.
- Run code before or after the handler.
- End the request early (for example, reject an unauthenticated call).
- Pass control to the next middleware or the handler.

## How middleware works in Fastay

Each middleware receives three arguments:

- `request`: the Fastay `Request`.
- `response`: the Fastay `Response`.
- `next`: a function that continues the chain.

### The Middleware Chain

When a request hits your Fastay application, it goes through a pipeline of middleware functions before reaching your route handler:

<div class="fastay-overview">
  <img 
    src="/img/fastay-middleware.png" 
    alt="Arquiteture Fastay" 
  />
</div>

When a middleware calls `next()`, the next middleware runs. When it sends a response, the chain stops.

## Creating a middleware

```typescript
// src/middlewares/logger.ts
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

What it does:

1. Records the start time.
2. Attaches a `finish` listener that runs when the response is sent.
3. Calls `next()` to continue.

The `finish` listener runs after the response is sent, so it can read `response.statusCode` and the elapsed time.

## Registering middleware

Middleware is registered in `src/middlewares/middleware.ts` using `createMiddleware`:

```typescript
// src/middlewares/middleware.ts
import { createMiddleware } from "@syntay/fastay";
import { logger } from "./logger";
import { auth } from "./auth";

export const middleware = createMiddleware({
  "/api/hello": [logger],
  "/api/admin/*": [auth],
  "/api/users": [auth, logger],
});
```

`createMiddleware` returns a function `(app) => void`. Fastay calls it during boot; you do not call `app.use` yourself.

## Path matching

Matching is exact by default. Wildcards are explicit.

| Pattern        | Matches                                       | Does not match   |
| -------------- | --------------------------------------------- | ---------------- |
| `/api/users`   | `/api/users`, `/api/users/`                   | `/api/users/123` |
| `/api/users/*` | `/api/users`, `/api/users/`, `/api/users/123` | `/other`         |
| `/api/*/admin` | rejected at boot                              | —                |

Rules:

- **Exact match** (no `*`): matches only its own path and the trailing-slash variant.
- **Wildcard suffix** (`/*`): matches the base path and everything below it.
- **`*` must be at the end**: `"/api/*/admin"` throws at boot.
- **Trailing slashes are normalized**: `"/api/users/"` and `"/api/users"` are equivalent.
- **No inheritance**: `"/api/dashboard"` does not run for `/api/dashboard/user`. Use `"/api/dashboard/*"` if you want a guard for every path below.

### Example

```typescript
export const middleware = createMiddleware({
  // Exact: runs only for /api/hello
  "/api/hello": [helloMiddleware],

  // Exact: runs only for /api/whoami
  "/api/whoami": [bad],

  // Wildcard: runs for /api/dashboard and everything below
  "/api/dashboard/*": [dashboardAuth],

  // Exact: runs only for /api/dashboard/user
  "/api/dashboard/user": [userAuth],

  // Exact: runs only for /api/dashboard/user/profile
  "/api/dashboard/user/profile": [profileAuth],
});
```

For `GET /api/dashboard/user/profile`:

1. `dashboardAuth` runs (wildcard matches the prefix).
2. `userAuth` does not run (exact match on `/api/dashboard/user`).
3. `profileAuth` runs (exact match).

For `GET /api/dashboard/user`:

1. `dashboardAuth` runs.
2. `userAuth` runs.
3. `profileAuth` does not run.

For `GET /api/dashboard/settings`:

1. `dashboardAuth` runs.
2. No exact match.

## Execution order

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

Within a `middlewares` map, entries run in **declaration order** (the order of keys in the object). There is no implicit specificity sorting.

### Example

```typescript
export const middleware = createMiddleware({
  "/api/dashboard/*": [dashboardAuth], // declared first, runs first
  "/api/dashboard/user": [userAuth], // declared second
  "/api/dashboard/user/profile": [profileAuth], // declared third
});
```

For `GET /api/dashboard/user/profile`:

1. `dashboardAuth` runs.
2. `userAuth` does not match.
3. `profileAuth` runs.

To change the order, change the declaration order. Declaring `/api/dashboard/user/profile` first would make `profileAuth` run before `dashboardAuth`.

## The three arguments

```typescript
export async function myMiddleware(
  request: Request,
  response: Response,
  next: Next,
) {
  // request: method, url, headers, ip, path, query, params, body, cookies
  console.log(request.method); // "GET"
  console.log(request.path); // "/api/users"
  console.log(request.query); // { page: "2" }
  console.log(request.params); // { id: "123" }
  console.log(await request.body); // parsed JSON

  // response: set headers, status, send body
  response.setHeader("X-Custom-Header", "value");
  response.status(201);

  // next: continue the chain
  next();
}
```

## The `next()` function

`next()` controls the flow:

- `next()`: continue to the next middleware or the route handler.
- `next(err)`: skip to the error handler.
- `next("route")`: Express semantics; rarely needed in Fastay because matching is exact by default.

If you send a response, do not call `next()`:

```typescript
export async function auth(request: Request, response: Response, next: Next) {
  if (!request.headers.authorization) {
    return response.status(401).json({ error: "Unauthorized" });
  }
  next();
}
```

## Common patterns

### Authentication

```typescript
// src/middlewares/auth.ts
import { Request, Response, Next } from "@syntay/fastay";
import jwt from "jsonwebtoken";

export async function auth(request: Request, response: Response, next: Next) {
  const header = request.headers.authorization;

  if (!header?.startsWith("Bearer ")) {
    return response.status(401).json({ error: "No token", code: "NO_TOKEN" });
  }

  try {
    request.user = jwt.verify(header.slice(7), process.env.JWT_SECRET!);
    next();
  } catch {
    return response
      .status(401)
      .json({ error: "Invalid token", code: "INVALID_TOKEN" });
  }
}
```

Usage in a route:

```typescript
// src/api/admin/dashboard/route.ts
import { Request } from "@syntay/fastay";

export async function GET(request: Request) {
  return { user: request.user };
}
```

### Validation

```typescript
// src/middlewares/validate.ts
import { Request, Response, Next } from "@syntay/fastay";
import { z } from "zod";

export function validate(schema: z.ZodSchema) {
  return async function (request: Request, response: Response, next: Next) {
    try {
      request.validatedBody = schema.parse(await request.body);
      next();
    } catch (error) {
      if (error instanceof z.ZodError) {
        return response.status(400).json({
          error: "Validation failed",
          details: error.errors.map((err) => ({
            field: err.path.join("."),
            message: err.message,
          })),
        });
      }
      next(error);
    }
  };
}
```

`validate` runs for every method that matches the path. If you need it only for `POST`, write it as `if (request.method !== "POST") return next();` at the top, or split the route into a `POST`-only middleware (see "Method-specific middleware" below).

### Rate limiting

```typescript
// src/middlewares/rateLimit.ts
import { Request, Response, Next } from "@syntay/fastay";

const buckets = new Map<string, { count: number; resetAt: number }>();

export function rateLimit(options: { windowMs: number; max: number }) {
  return async function (request: Request, response: Response, next: Next) {
    const key = request.ip;
    const now = Date.now();
    const bucket = buckets.get(key);

    if (!bucket || now > bucket.resetAt) {
      buckets.set(key, { count: 1, resetAt: now + options.windowMs });
      return next();
    }

    if (bucket.count >= options.max) {
      const retryAfter = Math.ceil((bucket.resetAt - now) / 1000);
      response.setHeader("Retry-After", retryAfter.toString());
      return response
        .status(429)
        .json({ error: "Too many requests", retryAfter });
    }

    bucket.count++;
    next();
  };
}
```

The in-memory store is fine for a single process. For multiple instances, use Redis.

### CORS

Fastay ships `enableCors` in `createApp`. Use it instead of writing your own CORS middleware:

```typescript
await createApp({
  enableCors: {
    allowAnyOrigin: true,
    credentials: false,
    methods: "GET,POST,PUT,PATCH,DELETE,OPTIONS",
    headers: "Content-Type, Authorization",
  },
});
```

If you need custom CORS behavior, write a middleware and register it in `src/middlewares/middleware.ts`. Do not use both `enableCors` and a custom CORS middleware; they will overlap.

## Global vs route-specific

Two ways to apply middleware:

**1. Route-specific (recommended)** in `src/middlewares/middleware.ts`:

```typescript
export const middleware = createMiddleware({
  "/api/hello": [logger],
  "/api/admin/*": [auth],
  "/api/users": [auth, logger],
});
```

**2. Global Express middleware** in `expressOptions.middlewares`:

```typescript
await createApp({
  expressOptions: {
    middlewares: [helmet(), compression()],
  },
});
```

Global Express middleware runs after Fastay's built-in parsers and cookies, before the route-specific middleware. Use it for cross-cutting concerns that apply to every request (security headers, compression). Use route-specific middleware for auth and validation.

## Method-specific middleware

`createMiddleware` matches by path, not by method. A middleware registered on `"/api/users"` runs for `GET`, `POST`, and every other method. If a middleware only makes sense for one method, check `request.method` at the top:

```typescript
export function validateForPost(schema: z.ZodSchema) {
  return async function (request: Request, response: Response, next: Next) {
    if (request.method !== "POST") return next();
    // validate...
  };
}
```

Method-in-key syntax (`"POST /api/users"`) is not supported. If you need it, register the middleware and check the method inside, as above.

## Advanced patterns

### Optional auth

```typescript
export async function optionalAuth(
  request: Request,
  response: Response,
  next: Next,
) {
  const header = request.headers.authorization;
  if (header?.startsWith("Bearer ")) {
    try {
      request.user = jwt.verify(header.slice(7), process.env.JWT_SECRET!);
    } catch {
      // invalid token; continue without a user
    }
  }
  next();
}
```

### Response transformation

Intercept `response.json` to transform the body before it is sent:

```typescript
export function snakeToCamel(request: Request, response: Response, next: Next) {
  const originalJson = response.json;
  response.json = function (data: any) {
    return originalJson.call(this, transformKeys(data, camelCase));
  };
  next();
}
```

This only affects responses sent via `response.json`. Responses returned from a handler go through the wrapper, not `response.json`. If you need to transform returned values, do it in the handler or wrap the return value yourself.

### Timing and metrics

```typescript
export function metrics(request: Request, response: Response, next: Next) {
  const startedAt = performance.now();
  response.on("finish", () => {
    const duration = performance.now() - startedAt;
    if (duration > 1000) {
      console.warn(`${request.method} ${request.path} took ${duration}ms`);
    }
    sendMetrics({ method: request.method, path: request.path, duration });
  });
  next();
}
```

### Cache

```typescript
const cache = new Map<string, { data: any; expiry: number }>();

export function cache(options: { ttl: number }) {
  return async function (request: Request, response: Response, next: Next) {
    if (request.method !== "GET") return next();

    const key = `${request.path}:${JSON.stringify(request.query)}`;
    const hit = cache.get(key);

    if (hit && hit.expiry > Date.now()) {
      return response.json(hit.data);
    }

    const originalJson = response.json;
    response.json = function (data: any) {
      cache.set(key, { data, expiry: Date.now() + options.ttl });
      return originalJson.call(this, data);
    };
    next();
  };
}
```

Like the transformation example, this intercepts `response.json`. Responses returned directly from a handler are not cached.

## Error handling

Fastay supports a single global error handler via `expressOptions.errorHandler`:

```typescript
await createApp({
  expressOptions: {
    errorHandler: (error, request, response, next) => {
      console.error(error);
      response.status(500).json({ error: error.message });
    },
  },
});
```

Pass errors with `next(err)`:

```typescript
export async function auth(request: Request, response: Response, next: Next) {
  try {
    request.user = await verifyToken(request.headers.authorization);
    next();
  } catch (error) {
    next(error);
  }
}
```

The `wrapMiddleware` wrapper catches thrown errors and forwards them with `next(err)`, unless the response has already started. If `res.headersSent` is true, the wrapper logs the error and returns without calling `next(err)`.

Fastay does not ship error classes (`AppError`, `ValidationError`). Define your own and check `error.name` in the handler.

## Development-only validation

`createMiddleware` validates the source of each middleware in development. If a middleware neither calls `next()` nor returns, Fastay throws a `FastayMiddlewareError` at boot with the formatted source. This check is skipped in production, because bundlers minify middleware names and source inspection becomes unreliable.

## Best practices

### Keep middleware focused

Each middleware should do one thing. A middleware that authenticates, logs, validates, and rate-limits is hard to test and reorder.

```typescript
// good
export async function logger(request, response, next) {
  /* only logs */ next();
}
export async function auth(request, response, next) {
  /* only auth */ next();
}
```

### Do not call next() after sending a response

```typescript
// wrong: sends twice
response.status(401).json({ error: "Unauthorized" });
next();

// correct
response.status(401).json({ error: "Unauthorized" });
return;
```

### Handle errors

```typescript
export async function middleware(
  request: Request,
  response: Response,
  next: Next,
) {
  try {
    next();
  } catch (error) {
    next(error);
  }
}
```

### Consider performance

- Put frequently failing checks (auth) before expensive ones (validation).
- Use route-specific middleware instead of global when possible.
- Cache expensive operations (JWT verification, database lookups) when they are repeated.

### Test middleware in isolation

```typescript
import { auth } from "../src/middlewares/auth";

it("allows requests with a valid token", async () => {
  const request = { headers: { authorization: "Bearer valid" } };
  const response = { status: jest.fn(), json: jest.fn() };
  const next = jest.fn();

  await auth(request as any, response as any, next);

  expect(next).toHaveBeenCalled();
});
```

### Document middleware

```typescript
/**
 * Verifies the JWT in the Authorization header and attaches the user
 * to request.user. Sends 401 if the token is missing or invalid.
 */
export async function auth(request: Request, response: Response, next: Next) {
  // ...
}
```

## Common issues

### Middleware not running

- Check the path pattern. Matching is exact by default.
- Use `"/api/admin/*"` for prefix behavior.
- Check the boot log. Fastay prints each registered middleware path.

### Headers already sent

- Do not call `next()` after sending a response.
- Ensure only one middleware sends the final response.
- Return after `response.json(...)`.

### Async operations not awaited

- Make the middleware `async` if it uses `await`.
- Return the promise or await it.

```typescript
// wrong
export function middleware(request, response, next) {
  database.query().then(() => next());
}

// correct
export async function middleware(request, response, next) {
  await database.query();
  next();
}
```

### `request.user` is undefined in the handler

- The auth middleware must run before the handler. Check the path pattern.
- The auth middleware must set `request.user` and call `next()`.
- If the handler returns 401, the auth middleware responded and the chain stopped.

## Full example

```typescript
// src/middlewares/middleware.ts
import { createMiddleware } from "@syntay/fastay";
import { logger } from "./logger";
import { auth, optionalAuth } from "./auth";
import { rateLimit } from "./rateLimit";
import { validate } from "./validate";

export const middleware = createMiddleware({
  // All /api routes
  "/api/*": [logger],

  // Auth endpoints
  "/api/auth/login": [
    rateLimit({ windowMs: 15 * 60 * 1000, max: 5 }),
    validate(loginSchema),
  ],
  "/api/auth/register": [
    rateLimit({ windowMs: 60 * 60 * 1000, max: 3 }),
    validate(userSchema),
  ],

  // Protected endpoints
  "/api/users": [auth],
  "/api/users/*": [auth],
  "/api/posts": [optionalAuth],
  "/api/posts/*": [optionalAuth],

  // Admin
  "/api/admin/*": [auth],

  // Public
  "/api/health": [],
});
```

This setup covers the common cases: a global logger for `/api/*`, rate limiting on auth endpoints, auth on protected routes, optional auth on posts, and an explicit empty list for public routes.
