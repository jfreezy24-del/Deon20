# Edge Report — live signal record

_Generated 2027-01-01_ · **2825** settled signals from 2026-08-17 to 2027-01-01 · 31 open, 39 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1952 of 2825) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 23% stopped out, 5% timed out.
- **Expectancy +1.53R per trade taken**, +1.06R per signal published.
- Promised **0.69R** to target 1 on average; delivered **+1.53R**.
- Trades ran **2.23R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1334 | 65% | 873 | 79% | +1.43 | +0.94 | +1252.04 |
| 55–64 | 1161 | 71% | 824 | 69% | +2.08 | +1.47 | +1711.70 |
| 65–74 (High) | 297 | 77% | 229 | 62% | +0.06 | +0.04 | +13.36 |
| 75+ (High) | 33 | 79% | 26 | 62% | +0.19 | +0.15 | +5.05 |

Spearman rank correlation between confidence and realised R: **0.001** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 860 | +2.22 | 1965 | +0.55 | +1.67 | 74% vs 72% |
| `ftfc-aligned` | 613 | +2.13 | 2212 | +0.76 | +1.37 | 71% vs 73% |
| `ftfc-opposed` | 613 | +2.13 | 2212 | +0.76 | +1.37 | 71% vs 73% |
| `base` | 2825 | +1.06 | 0 | +0.00 | +1.06 | 73% vs 0% |
| `rr-poor` | 1958 | +1.23 | 867 | +0.67 | +0.55 | 84% vs 39% |
| `reversal-backed` | 1573 | +1.15 | 1252 | +0.94 | +0.21 | 77% vs 67% |
| `close-location` | 1533 | +1.12 | 1292 | +0.98 | +0.15 | 75% vs 69% |
| `rr-ok` | 799 | +0.73 | 2026 | +1.19 | -0.46 | 39% vs 82% |
| `rr-strong` | 68 | +0.05 | 2757 | +1.08 | -1.03 | 34% vs 74% |
| `volume` | 611 | +0.03 | 2214 | +1.34 | -1.31 | 67% vs 74% |
| `ftfc-full` | 2210 | +0.76 | 615 | +2.12 | -1.36 | 73% vs 71% |
| `in-force` | 1340 | -0.04 | 1485 | +2.05 | -2.09 | 74% vs 69% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Reversal | 746 | 73% | 548 | 78% | -0.07 | -0.05 | -40.27 |
| 2-2 Continuation | 743 | 68% | 504 | 63% | +1.14 | +0.78 | +576.64 |
| 2-1-2 Reversal | 341 | 69% | 236 | 72% | -0.01 | -0.01 | -3.16 |
| 2-1-2 Continuation | 310 | 72% | 223 | 76% | +2.69 | +1.94 | +600.12 |
| Rev Strat (1-2-2) Reversal | 207 | 57% | 118 | 83% | +0.04 | +0.02 | +5.12 |
| 3-2-2 Reversal | 143 | 58% | 83 | 81% | +6.52 | +3.79 | +541.33 |
| 3-1-2 Reversal | 138 | 65% | 90 | 81% | +14.52 | +9.47 | +1306.87 |
| 3-2 Continuation | 126 | 85% | 107 | 64% | -0.07 | -0.06 | -7.72 |
| 1-1-2 Continuation | 71 | 61% | 43 | 70% | +0.07 | +0.05 | +3.22 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1735 | 66% | 1138 | 72% | -0.03 | -0.02 | -30.02 |
| W | 814 | 72% | 588 | 75% | +0.93 | +0.67 | +544.77 |
| M | 276 | 82% | 226 | 67% | +10.92 | +8.94 | +2467.40 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 2210 | 66% | 1466 | 73% | +1.14 | +0.76 | +1677.91 |
| Mixed | 613 | 79% | 486 | 71% | +2.68 | +2.13 | +1304.24 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1250 | 70% | 877 | 67% | +1.34 | +0.94 | +1172.26 |
| Reversal | 1575 | 68% | 1075 | 77% | +1.68 | +1.15 | +1809.89 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1965 | 69% | 1360 | 72% | +0.79 | +0.55 | +1075.09 |
| Inside-bar compression (X-1-?) | 860 | 69% | 592 | 74% | +3.22 | +2.22 | +1907.06 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 125 | 17% | 21 | 100% | +144.61 | +24.30 | +3036.89 |
| TLT | 77 | 66% | 51 | 82% | +0.34 | +0.23 | +17.47 |
| AMD | 86 | 79% | 68 | 79% | +0.24 | +0.19 | +16.22 |
| BTC-USD | 70 | 80% | 56 | 75% | +0.14 | +0.11 | +7.58 |
| LTC-USD | 63 | 78% | 49 | 78% | +0.11 | +0.08 | +5.34 |
| DOGE-USD | 72 | 76% | 55 | 65% | +0.08 | +0.06 | +4.28 |
| EURUSD=X | 93 | 11% | 10 | 40% | +0.55 | +0.06 | +5.49 |
| XRP-USD | 81 | 65% | 53 | 72% | +0.09 | +0.06 | +4.71 |
| SOL-USD | 68 | 74% | 50 | 72% | +0.05 | +0.04 | +2.68 |
| XLI | 91 | 76% | 69 | 86% | +0.05 | +0.03 | +3.18 |
| ETH-USD | 70 | 79% | 55 | 71% | +0.03 | +0.02 | +1.70 |
| XLU | 91 | 75% | 68 | 71% | +0.02 | +0.02 | +1.63 |
| HYPE-USD | 63 | 81% | 51 | 71% | +0.02 | +0.02 | +0.96 |
| META | 82 | 63% | 52 | 69% | +0.02 | +0.01 | +0.87 |
| DIA | 92 | 85% | 78 | 81% | +0.01 | +0.01 | +0.69 |
| XLP | 82 | 72% | 59 | 71% | -0.00 | -0.00 | -0.08 |
| SMH | 87 | 70% | 61 | 77% | -0.02 | -0.01 | -0.95 |
| AMZN | 80 | 78% | 62 | 79% | -0.03 | -0.02 | -1.81 |
| XLK | 87 | 74% | 64 | 72% | -0.03 | -0.02 | -2.02 |
| QQQ | 86 | 78% | 67 | 67% | -0.03 | -0.03 | -2.29 |
| NVDA | 90 | 64% | 58 | 71% | -0.05 | -0.03 | -2.80 |
| XLE | 93 | 72% | 67 | 69% | -0.05 | -0.04 | -3.67 |
| IWM | 85 | 68% | 58 | 72% | -0.08 | -0.06 | -4.70 |
| XLV | 89 | 73% | 65 | 68% | -0.08 | -0.06 | -4.94 |
| XLC | 80 | 76% | 61 | 77% | -0.08 | -0.06 | -4.84 |
| SPY | 73 | 75% | 55 | 69% | -0.08 | -0.06 | -4.61 |
| XLF | 95 | 78% | 74 | 69% | -0.08 | -0.06 | -6.02 |
| MSFT | 80 | 78% | 62 | 73% | -0.09 | -0.07 | -5.79 |
| XLY | 77 | 74% | 57 | 75% | -0.12 | -0.09 | -6.93 |
| AAPL | 86 | 71% | 61 | 67% | -0.17 | -0.12 | -10.46 |
| GLD | 91 | 69% | 63 | 65% | -0.25 | -0.17 | -15.84 |
| TSLA | 76 | 71% | 54 | 69% | -0.26 | -0.18 | -13.94 |
| GC=F | 85 | 64% | 54 | 72% | -0.31 | -0.20 | -16.93 |
| GOOGL | 79 | 81% | 64 | 63% | -0.30 | -0.24 | -18.93 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
