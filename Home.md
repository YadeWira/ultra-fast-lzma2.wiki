# Ultra Fast LZMA2

**A lossless high-ratio compression library**: a maintained line of
[fast-lzma2](https://github.com/conor42/fast-lzma2), with standard .xz output, level 11, an ARM64
assembler decoder and the fixes from a sanitizer and fuzzing campaign.

```c
UF2_compress(dst, cap, src, srcSize, 10);       /* level 1-11 */
UF2_decompress(out, outLen, dst, cSize);
```

`make cli` builds `uflzma2`, the test and bug-report tool; see [Using uf-lzma2](Using-uf-lzma2).

- **Ratio and speed.** Silesia at level 10 (lzbench, 1 thread): **22.97%**, the smallest in its
  table, at the decode speed of xz. 20% to 100% faster compression than 7-Zip's LZMA2 at the higher
  levels.
- **Integrity.** .xz output carries CRC32/CRC64 and is checked while decoding; native output carries
  an optional xxhash. Corrupt input is rejected, never accepted with partial data.
- **Compatibility.** Every stream any version wrote still decodes. The bytes at levels 1-10 are
  fast-lzma2's; .xz and level 11 are additions.
- **Platforms.** Linux x86_64/x86/ARM64, Windows x64/x86, macOS ARM64, all tested by CI.

Current release: **[v1.6.5](https://github.com/YadeWira/ultra-fast-lzma2/releases/tag/v1.6.5)**.

## The c-ex family

ultra-fast-lzma2 is one of the maintained compressor lines that share this wiki layout and
command-line conventions:

| Project | Upstream | Kind |
| --- | --- | --- |
| [bcm-ex](https://github.com/YadeWira/bcm-ex) | BCM (Ilya Muravyov) | BWT + context mixing |
| heatshrink-ex | heatshrink | LZSS for embedded systems |
| lizard-ex | Lizard | LZ77 + Huffman |
| lz5-ex | LZ5 | LZ77 |
| lzham-ex | LZHAM | LZ77 + adaptive Huffman |
| lzfse-ex | LZFSE | LZ77 + finite state entropy |
| [FreeArc-ex](https://github.com/YadeWira/FreeArc-ex) | FreeArc 0.67.1 | archiver |
| **ultra-fast-lzma2** | fast-lzma2 | LZMA2 library |

## Pages

| Page | What it covers |
| --- | --- |
| [Installing](Installing) | building from source and installing |
| [Using uf-lzma2](Using-uf-lzma2) | one-shot, .xz and streaming examples |
| [Compression levels](Compression-levels) | levels 1-11, dictionary sizes, parsers |
| [Compatibility and format](Compatibility-and-format) | native, raw LZMA2 and .xz; what reads what |
| [Benchmarks](Benchmarks) | the lz6 table and the speed/ratio curve |
| [Safety and robustness](Safety-and-robustness) | damaged input, fuzzing, what it does not do |
| [Library API](Library-API) | the functions and parameters |
| [Platforms](Platforms) | what is built and tested where |
| [Building](Building) | every platform and cross-compiling |
| [Testing](Testing) | `make check`, fuzzing, CI |
| [Source layout](Source-layout) | what each file does |
| [Releases](Releases) | every version in one line |
| [FAQ](FAQ) | short answers |
| [History](Changelog) | the detailed release notes |
| [Findings](Findings) | the speed/ratio measurements behind level 11 |
| [Output formats](Output-formats) | the .xz blocks and checks in detail |
