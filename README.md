[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/sw897636-web/png-squeeze-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/sw897636-web/png-squeeze-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

# PNG Squeeze

A lossless PNG re-encoder for the [make.fun png-squeeze-01-run-20261127 bounty](https://make.fun/bounty/png-squeeze-01-run-20261127): it reads each 1280x720 RGBA screenshot and writes it back as the smallest PNG it can, without changing a single channel of any pixel.

## How it squeezes

- **Colour-type reduction** — at most 256 distinct colours become a palette (type 3, transparent entries first, ordered by count or luminance); all-grey images become grey (type 0) or grey+alpha (type 4); fully opaque colour becomes RGB (type 2); a single transparent colour used nowhere opaque becomes a tRNS key instead of an alpha channel.
- **Per-row filter search** — every row tries all five PNG filters and keeps the one with the smallest real deflate cost (a short level-4 run against the preceding 32 KiB of filtered data), alongside fixed-filter and minimum-signed-sum candidates; each candidate is weighed by its actual zlib level-9 output.
- **Deflate** — Node's built-in zlib at level 9, memLevel 9; the winning stream is also tried with the FILTERED and RLE strategies and the smallest kept.

Everything is a fixed set of candidates — no clock, no randomness, no environment reads — so two runs write byte-identical outputs. Node 22 standard library only, nothing installed.

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Layout

- `main.ts` — the whole encoder: PNG decode, colour-type reduction, filter search, deflate, PNG write
- `LICENSE` — MIT
