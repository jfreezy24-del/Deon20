# Edge Report — live signal record

_Generated 2026-12-31_ · **2802** settled signals from 2026-08-17 to 2026-12-31 · 36 open, 40 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1936 of 2802) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 23% stopped out, 5% timed out.
- **Expectancy +1.54R per trade taken**, +1.06R per signal published.
- Promised **0.69R** to target 1 on average; delivered **+1.54R**.
- Trades ran **2.24R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1320 | 65% | 863 | 79% | +1.45 | +0.95 | +1248.94 |
| 55–64 | 1155 | 71% | 819 | 69% | +2.09 | +1.48 | +1713.01 |
| 65–74 (High) | 294 | 78% | 228 | 61% | +0.05 | +0.04 | +12.14 |
| 75+ (High) | 33 | 79% | 26 | 62% | +0.19 | +0.15 | +5.05 |

Spearman rank correlation between confidence and realised R: **0.003** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 853 | +2.23 | 1949 | +0.55 | +1.68 | 74% vs 72% |
| `ftfc-aligned` | 607 | +2.14 | 2195 | +0.76 | +1.38 | 70% vs 73% |
| `ftfc-opposed` | 607 | +2.14 | 2195 | +0.76 | +1.38 | 70% vs 73% |
| `base` | 2802 | +1.06 | 0 | +0.00 | +1.06 | 73% vs 0% |
| `rr-poor` | 1945 | +1.23 | 857 | +0.68 | +0.55 | 84% vs 39% |
| `reversal-backed` | 1560 | +1.16 | 1242 | +0.95 | +0.21 | 77% vs 67% |
| `close-location` | 1520 | +1.13 | 1282 | +0.98 | +0.15 | 75% vs 69% |
| `rr-ok` | 789 | +0.74 | 2013 | +1.19 | -0.45 | 39% vs 82% |
| `rr-strong` | 68 | +0.05 | 2734 | +1.09 | -1.04 | 34% vs 74% |
| `volume` | 608 | +0.03 | 2194 | +1.35 | -1.33 | 67% vs 74% |
| `ftfc-full` | 2193 | +0.77 | 609 | +2.14 | -1.37 | 73% vs 70% |
| `in-force` | 1334 | -0.04 | 1468 | +2.07 | -2.11 | 74% vs 69% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Reversal | 741 | 73% | 544 | 77% | -0.08 | -0.06 | -41.02 |
| 2-2 Continuation | 735 | 68% | 497 | 63% | +1.16 | +0.79 | +578.95 |
| 2-1-2 Reversal | 337 | 69% | 233 | 71% | -0.03 | -0.02 | -6.68 |
| 2-1-2 Continuation | 310 | 72% | 223 | 76% | +2.69 | +1.94 | +600.12 |
| Rev Strat (1-2-2) Reversal | 206 | 57% | 118 | 83% | +0.04 | +0.02 | +5.12 |
| 3-2-2 Reversal | 141 | 59% | 83 | 81% | +6.52 | +3.84 | +541.33 |
| 3-1-2 Reversal | 137 | 65% | 89 | 81% | +14.67 | +9.53 | +1306.05 |
| 3-2 Continuation | 126 | 85% | 107 | 64% | -0.07 | -0.06 | -7.72 |
| 1-1-2 Continuation | 69 | 61% | 42 | 69% | +0.07 | +0.04 | +2.98 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1729 | 66% | 1135 | 72% | -0.03 | -0.02 | -29.09 |
| W | 800 | 72% | 576 | 75% | +0.94 | +0.68 | +542.27 |
| M | 273 | 82% | 225 | 67% | +10.96 | +9.03 | +2465.96 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 2193 | 66% | 1454 | 73% | +1.15 | +0.77 | +1678.08 |
| Mixed | 607 | 79% | 482 | 70% | +2.70 | +2.14 | +1301.05 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1240 | 70% | 869 | 67% | +1.35 | +0.95 | +1174.33 |
| Reversal | 1562 | 68% | 1067 | 77% | +1.69 | +1.16 | +1804.81 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1949 | 69% | 1349 | 72% | +0.80 | +0.55 | +1076.66 |
| Inside-bar compression (X-1-?) | 853 | 69% | 587 | 74% | +3.24 | +2.23 | +1902.48 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 123 | 17% | 21 | 100% | +144.61 | +24.69 | +3036.89 |
| TLT | 74 | 66% | 49 | 82% | +0.33 | +0.22 | +16.03 |
| AMD | 85 | 79% | 67 | 79% | +0.24 | +0.19 | +15.98 |
| BTC-USD | 68 | 81% | 55 | 75% | +0.14 | +0.11 | +7.52 |
| LTC-USD | 62 | 77% | 48 | 77% | +0.11 | +0.08 | +5.26 |
| EURUSD=X | 92 | 11% | 10 | 40% | +0.55 | +0.06 | +5.49 |
| XRP-USD | 81 | 65% | 53 | 72% | +0.09 | +0.06 | +4.71 |
| DOGE-USD | 71 | 76% | 54 | 67% | +0.07 | +0.05 | +3.66 |
| SOL-USD | 68 | 74% | 50 | 72% | +0.05 | +0.04 | +2.68 |
| XLI | 91 | 76% | 69 | 86% | +0.05 | +0.03 | +3.18 |
| ETH-USD | 70 | 79% | 55 | 71% | +0.03 | +0.02 | +1.70 |
| XLU | 90 | 74% | 67 | 70% | +0.02 | +0.02 | +1.51 |
| DIA | 90 | 84% | 76 | 82% | +0.02 | +0.02 | +1.44 |
| META | 82 | 63% | 52 | 69% | +0.02 | +0.01 | +0.87 |
| HYPE-USD | 60 | 82% | 49 | 69% | +0.00 | +0.00 | +0.14 |
| XLP | 82 | 72% | 59 | 71% | -0.00 | -0.00 | -0.08 |
| SMH | 87 | 70% | 61 | 77% | -0.02 | -0.01 | -0.95 |
| AMZN | 79 | 78% | 62 | 79% | -0.03 | -0.02 | -1.81 |
| NVDA | 90 | 64% | 58 | 71% | -0.05 | -0.03 | -2.80 |
| XLK | 86 | 73% | 63 | 71% | -0.05 | -0.03 | -2.88 |
| XLE | 93 | 72% | 67 | 69% | -0.05 | -0.04 | -3.67 |
| QQQ | 85 | 78% | 66 | 67% | -0.05 | -0.04 | -3.51 |
| IWM | 85 | 68% | 58 | 72% | -0.08 | -0.06 | -4.70 |
| XLV | 88 | 73% | 64 | 67% | -0.08 | -0.06 | -5.24 |
| XLC | 80 | 76% | 61 | 77% | -0.08 | -0.06 | -4.84 |
| MSFT | 79 | 77% | 61 | 74% | -0.08 | -0.06 | -4.79 |
| SPY | 73 | 75% | 55 | 69% | -0.08 | -0.06 | -4.61 |
| XLF | 95 | 78% | 74 | 69% | -0.08 | -0.06 | -6.02 |
| XLY | 77 | 74% | 57 | 75% | -0.12 | -0.09 | -6.93 |
| AAPL | 86 | 71% | 61 | 67% | -0.17 | -0.12 | -10.46 |
| GLD | 90 | 69% | 62 | 66% | -0.24 | -0.16 | -14.84 |
| TSLA | 76 | 71% | 54 | 69% | -0.26 | -0.18 | -13.94 |
| GC=F | 85 | 64% | 54 | 72% | -0.31 | -0.20 | -16.93 |
| GOOGL | 79 | 81% | 64 | 63% | -0.30 | -0.24 | -18.93 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
