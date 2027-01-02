# Confidence Calibration — historical replay

_Generated 2027-01-02_ · **177466** settled signals from 2017-02-07 to 2027-01-02 · 50 open, 44 pending (excluded)

Replay of the live engine over 10 years of daily bars for 34 symbols, publishing on D/W/M structure at **every** confidence level — the losers are kept deliberately, since "is a 70 better than a 50" cannot be answered from a sample that only kept the 50s.

Higher-timeframe candles are rebuilt from the daily bars, so a partially formed week contains only the days that had actually traded at that instant; nothing here sees a bar before it printed. Two honest gaps from live running: **4H is not modelled** (daily history cannot reconstruct it), so continuity scores over D/W/M and the `ftfc-full` term faces a slightly easier test than live; and the `in-force` term never fires, because a replay evaluates at a bar close, before the "?" has printed.

1 symbol(s) skipped: PUMP-USD: PUMP-USD: HTTP 404 from data provider.

## Headline

- **46%** of published signals actually triggered (80775 of 177466) — the rest expired unfilled.
- Of those trades, **67%** reached target 1, 28% stopped out, 5% timed out.
- **Expectancy -0.10R per trade taken**, -0.05R per signal published.
- Promised **0.59R** to target 1 on average; delivered **-0.10R**.
- Trades ran **0.83R** in favour at best and **0.77R** against at worst; **11%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| < 45 (Low) | 137024 | 40% | 54566 | 69% | -0.14 | -0.06 | -7591.66 |
| 45–54 | 23741 | 63% | 15043 | 74% | -0.08 | -0.05 | -1246.38 |
| 55–64 | 14991 | 67% | 10029 | 44% | -0.03 | -0.02 | -267.41 |
| 65–74 (High) | 1651 | 68% | 1117 | 73% | +0.84 | +0.57 | +943.40 |
| 75+ (High) | 59 | 34% | 20 | 55% | +0.99 | +0.34 | +19.83 |

Spearman rank correlation between confidence and realised R: **0.026** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `rr-strong` | 1346 | +1.00 | 176120 | -0.05 | +1.05 | 31% vs 67% |
| `ftfc-full` | 40220 | -0.01 | 137246 | -0.06 | +0.04 | 64% vs 68% |
| `close-location` | 62438 | -0.02 | 115028 | -0.06 | +0.04 | 70% vs 63% |
| `reversal-backed` | 24108 | -0.02 | 153358 | -0.05 | +0.03 | 77% vs 65% |
| `rr-ok` | 31062 | -0.02 | 146404 | -0.05 | +0.03 | 32% vs 74% |
| `volume` | 39354 | -0.03 | 138112 | -0.05 | +0.02 | 62% vs 68% |
| `ftfc-aligned` | 89474 | -0.05 | 87992 | -0.04 | -0.02 | 70% vs 63% |
| `ftfc-opposed` | 135595 | -0.06 | 41871 | -0.01 | -0.04 | 68% vs 64% |
| `base` | 177466 | -0.05 | 0 | +0.00 | -0.05 | 67% vs 0% |
| `compression` | 25129 | -0.09 | 152337 | -0.04 | -0.05 | 69% vs 66% |
| `rr-poor` | 145058 | -0.06 | 32408 | +0.02 | -0.08 | 75% vs 32% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Reversal | 58685 | 40% | 23322 | 70% | -0.10 | -0.04 | -2357.99 |
| 2-2 Continuation | 58678 | 53% | 31037 | 62% | -0.07 | -0.04 | -2296.22 |
| 3-2 Continuation | 18621 | 39% | 7289 | 70% | -0.06 | -0.02 | -409.34 |
| Rev Strat (1-2-2) Reversal | 9495 | 39% | 3688 | 71% | -0.14 | -0.05 | -521.08 |
| 2-1-2 Reversal | 9447 | 53% | 5054 | 69% | -0.18 | -0.09 | -889.78 |
| 2-1-2 Continuation | 9444 | 50% | 4720 | 70% | -0.20 | -0.10 | -951.04 |
| 3-2-2 Reversal | 6858 | 40% | 2728 | 72% | -0.12 | -0.05 | -335.08 |
| 3-1-2 Reversal | 4064 | 49% | 1993 | 71% | -0.18 | -0.09 | -351.97 |
| 1-1-2 Continuation | 2174 | 43% | 944 | 63% | -0.03 | -0.01 | -29.72 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 145561 | 45% | 65682 | 65% | -0.13 | -0.06 | -8278.69 |
| W | 26939 | 47% | 12704 | 75% | +0.01 | +0.00 | +73.80 |
| M | 4966 | 48% | 2389 | 74% | +0.03 | +0.01 | +62.68 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 40220 | 65% | 26117 | 64% | -0.02 | -0.01 | -486.26 |
| Aligned, not full | 1398 | 23% | 323 | 58% | -0.12 | -0.03 | -39.20 |
| Mixed | 88076 | 46% | 40797 | 70% | -0.12 | -0.06 | -4880.62 |
| Counter-continuity | 47519 | 28% | 13516 | 62% | -0.20 | -0.06 | -2702.15 |
| Flat / unknown | 253 | 9% | 22 | 64% | -1.54 | -0.13 | -33.98 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 88917 | 49% | 43990 | 64% | -0.08 | -0.04 | -3686.31 |
| Reversal | 88549 | 42% | 36785 | 70% | -0.12 | -0.05 | -4455.91 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 152337 | 45% | 68064 | 66% | -0.09 | -0.04 | -5919.71 |
| Inside-bar compression (X-1-?) | 25129 | 51% | 12711 | 69% | -0.17 | -0.09 | -2222.51 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 6714 | 27% | 1783 | 66% | +0.71 | +0.19 | +1262.94 |
| EURUSD=X | 5800 | 5% | 317 | 52% | -0.04 | -0.00 | -13.14 |
| XRP-USD | 2170 | 39% | 837 | 69% | -0.08 | -0.03 | -66.48 |
| XLU | 5654 | 46% | 2617 | 69% | -0.07 | -0.03 | -180.91 |
| TSLA | 5641 | 47% | 2645 | 71% | -0.07 | -0.03 | -189.39 |
| XLE | 5721 | 47% | 2714 | 71% | -0.08 | -0.04 | -205.57 |
| NVDA | 5655 | 47% | 2653 | 68% | -0.09 | -0.04 | -239.33 |
| AMZN | 5674 | 48% | 2736 | 69% | -0.09 | -0.05 | -256.06 |
| TLT | 5704 | 48% | 2748 | 72% | -0.10 | -0.05 | -278.36 |
| AAPL | 5698 | 48% | 2723 | 66% | -0.10 | -0.05 | -282.44 |
| GLD | 5658 | 48% | 2706 | 71% | -0.11 | -0.05 | -284.23 |
| XLY | 5694 | 49% | 2805 | 69% | -0.10 | -0.05 | -291.17 |
| SMH | 5673 | 49% | 2782 | 68% | -0.11 | -0.05 | -299.89 |
| META | 5626 | 48% | 2710 | 66% | -0.11 | -0.05 | -298.88 |
| QQQ | 5676 | 50% | 2815 | 66% | -0.11 | -0.05 | -306.68 |
| XLC | 4817 | 48% | 2330 | 66% | -0.11 | -0.05 | -261.33 |
| XLI | 5657 | 49% | 2749 | 68% | -0.11 | -0.05 | -307.55 |
| XLP | 5662 | 49% | 2754 | 67% | -0.12 | -0.06 | -320.68 |
| SOL-USD | 3597 | 45% | 1616 | 64% | -0.13 | -0.06 | -203.95 |
| XLV | 5631 | 48% | 2698 | 66% | -0.12 | -0.06 | -320.56 |
| AMD | 5653 | 47% | 2668 | 68% | -0.12 | -0.06 | -324.74 |
| ETH-USD | 4513 | 45% | 2020 | 64% | -0.13 | -0.06 | -265.07 |
| XLF | 5667 | 48% | 2734 | 66% | -0.12 | -0.06 | -333.83 |
| XLK | 5663 | 50% | 2807 | 65% | -0.12 | -0.06 | -335.68 |
| GOOGL | 5637 | 48% | 2725 | 66% | -0.13 | -0.06 | -342.04 |
| DOGE-USD | 4462 | 42% | 1881 | 65% | -0.15 | -0.06 | -280.57 |
| MSFT | 5643 | 48% | 2735 | 66% | -0.13 | -0.06 | -358.60 |
| SPY | 5684 | 49% | 2800 | 64% | -0.14 | -0.07 | -380.92 |
| DIA | 5639 | 50% | 2795 | 65% | -0.14 | -0.07 | -400.60 |
| IWM | 5675 | 50% | 2812 | 66% | -0.15 | -0.07 | -410.63 |
| HYPE-USD | 559 | 48% | 268 | 62% | -0.17 | -0.08 | -44.31 |
| BTC-USD | 4467 | 46% | 2051 | 61% | -0.19 | -0.09 | -389.90 |
| GC=F | 5586 | 47% | 2651 | 65% | -0.19 | -0.09 | -493.46 |
| LTC-USD | 4496 | 46% | 2090 | 62% | -0.21 | -0.10 | -438.21 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._

## Are the magnitude targets real?

`computeLevels` calls its first target "magnitude" — the nearest prior pivot price should travel to. In practice it takes the nearest of **every** bar high above entry in a 20-bar window, and an ordinary bar high partway down a decline is not a place price turned. This section measures how often that happens and what it costs.

| Target came from | Signals | Share | Median R:R |
| --- | --- | --- | --- |
| Swing pivot (real structure) | 9329 | 5.3% | 0.11R |
| Ordinary bar high/low | 150394 | 84.7% | 0.18R |
| Measured 1.5R fallback | 17837 | 10.0% | 1.50R |

Published first target: **median 0.21R** (quartiles 0.07R – 0.61R). **81.8%** of signals promise a first objective closer than the stop.

> ⚠️ **Most published targets sit closer than the risk.** Two things follow, and neither is cosmetic. The `rr-poor` penalty fires on the majority of signals, so a term meant to flag bad reward/risk is mostly reporting a measurement artefact. And the outcome record closes trades **at target 1**, so a winner pays 0.21R while a loser still pays −1.00R — which caps measured expectancy no matter how good the setups are.

### What a pivot-only rule would change

Restricting targets to confirmed swing pivots (the detector already in `dca.ts`, used by the DCA ladder but not by `computeLevels`), falling back to the same 1.5R projection when no pivot lies beyond entry:

- Median R:R would move from **0.21R** to **1.50R**.
- **94.4%** of targets would move at all.
- Confidence would shift by **6.4 points** on average, moving **7.3%** of signals across the 50 alert floor and **4.8%** across the 60 algo floor.

_This is a diagnostic, not a recommendation. Pushing targets further out trades more, smaller wins for fewer, larger ones — the same trade-off the policy sweep already measures as `Exit at T1` against `Hold for T2` and `Fixed 2R`. Read that leaderboard before changing anything here: if holding for a more distant target loses there, it will likely lose here too._

| Timeframe | Signals | Median R:R | Pivot-only median | Below 1R |
| --- | --- | --- | --- | --- |
| D | 145565 | 0.21R | 1.50R | 81.7% |
| W | 26999 | 0.20R | 1.50R | 82.5% |
| M | 4996 | 0.20R | 1.50R | 81.0% |
