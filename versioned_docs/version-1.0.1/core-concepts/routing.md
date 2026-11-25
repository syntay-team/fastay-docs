---
title: "Routing"
---

# Routing System

Fastay uses file-based routing: the directory tree under `apiDir` defines the routes, and each `route.ts` file exports one function per HTTP method. There is no manual registration.

## Route files

Only files named `route.ts`, `route.js`, `route.mts`, or `route.mjs` are treated as routes. Other files in the same folder (helpers, types, JSON data) are ignored at boot, so route files can import them without side effects.

```

src/
├── api/
│ ├── hello/
│ │ └── route.ts # → /api/hello
│ ├── users/
│ │ └── route.ts # → /api/users
│ └── products/
│ └── route.ts # → /api/products

```

A file named `helpers.ts` next to `route.ts` is **not** imported during boot. Only `route.*` files are loaded.

## First route

```typescript
// src/api/hello/route.ts
import { Request } from "@syntay/fastay";

export async function GET() {
  return { message: "Hello World" };
}

export async function POST(request: Request) {
  const body = await request.body;
  return { message: "Data received", received: body };
}
```

- `src/api/hello/route.ts` maps to `/api/hello`.
- Each exported function handles one HTTP method.
- `request.body` is a Promise; always `await` it.
- The return value is serialized by the wrapper (see [Response Object](../api-reference/response-object.md)).

`import { Request }` works at runtime because Fastay exports a value stub. `import type { Request }` is also accepted and preferred in TypeScript.

## Nested routes

```text
src/api/
├── users/
│   ├── route.ts          # /api/users
│   └── profile/
│       └── route.ts      # /api/users/profile
└── posts/
    ├── route.ts          # /api/posts
    └── comments/
        └── route.ts      # /api/posts/comments
```

The folder structure is the URL structure. There is no separate route definition.

## Dynamic routes

Use square brackets in the folder name:

```text
src/api/
├── users/
│   ├── [id]/
│   │   └── route.ts      # /api/users/:id
│   └── [id]/posts/
│       └── route.ts      # /api/users/:id/posts
```

```typescript
// src/api/users/[id]/route.ts
import { Request } from "@syntay/fastay";

export async function GET(request: Request) {
  const { id } = request.params;
  return { id };
}
```

Parameter names are sanitized: `[user-id]` becomes `:user_id`, so the key is `request.params.user_id`. Only letters, digits, and underscores survive sanitization.

You can combine multiple dynamic segments: `[userId]/posts/[postId]`.

## Catch-all routes

Use `[...name]` to capture one or more segments:

```text
src/api/files/[...path]/route.ts   # → /api/files/*path
```

```typescript
// src/api/files/[...path]/route.ts
import { Request } from "@syntay/fastay";

export async function GET(request: Request) {
  const segments = request.params.path.split("/");
  return { segments };
}
```

```
GET /api/files/a/b/c
→ request.params.path = "a/b/c"
→ segments = ["a", "b", "c"]
```

Rules:

- `[...name]` requires at least one segment. `/api/files` alone does not match; `/api/files/` matches with an empty string.
- Optional catch-all (`[[...name]]`) is not supported natively. Use two route files if you need both `/files` and `/files/a/b`.

The catch-all maps to `*path` in Express 5. In Express 4, it maps to `*` and the value is in `request.params[0]`. Fastay detects the Express version at boot.

## HTTP methods

Export one function per method:

```typescript
// src/api/users/route.ts
import { Request } from "@syntay/fastay";

export async function GET() {
  return { users: [{ id: 1, name: "John" }] };
}

export async function POST(request: Request) {
  const body = await request.body;
  return { status: 201, body: { user: body } };
}

export async function PUT(request: Request) {
  const body = await request.body;
  return { message: "Replaced", data: body };
}

export async function PATCH(request: Request) {
  const updates = await request.body;
  return { message: "Patched", updates };
}

export async function DELETE() {
  return { message: "Deleted" };
}
```

Supported method exports: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`, `HEAD`.

### Handlers for every method

Export `ALL` (or `ANY`) to handle any HTTP method. This is useful for webhooks, proxies, and generic OPTIONS handlers:

```typescript
// src/api/webhooks/route.ts
import { Request } from "@syntay/fastay";

export async function ALL(request: Request) {
  const body = await request.body;
  return { method: request.method, received: body };
}
```

`ALL` maps to `router.all("/", handler)`. It runs after the per-method handlers, so if you export both `GET` and `ALL`, a GET request runs `GET` and does not fall through to `ALL`.

### HEAD and OPTIONS

If you do not export `HEAD`, Express answers `HEAD` requests automatically for routes that define `GET` (same headers, no body). If you do not export `OPTIONS`, Express answers with the allowed methods.

## Request data

### Route parameters

```typescript
// src/api/users/[id]/route.ts
import { Request } from "@syntay/fastay";

export async function GET(request: Request) {
  const { id } = request.params;

  if (!/^\d+$/.test(id)) {
    return { status: 400, body: { error: "Invalid user ID" } };
  }

  const user = await database.users.findUnique({ where: { id: parseInt(id) } });
  if (!user) {
    return { status: 404, body: { error: "User not found" } };
  }

  return { user };
}
```

### Query parameters

```typescript
// GET /api/users?role=admin&page=2&limit=10
export async function GET(request: Request) {
  const role = request.query.role as string | undefined;
  const page = parseInt(request.query.page as string, 10) || 1;
  const limit = parseInt(request.query.limit as string, 10) || 20;

  const where: any = {};
  if (role) where.role = role;

  const [users, total] = await Promise.all([
    database.users.findMany({
      where,
      skip: (page - 1) * limit,
      take: limit,
    }),
    database.users.count({ where }),
  ]);

  return {
    users,
    pagination: { page, limit, total, totalPages: Math.ceil(total / limit) },
  };
}
```

Query values are strings. Repeated keys become arrays (`?tag=a&tag=b` → `["a", "b"]`). Convert to numbers or booleans explicitly.

### JSON body

```typescript
// src/api/users/route.ts
import { Request } from "@syntay/fastay";

interface CreateUser {
  name: string;
  email: string;
  password: string;
  role?: string;
}

export async function POST(request: Request) {
  const data = (await request.body) as CreateUser;

  if (!data.name || !data.email || !data.password) {
    return { status: 400, body: { error: "Missing required fields" } };
  }

  const user = await database.users.create({
    data: {
      name: data.name,
      email: data.email,
      passwordHash: hashPassword(data.password),
      role: data.role ?? "user",
    },
  });

  return { status: 201, body: { user } };
}
```

### FormData body

```typescript
// src/api/upload/route.ts
import { Request } from "@syntay/fastay";

export async function POST(request: Request) {
  const formData = await request.formData();

  const title = formData.get("title") as string;
  const file = formData.get("file") as FastayFile | null;

  if (!title || !file) {
    return { status: 400, body: { error: "Title and file are required" } };
  }

  const buffer = Buffer.from(await file.arrayBuffer());
  // save buffer...

  return {
    message: "File uploaded",
    file: { name: file.name, type: file.type, size: file.size },
  };
}
```

`FastayFile` has `name`, `type`, `size`, `buffer`, and `arrayBuffer()`. It has no filesystem `path`. Use `buffer` or `arrayBuffer()` to read the content.

For multiple files with the same field name, use `formData.getAll("files")`.

## Response handling

The wrapper in `router.ts` turns the return value into an HTTP response. See [Response Object](../api-reference/response-object.md) for the full contract.

```typescript
// JSON (default)
return { message: "Hello" };

// String
return "Hello";

// Number
return 42;

// Array
return [1, 2, 3];

// No content (204)
return undefined;
// or no return at all

// null is a value, not "no content"
return null; // 200 text/plain, body "null"
```

For status, headers, cookies, redirect, file, stream, raw, and static responses, return a `FastayResponse` object:

```typescript
return {
  status: 201,
  body: { user },
  headers: { Location: `/api/users/${user.id}` },
};
```

## Common response types

### File download

```typescript
import path from "path";
import fs from "fs";

export async function GET(request: Request) {
  const reportPath = path.join(
    process.cwd(),
    "reports",
    `${request.params.id}.pdf`,
  );

  if (!fs.existsSync(reportPath)) {
    return { status: 404, body: { error: "Report not found" } };
  }

  return {
    file: {
      path: reportPath,
      filename: `report-${request.params.id}.pdf`,
    },
  };
}
```

`file` uses `res.download`. `filename` sets the `Content-Disposition` filename. There is no `contentType` field on `file`; set a `Content-Type` header if needed, or use `static`.

### Stream

```typescript
import fs from "fs";
import path from "path";

export async function GET(request: Request) {
  const videoPath = path.join(
    process.cwd(),
    "videos",
    `${request.params.id}.mp4`,
  );
  const stats = fs.statSync(videoPath);

  return {
    stream: fs.createReadStream(videoPath),
    headers: {
      "Content-Type": "video/mp4",
      "Content-Length": stats.size.toString(),
    },
  };
}
```

Fastay attaches an `error` listener to the stream and forwards errors to the error handler.

### Redirect

```typescript
return { redirect: "/new-location", status: 302 };
```

`status` defaults to `302` when `redirect` is set.

## Error handling

### Route-level

```typescript
export async function GET(request: Request) {
  try {
    const user = await database.users.findUnique({
      where: { id: parseInt(request.params.id) },
    });
    if (!user) return { status: 404, body: { error: "User not found" } };
    return { user };
  } catch (error) {
    console.error("Error fetching user:", error);
    return { status: 500, body: { error: "Internal server error" } };
  }
}
```

### Throwing errors

Throw from a handler to hand control to the global error handler:

```typescript
export async function POST(request: Request) {
  const data = await request.body;
  if (!data.email) {
    throw new ValidationError("Email is required");
  }
  return { user: await createUser(data) };
}
```

```typescript
// src/utils/errors.ts
export class AppError extends Error {
  constructor(
    public statusCode: number,
    public code: string,
    message: string,
    public details?: any,
  ) {
    super(message);
    this.name = "AppError";
  }
}

export class ValidationError extends AppError {
  constructor(message: string, details?: any) {
    super(400, "VALIDATION_ERROR", message, details);
  }
}
```

Fastay's wrapper catches thrown errors and calls `next(err)`. The global error handler (`expressOptions.errorHandler`) or the default one responds. If the response has already started (`res.headersSent`), the wrapper logs the error and returns without calling `next(err)`.

Fastay does not ship `AppError` or `ValidationError`. Define your own or use a library.

## Best practices

### Organize by resource

```text
src/api/
├── auth/
│   ├── login/route.ts
│   ├── register/route.ts
│   └── logout/route.ts
├── users/
│   ├── route.ts
│   ├── [id]/route.ts
│   └── [id]/posts/route.ts
├── posts/
│   ├── route.ts
│   └── [id]/
│       ├── route.ts
│       └── comments/route.ts
└── admin/
    ├── users/route.ts
    └── analytics/route.ts
```

### Consistent response shape

```typescript
// src/utils/response.ts
export function success<T>(data: T, meta?: Record<string, any>) {
  return { success: true, data, meta };
}

export function failure(code: string, message: string, details?: any) {
  return { success: false, error: { code, message, details } };
}
```

### Validate input

Fastay does not validate bodies or queries. Use Zod, Valibot, or Yup inside the handler, or write a Fastay middleware that runs only on the relevant method (see [Middleware API](../api-reference/middleware-api.md)).

```typescript
import { z } from "zod";

const CreateUser = z.object({
  name: z.string().min(2),
  email: z.string().email(),
  password: z.string().min(8),
});

export async function POST(request: Request) {
  const result = CreateUser.safeParse(await request.body);
  if (!result.success) {
    return {
      status: 400,
      body: { error: "Validation failed", details: result.error.issues },
    };
  }
  // result.data is typed and coerced
  return { user: await createUser(result.data) };
}
```

### Security

- Validate and sanitize input.
- Use HTTPS in production; set `secure: true` on cookies.
- Add rate limiting on public endpoints.
- Configure CORS explicitly (`enableCors`).
- Do not expose internal error details in production.

### Performance

- Paginate list endpoints.
- Stream large files instead of buffering.
- Index frequently filtered database fields.
- Return `202 Accepted` for long-running work and process asynchronously.

## Development vs production

In development (`mode: "dev"` or `NODE_ENV !== "production"`), routes are loaded from `src/api` and TypeScript files are executed directly. In production, they are loaded from `dist/api`, which `fastay build` produces.

The `fastay build` CLI rewrites `apiDir: "./src/X"` to `apiDir: "./dist/X"` in the compiled `index.js`, so a custom `apiDir` (for example `./src/routes`) keeps working in production without changes to the source.

## Troubleshooting

**Route not found**

- The file must be named `route.ts`, `route.js`, `route.mts`, or `route.mjs`. `index.ts` and `routes.ts` are not routes.
- The file must be inside `apiDir`.
- Check the boot log: each route is printed as `[METHOD] /api/path`.

**Catch-all not matching**

- `[...path]` requires at least one segment. `/api/files` does not match; `/api/files/` does.
- The value is in `request.params.path`. In Express 4 it is in `request.params[0]`.

**`request.body` is undefined**

- `request.body` is a Promise. Use `await request.body`.
- The `Content-Type` must be `application/json` for JSON bodies. Fastay parses it automatically.

**JSON import fails in dev**

- Node 22 requires `import data from "./data.json" with { type: "json" }`. The `fastay build` CLI adds the attribute in `dist/`, but in dev the source must include it.

**Custom `apiDir` ignored in production**

- `fastay build` rewrites `./src/X` to `./dist/X`. If you pass an absolute path or a path outside `src/`, the rewrite is skipped and the path is used as-is.

## See Also

- [Middleware](../api-reference/middleware-api.md)
- [Request Object](../api-reference/request-object.md)
- [Response Object](../api-reference/response-object.md)
- [createApp](../api-reference/create-app.md)
