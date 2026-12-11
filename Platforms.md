# Platforms

Six targets, built and tested by CI on every push:

| System | Architecture | Decoder | CI |
|---|---|---|---|
| Linux | x86_64 | assembler | `make check` |
| Linux | x86 (32-bit, `-m32`) | C | `make check` |
| Linux | ARM64 (aarch64) | assembler | `make check` under qemu |
| Windows | x64 | assembler | `make check` with mingw-w64 |
| Windows | x86 (32-bit) | C | `make check` with mingw-w64 |
| macOS | ARM64 (Apple Silicon) | assembler | `make check` |

Release builds: `build-linux-so-matrix.yml` (manual, `workflow_dispatch`) publishes the Linux
shared library for x86_64, x86 and ARM64; Windows and macOS build from source or the Visual Studio
solution. Release candidates are also tested on Windows 10 x64, Windows 7 x86 and ARM64 machines.

## Notes

- **macOS Intel is not supported.** The x86_64 assembler decoder uses MASM-style syntax the Mach-O
  assembler rejects; only Apple Silicon is built and tested, and `make` stops with an error on Intel.
- **Windows** uses the Visual Studio solution in `build/VS`, or mingw-w64. The DLL exports only the
  `UF2_*` API; the internal symbols are hidden.
- **Linux** builds against the distribution's glibc; the shared library is `libuf-lzma2.so.1`
  (SONAME) with `libuf-lzma2.so.1.0`.
- **ARM 32-bit and Windows XP are not supported targets**: the library is not built or tested there.
  A platform not listed here is not supported, even if it compiles.
- On x86_64 and ARM64 the build substitutes the assembler LZMA decoder for the C one; `x86_64=0
  arm64=0` forces the C decoder and is tested too.
