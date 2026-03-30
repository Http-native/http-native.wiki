# Session Middleware

Http-native provides a Rust-backed in-memory session store with HMAC-signed cookies.

## Basic Usage

```ts
import { createApp } from "@http-native/core";
import { session } from "@http-native/core/session";

const app = createApp();

app.use(session({
  secret: "your-secret-key",
}));

app.get("/", async (req, res) => {
  const views = req.session.views || 0;
  req.session.views = views + 1;
  res.json({ views: req.session.views });
});
```

## Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `secret` | `string` | — | **Required.** Key used for HMAC cookie signing |
| `name` | `string` | `"sid"` | Name of the session cookie |
| `maxAge` | `number` | `86400000` | Cookie lifetime in milliseconds |
| `httpOnly` | `boolean` | `true` | Prevent client-side JavaScript access |
| `secure` | `boolean` | `false` | Only send cookie over HTTPS |
| `sameSite` | `string` | `"lax"` | SameSite cookie attribute |

## How It Works

1. On each request, the middleware reads the session cookie
2. The cookie value is verified using HMAC to prevent tampering
3. Session data is loaded from the Rust-backed in-memory store (sharded RwLock for thread safety)
4. After the handler runs, modified session data is written back to the store
5. A signed cookie is set on the response

## Example: Login Flow

```ts
app.post("/login", async (req, res) => {
  const { username, password } = req.body;
  const user = await authenticate(username, password);
  if (!user) return res.status(401).json({ error: "Invalid credentials" });

  req.session.userId = user.id;
  req.session.loggedIn = true;
  res.json({ message: "Logged in" });
});

app.get("/profile", async (req, res) => {
  if (!req.session.loggedIn) {
    return res.status(401).json({ error: "Not logged in" });
  }
  const user = await getUser(req.session.userId);
  res.json(user);
});

app.post("/logout", async (req, res) => {
  req.session = {};
  res.json({ message: "Logged out" });
});
```

> **Note:** The default store is in-memory and will be cleared when the server restarts. For production, consider implementing a persistent store (e.g., Redis).
