---
"@statewalker/db-duckdb-browser": minor
---

Moves to `@duckdb/duckdb-wasm` 1.33.1-dev119.0. Its `DuckDBBundles` no longer has the `mvp` and
`eh` bundles: `options.bundles` now takes `base` (`duckdb-base.wasm`,
`duckdb-browser-base.worker.js`) and an optional `threads` bundle. The README's self-hosting
example shows the new files.
