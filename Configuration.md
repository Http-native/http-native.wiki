# Configuration

Http-native can be configured through `http-server.config.js` and `app.listen()` options.

## Server Configuration File

Create an `http-server.config.js` in your project root:

```js
export default {
  host: "127.0.0.1",
  backlog: 2048,
  maxHeaderBytes: 16384,
  hotPathHeaders: [],
};
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `host` | `string` | `"127.0.0.1"` | Address to bind the server to |
| `backlog` | `number` | `2048` | TCP connection backlog queue size |
| `maxHeaderBytes` | `number` | `16384` | Maximum allowed header size in bytes |
| `hotPathHeaders` | `string[]` | `[]` | Headers to include in optimization analysis |

## Listen Options

```ts
const server = await app.listen({
  port: 8190,
  host: "0.0.0.0",
});
```

## TLS / HTTPS

Enable HTTPS by providing TLS certificate paths:

```js
// http-server.config.js
export default {
  tls: {
    cert: "./certs/server.crt",
    key: "./certs/server.key",
  },
};
```

The Rust layer uses [rustls](https://github.com/rustls/rustls) for TLS — a memory-safe TLS implementation.

## Environment-Based Configuration

```js
const isDev = process.env.NODE_ENV !== "production";

export default {
  host: isDev ? "127.0.0.1" : "0.0.0.0",
  backlog: isDev ? 128 : 4096,
};
```
