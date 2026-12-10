# webxtism — guest-triggered host aborts and missing-limits hang (fixed)

- **Status:** published (embargo lifted by the maintainer; may be published at any time)
- **Reported:** 2026-10-22 (privately, with executed PoCs; nothing published before the fix)
- **Target:** `github.com/anlumo/webxtism` (experimental Extism-compatible WASM plugin runtime on Wasmer, by Andreas Monitzer), reported against `7f67cbedca482b65ceb50d7e3c89e5f816de3dd4`
- **Sir Revizor:** v0.10.10 (`trace_audit_rs`; findings confirmed by executed PoC, not by pattern match)
- **Fix verified by execution:** on `195c1a6` (= `fc0cf50` + docs) and on `b456fb8` (loader timeouts + manifest-hash check), including the maintainer's regression suites
- **Credit (verbatim, per the maintainer's terms):** "found by Vladimir Sitnikov with Sir Revizor" (first release notes)

---

# Execution-verified audit of webxtism: two guest-triggered host aborts and a missing-limits hang, fixed

An execution-observed audit of webxtism, an experimental Extism-compatible WASM plugin runtime on Wasmer: two guest-triggered host aborts and a missing-limits hang, each reproduced by running the code, all fixed by the maintainer on `main` (finding 3 via an opt-in timeout feature), with regression tests written from the submitted PoCs. No sandbox escape was demonstrated.

## Scope and method

- Target: `github.com/anlumo/webxtism` (experimental project by Andreas Monitzer). Reported against `7f67cbedca482b65ceb50d7e3c89e5f816de3dd4`; fixes verified at `195c1a6` (= `fc0cf50` + docs) and `b456fb8`.
- Method: every finding below was observed by running the code — real executions with transcripts, not pattern matches (full PoC transcripts were sent with the original report and are available on request). Findings were produced with Sir Revizor, an execution-observation system: it runs the target and attaches an executed reproducer to each finding. Findings 1 and 2 were `todo!()` stubs reachable from guest code. The stubs themselves were presumably known; what was new is that a guest reaches them — the transcripts prove it.

## Finding 1 — nonzero guest return code aborts the host (fixed)

A plugin returning a nonzero `i32` from an exported function aborted the host process (`todo!()` in `src/plugin.rs`) instead of producing an error. Any buggy or malicious plugin could crash the host. Present since the first implementation (November 2024).

Fix (by the maintainer, `fc0cf50`): a nonzero code now yields `PluginRunError::Guest { code, message }`, carrying the message set via `error_set`. Each call also resets the kernel and clears the previous error, matching upstream Extism.

## Finding 2 — unimplemented HTTP host functions abort the host (fixed)

Calling `http_request` / `http_status_code` / `http_headers` from a guest hit `todo!()` and panicked the host. Same nature as Finding 1: known stubs, newly shown reachable. Present since the file was created.

Fix (by the maintainer, `fc0cf50`): `http_request` now fails the call with a "not supported" error; `http_status_code` (now returning `i32`, as upstream does) and `http_headers` return zeros. No panic.

Severity note (as in the original report): these are availability issues with no sandbox escape demonstrated.

## Finding 3 — no execution limits; infinite loop hangs the host thread (fixed, opt-in design)

No fuel, epoch interruption, or timeout ever existed — absent since the project's inception (November 2024); memory limits were a TODO. A looping guest hung the host thread (observed: 60 s hang, killed externally). Confirmed on re-verification that the default build still hangs — this matches the maintainer's description (the timeout feature takes over `SIGUSR1` for the whole process), recorded as expected behavior, not an issue.

Fix (by the maintainer, `fc0cf50`): wall-clock timeouts (`ContextSettings::timeout` / manifest `timeout_ms`), per-memory page caps, 1 MiB default variable limit, fail-closed `UnsupportedLimit` where a limit cannot be enforced.

## Follow-up notes (not findings; fixed by the maintainer in `b456fb8`)

- The plugin URL loader had no timeout: a stalled server stalled plugin loading. Fixed with `ContextSettings::fetch_timeout` (60 s default, covering connect through end of body).
- While addressing the loader, the maintainer himself found that webxtism ignored the manifest's per-module SHA-256 hash — for file, data, and URL modules alike, unlike upstream Extism. Hashes are now verified (`PluginLoadError::HashMismatch` on mismatch), as shown in the fix commit.
- `Plugin::deserialize` input handling was reviewed together and confirmed acceptable: it is `unsafe`, requires trusted input, and loads native code — left as is by design.

## Verification

- Re-verified by execution on the fixed revisions: Findings 1–3 confirmed fixed; new manifest tests pass 3/3 (`hash_mismatch_is_rejected`, `matching_hash_loads`, `stalled_download_times_out`).
- Maintainer's regression tests, written from the submitted PoCs: `guest_errors` 6/6, `limits` 10/10 by default and 14/14 with the `timeout` feature — all green on the verifying side as well.

## Disclosure

- Reported privately to the maintainer on 2026-10-22 with PoCs; nothing published before the fix.
- The maintainer reproduced all three findings independently, fixed them on `main`, and added the regression tests above.
- The maintainer confirmed the findings may be published, and that the first release notes will credit them as "found by Vladimir Sitnikov with Sir Revizor".

## Links

- Report revision: https://github.com/anlumo/webxtism/commit/7f67cbedca482b65ceb50d7e3c89e5f816de3dd4
- Fix (guest errors, HTTP, limits): https://github.com/anlumo/webxtism/commit/fc0cf50
- Fix verification revision: https://github.com/anlumo/webxtism/commit/195c1a6f016078f5c38c2b157522f5549a75f4fb
- Fix (fetch timeout, manifest hashes): https://github.com/anlumo/webxtism/commit/b456fb8bcc685f379757feb5812be65ee8a8fb7e
- Tests: https://github.com/anlumo/webxtism/blob/b456fb8bcc685f379757feb5812be65ee8a8fb7e/tests/manifest.rs
