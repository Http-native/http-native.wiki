## Quick start
```ts
import { createApp } from "@http-native/core";

const app = createApp();

app.get("/", async (req, res) => {
  res.send("Hello from HTTP-native");
});

const server = await app.listen({
  port: 8190,
});
```

> If you've used Express, you already know the API — HTTP-native follows the same `app.method(path, handler)` pattern.

---

## Routing

Define routes with the standard HTTP methods. Every handler receives `req` and `res`, just like Express.
```ts
app.get("/users", async (req, res) => {});
app.post("/users", async (req, res) => {});
app.put("/users/:id", async (req, res) => {});
app.patch("/users/:id", async (req, res) => {});
app.delete("/users/:id", async (req, res) => {});
```

---

## Working with requests

### Query parameters
```ts
// GET /search?q=hello&limit=10
app.get("/search", async (req, res) => {
  const query = req.query.q;       // "hello"
  const limit = req.query.limit;   // "10"
});
```

### Route parameters
```ts
// GET /users/42
app.get("/users/:id", async (req, res) => {
  const userId = req.params.id;    // "42"
});
```

### Reading the body
```ts
app.post("/users", async (req, res) => {
  const body = req.body;           // parsed JSON object
  const name = body.name;
});
```

### Headers
```ts
app.get("/auth", async (req, res) => {
  const token = req.headers["authorization"];
});
```

---

## Sending responses

### `res.send` — plain text or HTML
```ts
app.get("/", async (req, res) => {
  res.send("Hello world");
});
```

### `res.json` — JSON with the correct content-type
```ts
app.get("/users", async (req, res) => {
  res.json({ id: 1, name: "Kushi" });
});
```

### `res.status` — set the status code
```ts
app.post("/users", async (req, res) => {
  // chain with a response method
  res.status(201).json({ created: true });
});
```

### `res.redirect` — redirect the client
```ts
app.get("/old-page", async (req, res) => {
  res.redirect("/new-page");
});
```

### Setting headers
```ts
app.get("/download", async (req, res) => {
  res.set("Content-Disposition", "attachment; filename=report.pdf");
  res.send(fileBuffer);
});
```

---

## Putting it all together
```ts
import { createApp } from "@http-native/core";

const app = createApp();

const users = [{ id: 1, name: "Kushi" }];

app.get("/users", async (req, res) => {
  res.json(users);
});

app.get("/users/:id", async (req, res) => {
  const user = users.find(u => u.id === Number(req.params.id));
  if (!user) return res.status(404).json({ error: "Not found" });
  res.json(user);
});

app.post("/users", async (req, res) => {
  const newUser = { id: users.length + 1, ...req.body };
  users.push(newUser);
  res.status(201).json(newUser);
});

const server = await app.listen({
  port: 8190,
});
```

> **Why async?** Handlers are async by default so you can `await` database calls, file reads, or native bridge API calls without blocking the Rust HTTP layer.