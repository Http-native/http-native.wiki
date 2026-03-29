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
<img src="https://cf-data.pkg.lat/httpnative-banner.png" style="width: 600px; height: 450px; object-fit: cover;" />
