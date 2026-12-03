# Compression levels

Levels 1 to 10 select a row of the encoder table (dictionary size, match-finder depth and
parameters, and the parser: fast, optimal or ultra). Level 11 is level 10 plus a search over the
literal/position settings (lc/lp/pb) that keeps the smallest output. `UF2_maxCLevel()` returns 11;
a level above the maximum clamps to it.

| level | dictionary | parser | notes |
|---:|---:|---|---|
| 1 | 1 MiB | fast | fastest |
| 2 | 2 MiB | fast | |
| 3 | 2 MiB | optimal | |
| 4 | 4 MiB | optimal | |
| 5 | 8 MiB | optimal | |
| 6 | 16 MiB | ultra | default |
| 7 | 32 MiB | ultra | |
| 8 | 64 MiB | ultra | |
| 9 | 64 MiB | ultra | deeper search |
| 10 | 128 MiB | ultra | deepest search |
| 11 | 128 MiB | ultra | level 10 + lc/lp/pb search (~3x compression time, one extra output buffer) |

The table's numbers are the defaults in `uf2_compress.c`; `UF2_getLevelParameters()` returns the
full row, and `UF2_CCtx_setParameter()` overrides the dictionary size, the reset interval, the
threads and the .xz settings. The top of the high-compression table (`UF2_maxHighCLevel()`) works
the same way.

Level 11 is one-shot only: streaming compression ignores the property search and writes the same
bytes as level 10. Level 11 never makes the output larger: the candidates are the current setting
plus two chosen by measurement.

The compressed bytes at levels 1 to 10 are the same as fast-lzma2 1.0.1's. Changing the thread
count does not change them; changing the dictionary size, the reset interval or a level does.
