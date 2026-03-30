# Performance & Optimization

Http-native is designed for maximum throughput. Several optimization layers work together to minimize overhead.

## Benchmark Results

### Bun Runtime
| Engine | Scenario | RPS Mean | Latency Mean (ms) | Throughput (MB/s) |
| --- | --- | ---: | ---: | ---: |
| **http-native** | static | **154,629** | 1.29 | 23.59 |
| **http-native** | dynamic | **63,485** | 3.15 | 9.75 |
| **http-native** | opt | **79,191** | 2.52 | 13.75 |
| bun.serve | static | 77,712 | 2.57 | 12.15 |
| bun.serve | dynamic | 69,581 | 2.87 | 10.95 |

### Node.js Runtime
| Engine | Scenario | RPS Mean | Latency Mean (ms) | Throughput (MB/s) |
| --- | --- | ---: | ---: | ---: |
| **http-native** | static | **105,763** | 1.89 | 16.13 |
| **http-native** | dynamic | **56,292** | 3.55 | 8.63 |
| **http-native** | opt | **66,043** | 3.02 | 11.46 |
| bun.serve | static | 50,604 | 3.95 | 7.91 |
| bun.serve | dynamic | 46,685 | 4.28 | 7.34 |

## Optimization Tiers

### 1. Static Fast Path
Routes returning deterministic responses are auto-detected. After enough hits, the response is cached in Rust and served without invoking JavaScript.

```ts
// Auto-promoted to static fast path
app.get("/health", async (req, res) => {
  res.json({ status: "ok" });
});
```

### 2. Native Response Cache (`res.ncache`)
Explicitly cache responses in the Rust layer:

```ts
app.get("/config", async (req, res) => {
  const config = await loadConfig();
  res.ncache(config, 60000); // cache for 60 seconds
});
```

### 3. Binary Bridge Protocol
JS-Rust communication uses a custom binary protocol instead of JSON, reducing encoding overhead.

### 4. Request Access Analysis
The analyzer inspects which `req` fields your handler uses. If a handler only reads `req.query`, the bridge skips serializing headers and body.

### 5. Router Optimization
- **Static routes** — O(1) hash map lookup
- **Parameterized routes** — O(M) radix tree (M = segment count)

### 6. Rust-Level Optimizations
- Thread-local buffer pools
- Keep-alive connection reuse
- Zero-copy via NAPI-rs
- io_uring / kqueue async I/O (monoio)

## Running Benchmarks

```bash
bun run bench:http-native:static
bun run bench:http-native:dynamic
bun run bench:http-native:opt
bun run bench:bun:static
bun run bench:bun:dynamic
```

## Optimization Tips

1. **Use `res.ncache()`** for cacheable responses
2. **Prefer `res.json()`** over `res.send(JSON.stringify())`
3. **Minimize middleware** — use path-scoped middleware to avoid unnecessary work
4. **Use route groups** — helps the analyzer understand your structure
5. **Avoid reading unused request data** — the analyzer skips unused fields
