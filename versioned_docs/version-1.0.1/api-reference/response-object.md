---
title: "Response Object"
description: "API reference for Fastay's response handling, including automatic formatting and advanced response configuration."
---

# Response Object

Fastay lets route handlers return plain values or a response configuration object. The wrapper in `router.ts` turns the return value into an HTTP response, so handlers rarely need to touch the Express `res` directly.

## How responses are produced

A handler can do one of three things:

1. Return a plain value (object, string, number, array, `null`, `undefined`). Fastay serializes it.
2. Return a `FastayResponse` object with `status`, `body`, `headers`, `cookies`, `redirect`, `file`, `stream`, `raw` or `static`.
3. Call `res.*` directly (Express methods) and return nothing. Fastay detects `res.headersSent` and does not send a second response.

If the handler returns a value and has not written to `res`, Fastay sends the response. If it has already written (for example, `res.render`), Fastay leaves it alone.

## Response Types

```typescript
interface FastayResponse {
  status?: number;
  body?: any;
  redirect?: string;
  headers?: Record<string, string>;
  cookies?: Record<string, FastayCookie>;
  file?: FastayFile;
  stream?: NodeJS.ReadableStream;
  raw?: Buffer | string;
  static?: FastayStatic;
}

interface FastayCookie {
  value: string;
  options?: {
    path?: string;
    httpOnly?: boolean;
    secure?: boolean;
    sameSite?: "lax" | "strict" | "none";
    domain?: string;
    maxAge?: number;
  };
}

interface FastayFile {
  path: string;
  filename?: string;
  options?: any;
}

interface FastayStatic {
  path: string;
  contentType?: string;
}
```

## Simple Return Values

The wrapper checks the type of the returned value and picks the matching response.

### Objects and arrays

Returned as JSON with `Content-Type: application/json`.

```typescript
export async function GET() {
  return { message: "Hello", count: 42 };
}
// 200 OK, application/json
// {"message":"Hello","count":42}
```

```typescript
export async function GET() {
  return [1, 2, 3];
}
// 200 OK, application/json
// [1,2,3]
```

### Strings, numbers, booleans

Sent as text with `Content-Type: text/plain`.

```typescript
export async function GET() {
  return "Hello World";
}
// 200 OK, text/plain
// Hello World
```

```typescript
export async function GET() {
  return 42;
}
// 200 OK, text/plain
// 42
```

### `null`

Sent as the literal string `null` with `Content-Type: text/plain`. This is intentional: `null` is a value, not "no response". If you want `204`, return `undefined` instead.

```typescript
export async function GET() {
  return null;
}
// 200 OK, text/plain
// null
```

### `undefined` or no return

Returns `204 No Content`.

```typescript
export async function DELETE() {
  // no return
}
// 204 No Content
```

```typescript
export async function DELETE() {
  return undefined;
}
// 204 No Content
```

## Advanced Response Configuration

Return a `FastayResponse` object to control status, headers, cookies, and body.

### Status and body

```typescript
export async function POST(request: Request) {
  const body = await request.body;
  return {
    status: 201,
    body: { success: true, data: body },
  };
}
// 201 Created, application/json
```

If `body` is omitted, the whole object is serialized (minus the recognized keys). If `body` is present, only `body` is serialized.

### Custom headers

```typescript
export async function GET() {
  return {
    status: 200,
    body: { data: "value" },
    headers: {
      "X-Custom-Header": "custom-value",
      "Cache-Control": "public, max-age=3600",
    },
  };
}
```

Headers are applied before the body. If you set `Content-Type` in `headers`, it wins over the default.

### Cookies

```typescript
export async function POST() {
  return {
    status: 200,
    body: { message: "Login successful" },
    cookies: {
      auth_token: {
        value: generateAuthToken(),
        options: {
          httpOnly: true,
          secure: process.env.NODE_ENV === "production",
          maxAge: 24 * 60 * 60 * 1000,
          sameSite: "strict",
          path: "/",
        },
      },
      user_prefs: {
        value: "dark_mode",
        options: { maxAge: 30 * 24 * 60 * 60 * 1000 },
      },
    },
  };
}
```

Cookies from the `return { cookies }` object go through `request.cookies.set(...)` when available, so they share the same queue as `request.cookies.set` and are flushed on `res.end`. If `request.cookies` is missing (for example, a handler called outside a Fastay request), Fastay falls back to `res.cookie`.

#### Cookie options

| Option     | Type                          | Default   | Description               |
| ---------- | ----------------------------- | --------- | ------------------------- |
| `httpOnly` | `boolean`                     | `false`   | Prevent JavaScript access |
| `secure`   | `boolean`                     | `false`   | Only send over HTTPS      |
| `maxAge`   | `number`                      | (session) | Lifetime in milliseconds  |
| `sameSite` | `"lax" \| "strict" \| "none"` | `"lax"`   | SameSite policy           |
| `path`     | `string`                      | `"/"`     | Cookie path scope         |
| `domain`   | `string`                      | (none)    | Domain scope              |

### Redirects

```typescript
export async function GET() {
  return { redirect: "/new-location", status: 302 };
}
```

`status` defaults to `302` when `redirect` is set.

### File downloads

```typescript
export async function GET() {
  return {
    file: {
      path: "/path/to/document.pdf",
      filename: "monthly-report.pdf",
    },
  };
}
```

`file.path` is passed to `res.download`. `filename` sets the `Content-Disposition` filename. The `contentType` field is **not** used here; if you need a custom MIME type, set a `Content-Type` header or use the `static` response.

### Static files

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

`static` uses `res.sendFile` and sets `Content-Type` from `contentType` or from the file extension. The path is resolved against `process.cwd()`. Treat `path` as trusted: do not pass user input to it.

### Streams

```typescript
import fs from "fs";

export async function GET() {
  return {
    stream: fs.createReadStream("/path/to/video.mp4"),
    headers: {
      "Content-Type": "video/mp4",
    },
  };
}
```

Fastay attaches an `error` listener to the stream and forwards errors to the error handler. The stream is piped to the response.

### Raw bytes

```typescript
export async function GET() {
  return {
    raw: Buffer.from("binary payload"),
    headers: { "Content-Type": "application/octet-stream" },
  };
}
```

`raw` accepts `Buffer` or `string` and is sent with `res.send`.

## Precedence inside a `FastayResponse`

When the returned object has multiple recognized keys, Fastay evaluates them in this order and returns after the first match:

1. `redirect`
2. `file`
3. `stream`
4. `raw`
5. `static`
6. `body` (or the object itself)

`headers` and `cookies` are applied before the body is sent.

Because Fastay returns after the first match, specifying both `redirect` and `body` sends the redirect and ignores `body`. Fastay does not raise a "conflicting response types" error; it just follows the order above.

## Using Express methods directly

Handlers receive the Express `Response` as the second argument. You can call its methods and return nothing.

### Status and headers

```typescript
export async function GET(request: Request, response: Response) {
  response.status(201);
  response.setHeader("X-Custom-Header", "value");
  return { message: "Created" };
}
```

When you call `response.status(...)` and then return a value, Fastay uses the value as the body but keeps the status you set. If you prefer, set `status` in the returned object and skip `response.status`.

### Cookies

```typescript
export async function GET(request: Request, response: Response) {
  response.cookie("session", "token123", { httpOnly: true });
  response.clearCookie("old_session");
  return { ok: true };
}
```

Prefer `request.cookies.set` for new code: it goes through the same queue as `return { cookies }` and is flushed on `res.end`. `response.cookie` writes the header immediately and bypasses that queue.

### `res.render`

`res.render` sends the response itself and returns nothing. Do not `return res.render(...)`: the wrapper would see a falsy return and try to send `204` on top of the rendered response.

```typescript
export async function GET(request: Request, response: Response) {
  response.render("index", { title: "Hello" });
  // no return
}
```

## Content negotiation

Fastay does not negotiate automatically. Use `request.accepts` and return the matching format:

```typescript
export async function GET(request: Request) {
  const data = { message: "Hello" };

  if (request.accepts("html")) {
    return {
      raw: `<h1>${data.message}</h1>`,
      headers: { "Content-Type": "text/html" },
    };
  }

  return data;
}
```

## Error responses

Return a `FastayResponse` with the error status and body:

```typescript
export async function GET(request: Request) {
  const resource = await findResource(request.params.id);

  if (!resource) {
    return {
      status: 404,
      body: { error: "Resource not found", code: "NOT_FOUND" },
    };
  }

  return resource;
}
```

If a handler throws, Fastay calls `next(err)` and the error handler responds. The wrapper does not call `next(err)` if `res.headersSent` is already true.

## Response compression

Fastay does not compress responses. Add `compression()` through `expressOptions.middlewares`:

```typescript
import compression from "compression";

await createApp({
  expressOptions: {
    middlewares: [compression()],
  },
});
```

## Caching headers

```typescript
export async function GET() {
  const data = await getCachableData();
  return {
    body: data,
    headers: {
      "Cache-Control": "public, max-age=300",
      ETag: generateETag(data),
      "Last-Modified": new Date().toUTCString(),
    },
  };
}
```

## Common patterns

### Paginated response

```typescript
export async function GET(request: Request) {
  const page = parseInt(request.query.page as string, 10) || 1;
  const limit = parseInt(request.query.limit as string, 10) || 20;

  const [items, total] = await Promise.all([
    getItems(page, limit),
    getTotalCount(),
  ]);

  return {
    body: {
      items,
      pagination: {
        page,
        limit,
        total,
        totalPages: Math.ceil(total / limit),
      },
    },
    headers: {
      "X-Total-Count": total.toString(),
    },
  };
}
```

### File upload response

```typescript
export async function POST(request: Request) {
  const formData = await request.formData();
  const file = formData.get("file") as FastayFile | null;

  if (!file) {
    return { status: 400, body: { error: "No file uploaded" } };
  }

  const url = await saveFile(file);

  return {
    status: 201,
    body: {
      message: "File uploaded",
      file: { name: file.name, size: file.size, type: file.type, url },
    },
    headers: { Location: url },
  };
}
```

## Not supported

The current wrapper does not:

- Validate the shape of a `FastayResponse`. Missing `file.path` or `static.path` fails at runtime with an Express error, not at boot.
- Detect conflicting keys (`redirect` + `file`). It follows the precedence order and ignores the rest.
- Compress responses. Use `compression()` in `expressOptions.middlewares`.
- Negotiate content types. Use `request.accepts`.

## See Also

- [Request Object](./request-object.md)
- [createApp](./create-app.md)
- [Middleware API](./middleware-api.md)
- [Express.js Response Documentation](https://expressjs.com/en/api.html#res)
