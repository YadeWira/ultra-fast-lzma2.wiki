# Compatibility and format

**Every stream any version wrote still decodes.** The library reads fast-lzma2's native streams,
the raw LZMA2 that 7-Zip-zstd and other containers store, and standard .xz. A corrupt or truncated
stream is rejected with an error code, never accepted with partial data.

## What the encoder writes

| format | how to select it | read by | integrity |
|---|---|---|---|
| native (default) | nothing to set | this library | xxhash32, flagged in the property byte |
| raw LZMA2 | `UF2_p_omitProperties` = 1 | any LZMA2 decoder, given the property byte | the container's |
| .xz | `UF2_p_format` = `UF2_format_xz` | xz, 7-Zip, any .xz decoder | CRC64 (default), CRC32 or none |

The property byte of a native stream carries the dictionary size and a flag for the xxhash. Raw
output is for a container that stores the property byte itself, as 7-Zip does. .xz is the standard
container; its blocks and multithreaded decoding are described in
[Output formats](Output-formats).

## What the decoder reads

- Native fast-lzma2/uf-lzma2 streams, with or without the xxhash.
- Raw LZMA2 when the property byte is supplied (as the API requires).
- .xz: its first byte, 0xFD, is never a valid native property byte, so detection is unambiguous.
  Any number of blocks, with or without sizes in the Block Headers, concatenated Streams, Stream
  Padding, and CRC32, CRC64 or no check. Every CRC of the framing and every block check is
  verified, and the Index is compared against the blocks actually decoded. Filter chains (BCJ,
  delta) and SHA-256 are refused with `parameter_unsupported`.

## Stability

The compressed bytes do not change at levels 1 to 10 (fast-lzma2's output). The .xz framing and
level 11 are additions; level 11 output is standard LZMA2 and decodes in any decoder. A future
format change would be a new release with its own notes, never a silent change.

The native framing's optional xxhash can be disabled with `UF2_p_doXXHash` = 0; such a stream is
still native LZMA2 but carries no integrity check.
