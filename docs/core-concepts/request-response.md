---
title: "Request & Response"
---

# Request & Response Objects

In Fastay, every route handler receives `Request` and `Response` objects. They extend the Express equivalents and add Fastay-specific features: parsed cookies, `formData()`, and the return-value wrapper.

## Overview

Handlers receive `(request, response)`. The first argument is always the request. The second is the response.

```typescript
import { Request, Response } from "@syntay/fastay";

export async function GET(request: Request, response: Response) {
  return { method: request.method };
}

export async function POST(request: Request) {
  const body = await request.body;
  return { body };
}
```

The `response` argument is optional. If a handler only returns a value, Fastay serializes it. If a handler needs Express methods (`res.render`, `res.cookie`, `res.status`), it uses the second argument and returns nothing.

### Key features

- TypeScript-first. `Request` and `Response` extend the Express interfaces.
- `request.body` is a Promise; `await` it.
- `request.formData()` parses `multipart/form-data` into a `FastayFormData`.
- `request.cookies` is a `RequestCookies` instance with `get`, `set`, `delete`, `clear`.
- The return value is serialized automatically. Supported shapes: plain values, `FastayResponse`, `undefined` (204).

## The Request Object

### Accessing request data

```typescript
export async function GET(request: Request) {
  const method = request.method; // "GET", "POST", ...
  const url = request.url; // "/users?sort=desc" (mount stripped)
  const path = request.path; // "/users"
  const originalUrl = request.originalUrl; // "/api/users?sort=desc"

  const authHeader = request.headers.authorization;
  const contentType = request.get("content-type");

  const clientIp = request.ip;
  const hostname = request.hostname;

  return { method, path, clientIp };
}
```

`request.url` has the mount path stripped by Express. Use `request.originalUrl` for the full path.

### Query parameters

Query strings are parsed automatically. Values are strings. Repeated keys become arrays.

```typescript
// GET /api/users?role=admin&page=2&limit=20&tag=a&tag=b
export async function GET(request: Request) {
  const role = request.query.role; // "admin"
  const page = request.query.page; // "2"
  const tags = request.query.tag; // ["a", "b"]

  const pageNum = parseInt(request.query.page as string, 10) || 1;
  const limitNum = parseInt(request.query.limit as string, 10) || 20;

  return { role, page: pageNum, limit: limitNum, tags };
}
```

`request.query` is typed as `Record<string, string | string[] | undefined>`. Cast or parse values before using them as numbers or booleans.

### Route parameters

Dynamic segments become `request.params`. Names are sanitized: `[user-id]` becomes `:user_id`.

```typescript
// File: src/api/users/[userId]/route.ts
// GET /api/users/123
export async function GET(request: Request) {
  const userId = request.params.userId; // "123"

  if (!userId || !/^\d+$/.test(userId)) {
    return { status: 400, body: { error: "Invalid user ID" } };
  }

  return { userId: parseInt(userId, 10) };
}
```

Catch-all segments go to `request.params.path`:

```typescript
// File: src/api/files/[...path]/route.ts
// GET /api/files/a/b/c
export async function GET(request: Request) {
  const segments = request.params.path.split("/"); // ["a", "b", "c"]
  return { segments };
}
```

### Request body

`request.body` is a Promise. Always `await` it.

```typescript
interface CreateUser {
  name: string;
  email: string;
  age?: number;
}

export async function POST(request: Request) {
  const body = (await request.body) as CreateUser;
  return { received: body };
}
```

Fastay parses JSON and URL-encoded bodies before the handler runs. The default limit is `10mb`; change it with `expressOptions.jsonOptions`.

Accessing `request.body` without `await` returns the Promise, not the data. This is intentional: it lets Fastay support JSON, URL-encoded, and streamed bodies uniformly.

### FormData

For `multipart/form-data`, use `request.formData()`. It returns a `FastayFormData` with `get`, `getAll`, `has`, `append`, `set`, `delete`, `entries`, and `raw`.

```typescript
export async function POST(request: Request) {
  const formData = await request.formData();

  const name = formData.get("name") as string;
  const avatar = formData.get("avatar") as FastayFile | null;

  if (!avatar) {
    return { status: 400, body: { error: "No avatar uploaded" } };
  }

  const buffer = Buffer.from(await avatar.arrayBuffer());

  return {
    name,
    avatar: {
      name: avatar.name,
      size: avatar.size,
      type: avatar.type,
      bytes: buffer.length,
    },
  };
}
```

`FastayFile` has `name`, `type`, `size`, `buffer`, and `arrayBuffer()`. It does **not** have a filesystem `path`. Use `buffer` or `arrayBuffer()` to read the content.

Multiple files with the same field name:

```typescript
const files = formData.getAll("files") as FastayFile[];
```

`FastayFormData` is not the browser `FormData`. It implements `get`, `getAll`, `has`, `append`, `set`, `delete`, `entries`, and `raw`, but not `keys`, `values`, `forEach`, or `[Symbol.iterator]`.

### Cookies

`request.cookies` is a `RequestCookies` instance.

```typescript
export async function GET(request: Request) {
  const hasSession = request.cookies.has("session_id");
  const sessionId = request.cookies.get("session_id");
  const all = request.cookies.all();

  return { authenticated: hasSession, sessionId: sessionId?.value, all };
}

export async function POST(request: Request) {
  request.cookies.set("session_id", "abc123", {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    path: "/",
  });

  request.cookies.delete("old_session", { path: "/" });

  return { ok: true };
}
```

Cookies set with `set()` are queued and flushed on `res.end`. They are not sent until the response ends. `delete(name)` reuses the `path` and `domain` from the corresponding `set` call in the same request; if the cookie was set in a previous request, pass the path explicitly.

### Authentication

`request.user` is not populated by Fastay. Set it in your own middleware.

```typescript
// src/middlewares/auth.ts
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

```typescript
// in a route
export async function GET(request: Request) {
  return { user: request.user };
}
```

Type `request.user` with module augmentation:

```typescript
// types/fastay.d.ts
declare global {
  namespace Express {
    interface Request {
      user?: { id: string; role: string };
    }
  }
}
```

## The Response Object

The response argument gives access to Express methods. Most handlers do not need it: returning a value is enough. Use `response` when you need `res.render`, `res.cookie`, or to send the response yourself.

### Returning values

```typescript
export async function GET() {
  return { message: "Hello" }; // 200 application/json
}

export async function GET() {
  return "Hello"; // 200 text/plain
}

export async function GET() {
  return 42; // 200 text/plain "42"
}

export async function GET() {
  return [1, 2, 3]; // 200 application/json
}

export async function DELETE() {
  return undefined; // 204 No Content
}

export async function GET() {
  return null; // 200 text/plain "null"
}
```

`undefined` (or no return) produces `204`. `null` is a value: it is sent as the string `"null"` with `text/plain`.

### Returning a response object

```typescript
export async function POST(request: Request) {
  const data = await request.body;

  return {
    status: 201,
    body: { success: true, data },
    headers: {
      Location: `/api/resources/${data.id}`,
      "X-Custom-Header": "value",
    },
    cookies: {
      auth_token: {
        value: "jwt_token_here",
        options: {
          httpOnly: true,
          secure: process.env.NODE_ENV === "production",
          maxAge: 24 * 60 * 60 * 1000,
          sameSite: "strict",
          path: "/",
        },
      },
    },
  };
}
```

The wrapper evaluates `redirect`, `file`, `stream`, `raw`, `static`, and `body` in that order, and returns after the first match. Headers and cookies are applied before the body is sent.

### Using Express methods

```typescript
export async function GET(request: Request, response: Response) {
  response.status(201);
  response.setHeader("X-API-Version", "1.0.0");
  response.set({
    "Cache-Control": "public, max-age=3600",
    "X-Request-ID": generateRequestId(),
  });

  return { message: "Created" };
}
```

`response.set()` accepts an object of headers. `response.setHeader()` accepts a single header.

### Setting cookies with Express

```typescript
export async function POST(request: Request, response: Response) {
  response.cookie("session_token", "encrypted", {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "strict",
    maxAge: 24 * 60 * 60 * 1000,
    path: "/",
  });

  response.clearCookie("old_session");

  return { ok: true };
}
```

`response.cookie` writes the header immediately and bypasses the `RequestCookies` queue. Prefer `request.cookies.set` for new code, so cookies from `request.cookies.set` and `return { cookies }` share the same queue.

### `res.render`

`res.render` sends the response itself and returns nothing. Do not `return res.render(...)`: the wrapper would see `undefined` and try to send `204` on top of the rendered response.

```typescript
export async function GET(request: Request, response: Response) {
  response.render("index", { title: "Hello" });
  // no return
}
```

## Content negotiation

Fastay does not negotiate content types automatically. Use `request.accepts`:

```typescript
export async function GET(request: Request) {
  const accept = request.get("accept");

  if (accept?.includes("application/xml")) {
    return {
      raw: `<?xml version="1.0"?><response><status>ok</status></response>`,
      headers: { "Content-Type": "application/xml" },
    };
  }

  if (accept?.includes("text/html")) {
    return {
      raw: `<!DOCTYPE html><html><body><h1>API</h1></body></html>`,
      headers: { "Content-Type": "text/html" },
    };
  }

  return { status: "ok" };
}
```

### Security headers

```typescript
export async function GET(request: Request, response: Response) {
  response.setHeader("X-Content-Type-Options", "nosniff");
  response.setHeader("X-Frame-Options", "DENY");
  response.setHeader("X-XSS-Protection", "1; mode=block");
  response.setHeader("Cache-Control", "private, max-age=300");
  return { data: "secure" };
}
```

## Response types

### File download

```typescript
export async function GET() {
  return {
    file: {
      path: "/path/to/document.pdf",
      filename: "document.pdf",
    },
  };
}
```

`file` uses `res.download`. `filename` sets the `Content-Disposition` filename. There is no `contentType` field on `file`; set a `Content-Type` header if needed, or use `static`.

### Static file

```typescript
export async function GET() {
  return {
    static: {
      path: "/path/to/image.png",
      contentType: "image/png",
    },
  };
}
```

`static` uses `res.sendFile` and sets `Content-Type` from `contentType` or from the file extension. The path is resolved against `process.cwd()`. Treat the path as trusted; do not pass user input to it.

### Redirect

```typescript
export async function GET() {
  return { redirect: "/new-location", status: 302 };
}
```

`status` defaults to `302` when `redirect` is set.

### Stream

```typescript
import fs from "fs";

export async function GET() {
  return {
    stream: fs.createReadStream("/path/to/video.mp4"),
    headers: {
      "Content-Type": "video/mp4",
      "Content-Length": fs.statSync("/path/to/video.mp4").size.toString(),
    },
  };
}
```

Fastay attaches an `error` listener to the stream and forwards errors to the error handler.

## Practical examples

### User registration

```typescript
export async function POST(request: Request) {
  const data = await request.body;

  if (!data.email || !data.password) {
    return { status: 400, body: { error: "Email and password are required" } };
  }

  const user = await database.users.create({
    data: {
      email: data.email,
      passwordHash: await hashPassword(data.password),
      name: data.name,
    },
  });

  const token = generateJWT({ userId: user.id });

  return {
    status: 201,
    body: {
      message: "User registered",
      user: { id: user.id, email: user.email },
    },
    cookies: {
      auth_token: {
        value: token,
        options: {
          httpOnly: true,
          secure: process.env.NODE_ENV === "production",
          maxAge: 7 * 24 * 60 * 60 * 1000,
          sameSite: "strict",
          path: "/",
        },
      },
    },
  };
}
```

### File upload

```typescript
export async function POST(request: Request) {
  const formData = await request.formData();

  const title = formData.get("title") as string;
  const file = formData.get("file") as FastayFile | null;

  if (!title || !file) {
    return { status: 400, body: { error: "Title and file are required" } };
  }

  const buffer = Buffer.from(await file.arrayBuffer());
  const fileName = `${Date.now()}-${Math.random().toString(36).slice(2)}.${file.name.split(".").pop()}`;
  const filePath = `/uploads/${fileName}`;

  await writeFile(path.join(process.cwd(), "public", filePath), buffer);

  return {
    status: 200,
    body: {
      message: "File uploaded",
      file: {
        originalName: file.name,
        storedName: fileName,
        size: file.size,
        type: file.type,
        url: filePath,
      },
    },
  };
}
```

## Best practices

### Validate input early

```typescript
export async function POST(request: Request) {
  const data = await request.body;

  const required = ["name", "email", "password"];
  const missing = required.filter((f) => !data[f]);
  if (missing.length > 0) {
    return { status: 400, body: { error: "Missing required fields", missing } };
  }

  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(data.email)) {
    return { status: 400, body: { error: "Invalid email format" } };
  }

  return { user: await createUser(data) };
}
```

For larger schemas, use Zod or Valibot inside the handler.

### Use appropriate status codes

```typescript
return { status: 201, body: created }; // 201 Created
return { status: 204 }; // 204 No Content
return { status: 400, body: { error } }; // 400 Bad Request
return { status: 401, body: { error } }; // 401 Unauthorized
return { status: 403, body: { error } }; // 403 Forbidden
return { status: 404, body: { error } }; // 404 Not Found
return { status: 409, body: { error } }; // 409 Conflict
return { status: 500, body: { error } }; // 500 Internal Server Error
```

### Handle errors without exposing internals

```typescript
export async function GET(request: Request) {
  try {
    const data = await database.find(request.params.id);
    if (!data) {
      return {
        status: 404,
        body: { error: "Not found", id: request.params.id },
      };
    }
    return { data };
  } catch (error) {
    console.error("Request failed:", error);
    const isProd = process.env.NODE_ENV === "production";
    return {
      status: 500,
      body: {
        error: "Internal server error",
        ...(isProd ? {} : { details: (error as Error).message }),
      },
    };
  }
}
```

## Common patterns

### Pagination

```typescript
export async function GET(request: Request) {
  const page = parseInt(request.query.page as string, 10) || 1;
  const limit = parseInt(request.query.limit as string, 10) || 20;
  const offset = (page - 1) * limit;

  const [items, total] = await Promise.all([
    database.items.findMany({
      skip: offset,
      take: limit,
      orderBy: { createdAt: "desc" },
    }),
    database.items.count(),
  ]);

  const totalPages = Math.ceil(total / limit);

  return {
    body: {
      items,
      pagination: {
        page,
        limit,
        total,
        totalPages,
        hasNext: page < totalPages,
        hasPrev: page > 1,
      },
    },
  };
}
```

### API versioning via headers

```typescript
export async function GET(request: Request) {
  const version = request.get("x-api-version") || "v1";

  if (version === "v2") {
    return {
      data: {
        /* v2 shape */
      },
      meta: { version: "v2" },
    };
  }

  if (version === "v1") {
    return {
      data: {
        /* v1 shape */
      },
      meta: { version: "v1" },
    };
  }

  return {
    status: 400,
    body: { error: "Unsupported API version", supported: ["v1", "v2"] },
  };
}
```

## Troubleshooting

### `request.body` is undefined

`request.body` is a Promise. Access it with `await`.

```typescript
const body = request.body; // Promise, not data
const body = await request.body; // parsed data
```

Fastay parses JSON and URL-encoded bodies before the handler runs. If `await request.body` is still empty, check that the request has `Content-Type: application/json` (or `application/x-www-form-urlencoded`).

### Cannot set headers after they are sent

Sending a response twice causes this error. Once `response.json()`, `response.send()`, or the returned value has been serialized, the response is finalized.

```typescript
// wrong: sends twice
response.status(401).json({ error: "Unauthorized" });
response.json({ data: "secret" });

// correct: stop after sending
response.status(401).json({ error: "Unauthorized" });
return;
```

The same applies to `request.cookies.set` followed by a direct response: the cookie queue is flushed on `res.end`, so it works. But `response.json` followed by `response.json` throws.

### File upload not working

File uploads require `multipart/form-data` and `request.formData()`. `request.body` does not parse multipart.

```typescript
const formData = await request.formData();
const file = formData.get("file") as FastayFile | null;
```

If `formData.get("file")` returns `null`, check that the field name matches the one in the request and that the `Content-Type` is `multipart/form-data`.

### Cookies not being set

Cookie behavior is controlled by the browser and by the options you pass.

```typescript
request.cookies.set("name", "value", {
  httpOnly: true,
  secure: true, // requires HTTPS
  sameSite: "none", // required for cross-site cookies
  domain: ".example.com",
  path: "/",
});
```

If the cookie is missing in the browser:

- `secure: true` requires HTTPS. On HTTP, the browser drops the cookie.
- `sameSite: "none"` requires `secure: true`.
- `domain` must match the response host.
- `path` must match the request path.
- The cookie queue is flushed on `res.end`. If the handler throws before responding, the cookie is not sent.

### `request.user` is undefined

Fastay does not populate `request.user`. Set it in a middleware that runs before the handler. See [Middleware API](../api-reference/middleware-api.md).

> If a request reaches a route handler, all registered middlewares have already completed successfully.
