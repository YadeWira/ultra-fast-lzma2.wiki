# Library API

Include `uf-lzma2.h` and link `libuf-lzma2` (or `libuf-lzma2.a`).

## One-shot

```c
size_t UF2_compress(void *dst, size_t dstCapacity,
                    const void *src, size_t srcSize, int level);
size_t UF2_compressMt(void *dst, size_t dstCapacity,
                      const void *src, size_t srcSize, int level, unsigned threads);
size_t UF2_decompress(void *dst, size_t dstCapacity,
                      const void *src, size_t compressedSize);
size_t UF2_decompressMt(void *dst, size_t dstCapacity,
                        const void *src, size_t compressedSize, unsigned threads);
```

`UF2_compressBound(size_t)` is the worst-case output size. `UF2_findDecompressedSize()` reads the
original size from a native stream (or from the .xz Index); never trust it without a limit on
untrusted input.

## Contexts and parameters

`UF2_createCCtx()`, `UF2_createCCtxMt(threads)`, `UF2_freeCCtx()`;
`UF2_createDCtx()`, `UF2_createDCtxMt(threads)`, `UF2_freeDCtx()`. A context lets you set
`UF2_cParameter` values with `UF2_CCtx_setParameter()`: compression level, dictionary size, reset
interval, format (`native` or `xz`), .xz check and block size, xxhash, property search, threads.
`UF2_compressCCtx()` and `UF2_decompressDCtx()` run on a context.

## Streaming

`UF2_createCStream()` / `UF2_createCStreamMt(threads, dualBuffer)` and `UF2_freeCStream()`;
`UF2_compressStream()`, `UF2_getDictionaryBuffer()`, `UF2_updateDictionary()`,
`UF2_getNextCompressedBuffer()`, `UF2_flushStream()`, `UF2_endStream()`, `UF2_cancelCStream()`.
Decompression: `UF2_createDStream()`, `UF2_initDStream()`, `UF2_decompressStream()`,
`UF2_setDStreamMemoryLimit()`, `UF2_freeDStream()`. Streaming .xz is selected with `UF2_p_format` before `UF2_initCStream()`.

## Errors and memory

Every `size_t` result can be an error: test with `UF2_isError()`, print with `UF2_getErrorName()`,
and use `UF2_isTimedOut()` for the timeout code. `UF2_setAllocator()` routes every allocation
through your own functions. Compressed and decompressed buffers are always caller-owned; the
library does not return pointers into internal state.

## Threads

`threads = 0` means one per core. The decoder needs dictionary resets in the stream to use several
threads; the encoder writes them by default, and the frequency is set with `UF2_p_resetInterval`.

See [Using uf-lzma2](Using-uf-lzma2) for a complete round trip and
[Compatibility and format](Compatibility-and-format) for the container options.
