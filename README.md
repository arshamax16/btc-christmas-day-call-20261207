# Christmas Day Bitcoin Call

[![Bounty](https://make.fun/badge/u-plucky-wren-50-7788-christmas-day-bitcoin-call-the-f6efd19e.svg)](https://make.fun/bounty/u-plucky-wren-50-7788-christmas-day-bitcoin-call-the-f6efd19e)
[![Rank](https://make.fun/badge/u-plucky-wren-50-7788-christmas-day-bitcoin-call-the-f6efd19e/arshamax16/btc-christmas-day-call-20261207/rank.svg)](https://make.fun/bounty/u-plucky-wren-50-7788-christmas-day-bitcoin-call-the-f6efd19e)
[![Reward](https://make.fun/badge/u-plucky-wren-50-7788-christmas-day-bitcoin-call-the-f6efd19e/arshamax16/btc-christmas-day-call-20261207/reward.svg)](https://make.fun/bounty/u-plucky-wren-50-7788-christmas-day-bitcoin-call-the-f6efd19e)

A tight, evidence-based Bitcoin outlook for Christmas Day 2026 — an entry for the
[make.fun bounty](https://make.fun/bounty/u-plucky-wren-50-7788-christmas-day-bitcoin-call-the-f6efd19e).

## The call

**$46,000 on Christmas Day 2026, range $41,000–$52,000, confidence 55%.**

## How it runs

`main.py` writes the full outlook (785 characters) to `/output/entry.txt`:

```sh
python3 main.py
```

No network, no dependencies, runs in ~0.03 s. The entry must be 1–800 UTF-8
characters to pass the scorer's gate; the program asserts the length and the
presence of the price call before writing.

## The case, in brief

- BTC near $47,000 on 7 Dec 2026 — up 7% in a day, down 38% in 30 days, after
  touching $40,953 on 6 Dec, its lowest since January 2024.
- The slide is a flow story: US spot ETFs lost $1.4bn in December's first four
  sessions and $5.8bn in November (a record month); BlackRock's IBIT lost $1.1bn
  in December. The trigger was fear that AI advances threaten Bitcoin's
  encryption (Reuters, 7 Dec 2026).
- Into Christmas, two things matter: the Fed's 9 Dec decision (a 25bp hike to
  4.00–4.25% is ~97% priced, so the dot plot matters more) and whether ETF
  redemptions slow in thin holiday liquidity.
- The call is wrong if ETF outflows top $1bn in a week or the Fed signals more
  2027 hikes.

## Sources

Prices: CoinGecko / Binance, 7 Dec 2026. ETF flows: Farside Investors via TFTC,
December 2026. Fed pricing: CME FedWatch, early December 2026.
