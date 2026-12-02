# Edge Report — live signal record

_Generated 2026-12-02_ · **2221** settled signals from 2026-08-17 to 2026-12-01 · 38 open, 49 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **68%** of published signals actually triggered (1517 of 2221) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 22% stopped out, 4% timed out.
- **Expectancy +1.99R per trade taken**, +1.36R per signal published.
- Promised **0.70R** to target 1 on average; delivered **+1.99R**.
- Trades ran **2.70R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1039 | 64% | 664 | 81% | +1.92 | +1.23 | +1274.66 |
| 55–64 | 928 | 71% | 657 | 69% | +2.63 | +1.86 | +1729.06 |
| 65–74 (High) | 229 | 76% | 175 | 63% | +0.07 | +0.05 | +12.32 |
| 75+ (High) | 25 | 84% | 21 | 67% | +0.31 | +0.26 | +6.47 |

Spearman rank correlation between confidence and realised R: **0.010** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 668 | +2.86 | 1553 | +0.71 | +2.15 | 76% vs 72% |
| `ftfc-aligned` | 473 | +2.77 | 1748 | +0.98 | +1.79 | 72% vs 74% |
| `ftfc-opposed` | 473 | +2.77 | 1748 | +0.98 | +1.79 | 72% vs 74% |
| `base` | 2221 | +1.36 | 0 | +0.00 | +1.36 | 73% vs 0% |
| `rr-poor` | 1528 | +1.58 | 693 | +0.87 | +0.71 | 84% vs 41% |
| `reversal-backed` | 1228 | +1.49 | 993 | +1.20 | +0.28 | 78% vs 68% |
| `close-location` | 1172 | +1.48 | 1049 | +1.23 | +0.26 | 76% vs 70% |
| `rr-ok` | 642 | +0.92 | 1579 | +1.54 | -0.63 | 41% vs 83% |
| `rr-strong` | 51 | +0.30 | 2170 | +1.39 | -1.09 | 44% vs 74% |
| `volume` | 517 | +0.03 | 1704 | +1.76 | -1.73 | 67% vs 75% |
| `ftfc-full` | 1746 | +0.98 | 475 | +2.76 | -1.78 | 74% vs 72% |
| `in-force` | 1037 | -0.02 | 1184 | +2.57 | -2.58 | 75% vs 70% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Continuation | 591 | 65% | 387 | 62% | +1.51 | +0.99 | +585.59 |
| 2-2 Reversal | 586 | 72% | 423 | 78% | -0.05 | -0.04 | -23.06 |
| 2-1-2 Reversal | 263 | 68% | 179 | 72% | -0.02 | -0.01 | -3.26 |
| 2-1-2 Continuation | 244 | 73% | 177 | 78% | +3.42 | +2.48 | +604.53 |
| Rev Strat (1-2-2) Reversal | 166 | 57% | 95 | 83% | +0.02 | +0.01 | +2.17 |
| 3-1-2 Reversal | 109 | 64% | 70 | 84% | +18.70 | +12.01 | +1309.08 |
| 3-2-2 Reversal | 106 | 62% | 66 | 82% | +8.21 | +5.11 | +541.71 |
| 3-2 Continuation | 104 | 84% | 87 | 72% | +0.04 | +0.03 | +3.15 |
| 1-1-2 Continuation | 52 | 63% | 33 | 67% | +0.08 | +0.05 | +2.60 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1396 | 65% | 904 | 73% | -0.01 | -0.01 | -12.64 |
| W | 611 | 71% | 436 | 76% | +1.29 | +0.92 | +561.68 |
| M | 214 | 83% | 177 | 69% | +13.97 | +11.56 | +2473.47 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 1746 | 66% | 1146 | 74% | +1.49 | +0.98 | +1712.55 |
| Mixed | 473 | 78% | 371 | 72% | +3.53 | +2.77 | +1309.96 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 991 | 69% | 684 | 68% | +1.75 | +1.21 | +1195.86 |
| Reversal | 1230 | 68% | 833 | 78% | +2.19 | +1.49 | +1826.65 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1553 | 68% | 1058 | 72% | +1.05 | +0.71 | +1109.57 |
| Inside-bar compression (X-1-?) | 668 | 69% | 459 | 76% | +4.17 | +2.86 | +1912.94 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 94 | 18% | 17 | 100% | +178.61 | +32.30 | +3036.40 |
| AMD | 68 | 78% | 53 | 85% | +0.38 | +0.29 | +20.05 |
| TLT | 64 | 67% | 43 | 79% | +0.33 | +0.22 | +14.02 |
| LTC-USD | 47 | 81% | 38 | 84% | +0.19 | +0.15 | +7.11 |
| BTC-USD | 53 | 83% | 44 | 77% | +0.17 | +0.14 | +7.64 |
| SOL-USD | 59 | 75% | 44 | 75% | +0.11 | +0.08 | +4.97 |
| XRP-USD | 68 | 63% | 43 | 72% | +0.12 | +0.07 | +4.99 |
| HYPE-USD | 46 | 80% | 37 | 68% | +0.07 | +0.05 | +2.53 |
| ETH-USD | 56 | 77% | 43 | 72% | +0.07 | +0.05 | +3.02 |
| XLK | 66 | 67% | 44 | 77% | +0.07 | +0.05 | +3.11 |
| META | 69 | 62% | 43 | 74% | +0.05 | +0.03 | +2.20 |
| XLU | 72 | 71% | 51 | 67% | +0.03 | +0.02 | +1.74 |
| EURUSD=X | 68 | 7% | 5 | 60% | +0.28 | +0.02 | +1.40 |
| SMH | 64 | 67% | 43 | 77% | +0.03 | +0.02 | +1.18 |
| DIA | 73 | 84% | 61 | 80% | +0.01 | +0.01 | +0.79 |
| DOGE-USD | 59 | 73% | 43 | 63% | +0.01 | +0.01 | +0.53 |
| NVDA | 71 | 62% | 44 | 73% | +0.00 | +0.00 | +0.22 |
| XLI | 70 | 71% | 50 | 84% | -0.00 | -0.00 | -0.09 |
| GC=F | 71 | 62% | 44 | 80% | -0.01 | -0.01 | -0.42 |
| QQQ | 64 | 75% | 48 | 65% | -0.01 | -0.01 | -0.60 |
| AMZN | 63 | 79% | 50 | 82% | -0.02 | -0.02 | -1.05 |
| MSFT | 60 | 77% | 46 | 78% | -0.05 | -0.04 | -2.18 |
| SPY | 54 | 72% | 39 | 69% | -0.08 | -0.05 | -2.94 |
| XLP | 67 | 67% | 45 | 67% | -0.08 | -0.05 | -3.67 |
| IWM | 72 | 65% | 47 | 70% | -0.09 | -0.06 | -4.17 |
| XLC | 64 | 80% | 51 | 78% | -0.08 | -0.07 | -4.19 |
| XLV | 70 | 71% | 50 | 66% | -0.11 | -0.08 | -5.56 |
| XLF | 75 | 79% | 59 | 66% | -0.12 | -0.09 | -6.98 |
| AAPL | 62 | 73% | 45 | 71% | -0.15 | -0.11 | -6.60 |
| XLY | 63 | 78% | 49 | 76% | -0.14 | -0.11 | -6.74 |
| XLE | 72 | 75% | 54 | 63% | -0.14 | -0.11 | -7.78 |
| TSLA | 59 | 73% | 43 | 74% | -0.16 | -0.11 | -6.68 |
| GLD | 75 | 67% | 50 | 72% | -0.17 | -0.11 | -8.54 |
| GOOGL | 63 | 81% | 51 | 55% | -0.42 | -0.34 | -21.21 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
