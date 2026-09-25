# Output formats

The same LZMA2 data can leave the library in three wrappings. The encoder runs identically in all
three; only the framing around its output differs.

| format | how | read by | integrity |
|---|---|---|---|
| **native** (default) | nothing to set | this library | xxhash32, flagged in the property byte |
| **raw LZMA2** | `UF2_p_omitProperties` = 1 | any LZMA2 decoder, given the property byte | the container's |
| **.xz** | `UF2_p_format` = `UF2_format_xz` | xz, 7-Zip, any .xz decoder | CRC64 (default), CRC32 or none |

## Native

fast-lzma2's framing, unchanged: a property byte, the LZMA2 chunks, and by default a 32-bit xxhash of
the input. The hash is flagged in the top bit of the property byte. A standard LZMA2 property is at
most 40, so that bit is never set in a standard stream, and a standard decoder rejects this output at
its first byte unless it is written with `UF2_p_doXXHash` = 0.

## Raw LZMA2, for containers

For a container that stores the property byte itself, as 7-Zip does in its archive header:

```c
UF2_CCtx_setParameter(cctx, UF2_p_omitProperties, 1);
size_t n = UF2_compressCCtx(cctx, dst, cap, src, srcSize, level);
unsigned char prop = UF2_getCCtxDictProp(cctx);   /* store this in the container */
```

Omitting the property byte also drops the hash, because the flag has nowhere to go. This is how
7-Zip-zstd uses the library. It is why the default format has to stay native: an integrator that sets
only `omitProperties` must keep receiving raw LZMA2.

## .xz

```c
UF2_CCtx_setParameter(cctx, UF2_p_format, UF2_format_xz);
UF2_CCtx_setParameter(cctx, UF2_p_xzCheck, 4);        /* 4 = CRC64, 1 = CRC32, 0 = none */
UF2_CCtx_setParameter(cctx, UF2_p_xzBlockSize, 0);    /* 0 = one block per dictionary reset */
size_t n = UF2_compressCCtx(cctx, dst, cap, src, srcSize, level);   /* or UF2_compressMt() */
```

A standard .xz file ("The .xz File Format" 1.2.1) with the LZMA2 data inside, in one or more blocks.
The dictionary each Block Header declares is capped at the block size, the same way the native format caps its own, so a
small input does not make its decoder reserve the whole dictionary of a high level. `UF2_compressBound()`
covers both formats.

### Blocks, and decoding on several threads

Each block is an ordinary compression of its slice of the input, starting with a fresh dictionary, so
blocks are independent and decode in parallel. `UF2_p_xzBlockSize` sets their uncompressed size; the
default, 0, ends a block wherever the encoder resets its dictionary anyway, every dictionary size times
`UF2_p_resetInterval` (4 by default) bytes. That split costs only the block framing: an input no larger
than one reset interval gives exactly the bytes of 1.2.0, and level 6 already writes Silesia as 4 blocks
at the same size. An explicit size must be at least `UF2_XZ_BLOCKSIZE_MIN` (1 MiB); smaller blocks
decode on more threads and compress worse.

A multi-threaded context (`UF2_decompressMt()`, `UF2_createDCtxMt()`) decodes the blocks of a stream
side by side. It needs both sizes in every Block Header to place each block before decoding the one
before it; this library always writes them, and so does xz when it compresses on several threads.
Files without them, such as those of `xz -T1`, are decoded in order. xz 5.4 and later also decode this
library's multi-block files on several threads.

Silesia (211 MB, one file), x86_64, assembler decoder, CRC64, best of 3 in round robin:

| level | block | size | 1 thread | 2 | 4 | 8 | 16 |
|---|---|---:|---:|---:|---:|---:|---:|
| 10 | default (1 block) | 22.966% | 107 MB/s | 105 | 104 | 109 | 109 |
| 10 | 64 MiB (4 blocks) | 22.998% | 104 | 157 | 276 | 281 | 278 |
| 10 | 32 MiB (7) | 23.171% | 107 | 198 | 295 | 505 | 542 |
| 10 | 16 MiB (13) | 23.363% | 102 | 187 | 325 | 542 | 859 |
| 10 | 8 MiB (26) | 23.673% | 102 | 187 | 337 | 557 | 803 |
| 6 | default (64 MiB, 4) | 23.670% | 101 | 151 | 274 | 272 | 271 |
| 6 | 32 MiB (7) | 23.723% | 104 | 203 | 285 | 510 | 547 |
| 6 | 16 MiB (13) | 23.758% | 107 | 184 | 316 | 553 | 893 |
| 6 | 8 MiB (26) | 24.022% | 101 | 191 | 332 | 548 | 810 |

Speed stops rising once every block has a thread: 4 blocks top out near 280 MB/s on any thread count.
Past 16 MiB, halving the block costs more ratio than the extra threads give back (8 MiB is slower than
16 MiB on 16 threads). xz 5.8.3 decodes the 16 MiB level-10 file at 557 MB/s on 16 threads and 94 MB/s
on one, through a pipe.

### Reading

Nothing to set: `UF2_decompress()`, `UF2_decompressMt()` and `UF2_decompressDCtx()` recognise .xz by its
signature. Its first byte, 0xFD, is never a valid native property byte, so there is no ambiguity. They
also read .xz written by xz itself: any number of blocks, with or without sizes in the Block Headers,
concatenated streams, Stream Padding, and CRC32, CRC64 or no check. Every CRC of the framing and every
block check is verified, and the Index is compared against the blocks actually decoded.
`UF2_findDecompressedSize()` reads the size from the Index.

What the decoder cannot read, it rejects with `parameter_unsupported` rather than decoding it wrongly:
filter chains such as BCJ or delta, and SHA-256.

### What the check costs

The check is the one part of .xz that costs decompression speed. Measured on Silesia, x86_64, assembler
decoder, against native output without a hash:

| check | decompression |
|---|---:|
| none | -0.4% |
| CRC32 | -3.8% |
| CRC64 | -4.6% |
| *native xxhash, for comparison* | *-2.1%* |

The CRCs are slicing-by-16 over constant tables, generated by `tools/gen_xz_tables.py`. The first,
byte-at-a-time version cost 22%.

## Not supported yet

- Streaming (`UF2_CStream` / `UF2_DStream`) handles the native format only; with .xz both sides return
  `parameter_unsupported` rather than producing or accepting the wrong thing.
- ARM64 does not yet use the processor's CRC32 instruction.
