# wang-deflate

[简体中文](README-CN.md) | English

Pure-Wang decompression for **raw DEFLATE (RFC 1951)**, **zlib (RFC 1950)**, and **gzip (RFC 1952)**.

`wang-deflate` is a second-party Wang ecosystem library. It operates on lowercase hex byte windows and validates zlib Adler-32 and gzip CRC32/ISIZE trailers through [`wang-crc`](https://github.com/neko233-com/wang-crc).

## Status

v0.3.1 rejects truncated stored blocks, malformed hex, preset zlib dictionaries and reserved gzip flags. It supports the following operations.

- Stored, fixed-Huffman, and dynamic-Huffman DEFLATE blocks
- LZ77 length/distance copies, including overlapping back-references
- zlib header and Adler-32 verification
- gzip header parsing for FEXTRA, FNAME, FCOMMENT, and FHCRC verification
- gzip CRC32 and original-size verification
- Hash-chain LZ77 matching (64 candidates, 32 KiB window) with literal/match tokenization
- Length-limited dynamic Huffman encoding (15-bit literal/distance trees, 7-bit code-length tree, RLE code-length encoding)
- Stored, fixed-Huffman and dynamic-Huffman raw DEFLATE encoding with smallest-block selection
- Deterministic output; zlib/gzip packing
- zlib and gzip packing with correct Adler-32/CRC32/ISIZE trailers
- Embedded resource manifest and test fixtures

The compressor is deterministic and interoperable (cross-checked with zlib/Python); it selects the smallest of stored, fixed and dynamic Huffman blocks. It is not an exhaustive optimal parser and does not support preset dictionaries. ZIP method 8 file writing is exposed by `wang-archive`.

## Usage

```wang
import Deflate;

const raw = Deflate.InflateRaw(compressedHex, -1);
if (!raw.Ok) {
    Panic(raw.Error);
}

const z = Deflate.InflateZlib(zlibHex);
const g = Deflate.InflateGzip(gzipHex);

const rawPacked = Deflate.CompressRaw(plainHex);
const zlibPacked = Deflate.PackZlib(plainHex);
const gzipPacked = Deflate.PackGzip(plainHex);
```

`InflateRaw` accepts an expected uncompressed byte count. Pass `-1` when the size is unknown. The returned `Hex` is lowercase uncompressed data; `ConsumedBytes` is the number of compressed-stream bytes consumed.

## Resources

- Default manifest: `src/resources/manifest.json`
- Manifest/resource validation: `src/Resources.wang`
- Test fixtures: `tests/resources/`
- Resource tests: `tests/Resources.test.wang`

Fixtures include dynamic, fixed-Huffman, stored, zlib, gzip, expected plaintext hex, and a deliberately corrupted gzip CRC.

## Test

```bash
wang test tests/Deflate.test.wang
wang test tests/Resources.test.wang
wang test --native tests/Deflate.test.wang
wang test --native tests/Resources.test.wang
```

## License

MIT. See [LICENSE](LICENSE).

## 0.4 checked bounds

Canonical `Deflate` with exact reviewed locks ByteCodec e5fda831, Crc 59e6b5d3, WangJson 773cb30a. Default output cap 1MiB; use InflateRawLimited(hex, expectedSize, maxOutput), InflateZlibLimited(hex, maxOutput), InflateGzipLimited(hex, maxOutput) explicitly for 0..8MiB per stream/member. Packed input cap8MiB+64KiB, compress input cap1MiB; these are in-memory codec limits, not archive/project-size limits. ExpectedSize -1 means unknown, other negatives refuse. Fixed bounded output bytes allocated before decode; checks before stored/literal/match writes, malformed dynamic trees/header/declared zlib window refuse. Raw retains prefix consumption; wrapped zlib/gzip require exactly one member, no trailing/concatenated bytes, success ConsumedBytes includes full wrapper. FHCRC verified where present. No partial output returned on failure. Compression still uses deterministic bounded hash-chain and candidates; no streaming/production performance claim.

Mac CWANG=0 exact compiler2aff45ee primary: 15 unique codec tests and 2 resource tests passed (17 unique), strict root/smoke and two tiny bidirectional zlib/Python raw/zlib/gzip vectors (48/122 bytes). Prior receipts remain historical; no new native/cross-platform claim.
