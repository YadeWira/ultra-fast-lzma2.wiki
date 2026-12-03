# FAQ

**Is it lossless?** Yes. Compression is lossless; decompression returns the exact input bytes.

**What does it write?** Standard LZMA2: the native framing (a property byte, the LZMA2 data and an
optional xxhash) or a standard .xz file. xz, 7-Zip and any .xz decoder read the .xz output.

**Can xz read the native stream?** No. Native output is this library's own framing; use .xz for
interchange.

**Does it change the bytes fast-lzma2 wrote?** No, at levels 1 to 10. Level 11 is an addition.

**Is it multithreaded?** Yes: `UF2_compressMt()`, `UF2_decompressMt()`, and the `Mt` contexts and
streams. `0` means one thread per core. The decoder needs dictionary resets to split the work; the
encoder writes them by default.

**What is level 11?** Level 10 plus a search over lc/lp/pb that keeps the smallest output; one-shot
only, about 3x the compression time, never larger.

**Can it detect corruption?** In .xz, yes: CRC32/CRC64 and the Index are verified. In the native
format, the optional xxhash is verified when present; with `UF2_p_doXXHash` = 0 there is no check.

**Does it read old streams?** Yes. Every stream any version wrote still decodes, including
fast-lzma2's.

**Does it repair damaged files?** No. It rejects what it can detect and never fabricates output.

**Does it encrypt or authenticate?** No.

**32-bit?** x86 (32-bit) on Linux and Windows is supported. ARM 32-bit is not.

**macOS Intel?** Not supported; only Apple Silicon is built and tested.

**How much memory?** Depends on the level, the dictionary and the threads;
`UF2_estimateCCtxSize()` gives the encoder figure for a level. Level 10 uses a 128 MiB dictionary
per buffer.

**Where do I report a bug?** <https://github.com/YadeWira/ultra-fast-lzma2/issues>, with version,
system, level and the smallest reproducing input.
