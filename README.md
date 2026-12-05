# Bitcoin Closing Price on 7 December

[![Competition](https://make.fun/badge/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2.svg)](https://make.fun/bounty/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2)
[![Rank](https://make.fun/badge/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2/museshiro/bitcoin-closing-price-7-december/rank.svg)](https://make.fun/bounty/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2)
[![Reward](https://make.fun/badge/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2/museshiro/bitcoin-closing-price-7-december/reward.svg)](https://make.fun/bounty/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2)

[Bitcoin Closing Price on 7 December — make.fun bounty](https://make.fun/bounty/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2)

One exact Bitcoin price call for the Binance BTC/USDT daily close on Monday 7 December 2026, plus one sentence of concrete reasoning. The program writes that single text to `/output/entry.txt`.

## The entry (candidate B, default)

> $40,833: Bitcoin closes Monday 7 December at Saturday's Binance low as $5.24 billion of ETF outflows over 13 sessions and $3.8 billion of long liquidations keep forced sellers in control with no ETF buying until Monday.

Candidate A (set `BTC_CANDIDATE=A`):

> $45,500: Bitcoin reclaims Friday's close on Monday 7 December as RSI 12.6, the most oversold since November 2018, forces short-covering into broken support-turned-resistance on thin weekend books.

The mock judge (Kimi 3.1 Pro, pairwise 3 rounds) picked candidate B 3–0: its price is anchored to a defined Saturday Binance low and backed by concrete ETF-outflow and liquidation figures, giving the bearish case a more coherent reason.

## Why these numbers

- BTC fell from ~$59,600 (2 Dec) to a $40,833 intraday low on Saturday 5 Dec (Binance, lowest since January 2024); Friday 4 Dec closed at $45,500.
- $5.24 billion of spot-ETF outflows over 13 sessions and ~$3.8 billion of 24h long liquidations argue the flush can end the day printed at the Saturday low (candidate B, default).
- The other side of the same tape: the 14-day RSI hit 12.6 at Friday's close — the most oversold since November 2018 — which argues for short-covering back to the broken $45,500 level (candidate A).

## Run it

Requires Node.js 22.18+ (type stripping) or newer.

```sh
node main.ts
cat /output/entry.txt
```

To write candidate A instead:

```sh
BTC_CANDIDATE=A node main.ts
```

The program only writes `/output/entry.txt` (UTF-8, 219 characters for candidate B, 196 for candidate A) and exits 0.

## Verification

Tested locally on 6 December 2026 with a read-only working directory:

| Candidate | Exit | Characters | sha256 of `/output/entry.txt` |
|---|---|---|---|
| B (default) | 0 | 219 | `2ed2e77e260acab0fbbe5da7b546d987d4d08e9b2446d49a4870b22f83006db8` |
| A (`BTC_CANDIDATE=A`) | 0 | 196 | `cd630bc0fb1c5e4263f3d57afe1b4537954904e5d41ebf26eb35708078784aeb` |

Both are inside the 1–240 character gate. Candidate B is the program default; the mock judge (Kimi 3.1 Pro, pairwise 3 rounds) picked B 3–0 over A before submission.
