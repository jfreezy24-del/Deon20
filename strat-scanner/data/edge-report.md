# Edge Report — live signal record

_Generated 2026-12-29_ · **2754** settled signals from 2026-08-17 to 2026-12-29 · 43 open, 36 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1897 of 2754) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 23% stopped out, 4% timed out.
- **Expectancy +1.58R per trade taken**, +1.09R per signal published.
- Promised **0.69R** to target 1 on average; delivered **+1.58R**.
- Trades ran **2.27R** in favour at best and **0.64R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1293 | 65% | 842 | 79% | +1.50 | +0.97 | +1260.64 |
| 55–64 | 1139 | 71% | 805 | 69% | +2.13 | +1.51 | +1715.43 |
| 65–74 (High) | 289 | 78% | 224 | 62% | +0.05 | +0.04 | +10.21 |
| 75+ (High) | 33 | 79% | 26 | 62% | +0.19 | +0.15 | +5.05 |

Spearman rank correlation between confidence and realised R: **0.003** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 831 | +2.29 | 1923 | +0.57 | +1.72 | 74% vs 72% |
| `ftfc-aligned` | 588 | +2.21 | 2166 | +0.78 | +1.42 | 70% vs 74% |
| `ftfc-opposed` | 588 | +2.21 | 2166 | +0.78 | +1.42 | 70% vs 74% |
| `base` | 2754 | +1.09 | 0 | +0.00 | +1.09 | 73% vs 0% |
| `rr-poor` | 1907 | +1.26 | 847 | +0.69 | +0.57 | 84% vs 39% |
| `reversal-backed` | 1533 | +1.18 | 1221 | +0.96 | +0.22 | 77% vs 67% |
| `close-location` | 1492 | +1.15 | 1262 | +1.01 | +0.14 | 75% vs 69% |
| `rr-ok` | 780 | +0.74 | 1974 | +1.22 | -0.48 | 39% vs 82% |
| `rr-strong` | 67 | +0.04 | 2687 | +1.11 | -1.07 | 35% vs 74% |
| `volume` | 607 | +0.03 | 2147 | +1.39 | -1.36 | 67% vs 74% |
| `ftfc-full` | 2164 | +0.78 | 590 | +2.20 | -1.41 | 74% vs 70% |
| `in-force` | 1305 | -0.04 | 1449 | +2.10 | -2.13 | 74% vs 69% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Reversal | 731 | 73% | 537 | 77% | -0.05 | -0.04 | -27.68 |
| 2-2 Continuation | 725 | 67% | 489 | 64% | +1.18 | +0.80 | +578.28 |
| 2-1-2 Reversal | 327 | 69% | 224 | 70% | -0.05 | -0.03 | -10.19 |
| 2-1-2 Continuation | 300 | 71% | 214 | 77% | +2.82 | +2.01 | +603.72 |
| Rev Strat (1-2-2) Reversal | 202 | 57% | 115 | 83% | +0.04 | +0.02 | +4.16 |
| 3-2-2 Reversal | 139 | 58% | 81 | 81% | +6.69 | +3.90 | +541.98 |
| 3-1-2 Reversal | 136 | 65% | 89 | 81% | +14.67 | +9.60 | +1306.05 |
| 3-2 Continuation | 126 | 85% | 107 | 64% | -0.07 | -0.06 | -7.72 |
| 1-1-2 Continuation | 68 | 60% | 41 | 68% | +0.07 | +0.04 | +2.73 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1699 | 65% | 1111 | 73% | -0.03 | -0.02 | -30.45 |
| W | 782 | 72% | 561 | 75% | +0.99 | +0.71 | +555.82 |
| M | 273 | 82% | 225 | 67% | +10.96 | +9.03 | +2465.96 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 2164 | 66% | 1434 | 74% | +1.18 | +0.78 | +1694.59 |
| Mixed | 588 | 79% | 463 | 70% | +2.80 | +2.21 | +1296.74 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1219 | 70% | 851 | 67% | +1.38 | +0.97 | +1177.01 |
| Reversal | 1535 | 68% | 1046 | 77% | +1.73 | +1.18 | +1814.32 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1923 | 69% | 1329 | 72% | +0.82 | +0.57 | +1089.02 |
| Inside-bar compression (X-1-?) | 831 | 68% | 568 | 74% | +3.35 | +2.29 | +1902.31 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 121 | 17% | 21 | 100% | +144.61 | +25.10 | +3036.89 |
| TLT | 74 | 66% | 49 | 82% | +0.33 | +0.22 | +16.03 |
| AMD | 82 | 79% | 65 | 82% | +0.26 | +0.20 | +16.72 |
| BTC-USD | 65 | 80% | 52 | 75% | +0.15 | +0.12 | +7.95 |
| LTC-USD | 61 | 77% | 47 | 77% | +0.11 | +0.09 | +5.19 |
| EURUSD=X | 90 | 11% | 10 | 40% | +0.55 | +0.06 | +5.49 |
| XRP-USD | 81 | 65% | 53 | 72% | +0.09 | +0.06 | +4.71 |
| DOGE-USD | 70 | 76% | 53 | 66% | +0.07 | +0.05 | +3.61 |
| SOL-USD | 68 | 74% | 50 | 72% | +0.05 | +0.04 | +2.68 |
| ETH-USD | 70 | 79% | 55 | 71% | +0.03 | +0.02 | +1.70 |
| XLI | 89 | 75% | 67 | 85% | +0.03 | +0.02 | +1.84 |
| XLU | 90 | 74% | 67 | 70% | +0.02 | +0.02 | +1.51 |
| DIA | 88 | 84% | 74 | 81% | +0.02 | +0.01 | +1.28 |
| HYPE-USD | 59 | 81% | 48 | 69% | -0.00 | -0.00 | -0.01 |
| XLP | 82 | 72% | 59 | 71% | -0.00 | -0.00 | -0.08 |
| META | 81 | 63% | 51 | 69% | -0.01 | -0.01 | -0.59 |
| AMZN | 76 | 79% | 60 | 82% | -0.02 | -0.01 | -1.11 |
| SMH | 84 | 70% | 59 | 76% | -0.02 | -0.02 | -1.44 |
| XLK | 84 | 73% | 61 | 72% | -0.05 | -0.04 | -3.00 |
| GC=F | 84 | 63% | 53 | 74% | -0.06 | -0.04 | -3.05 |
| NVDA | 88 | 64% | 56 | 70% | -0.06 | -0.04 | -3.43 |
| QQQ | 84 | 77% | 65 | 66% | -0.05 | -0.04 | -3.57 |
| XLE | 91 | 71% | 65 | 68% | -0.07 | -0.05 | -4.39 |
| MSFT | 78 | 77% | 60 | 75% | -0.06 | -0.05 | -3.79 |
| IWM | 83 | 67% | 56 | 73% | -0.07 | -0.05 | -4.14 |
| XLV | 85 | 73% | 62 | 68% | -0.07 | -0.05 | -4.60 |
| SPY | 72 | 75% | 54 | 69% | -0.09 | -0.07 | -5.00 |
| XLC | 78 | 76% | 59 | 76% | -0.10 | -0.08 | -5.94 |
| XLF | 92 | 77% | 71 | 69% | -0.10 | -0.08 | -7.02 |
| XLY | 75 | 75% | 56 | 77% | -0.11 | -0.08 | -5.93 |
| AAPL | 85 | 71% | 60 | 67% | -0.17 | -0.12 | -10.47 |
| GLD | 90 | 69% | 62 | 66% | -0.24 | -0.16 | -14.84 |
| TSLA | 75 | 71% | 53 | 70% | -0.24 | -0.17 | -12.94 |
| GOOGL | 79 | 81% | 64 | 63% | -0.30 | -0.24 | -18.93 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
