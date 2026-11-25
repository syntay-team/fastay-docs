---
title: "Request Object"
description: "Complete API reference for the Fastay Request object, extending Express.js and Node.js HTTP capabilities."
---

# Request Object

The Fastay Request object extends Express.js's Request interface, providing access to HTTP request data, headers, parameters, cookies, and body content. It is automatically passed to all route handlers as the first parameter.

```typescript
import { Request } from "@syntay/fastay";
// or, preferred in TypeScript:
import type { Request } from "@syntay/fastay";

export async function GET(request: Request) {
  return { path: request.path };
}
```

Both import forms work. `import type` is preferred because `Request` is a TypeScript interface and is erased at compile time.

## Interface Definition

```typescript
interface Request extends http.IncomingMessage {
  // Core Express properties
  app: Express;
  baseUrl: string;
  body: Promise<any>;
  cookies: RequestCookies;
  fresh: boolean;
  hostname: string;
  ip: string;
  ips: string[];
  method: string;
  originalUrl: string;
  params: Record<string, string>;
  path: string;
  protocol: string;
  query: Record<string, string | string[] | undefined>;
  route: any;
  secure: boolean;
  stale: boolean;
  subdomains: string[];
  xhr: boolean;

  // Express methods
  accepts(types: string | string[]): string | false;
  acceptsCharsets(charsets: string | string[]): string | false;
  acceptsEncodings(encodings: string | string[]): string | false;
  acceptsLanguages(langs: string | string[]): string | false;
  get(field: string): string;
  header(name: string): string;
  is(types: string | string[]): string | false;
  range(size: number, options?: any): any;

  // FormData handling
  formData(): Promise<FastayFormData>;

  // Middleware-added properties (not populated by Fastay itself)
  user?: any;
  session?: any;
  sessionID?: string;
  authInfo?: any;
  cspNonce?: string;
}
```

## Core Properties

### `body`

**Type**: `Promise<any>`

**Description**: The parsed request body. `request.body` is a **Promise**; always `await` it. JSON and URL-encoded bodies are parsed by Fastay's built-in parsers before the handler runs.

```typescript
export async function POST(request: Request) {
  const body = await request.body;
  const { name, email } = body as { name: string; email: string };
  return { name, email };
}
```

Accessing `request.body` without `await` returns the Promise, not the data. This is by design: it lets Fastay support JSON, URL-encoded, and streamed bodies uniformly.

### `cookies`

**Type**: `RequestCookies`

**Description**: Request cookies, parsed from the `Cookie` header. Cookies set via `set()` are queued and flushed on `res.end`, so they reach the client.

```typescript
interface RequestCookies {
  get(name: string): CookieItem | undefined;
  has(name: string): boolean;
  all(): Record<string, string>;
  set(name: string, value: string, options?: CookieSetOptions): void;
  delete(name: string, options?: { path?: string; domain?: string }): void;
  clear(): void;
  readonly setCookies: string[];
  applyToResponse(res: ServerResponse): void;
}

export async function GET(request: Request) {
  const session = request.cookies.get("session");
  if (!session) {
    return { status: 401, body: { error: "No session cookie" } };
  }
  return { session: session.value };
}

export async function POST(request: Request) {
  request.cookies.set("session", "abc123", { httpOnly: true, path: "/" });
  request.cookies.delete("old", { path: "/" });
  return { ok: true };
}
```

When deleting, pass the same `path` (and `domain`) used when the cookie was set. If the cookie was set in the same request, `delete` reuses the stored options automatically.

### `formData()`

**Type**: `() => Promise<FastayFormData>`

**Description**: Parses a `multipart/form-data` body and returns a `FastayFormData` instance. Use it for file uploads and form submissions.

```typescript
interface FastayFile {
  name: string;
  type: string;
  size: number;
  buffer: Buffer;
  arrayBuffer(): ArrayBuffer;
}

interface FastayFormData {
  get(key: string): string | FastayFile | null;
  getAll(key: string): (string | FastayFile)[];
  has(key: string): boolean;
  append(key: string, value: string | FastayFile): void;
  set(key: string, value: string | FastayFile): void;
  delete(key: string): void;
  entries(): IterableIterator<[string, string | FastayFile]>;
  raw: {
    fields: Record<string, string | string[]>;
    files: Record<string, FastayFile[]>;
  };
}
```

```typescript
export async function POST(request: Request) {
  const formData = await request.formData();

  const title = formData.get("title") as string;
  const file = formData.get("avatar") as FastayFile;

  if (!file) {
    return { status: 400, body: { error: "No file uploaded" } };
  }

  const buffer = Buffer.from(await file.arrayBuffer());
  // ...
}
```

`FastayFormData` is not the browser `FormData`. It implements `get`, `getAll`, `has`, `append`, `set`, `delete`, `entries` and `raw`, but not `keys`, `values`, `forEach` or `[Symbol.iterator]`.

### `params`

**Type**: `Record<string, string>`

**Description**: Route parameters from dynamic segments.

```typescript
// File: src/api/users/[id]/route.ts
// Request: GET /api/users/123
export async function GET(request: Request) {
  const userId = request.params.id; // "123"
}
```

Parameter names are sanitized: `[user-id]` becomes `:user_id`, so `request.params.user_id` is the key.

Catch-all segments (`[...path]`) put the captured value in `request.params.path`:

```typescript
// File: src/api/files/[...path]/route.ts
// Request: GET /api/files/a/b/c
export async function GET(request: Request) {
  const segments = request.params.path.split("/"); // ["a", "b", "c"]
}
```

### `query`

**Type**: `Record<string, string | string[] | undefined>`

**Description**: Parsed query string parameters. Values are strings. Repeated keys become arrays.

```typescript
// Request: GET /api/users?role=admin&page=2&tags=a&tags=b
export async function GET(request: Request) {
  const role = request.query.role;   // "admin"
  const page = request.query.page;   // "2"
  const tags = request.query.tags;   // ["a", "b"]
}
```

Convert to numbers as needed:

```typescript
const page = parseInt(request.query.page as string, 10) || 1;
```

### `headers`

**Type**: `http.IncomingHttpHeaders`

**Description**: Request headers. Header names are lowercased.

```typescript
export async function GET(request: Request) {
  const auth = request.headers.authorization;
  const contentType = request.get("content-type");
  const userAgent = request.headers["user-agent"];
}
```

### `method`

**Type**: `string`

**Description**: HTTP method of the request. Values are `GET`, `POST`, `PUT`, `DELETE`, `PATCH`, `OPTIONS`, `HEAD`, or any custom method sent by the client. `ALL` is not a method; it is a handler export that maps to `router.all`.

```typescript
export async function GET(request: Request) {
  return { method: request.method }; // "GET"
}

export async function ALL(request: Request) {
  return { method: request.method }; // whatever the client sent
}
```

### `path`

**Type**: `string`

**Description**: Path portion of the request URL, without the query string.

```typescript
// Request: GET /api/users?sort=desc
request.path; // "/api/users"
```

### `url`

**Type**: `string`

**Description**: Request URL including the query string, relative to the mount point.

```typescript
// Request: GET /api/users?sort=desc
request.url; // "/users?sort=desc" (mount path stripped by Express)
```

### `originalUrl`

**Type**: `string`

**Description**: Original request URL before any internal rewriting.

```typescript
// Request: GET /api/users?sort=desc
request.originalUrl; // "/api/users?sort=desc"
```

## URL and Path Properties

| Property      | Type     | Example                  | Description                      |
| ------------- | -------- | ------------------------ | -------------------------------- |
| `baseUrl`     | `string` | `"/api"`                 | Mount path of the router         |
| `path`        | `string` | `"/users"`               | Path without query string        |
| `url`         | `string` | `"/users?sort=desc"`     | URL with query, mount stripped   |
| `originalUrl` | `string` | `"/api/users?sort=desc"` | Original URL                     |
| `protocol`    | `string` | `"https"`                | `http` or `https`                |
| `hostname`    | `string` | `"api.example.com"`      | Host from the `Host` header      |

## Client Information Properties

### `ip`

**Type**: `string`

**Description**: Client IP address. When `trustProxy` is enabled, it is derived from the left-most `X-Forwarded-For` entry.

### `ips`

**Type**: `string[]`

**Description**: IPs from `X-Forwarded-For` when `trustProxy` is enabled. Empty array otherwise.

```typescript
// with trustProxy: true and X-Forwarded-For: 1.2.3.4, 5.6.7.8
request.ip;  // "1.2.3.4"
request.ips; // ["1.2.3.4", "5.6.7.8"]
```

### `xhr`

**Type**: `boolean`

**Description**: `true` if the request has `X-Requested-With: XMLHttpRequest`.

### `subdomains`

**Type**: `string[]`

**Description**: Subdomains from the hostname, reversed.

```typescript
// Host: "api.staging.example.com"
request.subdomains; // ["staging", "api"]
```

## Content Negotiation Methods

### `accepts(types)`

**Type**: `(string | string[]) => string | false`

**Description**: Returns the best match from the `Accept` header, or `false`.

```typescript
request.accepts(["json", "html", "xml"]); // "json" | "html" | "xml" | false
```

### `acceptsCharsets(charsets)`

**Type**: `(string | string[]) => string | false`

**Description**: Returns the best match from the `Accept-Charset` header.

### `acceptsEncodings(encodings)`

**Type**: `(string | string[]) => string | false`

**Description**: Returns the best match from the `Accept-Encoding` header.

### `acceptsLanguages(langs)`

**Type**: `(string | string[]) => string | false`

**Description**: Returns the best match from the `Accept-Language` header.

## Header Methods

### `get(field)`

**Type**: `(string) => string`

**Description**: Returns a header value (case-insensitive). Alias: `header()`.

```typescript
request.get("Content-Type");
request.header("Authorization");
```

### `is(types)`

**Type**: `(string | string[]) => string | false`

**Description**: Checks the `Content-Type` header against the given types.

```typescript
// Content-Type: application/json
request.is("json");              // "json"
request.is("application/json");  // "application/json"
request.is("html");              // false
```

## Cookie Handling

Fastay parses cookies into a `RequestCookies` instance. Use `set` and `delete` to queue `Set-Cookie` headers; they are flushed on `res.end`.

```typescript
export async function GET(request: Request) {
  if (request.cookies.has("session")) {
    const session = request.cookies.get("session");
    return { value: session?.value };
  }

  return { cookies: request.cookies.all() };
}

export async function POST(request: Request) {
  request.cookies.set("session", "abc123", {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    path: "/",
  });
  return { ok: true };
}
```

Cookies set via `return { cookies: { ... } }` in a handler are also queued through `RequestCookies`, so they are flushed on `res.end`.

Fastay does not sign cookies. If you need signed cookies, sign the value yourself with `crypto` and store the signature alongside it.

## Authentication Properties

These properties are not populated by Fastay. They exist only if the corresponding middleware is installed and configured.

### `user`

**Type**: `any`

**Description**: The authenticated user. Set by your own authentication middleware.

```typescript
export async function GET(request: Request) {
  if (!request.user) {
    return { status: 401, body: { error: "Authentication required" } };
  }
  return { user: request.user };
}
```

A common pattern is to read a JWT from the `Authorization` header and set `request.user` in a Fastay middleware:

```typescript
import jwt from "jsonwebtoken";

export async function auth(request: Request, response: Response, next: Next) {
  const header = request.headers.authorization;
  if (!header?.startsWith("Bearer ")) {
    return response.status(401).json({ error: "No token" });
  }

  try {
    request.user = jwt.verify(header.slice(7), process.env.JWT_SECRET!);
    next();
  } catch {
    return response.status(401).json({ error: "Invalid token" });
  }
}
```

### `session`

**Type**: `any`

**Description**: Session object set by `express-session`. Not installed by Fastay.

### `sessionID`

**Type**: `string | undefined`

**Description**: Session ID set by `express-session`.

### `authInfo`

**Type**: `any`

**Description**: Additional authentication context, typically set by Passport.js.

## Security Properties

### `secure`

**Type**: `boolean`

**Description**: `true` if the request is over TLS. Equivalent to `request.protocol === "https"`.

### `fresh`

**Type**: `boolean`

**Description**: `true` if the request is cache-fresh for conditional GET requests.

### `stale`

**Type**: `boolean`

**Description**: Opposite of `fresh`.

### `cspNonce`

**Type**: `string | undefined`

**Description**: CSP nonce set by `helmet`. Not installed by Fastay.

## FormData in Practice

`formData()` returns a `FastayFormData` instance. The `FastayFile` class has `name`, `type`, `size`, `buffer`, and `arrayBuffer()`. It does not have a filesystem `path`; use `buffer` or `arrayBuffer()` to read the content.

```typescript
export async function POST(request: Request) {
  const formData = await request.formData();

  const name = formData.get("name") as string;
  const avatar = formData.get("avatar") as FastayFile | null;

  if (!avatar) {
    return { status: 400, body: { error: "No file uploaded" } };
  }

  const buffer = Buffer.from(await avatar.arrayBuffer());

  return {
    name,
    file: {
      name: avatar.name,
      size: avatar.size,
      type: avatar.type,
      bytes: buffer.length,
    },
  };
}
```

Multiple files with the same field name:

```typescript
const files = formData.getAll("files") as FastayFile[];
for (const file of files) {
  const buffer = Buffer.from(await file.arrayBuffer());
  // ...
}
```

## Common Patterns

### Type-safe body handling

```typescript
interface CreateUserRequest {
  name: string;
  email: string;
  age?: number;
}

export async function POST(request: Request) {
  const body = (await request.body) as CreateUserRequest;
  const { name, email, age } = body;
  return { name, email, age };
}
```

### Query parameters

```typescript
export async function GET(request: Request) {
  const page = parseInt(request.query.page as string, 10) || 1;
  const limit = parseInt(request.query.limit as string, 10) || 20;
  return { page, limit };
}
```

### JWT authentication

```typescript
import jwt from "jsonwebtoken";

function getUserId(request: Request): string | null {
  const header = request.headers.authorization;
  if (!header?.startsWith("Bearer ")) return null;
  try {
    const decoded = jwt.verify(header.slice(7), process.env.JWT_SECRET!) as {
      id: string;
    };
    return decoded.id;
  } catch {
    return null;
  }
}

export async function GET(request: Request) {
  const userId = getUserId(request);
  if (!userId) {
    return { status: 401, body: { error: "Unauthorized" } };
  }
  return { userId };
}
```

### File upload

```typescript
export async function POST(request: Request) {
  const formData = await request.formData();
  const file = formData.get("document") as FastayFile | null;

  if (!file) {
    return { status: 400, body: { error: "No file uploaded" } };
  }

  const buffer = Buffer.from(await file.arrayBuffer());

  return {
    message: "File uploaded",
    file: { name: file.name, size: file.size, type: file.type, bytes: buffer.length },
  };
}
```

## Middleware-Added Properties

The following properties are only present if the corresponding middleware is installed. Fastay itself does not populate them.

| Middleware             | Property         | Type             | Notes                          |
| ---------------------- | ---------------- | ---------------- | ------------------------------ |
| `express.json()`       | `body`           | `Promise<any>`   | Parsed by Fastay automatically |
| `express.urlencoded()` | `body`           | `Promise<any>`   | Parsed by Fastay automatically |
| Your auth middleware   | `user`           | `any`            | Set by the middleware          |
| `express-session`      | `session`        | `any`            | Not installed by Fastay        |
| Passport.js            | `user`, `authInfo` | `any`          | Not installed by Fastay        |
| multer                 | `file`, `files`  | `Multer.File`    | Fastay uses `formData()`, not multer |
| helmet                 | `cspNonce`       | `string`         | Not installed by Fastay        |

## Inheritance Chain

```
http.IncomingMessage (Node.js)
  ↓
Express.Request (Express.js)
  ↓
Fastay.Request (Fastay)
```

Fastay Request includes properties and methods from Node.js's `http.IncomingMessage` and Express's `Request`, plus the Fastay cookie API and `formData()`.

## See Also

- [Response Object](./response-object.md)
- [Middleware API](./middleware-api.md)
- [Routing](../core-concepts/routing.md)
- [Express.js Request Documentation](https://expressjs.com/en/api.html#req)
