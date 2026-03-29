## How Http-native works?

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

Http-native doesn't first send the request to JS instead uses a Rust powered Http layer to handle requests. This allows Http-native perform exceptionally with zero to minimum overhead from javascript. We use a binary bridge made with napi-rs to invoke Javascript when required for certain functions yet Http-native is still optimized to try its best to send requests from the in built rust http layer.

### What inspired the project?
Http-native was born to beat bun.server(), we wanted a minimal http server framework that works on node, deno, bun and all other Javascript frameworks that has the developer friendly verbosity of Express.js

### Benchmarks 
Below bench marks are run on a github actions runner, Http-native is running on the BUN javascript runtime.
| Engine | Scenario | RPS Mean | Latency Mean (ms) | Latency Max (ms) | Throughput (MB/s) |
| --- | --- | ---: | ---: | ---: | ---: |
| http-native | static | 154,629.53 | 1.29 | 15.95 | 23.59 |
| http-native | dynamic | 63,485.49 | 3.15 | 14.94 | 9.75 |
| http-native | opt | 79,191.75 | 2.52 | 26.13 | 13.75 |
| bun | static | 77,712.10 | 2.57 | 8.19 | 12.15 |
| bun | dynamic | 69,581.10 | 2.87 | 8.65 | 10.95 |
| bun | opt | 75,438.17 | 2.65 | 8.41 | 13.38 |

Http-native is running on the NODE javascript runtime.
| Engine | Scenario | RPS Mean | Latency Mean (ms) | Latency Max (ms) | Throughput (MB/s) |
| --- | --- | ---: | ---: | ---: | ---: |
| http-native | static | 105,763.46 | 1.89 | 17.83 | 16.13 |
| http-native | dynamic | 56,292.77 | 3.55 | 25.33 | 8.63 |
| http-native | opt | 66,043.73 | 3.02 | 18.89 | 11.46 |
| bun | static | 50,604.95 | 3.95 | 14.53 | 7.91 |
| bun | dynamic | 46,685.42 | 4.28 | 12.91 | 7.34 |
| bun | opt | 49,782.86 | 4.01 | 10.74 | 8.83 |


