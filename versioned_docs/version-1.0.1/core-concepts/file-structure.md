---
title: "File Structure"
---

# Project Structure in Fastay

Fastay uses a convention-based structure: the folder tree under `apiDir` defines the routes, `src/middlewares/middleware.ts` declares middleware, and `src/index.ts` calls `createApp`. Everything else (services, utils, config) is regular TypeScript, imported by route files.

## Why structure matters

- New team members can find things without a map.
- Related code stays together.
- The folder tree mirrors the URL tree.
- Tests can import services and handlers in isolation.
- The build output (`dist/`) maps one-to-one to `src/`.

## The standard structure

`npx fastay create-app my-app` produces:

```
my-app/
├── src/
│   ├── api/
│   ├── middlewares/
│   ├── services/
│   ├── utils/
│   └── index.ts
├── public/
├── fastay.config.json
├── package.json
├── tsconfig.json
└── .gitignore
```

`dist/` is created by `fastay build` and is not committed.

## Core directories

### `src/` — application code

All application code lives under `src/`. The `fastay build` CLI compiles `src/**` to `dist/**`, preserving the folder layout (`outbase: src`).

### `src/api/` — routes

The `api/` directory is the only place Fastay looks for routes. Each subfolder becomes an endpoint, and a `route.*` file defines the handlers for that endpoint.

```
src/api/
├── hello/
│   └── route.ts          # GET /api/hello
├── users/
│   ├── route.ts          # GET/POST /api/users
│   └── [id]/
│       └── route.ts      # GET/PUT/DELETE /api/users/:id
└── posts/
    ├── route.ts
    └── [id]/
        ├── route.ts
        └── comments/
            └── route.ts  # /api/posts/:id/comments
```

Rules:

- The file must be named `route.ts`, `route.js`, `route.mts`, or `route.mjs`. `index.ts` and `routes.ts` are not routes.
- Folders map directly to URL segments.
- `[id]` becomes `:id`. `[...path]` becomes a catch-all. Names are sanitized: `[user-id]` becomes `:user_id`.
- Helpers placed next to `route.ts` are **not** imported at boot. Only `route.*` files are loaded, so helpers can be imported without side effects.

A complete route:

```typescript
// src/api/users/route.ts
import { Request } from "@syntay/fastay";

export async function GET(request: Request) {
  const page = parseInt(request.query.page as string, 10) || 1;
  const limit = parseInt(request.query.limit as string, 10) || 20;
  return { users: [], page, limit };
}

export async function POST(request: Request) {
  const data = await request.body;
  return { status: 201, body: { message: "User created", data } };
}
```

Dynamic route:

```typescript
// src/api/users/[id]/route.ts
import { Request } from "@syntay/fastay";

export async function GET(request: Request) {
  const { id } = request.params;
  return { user: { id, name: "John" } };
}
```

Catch-all:

```typescript
// src/api/files/[...path]/route.ts
import { Request } from "@syntay/fastay";

export async function GET(request: Request) {
  const segments = request.params.path.split("/");
  return { segments };
}
```

Handlers for every method:

```typescript
// src/api/webhooks/route.ts
import { Request } from "@syntay/fastay";

export async function ALL(request: Request) {
  return { method: request.method };
}
```

### `src/middlewares/` — request processing

```
src/middlewares/
├── auth.ts
├── logger.ts
├── validate.ts
├── rateLimit.ts
└── middleware.ts          # auto-loaded
```

`middleware.ts` is auto-discovered by `loadFastayMiddlewares`. It must export `middleware`, either as a `createMiddleware(...)` result or as a `MiddlewareMap`.

```typescript
// src/middlewares/middleware.ts
import { createMiddleware } from "@syntay/fastay";
import { auth } from "./auth";
import { logger } from "./logger";

export const middleware = createMiddleware({
  "/api/hello": [logger],
  "/api/whoami": [auth],

  // Wildcard: /api/dashboard and everything below
  "/api/dashboard/*": [auth],

  // Exact: only /api/dashboard/user
  "/api/dashboard/user": [auth],

  // Exact: only /api/dashboard/user/profile
  "/api/dashboard/user/profile": [auth],
});
```

Matching is exact by default. Use `/*` for prefix behavior. `*` in the middle of a path is rejected at boot. Execution order is declaration order.

A custom middleware:

```typescript
// src/middlewares/auth.ts
import { Request, Response, Next } from "@syntay/fastay";
import jwt from "jsonwebtoken";

export async function auth(request: Request, response: Response, next: Next) {
  const header = request.headers.authorization;
  if (!header?.startsWith("Bearer ")) {
    return response.status(401).json({ error: "Unauthorized" });
  }
  try {
    request.user = jwt.verify(header.slice(7), process.env.JWT_SECRET!);
    next();
  } catch {
    return response.status(401).json({ error: "Invalid token" });
  }
}
```

### `src/services/` — business logic

Services hold business logic and data access, away from HTTP concerns. They are plain TypeScript classes or functions, imported by handlers or middleware.

```typescript
// src/services/user-service.ts
export class UserService {
  async createUser(data: { email: string; name: string; age: number }) {
    if (!data.email.includes("@")) throw new Error("Invalid email");
    if (data.age < 18) throw new Error("User must be at least 18");

    const user = await database.users.create({ data });
    await emailService.sendWelcomeEmail(user.email);
    return user;
  }
}
```

Used in a handler:

```typescript
// src/api/users/route.ts
import { Request } from "@syntay/fastay";
import { UserService } from "../../services/user-service";

const userService = new UserService();

export async function POST(request: Request) {
  try {
    const user = await userService.createUser(await request.body);
    return { status: 201, body: { user } };
  } catch (error) {
    return { status: 400, body: { error: (error as Error).message } };
  }
}
```

### `src/utils/` — helpers

Reusable functions, constants, and error classes that do not belong to a service or middleware.

```
src/utils/
├── formatters.ts
├── constants.ts
└── errors.ts
```

```typescript
// src/utils/errors.ts
export class AppError extends Error {
  constructor(
    public statusCode: number,
    public code: string,
    message: string,
  ) {
    super(message);
    this.name = "AppError";
  }
}

export class ValidationError extends AppError {
  constructor(message: string) {
    super(400, "VALIDATION_ERROR", message);
  }
}
```

Fastay does not ship error classes. Define your own and check `error.name` in the error handler.

### `src/index.ts` — entry point

```typescript
// src/index.ts
import { createApp } from "@syntay/fastay";
import "dotenv/config";

void (async () => {
  await createApp({
    apiDir: "./src/api",
    baseRoute: "/api",
    port: Number(process.env.PORT) || 5000,
    enableCors: {
      allowAnyOrigin: process.env.NODE_ENV !== "production",
      credentials: false,
    },
    expressOptions: {
      middlewares: [],
    },
  });
})();
```

`createApp` discovers routes from `apiDir`, loads `src/middlewares/middleware.ts`, applies Express middleware, and starts listening. The default `port` is `5000`. The default `baseRoute` is `/api`. The health check is at `${baseRoute}/health` (`/api/health`).

In production, `fastay build` rewrites `apiDir: "./src/X"` to `apiDir: "./dist/X"` in the compiled `index.js`, so the same source works in dev and prod.

## Supporting directories

### `public/` — static assets

The `public/` directory holds static files: images, CSS, client-side JavaScript, HTML. Fastay does **not** serve them automatically. Enable static serving in `createApp`:

```typescript
await createApp({
  expressOptions: {
    static: [
      { path: "public", options: { maxAge: "1d", etag: true } },
      { path: "uploads", options: { maxAge: "1h", immutable: true } },
    ],
  },
});
```

`static` accepts a single folder or an array. Folders are tried in order; the first one that contains the requested file wins.

```
public/
├── images/
│   ├── logo.png
│   └── favicon.ico
├── styles/
│   └── main.css
└── index.html
```

- `public/images/logo.png` → `/images/logo.png`
- `public/index.html` → `/`

Paths are resolved against `process.cwd()`. Treat them as trusted; do not pass user input to `static`.

Fastay requires explicit configuration for static files so there is no hidden behavior, caching and headers are under your control, and API routes stay separate from static content.

### `fastay.config.json` — build configuration

`fastay build` reads this file. The current schema is:

```json
{
  "outDir": "dist",
  "compiler": {
    "target": "es2020",
    "treeShaking": true,
    "legalComments": "none"
  }
}
```

- `outDir`: output directory (default `dist`).
- `compiler.target`: esbuild target (default `es2020`).
- `compiler.treeShaking`: enable tree shaking (default `false`).
- `compiler.legalComments`: `none`, `inline`, `linked`, or `external`.

`routesDir` is not used by the current build. Routes are compiled from `src/api` to `dist/api` by the same `outbase` as the rest of `src/`.

`fastay.config.json` is optional. Without it, the defaults above apply.

### `package.json`

```json
{
  "name": "my-fastay-app",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "fastay dev",
    "dev:watch": "fastay dev:watch",
    "build": "fastay build",
    "start": "fastay start",
    "lint": "eslint 'src/**/*.{ts,tsx}' --fix",
    "test": "vitest"
  },
  "dependencies": {
    "@syntay/fastay": "^1.0.0"
  },
  "devDependencies": {
    "typescript": "^5.9.3",
    "tsx": "^4.23.13",
    "vitest": "^4.0.17",
    "supertest": "^7.2.2",
    "@types/supertest": "^6.0.3",
    "eslint": "^9.39.1",
    "typescript-eslint": "^8.46.4"
  }
}
```

`"type": "module"` is required; Fastay's output is ESM.

## Advanced patterns

### Feature-based organization

```
src/
├── features/
│   ├── auth/
│   │   ├── route.ts
│   │   ├── service.ts
│   │   └── middleware.ts
│   ├── users/
│   │   ├── route.ts
│   │   ├── service.ts
│   │   └── types.ts
│   └── products/
│       ├── route.ts
│       ├── service.ts
│       └── validators.ts
├── shared/
│   ├── middleware/
│   ├── utils/
│   └── types/
└── index.ts
```

`apiDir` can point to `src/features` if you want each feature folder to be a route folder. Then `src/features/users/route.ts` maps to `/api/users`.

### Module-based organization

```
src/
├── modules/
│   ├── user/
│   │   ├── route.ts
│   │   ├── user.service.ts
│   │   ├── user.repository.ts
│   │   └── user.types.ts
│   └── product/
│       ├── route.ts
│       ├── product.service.ts
│       └── product.repository.ts
├── core/
│   ├── database/
│   └── config/
└── index.ts
```

### Changing `apiDir`

```typescript
await createApp({
  apiDir: "./src/routes",
  baseRoute: "/api/v1",
});
```

In production, `fastay build` rewrites `./src/routes` to `./dist/routes` in the compiled `index.js`. The source keeps the dev path; the build output points to the compiled folder.

## TypeScript configuration

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "lib": ["ES2020"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "resolveJsonModule": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

`module: "ESNext"` and `moduleResolution: "Bundler"` match the ESM output produced by `fastay build`. `paths["@/*"]` is the alias resolved by the post-build import fix.

### Path aliases

```typescript
// instead of relative paths
import { UserService } from "../../services/user-service";

// use path aliases
import { UserService } from "@/services/user-service";
```

`fastay build` rewrites `@/...` to relative paths in `dist/`.

## Environment configuration

Fastay follows the standard Node.js approach. Load `.env` explicitly; Fastay does not read it for you.

```typescript
// src/config/env.ts
import "dotenv/config";

export const config = {
  port: Number(process.env.PORT) || 5000,
  nodeEnv: process.env.NODE_ENV ?? "development",
  databaseUrl: process.env.DATABASE_URL,
  jwtSecret: process.env.JWT_SECRET!,
  get isProduction() {
    return this.nodeEnv === "production";
  },
};
```

Common files:

```
.env               # default, loaded first
.env.local         # local overrides, gitignored
.env.development
.env.production
.env.test
```

`fastay start` sets `NODE_ENV=production` before running `dist/index.js`.

## Testing structure

Fastay does not enforce a testing layout. A common pattern:

```
tests/
├── unit/
│   ├── services/
│   ├── utils/
│   └── middlewares/
├── integration/
│   └── api/
└── fixtures/
    ├── users.ts
    └── products.ts
```

`createApp({ mode: "test" })` does not call `server.listen`, so `supertest` can drive the returned `app` directly:

```typescript
import request from "supertest";
import { createApp } from "@syntay/fastay";

const { app } = await createApp({ mode: "test" });

const res = await request(app).get("/api/hello");
expect(res.status).toBe(200);
```

## Deployment

### Build and run

1. `npm ci`
2. `npm run build` → produces `dist/`
3. `NODE_ENV=production npm start` → runs `dist/index.js`

`fastay start` sets `NODE_ENV=production` and runs `dist/index.js`. It does not compile; run `fastay build` first.

### Docker

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

ENV NODE_ENV=production
EXPOSE 5000

CMD ["npm", "start"]
```

`node:22-alpine` matches the Node version Fastay targets. `npm ci` installs dev dependencies (needed for the build), then `npm run build` compiles. For a slimmer image, add a second stage that copies only `dist/`, `package.json`, and production dependencies.

### Checklist

- `npm test` passes.
- `npm run build` succeeds.
- `.env.production` is set on the target.
- Database migrations are applied.
- HTTPS is terminated in front of the app.
- `NODE_ENV=production` is set.
- Port is open.

## Anti-patterns

### One giant route file

```typescript
// wrong: src/api/all-routes.ts with dozens of handlers
// right: one folder per resource, one route.ts per endpoint
```

### Business logic inside handlers

```typescript
// wrong: database and email calls inside the handler
export async function POST(request: Request) {
  const data = await request.body;
  const user = await prisma.user.create({ data });
  await sendEmail(user.email);
  return { user };
}

// right: delegate to a service
export async function POST(request: Request) {
  const user = await userService.createUser(await request.body);
  return { user };
}
```

### Global mutable state in middleware

```typescript
// wrong: shared across requests
let requestCount = 0;

// right: per-request, or external storage
request.requestId = crypto.randomUUID();
```

### Helpers inside `src/api`

Helpers in `src/api` are not loaded at boot, so they are safe. But they are also not routes: if you want a file to be a route, it must be named `route.*`. Do not name helpers `route.ts` expecting them to run; they will be registered as routes.

## Migrating from Express

```
# Express
src/
├── routes/
│   ├── users.js
│   └── products.js
├── controllers/
├── models/
└── app.js

# Fastay
src/
├── api/
│   ├── users/route.ts
│   └── products/route.ts
├── services/
└── middlewares/
```

- `routes/users.js` + `controllers/users.js` collapse into `api/users/route.ts` (HTTP) + `services/user-service.ts` (logic).
- `app.use(auth)` becomes `middlewares: { "/api/*": [auth] }` in `src/middlewares/middleware.ts`.
- `app.use(cors())` becomes `enableCors` in `createApp`, or `expressOptions.middlewares: [cors()]` if you need custom behavior.

## Customizing the structure

`apiDir` is configurable:

```typescript
await createApp({ apiDir: "./src/routes", baseRoute: "/api/v1" });
```

`fastay build` rewrites `./src/X` to `./dist/X` in the compiled `index.js`. A custom path like `./src/routes` becomes `./dist/routes` without changes to the source. Absolute paths and paths outside `src/` are left as-is.

## Best practices

1. Follow the defaults until you have a reason not to.
2. Keep route handlers thin; move logic to services.
3. Use `route.*` for routes and anything else for helpers.
4. Type `request.body` and `request.query` explicitly; they are `any` and `string | string[] | undefined`.
5. Declare middleware in `src/middlewares/middleware.ts`; exact match by default, `/*` for prefix.
6. Use `request.cookies.set` instead of `response.cookie` so cookies share the flush queue.
7. Configure static folders explicitly; Fastay does not serve them automatically.
8. Load `.env` yourself; Fastay does not read it.
9. Use `mode: "test"` in tests so `createApp` does not open a port.
10. Run `fastay build` before `fastay start`; the CLI does not compile on start.
