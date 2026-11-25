---
title: "createApp"
description: "API reference for the createApp function, the entry point for configuring and bootstrapping Fastay applications."
---

# createApp

The `createApp` function initializes and configures a Fastay application. It discovers routes, applies middleware, and prepares the Express application for HTTP request handling.

## Interface

```typescript
async function createApp(options?: CreateAppOptions): Promise<{
  app: Express.Application;
  server: http.Server;
}>;
```

## CreateAppOptions

```typescript
interface CreateAppOptions {
  /** Directory containing route files (default: src/api in dev, dist/api in prod) */
  apiDir?: string;

  /** Base path for all routes (default: "/api") */
  baseRoute?: string;

  /** Application mode: "dev", "prod", or "test" (default: "dev") */
  mode?: "dev" | "prod" | "test";

  /** Port for the HTTP server (default: 5000) */
  port?: number;

  /** Whether to include the X-Powered-By header (default: true) */
  powered?: boolean;

  /** Fastay middleware configuration */
  middlewares?: MiddlewareMap;

  /** CORS configuration */
  enableCors?: CorsOptions;

  /** Low-level Express configuration */
  expressOptions?: ExpressOptions;
}

interface CorsOptions {
  allowAnyOrigin?: boolean;
  cookieOrigins?: string[];
  credentials?: boolean;
  methods?: string;
  headers?: string;
  exposedHeaders?: string;
  maxAge?: number;
}

interface StaticConfig {
  path: string;
  options?: ServeStaticOptions;
}

interface ExpressOptions {
  middlewares?: express.RequestHandler[];
  jsonOptions?: Parameters<typeof express.json>[0];
  urlencodedOptions?: Parameters<typeof express.urlencoded>[0];
  errorHandler?: express.ErrorRequestHandler;
  static?: StaticConfig | StaticConfig[];
  views?: { engine: string; dir: string };
  trustProxy?: boolean;
  locals?: Record<string, any>;
}

type MiddlewareMap = Record<string, Function[]>;
```

## Properties

### apiDir

- **Type**: `string`
- **Default**: `src/api` in dev, `dist/api` in prod
- **Optional**: Yes
- **Description**: Directory where Fastay discovers route files. Each subdirectory becomes an endpoint, and `route.ts` (or `route.js`, `route.mts`, `route.mjs`) defines the HTTP handlers.

Only files named `route.*` are loaded. Helpers and other modules placed next to routes are ignored, so they can be imported by route files without being executed at boot.

When running `fastay build`, the CLI rewrites `./src/X` to `./dist/X` in the compiled `index.js`. A custom `apiDir` like `./src/routes` becomes `./dist/routes` automatically.

### baseRoute

- **Type**: `string`
- **Default**: `"/api"`
- **Optional**: Yes
- **Description**: Base path prefix for all discovered routes. The health check is mounted at `${baseRoute}/health`.

### mode

- **Type**: `"dev" | "prod" | "test"`
- **Default**: `"dev"`
- **Optional**: Yes
- **Description**: Application mode. Fastay uses it to decide between `src/api` and `dist/api`, and to enable or disable development-only checks (such as middleware source validation). This is separate from `process.env.NODE_ENV`.

### port

- **Type**: `number`
- **Default**: `5000`
- **Optional**: Yes
- **Description**: Port for the HTTP server. Use `0` in test mode to pick an available port. The server only starts listening after routes, error handler, and 404 handler are registered, so a request cannot arrive before the app is ready.

### powered

- **Type**: `boolean`
- **Default**: `true`
- **Optional**: Yes
- **Description**: Controls the `X-Powered-By: Syntay Engine` response header. Express's own `X-Powered-By: Express` header is disabled unconditionally, so `powered: false` removes the header entirely.

### middlewares

- **Type**: `MiddlewareMap`
- **Optional**: Yes
- **Description**: Fastay middleware configuration mapping route patterns to middleware arrays. Middleware runs before route handlers.

#### Path Matching Rules

- **Exact match (default)**: `"/api/users"` matches only `/api/users` and `/api/users/`.
- **Wildcard suffix**: `"/api/admin/*"` matches `/api/admin` and any path below it.
- **`*` must be at the end**: `"/api/*/admin"` is rejected at boot.
- **Trailing slashes are normalized**: `"/api/users/"` and `"/api/users"` are equivalent.
- **Execution order is declaration order**: middlewares run in the order they appear in the object. Declare a wildcard first if it should run before exact routes.

#### Example

```typescript
middlewares: {
  // Runs first, for every path under /api/dashboard
  "/api/dashboard/*": [auth],

  // Runs after the wildcard, only for /api/dashboard
  "/api/dashboard": [dashboardLogger],

  // Exact match, siblings do not inherit this middleware
  "/api/dashboard/user": [requireUser],
}
```

For a request to `/api/dashboard/user`, both `auth` and `requireUser` run, in that order. For `/api/dashboard/settings`, only `auth` runs.

### enableCors

- **Type**: `CorsOptions`
- **Optional**: Yes
- **Description**: CORS configuration. When not provided, CORS headers are not set.

`Access-Control-Allow-Origin` is only emitted when the request origin is allowed. `Access-Control-Allow-Credentials` is only emitted when `credentials` is `true`. The preflight `OPTIONS` request is answered with `204 No Content`.

#### CorsOptions

- `allowAnyOrigin`: allow any origin (`*`). Do not combine with `credentials: true` — browsers reject `*` with credentials.
- `cookieOrigins`: specific origins allowed to send cookies. Required when `credentials: true`.
- `credentials`: enable cross-origin cookies.
- `methods`: comma-separated allowed methods (default: `GET,POST,PUT,PATCH,DELETE,OPTIONS`).
- `headers`: comma-separated allowed request headers (default: `Content-Type, Authorization`).
- `exposedHeaders`: comma-separated response headers exposed to the client.
- `maxAge`: preflight cache time in seconds.

### expressOptions

- **Type**: `ExpressOptions`
- **Optional**: Yes
- **Description**: Low-level Express configuration applied before routes are loaded.

#### ExpressOptions properties

- `middlewares`: Express middleware applied to all requests. Runs after Fastay's built-in parsers and cookies, before route handlers.
- `jsonOptions`: options for `express.json()`. Default: `{ limit: "10mb" }`.
- `urlencodedOptions`: options for `express.urlencoded()`. Default: `{ extended: true }`.
- `errorHandler`: custom global error handler. It must respond to the request; Fastay does not install a fallback after a custom handler.
- `static`: static file configuration. Accepts a single folder or an array. Folders are tried in order.
- `views`: view engine configuration. The engine is resolved from the app's `package.json` (`createRequire`), so it is looked up in the app's `node_modules`, not Fastay's.
- `trustProxy`: forwarded to `app.set("trust proxy", ...)`. Required when running behind a reverse proxy so `req.ip` and `req.protocol` reflect the client.
- `locals`: copied into `res.locals` on every request. Useful for shared template data.

#### Static files

```typescript
expressOptions: {
  static: [
    { path: "public", options: { maxAge: "1d" } },
    { path: "uploads", options: { maxAge: "1h", immutable: true } },
  ],
}
```

Folders are tried in order. The first one that contains the requested file wins.

#### View engines

```typescript
expressOptions: {
  views: { engine: "pug", dir: "views" },
}
```

`res.render` is fire-and-forget: it sends the response itself and returns nothing. Do not `return res.render(...)` from a handler, because the wrapper would try to send a `204` on top of the rendered response.

```typescript
export async function GET(req: Request, res: Response) {
  res.render("index", { title: "Hello" });
  // no return
}
```

## Return Value

Resolves to:

```typescript
{
  app: Express.Application,
  server: http.Server
}
```

The server has already been started when `createApp` resolves (unless `mode` is `"test"` or `port` was not provided). `listen` errors such as `EADDRINUSE` reject the promise.

## Usage

### Basic

```typescript
import { createApp } from "@syntay/fastay";

await createApp({
  apiDir: "./src/api",
  baseRoute: "/api",
  port: 5000,
});
```

### With middleware and CORS

```typescript
await createApp({
  enableCors: {
    allowAnyOrigin: true,
    credentials: false,
  },
  middlewares: {
    "/api/admin/*": [auth, requireAdmin],
    "/api/users": [validateUser],
  },
});
```

### With Express options

```typescript
await createApp({
  expressOptions: {
    middlewares: [helmet(), compression()],
    jsonOptions: { limit: "1mb" },
    trustProxy: true,
    locals: { appName: "Fastay" },
    static: [{ path: "public" }],
    views: { engine: "pug", dir: "views" },
  },
});
```

## Middleware Execution Order

For a request to `/api/users/123`:

1. Cookies middleware (creates `req.cookies`).
2. CORS handler.
3. `formDataMiddleware`.
4. Fastay middlewares from `middlewares` (declaration order).
5. Auto-loaded middlewares from `src/middlewares/middleware.ts`.
6. Health check route (`${baseRoute}/health`).
7. Body parsers (`express.json`, `express.urlencoded`).
8. Static folders, in order.
9. `expressOptions.middlewares`.
10. `X-Powered-By` middleware.
11. Route handlers from `apiDir`.
12. Custom `errorHandler` or the default one.
13. 404 handler.
14. `server.listen`.

## Mode vs NODE_ENV

Fastay uses two separate mechanisms:

- `mode`: decides `src/api` vs `dist/api`, and enables development-only checks such as middleware source validation.
- `process.env.NODE_ENV`: passed through to Express and third-party middleware. `fastay start` sets it to `production`.

They can differ, but in practice `mode: "prod"` and `NODE_ENV=production` should match. The `fastay build` CLI compiles `src/` to `dist/` and rewrites `apiDir` accordingly, so the same `index.ts` works in both modes.

## Non-HTTP protocols

`createApp` returns the Express app and the HTTP server, so additional protocols can be attached:

```typescript
const { server } = await createApp({ /* options */ });
const wss = new WebSocket.Server({ server });
```

## Error conditions

`createApp` rejects when:

- The port is already in use (`EADDRINUSE`).
- A view engine cannot be resolved from the app's `node_modules`.
- A middleware is declared with `*` in the middle of the path.
- Route discovery fails to import a `route.*` file.

## Default behavior

- Routes discovered from `src/api` (dev) or `dist/api` (prod).
- Health check at `${baseRoute}/health` (`/api/health` by default).
- JSON and URL-encoded parsers with `10mb` and `extended: true`.
- Cookies available as `req.cookies` (a `RequestCookies` instance).
- No static files unless `expressOptions.static` is set.
- `X-Powered-By: Syntay Engine` unless `powered: false`.

## See Also

- [Middleware API](./middleware-api.md)
- [Request Object](./request-object.md)
- [Response Object](./response-object.md)
- [Routing](../core-concepts/routing.md)
