# Using uf-lzma2

The library is the product. A small **test and bug-report** command line, `uflzma2`, ships with it
(`make cli`); it is not a production front end, and POSIX only for now.

## The test command line

    make cli
    ./uflzma2 a file            # -> file.uf2
    ./uflzma2 a --xz file       # -> file.xz
    ./uflzma2 x file.uf2        # -> file
    ./uflzma2 t file.uf2        # decode and verify, write nothing
    ./uflzma2 list file.uf2     # format, check and size
    ./uflzma2 info file         # header, or "not ours" for a foreign file
    ./uflzma2 bench file        # three runs each way
    ./uflzma2 selftest          # levels 1, 6, 10, 11; native and .xz

It refuses output = input (also through a symlink or hard link), writes atomically, and verifies
every compressed output before giving it a name. Exit status: 0 good, 1 a file failed, 2 usage, 3 a
bug in the tool. Full reference: [doc/CLI.md](https://github.com/YadeWira/ultra-fast-lzma2/blob/master/doc/CLI.md).

## One-shot

```c
#include "uf-lzma2.h"

size_t bound = UF2_compressBound(srcSize);
void  *dst   = malloc(bound);
size_t cSize = UF2_compress(dst, bound, src, srcSize, 10);   /* level 1-11 */
if (UF2_isError(cSize)) { /* UF2_getErrorName(cSize) */ }

unsigned long long outLen = UF2_findDecompressedSize(dst, cSize);
void  *out   = malloc((size_t)outLen);
size_t dSize = UF2_decompress(out, (size_t)outLen, dst, cSize);
if (UF2_isError(dSize)) { /* UF2_getErrorName(dSize) */ }
```

`UF2_compressMt()` and `UF2_decompressMt()` take a thread count; 0 means one per core. The stream
must carry dictionary resets for multi-threaded decoding; the encoder inserts them by default.

## .xz

Set the container on a context before compressing:

```c
UF2_CCtx *cctx = UF2_createCCtx();
UF2_CCtx_setParameter(cctx, UF2_p_format, UF2_format_xz);
UF2_CCtx_setParameter(cctx, UF2_p_xzCheck, 4);   /* 4 = CRC64, 1 = CRC32, 0 = none */
size_t cSize = UF2_compressCCtx(cctx, dst, cap, src, srcSize, 10);
```

Decompression detects .xz by its first byte, so `UF2_decompress()` and `UF2_decompressDCtx()` read
both formats. See [Compatibility and format](Compatibility-and-format) and
[Output formats](Output-formats).

## Streaming

`UF2_createCStream()` / `UF2_createDStream()` with `UF2_compressStream()`,
`UF2_getDictionaryBuffer()` / `UF2_updateDictionary()`, `UF2_endStream()` and
`UF2_decompressStream()`. `UF2_createCStreamMt(nbThreads, dualBuffer)` compresses on several threads,
and dual buffering keeps accepting input while the previous dictionary is being compressed.

## Errors

Every `size_t` result can be an error code: test with `UF2_isError()`, print with
`UF2_getErrorName()`. A timeout code is tested with `UF2_isTimedOut()`. Use `UF2_setAllocator()` to
route every allocation through your own allocator.
