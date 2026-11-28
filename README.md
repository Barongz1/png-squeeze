# PNG Squeeze — squeeze screenshots into the smallest PNG

[![bounty](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/barongz1/png-squeeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/barongz1/png-squeeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

A make.fun bounty entry: one Node 22 program (`main.ts`) that rewrites each
1280×720 RGBA screenshot as the smallest lossless PNG it can.

How it wins over the house baseline (fixed Paeth, RGBA, zlib 9):

- **Smaller colour type** — a palette (type 3) when the image holds at most
  256 colours, grey (type 0) or grey+alpha (type 4) when every pixel is grey,
  RGB (type 2) when every pixel is opaque, RGBA (type 6) only when it must;
  a single fully transparent value is keyed by tRNS instead of an alpha
  channel when it can be.
- **Each row's own filter** — every row is tried under all five PNG filters
  and kept under the one that compresses best (minimum-sum heuristic, or
  brute force: each filter compressed by zlib after the 32 KiB before it).
- **zlib level 9 to finish** — the winning form is deflated at level 9 with
  the smaller of the default and filtered strategies.

Every pixel decodes back exactly, including the colour of fully transparent
pixels. Deterministic: the same input always writes the same bytes.
