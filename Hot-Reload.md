# Hot Reload

Http-native includes a built-in hot-reload system for development.

## Usage

### Via CLI
```bash
bunx http-native dev
```

### Via Middleware
```ts
import { createApp } from "@http-native/core";
import { hot } from "@http-native/core/hot";

const app = createApp();

if (process.env.NODE_ENV !== "production") {
  app.use(hot());
}

// ... routes ...
await app.listen({ port: 8190 });
```

### Via npm Script
```json
{
  "scripts": {
    "dev": "bun run --hot server.js"
  }
}
```

## How It Works

1. The file watcher detects changes in your project
2. The current server is gracefully shut down
3. Module cache is invalidated for changed files
4. The server restarts with fresh code

This happens in milliseconds for near-instant feedback.

## Notes

- Hot reload is for **development only**
- The Rust native module is not recompiled (only JavaScript is reloaded)
- In-memory state (sessions, caches) is cleared on reload
