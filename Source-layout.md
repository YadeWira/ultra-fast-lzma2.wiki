# Source layout

| File or folder | What it does |
|---|---|
| `uf-lzma2.h` | Public API: one-shot functions, contexts, streams, parameters, errors |
| `uf2_compress.c` | Encoder: level tables, one-shot and streaming compression, .xz writing |
| `uf2_decompress.c` | Decoder: one-shot, streaming, multi-threaded, .xz reading |
| `lzma2_enc.c`, `lzma2_enc.h` | LZMA2 chunk framing and the range encoder loop |
| `lzma2_dec.c`, `lzma2_dec.h` | LZMA2 chunk parsing and the range decoder loop |
| `range_enc.c`, `range_enc.h` | Binary range coder |
| `radix_mf.c`, `radix_mf.h`, `radix_bitpack.c`, `radix_struct.c` | Parallel buffered radix match finder |
| `dict_buffer.c`, `data_block.h` | Dictionary buffer and block layout |
| `uf2_xz.c`, `uf2_xz.h`, `uf2_xz_tables.h` | .xz container: headers, Index, CRC32/CRC64 |
| `uf2_pool.c`, `uf2_threading.c` | Thread pool and threading helpers |
| `lzma_dec_x86_64.S`, `lzma_dec_x86_64.asm` | x86-64 assembler LZMA decoder (Unix and MASM) |
| `lzma_dec_arm64.S` | ARM64 assembler LZMA decoder |
| `util.c`, `mem.h`, `platform.h`, `compiler.h`, `atomic.h` | Portability, memory and atomic helpers |
| `xxhash.c`, `xxhash.h` | The optional native-stream hash |
| `test/`, `fuzzer/`, `bench/` | Tests, fuzzer, curve and lzbench tools |
| `tools/`, `doc/` | The `uflzma2` command line and its reference |
| `build/VS/` | Visual Studio solution |
| `fast-lzma2/` | The upstream library kept current and released separately |

The public symbols are `UF2_*`; the build hides everything else (`-fvisibility=hidden`).
