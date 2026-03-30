# API Reference

Complete reference for the `@http-native/core` API.

---

## `createApp()`

Creates a new Http-native application instance.

```ts
import { createApp } from "@http-native/core";
const app = createApp();
```

---

## Application

### `app.listen(options)`

Starts the HTTP server. Returns a promise that resolves to a `ServerHandle`.

```ts
const server = await app.listen({
  port: 8190,          // required
  host: "127.0.0.1",   // optional, default: "127.0.0.1"
});
```

**Options:**

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `port` | `number` | — | Port to listen on (required) |
| `host` | `string` | `"127.0.0.1"` | Hostname to bind to |

### Route Methods

Register route handlers for HTTP methods:

```ts
app.get(path, handler)
app.post(path, handler)
app.put(path, handler)
app.delete(path, handler)
app.patch(path, handler)
app.options(path, handler)
app.head(path, handler)
app.all(path, handler)     // matches any HTTP method
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `path` | `string` | URL path pattern (e.g. `"/users"`, `"/users/:id"`) |
| `handler` | `(req, res) => void \| Promise<void>` | Route handler function |

### `app.use(middleware)` / `app.use(path, middleware)`

Register middleware globally or scoped to a path prefix.

```ts
// Global — runs on every request
app.use(async (req, res, next) => {
  console.log(`${req.method} ${req.path}`);
  next();
});

// Path-scoped — only runs when path starts with "/api"
app.use("/api", async (req, res, next) => {
  // auth check
  next();
});
```

### `app.group(prefix, callback)`

Group routes under a common path prefix.

```ts
app.group("/api/v1", (group) => {
  group.get("/users", handler);     // GET /api/v1/users
  group.post("/users", handler);    // POST /api/v1/users
  group.get("/users/:id", handler); // GET /api/v1/users/:id
});
```

### `app.error(handler)` / `app.onError(handler)`

Register a global error handler.

```ts
app.error(async (err, req, res) => {
  console.error(err);
  res.status(500).json({ error: "Internal server error" });
});
```

---

## Request (`req`)

The request object provides access to all incoming request data.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `req.method` | `string` | HTTP method (`"GET"`, `"POST"`, etc.) |
| `req.path` | `string` | Request path (e.g. `"/users/42"`) |
| `req.url` | `string` | Full request URL including query string |
| `req.query` | `object` | Parsed query parameters |
| `req.params` | `object` | Named route parameters |
| `req.headers` | `object` | Request headers (lowercase keys) |
| `req.body` | `Buffer` | Raw request body |

### Methods

#### `req.header(name)`
Get a request header value (case-insensitive).

```ts
const token = req.header("Authorization");
```

#### `req.json()`
Parse the request body as JSON.

```ts
const data = req.json();
```

#### `req.text()`
Get the request body as a UTF-8 string.

```ts
const text = req.text();
```

#### `req.arrayBuffer()`
Get the request body as an ArrayBuffer.

```ts
const buffer = req.arrayBuffer();
```

---

## Response (`res`)

The response object is used to build and send HTTP responses. Most methods are chainable.

### `res.status(code)`
Set the HTTP status code. Returns `res` for chaining.

```ts
res.status(201).json({ created: true });
```

### `res.send(body)`
Send a response. Accepts a string, Buffer, or object.

```ts
res.send("Hello world");
res.send(Buffer.from("binary data"));
```

### `res.json(data)`
Send a JSON response with `Content-Type: application/json`.

```ts
res.json({ id: 1, name: "Kushi" });
```

### `res.sendStatus(code)`
Set the status code and send the status text as the body.

```ts
res.sendStatus(404); // sends "Not Found"
```

### `res.redirect(url)`
Redirect the client to another URL (302 by default).

```ts
res.redirect("/new-location");
```

### `res.set(name, value)`
Set a response header.

```ts
res.set("X-Request-Id", "abc123");
```

### `res.get(name)`
Get a previously set response header value.

```ts
const contentType = res.get("Content-Type");
```

### `res.type(contentType)`
Set the `Content-Type` header.

```ts
res.type("text/html");
```

### `res.ncache(data, ttl?, options?)`
Cache the response in Rust's native layer for ultra-fast subsequent responses. Cached responses bypass JavaScript entirely.

```ts
// Cache JSON response
res.ncache({ users: [...] });

// Cache with TTL (milliseconds)
res.ncache({ data: "cached" }, 60000);
```

### `res.locals`
An object for passing data between middleware functions.

```ts
// In middleware
app.use((req, res, next) => {
  res.locals.requestId = crypto.randomUUID();
  next();
});

// In handler
app.get("/", (req, res) => {
  console.log(res.locals.requestId);
});
```

---

## ServerHandle

Returned by `app.listen()`.

```ts
const server = await app.listen({ port: 8190 });
```

---

## Type Definitions

Full TypeScript definitions are available in `src/index.d.ts`:

```ts
import type {
  App,
  Request,
  Response,
  Middleware,
  RouteHandler,
  ServerHandle,
} from "@http-native/core";
```
