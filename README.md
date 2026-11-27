[![Bounty](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Rank](https://make.fun/badge/png-squeeze-01-run-20261127/irwan11795/makefun-png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Reward](https://make.fun/badge/png-squeeze-01-run-20261127/irwan11795/makefun-png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

# PNG Squeeze — Squeeze screenshots into the smallest PNG

Lossless PNG recompressor for 1280×720 screenshots. Reads `/input/<id>/image.png`,
writes a minimal lossless PNG to `/output/<id>/image.png`. Pure Node 22
(`node:zlib` + `node:fs`), no dependencies, no network, fully deterministic.

## Run

```sh
node main.ts
```

Local practice run:

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## How it works

1. **Decode** the stored RGBA PNG with an own parser (defensive unfilter 0–4).
2. **Analyse** each instance (unique colours, alpha, grey) and pick a colour type:
   grey first (type 0 / grey+alpha type 4), then palette ≤256 colours
   (type 3 + tRNS, entries by frequency), then RGB (type 2) / RGBA (type 6).
3. **Filter selection**: try candidate filters (None, Sub, Up, plus a per-row
   entropy filter for noisy images) and rank them by actual zlib level-9 size.
   Zero-order entropy is not a valid ranking proxy — it ignores LZ77.
4. **DEFLATE**: an optimal-parse compressor (zopfli-lite) — hash-chain match
   finder, DP over length-code breakpoints with dynamic Huffman (optimal
   Huffman lengths when they fit in 15 bits, Shannon otherwise), multi-block
   (256 KiB) — run on the winning filter, and the smallest of
   (zlib level 9, optimal parse) wins.
5. **Encode** a minimal PNG (IHDR + PLTE/tRNS when needed + single IDAT + IEND).

## Practice score

| instance | bytes | points |
|----------|-------|--------|
| i001 | 12,313 | 727.4 |
| i002 | 49,106 | 738.8 |
| i003 | 95,911 | 740.7 |
| i004 | 105,916 | 694.4 |
| i005 | 16,363 | 749.0 |
| i006 | 159,754 | 758.6 |
| i007 | 59,964 | 711.5 |
| i008 | 24,262 | 730.0 |
| **total** | | **731,285** |

Two runs on the practice set are byte-identical. Total runtime ~43–45 s
for 8 instances (limit 60 s, 1 CPU).

## License

MIT — see [LICENSE](LICENSE).
