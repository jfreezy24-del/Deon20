# Edge Report — live signal record

_Generated 2026-12-28_ · **2746** settled signals from 2026-08-17 to 2026-12-28 · 43 open, 32 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1891 of 2746) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 23% stopped out, 4% timed out.
- **Expectancy +1.58R per trade taken**, +1.09R per signal published.
- Promised **0.69R** to target 1 on average; delivered **+1.58R**.
- Trades ran **2.28R** in favour at best and **0.64R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1289 | 65% | 838 | 80% | +1.51 | +0.98 | +1261.96 |
| 55–64 | 1137 | 71% | 804 | 69% | +2.13 | +1.51 | +1716.43 |
| 65–74 (High) | 287 | 78% | 223 | 62% | +0.04 | +0.03 | +9.46 |
| 75+ (High) | 33 | 79% | 26 | 62% | +0.19 | +0.15 | +5.05 |

Spearman rank correlation between confidence and realised R: **0.002** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 829 | +2.29 | 1917 | +0.57 | +1.72 | 74% vs 72% |
| `ftfc-aligned` | 587 | +2.21 | 2159 | +0.78 | +1.43 | 70% vs 74% |
| `ftfc-opposed` | 587 | +2.21 | 2159 | +0.78 | +1.43 | 70% vs 74% |
| `base` | 2746 | +1.09 | 0 | +0.00 | +1.09 | 73% vs 0% |
| `rr-poor` | 1906 | +1.26 | 840 | +0.70 | +0.57 | 84% vs 39% |
| `reversal-backed` | 1529 | +1.19 | 1217 | +0.97 | +0.22 | 77% vs 67% |
| `close-location` | 1489 | +1.15 | 1257 | +1.02 | +0.14 | 75% vs 70% |
| `rr-ok` | 774 | +0.75 | 1972 | +1.22 | -0.48 | 40% vs 82% |
| `rr-strong` | 66 | +0.07 | 2680 | +1.12 | -1.04 | 35% vs 74% |
| `volume` | 607 | +0.03 | 2139 | +1.39 | -1.36 | 67% vs 74% |
| `ftfc-full` | 2157 | +0.79 | 589 | +2.20 | -1.42 | 74% vs 70% |
| `in-force` | 1303 | -0.03 | 1443 | +2.11 | -2.14 | 75% vs 69% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Reversal | 728 | 73% | 535 | 78% | -0.05 | -0.03 | -24.86 |
| 2-2 Continuation | 724 | 67% | 488 | 64% | +1.18 | +0.80 | +577.53 |
| 2-1-2 Reversal | 326 | 68% | 223 | 70% | -0.05 | -0.03 | -10.94 |
| 2-1-2 Continuation | 299 | 72% | 214 | 77% | +2.82 | +2.02 | +603.72 |
| Rev Strat (1-2-2) Reversal | 202 | 57% | 115 | 83% | +0.04 | +0.02 | +4.16 |
| 3-2-2 Reversal | 139 | 58% | 81 | 81% | +6.69 | +3.90 | +541.98 |
| 3-1-2 Reversal | 136 | 65% | 89 | 81% | +14.67 | +9.60 | +1306.05 |
| 3-2 Continuation | 124 | 85% | 105 | 65% | -0.07 | -0.06 | -7.47 |
| 1-1-2 Continuation | 68 | 60% | 41 | 68% | +0.07 | +0.04 | +2.73 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1696 | 65% | 1109 | 73% | -0.03 | -0.02 | -28.45 |
| W | 777 | 72% | 557 | 76% | +1.00 | +0.71 | +555.39 |
| M | 273 | 82% | 225 | 67% | +10.96 | +9.03 | +2465.96 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 2157 | 66% | 1429 | 74% | +1.19 | +0.79 | +1694.35 |
| Mixed | 587 | 79% | 462 | 70% | +2.81 | +2.21 | +1298.56 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1215 | 70% | 848 | 67% | +1.39 | +0.97 | +1176.51 |
| Reversal | 1531 | 68% | 1043 | 77% | +1.74 | +1.19 | +1816.40 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1917 | 69% | 1324 | 72% | +0.82 | +0.57 | +1091.34 |
| Inside-bar compression (X-1-?) | 829 | 68% | 567 | 74% | +3.35 | +2.29 | +1901.57 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 121 | 17% | 21 | 100% | +144.61 | +25.10 | +3036.89 |
| TLT | 74 | 66% | 49 | 82% | +0.33 | +0.22 | +16.03 |
| AMD | 82 | 79% | 65 | 82% | +0.26 | +0.20 | +16.72 |
| BTC-USD | 65 | 80% | 52 | 75% | +0.15 | +0.12 | +7.95 |
| LTC-USD | 61 | 77% | 47 | 77% | +0.11 | +0.09 | +5.19 |
| XRP-USD | 81 | 65% | 53 | 72% | +0.09 | +0.06 | +4.71 |
| DOGE-USD | 70 | 76% | 53 | 66% | +0.07 | +0.05 | +3.61 |
| EURUSD=X | 86 | 9% | 8 | 50% | +0.50 | +0.05 | +4.00 |
| SOL-USD | 68 | 74% | 50 | 72% | +0.05 | +0.04 | +2.68 |
| ETH-USD | 70 | 79% | 55 | 71% | +0.03 | +0.02 | +1.70 |
| XLI | 89 | 75% | 67 | 85% | +0.03 | +0.02 | +1.84 |
| XLU | 90 | 74% | 67 | 70% | +0.02 | +0.02 | +1.51 |
| DIA | 88 | 84% | 74 | 81% | +0.02 | +0.01 | +1.28 |
| META | 80 | 63% | 50 | 70% | +0.01 | +0.01 | +0.41 |
| HYPE-USD | 59 | 81% | 48 | 69% | -0.00 | -0.00 | -0.01 |
| XLP | 82 | 72% | 59 | 71% | -0.00 | -0.00 | -0.08 |
| AMZN | 76 | 79% | 60 | 82% | -0.02 | -0.01 | -1.11 |
| SMH | 84 | 70% | 59 | 76% | -0.02 | -0.02 | -1.44 |
| XLK | 84 | 73% | 61 | 72% | -0.05 | -0.04 | -3.00 |
| MSFT | 77 | 77% | 59 | 76% | -0.05 | -0.04 | -2.79 |
| GC=F | 84 | 63% | 53 | 74% | -0.06 | -0.04 | -3.05 |
| NVDA | 88 | 64% | 56 | 70% | -0.06 | -0.04 | -3.43 |
| QQQ | 84 | 77% | 65 | 66% | -0.05 | -0.04 | -3.57 |
| XLE | 91 | 71% | 65 | 68% | -0.07 | -0.05 | -4.39 |
| IWM | 83 | 67% | 56 | 73% | -0.07 | -0.05 | -4.14 |
| XLV | 85 | 73% | 62 | 68% | -0.07 | -0.05 | -4.60 |
| SPY | 72 | 75% | 54 | 69% | -0.09 | -0.07 | -5.00 |
| XLC | 78 | 76% | 59 | 76% | -0.10 | -0.08 | -5.94 |
| XLF | 92 | 77% | 71 | 69% | -0.10 | -0.08 | -7.02 |
| XLY | 75 | 75% | 56 | 77% | -0.11 | -0.08 | -5.93 |
| AAPL | 85 | 71% | 60 | 67% | -0.17 | -0.12 | -10.47 |
| GLD | 88 | 68% | 60 | 68% | -0.23 | -0.16 | -13.77 |
| TSLA | 75 | 71% | 53 | 70% | -0.24 | -0.17 | -12.94 |
| GOOGL | 79 | 81% | 64 | 63% | -0.30 | -0.24 | -18.93 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
