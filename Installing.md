# Installing

The library is distributed as source. Releases carry the source, not prebuilt binaries; the build
produces `libuf-lzma2.so.1.0` (or `.dylib` on macOS) and `libuf-lzma2.a`.

## From source

Requirements: a C compiler (`gcc` or `clang`) and `make`. The assembler decoder needs the GNU
assembler on x86-64 and ARM64; `x86_64=0 arm64=0` forces the C decoder.

```sh
make            # libuf-lzma2.so.1.0 and libuf-lzma2.a
make check      # builds and runs the tests (about 30 s)
make install    # PREFIX=/usr/local by default; DESTDIR is supported
```

`make install` installs the headers and the library; `make uninstall` removes them. On macOS the
shared library is a `.dylib` with an `-install_name`. On Windows, `build/VS` holds a Visual Studio
solution.

## Checking an install

There is no `selftest` command yet (the test/report CLI is in progress); `make check` is the check
of a build. For a library consumer, the smoke test is a round trip: compress, decompress and compare,
as in [Using uf-lzma2](Using-uf-lzma2).
