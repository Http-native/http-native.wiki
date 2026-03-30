# Http-native Wiki

A fast, Express-like HTTP framework for JavaScript powered by a Rust native module via [napi-rs](https://napi.rs/).

```mermaid
graph LR
  Client["Client (Browser)"] --> Rust["HTTP Layer (Rust)"]
  Rust -->|Invoke| JS["JavaScript Logic"]
  JS -->|Result| Rust
  Rust -->|Response| Client

  style Client fill:#F1EFE8,stroke:#5F5E5A,stroke-width:2px,color:#2C2C2A
  style Rust fill:#FAECE7,stroke:#993C1D,stroke-width:2px,color:#4A1B0C
  style JS fill:#FAEEDA,stroke:#854F0B,stroke-width:2px,color:#412402
```

Http-native doesn't first send the request to JS — instead it uses a Rust-powered HTTP layer to handle requests. This allows Http-native to perform exceptionally with zero to minimum overhead from JavaScript. We use a binary bridge made with napi-rs to invoke JavaScript when required, yet Http-native is optimized to serve requests directly from the built-in Rust HTTP layer whenever possible.

## Why Http-native?

- **2x faster than Bun.serve()** on static routes — 154K+ RPS
- **Express-compatible API** — if you know Express, you know Http-native
- **Works everywhere** — Node.js, Bun, and Deno
- **Automatic optimization** — the runtime analyzer promotes hot routes to Rust-served fast paths
- **Zero config** — `npm install` and go, no build tools needed

## Quick Links

| Topic | Description |
|-------|-------------|
| [[Installation]] | Install Http-native from npm |
| [[Quick Start]] | Your first Http-native server in 30 seconds |
| [[Architecture]] | How the Rust + JS hybrid engine works |
| [[API Reference]] | Complete `createApp`, `req`, and `res` API docs |
| [[Routing]] | Route parameters, groups, and matching |
| [[Middleware]] | Global and path-scoped middleware |
| [[CORS]] | Cross-Origin Resource Sharing configuration |
| [[Sessions]] | Rust-backed session management |
| [[Validation]] | Schema-agnostic request validation |
| [[Error Handling]] | Global error handlers and custom error classes |
| [[WebSockets]] | Real-time WebSocket support |
| [[Configuration]] | Server config, TLS, and tuning |
| [[Performance & Optimization]] | Benchmarks and optimization guide |
| [[Hot Reload]] | Development-time auto-restart |
| [[Contributing]] | How to build and contribute |

## Benchmarks

### Bun Runtime
| Engine | Scenario | RPS Mean | Latency Mean (ms) | Throughput (MB/s) |
| --- | --- | ---: | ---: | ---: |
| **http-native** | static | **154,629** | 1.29 | 23.59 |
| **http-native** | dynamic | **63,485** | 3.15 | 9.75 |
| bun.serve | static | 77,712 | 2.57 | 12.15 |
| bun.serve | dynamic | 69,581 | 2.87 | 10.95 |

### Node.js Runtime
| Engine | Scenario | RPS Mean | Latency Mean (ms) | Throughput (MB/s) |
| --- | --- | ---: | ---: | ---: |
| **http-native** | static | **105,763** | 1.89 | 16.13 |
| **http-native** | dynamic | **56,292** | 3.55 | 8.63 |
| bun.serve | static | 50,604 | 3.95 | 7.91 |
| bun.serve | dynamic | 46,685 | 4.28 | 7.34 |

## What Inspired the Project?

Http-native was born to beat `bun.serve()`. We wanted a minimal HTTP server framework that works on Node, Deno, Bun, and all other JavaScript runtimes — with the developer-friendly verbosity of Express.js.
