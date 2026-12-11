# Releases

Newest first. "Format" says whether the compressed bytes change. Every version decodes everything
earlier versions wrote. The detailed notes for each version, and the fast-lzma2 line released from
`fast-lzma2/`, are in [History](Changelog).

| Version | Date | What changed | Format |
| --- | --- | --- | --- |
| [v1.7.0](https://github.com/YadeWira/ultra-fast-lzma2/releases/tag/v1.7.0) | 2026-12-11 | New `uflzma2` command line and `UF2_setDStreamMemoryLimit()`; 32-bit .xz Index crash, cross-thread cancel hang, self-cancel deadlock, NULL buffers, property byte bit 6; macOS Intel dropped | unchanged |
| [v1.6.5](https://github.com/YadeWira/ultra-fast-lzma2/releases/tag/v1.6.5) | 2026-11-08 | `UF2_cancelDStream()` crash with one thread and a timeout; `XZ_hwState` race; `util.c` leaks; hidden visibility (only `UF2_*` exported); x86-64 assembler decoder updated to the 2024 LZMA SDK body | unchanged |
| [v1.6.4](https://github.com/YadeWira/ultra-fast-lzma2/releases/tag/v1.6.4) | 2026-10-23 | An out-of-range level (above `UF2_maxCLevel()`) clamps to the maximum instead of silently using the default | unchanged |
| [v1.6.3](https://github.com/YadeWira/ultra-fast-lzma2/releases/tag/v1.6.3) | 2026-10-17 | Builds on macOS (Apple Silicon): `.dylib`, `-install_name`, CI on an ARM64 runner | unchanged |
| [v1.6.2](https://github.com/YadeWira/ultra-fast-lzma2/releases/tag/v1.6.2) | 2026-10-09 | A completed LZMA chunk must consume its whole packed size, so every decode path rejects the corrupt case the same way | unchanged |
| [v1.6.1](https://github.com/YadeWira/ultra-fast-lzma2/releases/tag/v1.6.1) | 2026-10-08 | Stability release from fuzzing and sanitizers: decoder over-read, uninitialized `pb`, threading races, allocation failures, unaligned reads (11 defects) | unchanged |
| [v1.6.0](https://github.com/YadeWira/ultra-fast-lzma2/releases/tag/v1.6.0) | 2026-10-02 | `UF2_p_xzSizedHeaders` for streamed .xz; one-shot .xz block CRC checked while decoding; `bench/lzbench/add_uflzma2.py` fixed for Windows | unchanged |
| [v1.5.1](https://github.com/YadeWira/ultra-fast-lzma2/releases/tag/v1.5.1) | 2026-09-25 | Fixes a crash of the 32-bit x86 hardware CRC in threads that Windows starts | unchanged |
| [v1.5.0](https://github.com/YadeWira/ultra-fast-lzma2/releases/tag/v1.5.0) | 2026-09-25 | Hardware CRCs for .xz (PCLMULQDQ on x86, PMULL on ARM64); `make check` expanded; streamed .xz NULL `memcpy` fixed | unchanged |

Earlier releases, back to fast-lzma2 v0.9.1, are in [History](Changelog).
