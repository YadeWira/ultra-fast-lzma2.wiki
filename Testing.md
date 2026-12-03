# Testing

## `make check`

The test entry point. It runs:

- `make test`: builds `test/file_test` and compresses/decompresses a test file through the
  one-shot API.
- `test/crc_check`: the .xz CRC implementations against their tables and against each other.
- `test/xz_check`: the .xz reader and writer, one-shot and streaming, against files written by xz
  and 7-Zip (`test/xz`) and against the library's own output.
- If `xz` is installed, `xz -t` tests every `.xz` file the library wrote.

It takes about 30 s on x86_64.

## CI

On every push, the same checks run on Linux x86_64 (gcc and clang), Linux x86 (`-m32`), Linux
ARM64 under qemu, Windows x64 and x86 with mingw-w64, and macOS ARM64. CI also builds and runs an
ASan+UBSan configuration and a single-threaded configuration.

## Fuzzing

`fuzzer/` holds a libFuzzer target over the decoder paths. Build it with the Makefile there and run
it under ASan/UBSan; the differential mode compares the four decode paths on the same input.

## What counts as passed

- `make check` exits 0 on every supported platform and configuration.
- A fuzz run finds no crash and no sanitizer report.
- The output depends only on the input, the level, the dictionary and the reset interval; the same
  parameters give the same bytes. CI runs the same tests on every platform, but does not compare
  outputs between platforms.

Report a failure with the platform, the compiler, the level and the command, and the smallest
input that reproduces it.
