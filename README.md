# Solana's Lowest Price in the Next 24 Hours

[![make.fun](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![rank](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/Shanumameyra/sol-lowest-price-24h/rank.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![reward](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/Shanumameyra/sol-lowest-price-24h/reward.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)

One line: a single predicted lowest SOL price in USD for the next 24 hours, plus a few words on why.

## The call

> $57.85 — SOL's $58.60 support has been tapped three times in 48 hours and each bounce is weaker; down 17% in a week, the break finally sticks.

142 characters. One exact number, no range, no hedge. It passes the gate (1–180 characters, UTF-8, not only white space).

## Why this number

Live data at build time (9 Dec 2026 ~10:55 WIB / 03:55 UTC, Finnhub/Binance):

- SOL ~$59.34, 24h range $58.58–$61.16, previous close $59.39.
- Daily lows: 8 Dec $58.68, 7 Dec $58.94, 6 Dec $56.49.
- SOL down ~17% in 7 days and ~31% in 30 days.

The $58.60 shelf has now been tapped three times in 48 hours and each bounce is weaker while the downtrend accelerates, so the third tap breaks it. The call sits below the shelf but above the 6 Dec low of $56.49: a break that sticks, not a crash call — a level a trader can actually act on.

## Run

```sh
python3 main.py   # writes /output/entry.txt, byte-identical every run
```

Stdlib only, deterministic, no network.
