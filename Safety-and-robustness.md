# Safety and robustness

| Case | What the library does |
|---|---|
| Corrupt or truncated native stream | rejected with an error code; never reported as success with partial data |
| Corrupt .xz | every framing CRC and block check verified; the Index compared against the blocks decoded |
| A chunk whose packed size is larger than its LZMA data | rejected on all four decode paths (one-shot, single-threaded, multi-threaded, streaming) |
| Forged property byte / dictionary size | refused before a large allocation is attempted |
| Small or truncated input | no read past the input buffer, no write past the caller's capacity |
| Threading | shared match-finder state read atomically; `UF2POOL_waitAll()` waits for every job |
| Allocation failure | compression returns an error instead of crashing |
| `UF2_cancelDStream()` on a one-thread stream with a timeout | fixed in v1.6.5 (it dereferenced a NULL decoder) |

## How it is tested

- Long fuzzing campaigns with libFuzzer, under ASan and UBSan, over all four decode paths and a
  real-file corpus; a differential fuzzer compares the decoders against each other.
- ThreadSanitizer campaigns for the streaming and match-finder paths.
- Injected allocation failures, so an out-of-memory path returns an error rather than crashing.
- `make check` on every push in every platform, including a single-threaded build and an
  ASan+UBSan build.

## What it does not do

It does not repair a damaged stream, authenticate its origin, or encrypt anything. Native LZMA2
without the optional xxhash (or .xz with `UF2_p_xzCheck` = 0) has no integrity check: damage to such
a stream can go undetected. Use the .xz container with CRC64 when that matters.

Bugs: open an issue at <https://github.com/YadeWira/ultra-fast-lzma2/issues> with the version, the
system, the level and the smallest input that reproduces it.
