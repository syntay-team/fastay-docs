---
title: "Overview"
sidebar_position: 1
---

### Core Concepts Overview

Fastay is built on a small set of concepts that work together: file-based routing, a middleware map, a request/response wrapper, and a global error handler. This section introduces them and shows how they connect.

### The Fastay Architecture

Fastay follows a layered architecture that balances simplicity with power:

<div class="fastay-overview">
  <img 
    src="/img/fastay-overview.png" 
    alt="Arquiteture Fastay" 
  />
</div>

### Key Architectural Decisions

1. **File-Based Convention**: Routes live under `apiDir` (`src/api` by default). Each folder becomes an endpoint, and a `route.*` file defines the handlers for that endpoint.

2. **TypeScript First**: `Request` and `Response` extend the Express types, and the wrapper serializes return values with the right content type.

3. **Progressive Enhancement**: A minimal `createApp({})` works. Add CORS, middleware, views, static folders, and Express middleware only when needed.

4. **Express Compatibility**: Fastay runs on Express. Any Express middleware can be added through `expressOptions.middlewares`, and the underlying `app` and `server` are returned from `createApp`.

### The Four Pillars of Fastay

#### 1. File-Based Routing

Routes are discovered from the file tree. Each directory under `apiDir` becomes an endpoint. A `route.ts` (or `route.js`, `route.mts`, `route.mjs`) defines the HTTP methods.

```typescript
// src/api/users/route.ts -> GET/POST /api/users
export async function GET() {
  /* ... */
}
export async function POST(request: Request) {
  /* ... */
}

// src/api/users/[id]/route.ts -> GET/PUT/DELETE /api/users/:id
export async function GET(request: Request) {
  /* ... */
}
export async function PUT(request: Request) {
  /* ... */
}
```

Only `route.*` files are loaded. Helpers and other modules placed next to a route are ignored at boot, so they can be imported by route files without side effects.

Dynamic segments use brackets: `[id]` becomes `:id`, and `[...path]` becomes a catch-all. Parameter names are sanitized, so `[user-id]` becomes `:user_id`.

**Key benefits:**

- No manual route registration.
- URL structure mirrors the folder structure.
- Helpers stay out of the boot path.
- Catch-all routes for file serving, proxies, and CMS-style paths.

#### 2. Middleware System

Middleware is declared in `src/middlewares/middleware.ts` using `createMiddleware`. Matching is exact by default; use `/*` for prefix behavior.

```typescript
// src/middlewares/middleware.ts
import { createMiddleware } from "@syntay/fastay";

export const middleware = createMiddleware({
  // Runs for /api/dashboard and everything below
  "/api/dashboard/*": [dashboardAuth],

  // Runs only for /api/dashboard/user
  "/api/dashboard/user": [userAuth],

  // Runs only for /api/dashboard/user/profile
  "/api/dashboard/user/profile": [profileAuth],
});
```

`createMiddleware` returns a function `(app) => void`. Fastay calls it during boot; you do not call `app.use` yourself.

Rules:

- Exact match (no `*`): only the path itself and its trailing-slash variant.
- Wildcard suffix (`/*`): the base path and everything below it.
- `*` in the middle of a pattern is rejected at boot.
- Trailing slashes are normalized.
- Execution order is declaration order. No implicit specificity sorting.

For `GET /api/dashboard/user/profile` with the example above:

1. `dashboardAuth` runs.
2. `userAuth` does not match.
3. `profileAuth` runs.

**Key benefits:**

- Route-specific middleware without manual `app.use`.
- Explicit wildcard when prefix behavior is needed.
- Reusable middleware functions.
- Predictable execution order.

#### 3. Request/Response System

Handlers receive `(request, response)`. `request.body` is a Promise, `request.formData()` parses multipart, and `request.cookies` is a `RequestCookies` instance. The handler can return a value, or use `response` directly.

```typescript
import { Request, Response } from "@syntay/fastay";

export async function GET(request: Request) {
  return { id: request.params.id, page: request.query.page };
}

export async function POST(request: Request) {
  const body = await request.body;
  return { status: 201, body };
}

export async function GET2(request: Request, response: Response) {
  response.render("index", { title: "Hello" });
  // no return: res.render sends the response
}
```

Return values are serialized by the wrapper:

- Plain object or array -> JSON.
- String, number, boolean -> text.
- `null` -> `text/plain` with body `null`.
- `undefined` or no return -> `204 No Content`.
- `FastayResponse` object -> `status`, `headers`, `cookies`, `redirect`, `file`, `stream`, `raw`, `static`.

Cookies set with `request.cookies.set` are queued and flushed on `res.end`. Cookies from `return { cookies }` go through the same queue.

**Key benefits:**

- One return shape for JSON, text, redirects, files, streams, and static files.
- `request.body` works for JSON, URL-encoded, and streamed bodies.
- `request.formData()` handles multipart without multer.
- Express methods remain available for `res.render`, `res.cookie`, and `res.status`.

#### 4. Error Handling

Handlers can throw or return an error-shaped response. Thrown errors go to the global error handler, which you configure via `expressOptions.errorHandler`. If you do not configure one, Fastay uses a default that returns `500`.

```typescript
export async function GET() {
  const data = await riskyOperation();
  return { data };
}

export async function POST(request: Request) {
  try {
    const user = await createUser(await request.body);
    return { status: 201, body: user };
  } catch (error) {
    return {
      status: 400,
      body: { error: (error as Error).message, code: "VALIDATION_ERROR" },
    };
  }
}
```

The wrapper catches thrown errors and calls `next(err)`, unless the response has already started (`res.headersSent`). In that case it logs the error and returns, because sending another response would fail.

Fastay does not ship error classes (`AppError`, `ValidationError`). Define your own and check `error.name` in the handler.

**Key benefits:**

- One place to configure error output.
- `res.headersSent` guard against double responses.
- Errors thrown from middleware also reach the handler through the `wrapMiddleware` catch.

### The Development Workflow

#### 1. Project initialization

```bash
npx fastay create-app my-project
cd my-project
npm run dev
```

`npx` avoids a global install. If you prefer a global CLI, run `npm install -g fastay` first, then `fastay create-app my-project`.

#### 2. Creating features

```bash
mkdir -p src/api/products
touch src/api/products/route.ts

touch src/middlewares/auth.ts
```

#### 3. Development

- File-based discovery; add a file, get a route.
- TypeScript compilation with type errors reported before boot.
- `fastay dev` runs the app with `tsx`; `fastay dev:watch` reloads on change.

#### 4. Build and production

```bash
npm run build
npm start
```

`fastay build` compiles `src/` to `dist/` and rewrites `apiDir: "./src/X"` to `apiDir: "./dist/X"` in the compiled `index.js`. `fastay start` sets `NODE_ENV=production` and runs `dist/index.js`. A custom `apiDir` keeps working in production without changing the source.

#### 5. Testing

`createApp({ mode: "test" })` does not call `server.listen`, so tests can drive the app with `supertest` or call handlers directly. The returned `app` is a fully configured Express application.

### TypeScript Integration

```typescript
import { Request } from "@syntay/fastay";
// or, preferred in TypeScript:
import type { Request } from "@syntay/fastay";

export async function GET(request: Request) {
  const { id } = request.params; // Record<string, string>
  const page = request.query.page as string; // Record<string, string | string[] | undefined>
  const body = (await request.body) as { name: string };
  return { id, page, name: body.name };
}
```

`request.user` and other custom properties are not typed by default. Use module augmentation:

```typescript
declare global {
  namespace Express {
    interface Request {
      user?: { id: string; role: string };
    }
  }
}
```

**IntelliSense:** the Fastay types ship with the package. Request, Response, and the return shapes are documented inline. Source maps are emitted by `fastay build`.

### Configuration Philosophy

Fastay follows a "sensible defaults" approach.

#### Zero-config start

```typescript
import { createApp } from "@syntay/fastay";

void (async () => {
  await createApp({});
})();
```

Defaults: `apiDir: "src/api"` in dev and `"dist/api"` in prod, `baseRoute: "/api"`, `port: 5000`, `powered: true`, JSON and URL-encoded parsers with `10mb` and `extended: true`.

#### Progressive configuration

```typescript
await createApp({
  port: Number(process.env.PORT) || 5000,
  apiDir: "./src/api",
  baseRoute: "/api/v1",
  enableCors: {
    allowAnyOrigin: true,
    credentials: false,
  },
  expressOptions: {
    middlewares: [helmet()],
    jsonOptions: { limit: "1mb" },
    trustProxy: true,
    locals: { appName: "Fastay" },
    static: [{ path: "public" }],
    views: { engine: "pug", dir: "views" },
  },
});
```

### Performance Considerations

- Startup: route discovery imports only `route.*` files, so helper modules do not run at boot. Files are walked in lexicographic order, which keeps route registration deterministic.
- Runtime: the wrapper branches on the return type once per request. `res.headersSent` is checked before any response is sent, and `next(err)` is skipped when the response has started.
- Build: `fastay build` uses esbuild with `bundle: false`, so each file is compiled independently and minified. Source maps are emitted.

### Security

Fastay does not add security headers by default. Use `helmet()` through `expressOptions.middlewares`:

```typescript
import helmet from "helmet";

await createApp({
  expressOptions: { middlewares: [helmet()] },
});
```

CORS is configured through `enableCors`. When `credentials: true`, `Access-Control-Allow-Origin` is set to the request origin (not `*`), and `Access-Control-Allow-Credentials` is set to `true`. Do not combine `allowAnyOrigin: true` with `credentials: true`; browsers reject `*` with credentials.

Input validation is not built in. Use Zod, Valibot, or Yup inside the handler, or write a middleware that runs on the relevant method (see [Middleware](./middleware.md)).

Authentication and authorization are not built in. Write an auth middleware that sets `request.user`, then check it in handlers or in additional middleware.

### Extensibility

- **Middleware**: any Express middleware works through `expressOptions.middlewares`. Fastay middleware works through `createMiddleware`.
- **Express compatibility**: `createApp` returns the underlying `app` and `server`, so you can attach WebSockets, GraphQL, or other protocols.
- **Custom integrations**: database clients, auth providers, and loggers are plain modules imported by route files.

### Learning Path

1. Start here (this document).
2. [File Structure](./file-structure.md): how Fastay organizes projects.
3. [Routing](./routing.md): `route.*`, `[id]`, `[...path]`, `ALL`.
4. [Middleware](./middleware.md): `createMiddleware`, path matching, execution order.
5. [Request/Response](./request-response.md): `request.body`, `formData`, cookies, return shapes.
6. [Error Handling](./error-handling.md): custom error handler, `next(err)`, `res.headersSent`.
7. Advanced topics: production build, `apiDir` rewrite, performance.

### Next Steps

- [File Structure](./file-structure.md)
- [Routing](./routing.md)
- [Middleware](./middleware.md)
- [Request/Response](./request-response.md)
- [Error Handling](./error-handling.md)

Each concept builds on the previous one.
