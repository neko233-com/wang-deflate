---
name: wang-deflate
description: "Use Wang raw DEFLATE, zlib and gzip compression and decompression."
---

<!-- wang-library-agent-skill:v1 -->
# wang-deflate

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-deflate`, manifest version `0.3.1`, entry `src/lib.wang`.
- Source revision: `365e7ca5e9dbc70014aac128cd2430fa46c5667c` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: bytes, crc, wjson. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `deflate = { git = "https://github.com/neko233-com/wang-deflate", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import deflate;`. Do not silently update an existing lock.

## Choose the API

`InflateRaw`, `InflateZlib`, `InflateGzip`, `CompressRaw`, `PackZlib`, `PackGzip`

- Select container format explicitly and pass output caps when supported; check decode result and trailer validation. Use small conformance fixtures.

## Boundaries

- No claim of arbitrary archive/resource streaming or decompression-bomb safety beyond documented caps.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Deflate.test.wang`, `tests/Resources.test.wang`.
- Example from repo root: `wang test tests/Deflate.test.wang --strict -j 1` and `wang test tests/Deflate.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
