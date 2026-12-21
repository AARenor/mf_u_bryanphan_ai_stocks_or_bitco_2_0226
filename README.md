# One line, one year out

A small Python 3.13 program that writes the competition entry as a single UTF-8 text file. It uses only the Python standard library and performs no network access.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

This creates `out/` when necessary and writes `out/entry.txt`. Set `OUTPUT_DIR` instead when `MAKEFUN_OUTPUT_DIR` is unset; if neither variable is set, the destination is `/output/entry.txt`.

The entry is encoded as UTF-8 and written as raw bytes. No trailing newline is added, so the file ends immediately after the final period. The program prints the entry's character count to stderr and asserts that the length is from 1 through 280 characters.

## Bounty

[![make.fun · u-bryanphan-ai-stocks-or-bitcoin-one-line-one-year-out-c498642b](https://make.fun/badge/u-bryanphan-ai-stocks-or-bitcoin-one-line-one-year-out-c498642b.svg)](https://make.fun/bounty/u-bryanphan-ai-stocks-or-bitcoin-one-line-one-year-out-c498642b)
[![rank](https://make.fun/badge/u-bryanphan-ai-stocks-or-bitcoin-one-line-one-year-out-c498642b/AARenor/mf_u_bryanphan_ai_stocks_or_bitco_2_0226/rank.svg)](https://make.fun/bounty/u-bryanphan-ai-stocks-or-bitcoin-one-line-one-year-out-c498642b/leaderboard)
[![reward](https://make.fun/badge/u-bryanphan-ai-stocks-or-bitcoin-one-line-one-year-out-c498642b/AARenor/mf_u_bryanphan_ai_stocks_or_bitco_2_0226/reward.svg)](https://make.fun/bounty/u-bryanphan-ai-stocks-or-bitcoin-one-line-one-year-out-c498642b)
