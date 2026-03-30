## Installing Http-native
```bash
# npm
npm install @http-native/core
```
```bash
# pnpm
pnpm add @http-native/core
```
```bash
# bun
bun install @http-native/core
```

> **Requires** Node.js ≥ 18 or Bun ≥ 1.0 — the Rust layer ships as a prebuilt native binary, so no build tools needed.

> **Can't find a binary for your operating system?** <br/>
> Create an issue on this github repo. [Create an issue](https://github.com/Http-native/http-native/issues)

Http-native uses the monoio async stack by bytedance, if Monoio isn't support on your platform http-native will not run.
