# wasm-bindgen CLI — Two Execution-Verified Robustness Defects (Public Issues #5459, #5460 & Fix PR #5461)

- **Project:** [`wasm-bindgen/wasm-bindgen`](https://github.com/wasm-bindgen/wasm-bindgen)
- **Category:** Non-security robustness defects (host CLI abort / panic instead of recoverable `Result::Err` on malformed WASM input) — eligible for immediate public reporting without embargo.
- **Verified with:** Sir Revizor (execution-based verification with minimal crafted WASM binary payloads).
- **Public Upstream Links:**
  - Issue #1: [https://github.com/wasm-bindgen/wasm-bindgen/issues/5459](https://github.com/wasm-bindgen/wasm-bindgen/issues/5459) (`crates/cli-support/src/descriptor.rs:345` — `panic!("unknown descriptor: {other}")` on unknown `u32` descriptor `0xFFFFFFFF`, exit code `101`).
  - Issue #2: [https://github.com/wasm-bindgen/wasm-bindgen/issues/5460](https://github.com/wasm-bindgen/wasm-bindgen/issues/5460) (`crates/cli-support/src/wit/mod.rs:2989` — `Option::unwrap()` panic on `None` when parsing a truncated `__wasm_bindgen_unstable` custom section, exit code `101`).
  - Community Fix PR: [https://github.com/wasm-bindgen/wasm-bindgen/pull/5461](https://github.com/wasm-bindgen/wasm-bindgen/pull/5461) (replaces unconditional panics with recoverable `bail!` errors).
