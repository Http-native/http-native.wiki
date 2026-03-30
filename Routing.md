# Routing

Http-native uses an Express-style routing API backed by a high-performance Rust router.

## Basic Routes

```ts
import { createApp } from "@http-native/core";
const app = createApp();

app.get("/", async (req, res) => {
  res.send("Home page");
});

app.post("/users", async (req, res) => {
  res.status(201).json({ created: true });
});

app.put("/users/:id", async (req, res) => {
  res.json({ updated: req.params.id });
});

app.delete("/users/:id", async (req, res) => {
  res.sendStatus(204);
});
```

## Route Parameters

Use `:param` syntax to define dynamic segments. Parameters are available on `req.params`.

```ts
app.get("/users/:id", async (req, res) => {
  res.json({ userId: req.params.id });
});

// Multiple parameters
app.get("/posts/:postId/comments/:commentId", async (req, res) => {
  const { postId, commentId } = req.params;
  res.json({ postId, commentId });
});
```

## Query Parameters

Query strings are automatically parsed and available on `req.query`.

```ts
// GET /search?q=hello&limit=10
app.get("/search", async (req, res) => {
  const { q, limit } = req.query;
  res.json({ query: q, limit });
});
```

## Route Groups

Use `app.group()` to organize routes under a common prefix.

```ts
app.group("/api/v1", (api) => {
  api.get("/users", listUsers);          // GET  /api/v1/users
  api.post("/users", createUser);        // POST /api/v1/users
  api.get("/users/:id", getUser);        // GET  /api/v1/users/:id
  api.put("/users/:id", updateUser);     // PUT  /api/v1/users/:id
  api.delete("/users/:id", deleteUser);  // DELETE /api/v1/users/:id
});
```

## Catch-All with `app.all()`

Match any HTTP method on a given path:

```ts
app.all("/api/*", async (req, res) => {
  res.json({ method: req.method, path: req.path });
});
```

## How the Router Works

Under the hood, Http-native's Rust router uses a two-tier matching strategy:

1. **Exact Match (O(1))** — Static paths like `/users` or `/health` are stored in a hash map for instant lookup.
2. **Radix Tree (O(M))** — Parameterized paths like `/users/:id` use a radix tree. `M` is the number of path segments, not the total number of routes.

This means adding more routes does not slow down static route matching, and parameterized routes scale with path depth rather than route count.
