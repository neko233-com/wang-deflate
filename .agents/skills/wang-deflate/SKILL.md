---
name: wang-deflate
description: "Use Wang raw DEFLATE, zlib and gzip compression and decompression."
---

<!-- wang-library-agent-skill:v1 -->
# wang-deflate

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-deflate`, manifest version `0.4.0`, entry `src/Deflate.wang`.
- Source revision: `365e7ca5e9dbc70014aac128cd2430fa46c5667c` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: bytes, crc, wjson. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Deflate.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Deflate = { git = "https://github.com/neko233-com/wang-deflate", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Deflate;`. Do not silently update an existing lock.

## Choose the API

`InflateRaw`, `InflateZlib`, `InflateGzip`, `CompressRaw`, `PackZlib`, `PackGzip`

- Select container format explicitly and pass output caps when supported; check decode result and trailer validation. Use small conformance fixtures.

## Boundaries

- No claim of arbitrary archive/resource streaming or decompression-bomb safety beyond documented caps.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Deflate.test.wang`, `tests/Resources.test.wang`.
- Example from repo root: `wang test tests/Deflate.test.wang --strict -j 1` and `wang test tests/Deflate.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

## 0.4 checked bounds

Canonical `Deflate` with exact reviewed locks ByteCodec e5fda831, Crc 59e6b5d3, WangJson 773cb30a. Default output cap 1MiB; use InflateRawLimited(hex, expectedSize, maxOutput), InflateZlibLimited(hex, maxOutput), InflateGzipLimited(hex, maxOutput) explicitly for 0..8MiB per stream/member. Packed input cap8MiB+64KiB, compress input cap1MiB; these are in-memory codec limits, not archive/project-size limits. ExpectedSize -1 means unknown, other negatives refuse. Fixed bounded output bytes allocated before decode; checks before stored/literal/match writes, malformed dynamic trees/header/declared zlib window refuse. Raw retains prefix consumption; wrapped zlib/gzip require exactly one member, no trailing/concatenated bytes, success ConsumedBytes includes full wrapper. FHCRC verified where present. No partial output returned on failure. Compression still uses deterministic bounded hash-chain and candidates; no streaming/production performance claim.

Mac CWANG=0 exact compiler2aff45ee primary: 15 unique codec tests and 2 resource tests passed (17 unique), strict root/smoke and two tiny bidirectional zlib/Python raw/zlib/gzip vectors (48/122 bytes). Prior receipts remain historical; no new native/cross-platform claim.
