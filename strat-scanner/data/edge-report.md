# Edge Report — live signal record

_Generated 2026-12-02_ · **2235** settled signals from 2026-08-17 to 2026-12-02 · 49 open, 63 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **68%** of published signals actually triggered (1528 of 2235) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 22% stopped out, 4% timed out.
- **Expectancy +1.98R per trade taken**, +1.35R per signal published.
- Promised **0.70R** to target 1 on average; delivered **+1.98R**.
- Trades ran **2.68R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1044 | 64% | 668 | 81% | +1.91 | +1.22 | +1273.85 |
| 55–64 | 937 | 71% | 664 | 69% | +2.60 | +1.84 | +1728.37 |
| 65–74 (High) | 229 | 76% | 175 | 63% | +0.07 | +0.05 | +12.32 |
| 75+ (High) | 25 | 84% | 21 | 67% | +0.31 | +0.26 | +6.47 |

Spearman rank correlation between confidence and realised R: **0.009** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 671 | +2.85 | 1564 | +0.71 | +2.14 | 76% vs 72% |
| `ftfc-aligned` | 474 | +2.76 | 1761 | +0.97 | +1.79 | 72% vs 74% |
| `ftfc-opposed` | 474 | +2.76 | 1761 | +0.97 | +1.79 | 72% vs 74% |
| `base` | 2235 | +1.35 | 0 | +0.00 | +1.35 | 73% vs 0% |
| `rr-poor` | 1540 | +1.57 | 695 | +0.87 | +0.70 | 84% vs 41% |
| `reversal-backed` | 1238 | +1.48 | 997 | +1.20 | +0.28 | 78% vs 68% |
| `close-location` | 1180 | +1.47 | 1055 | +1.22 | +0.25 | 76% vs 70% |
| `rr-ok` | 644 | +0.91 | 1591 | +1.53 | -0.62 | 41% vs 83% |
| `rr-strong` | 51 | +0.30 | 2184 | +1.38 | -1.08 | 44% vs 74% |
| `volume` | 518 | +0.03 | 1717 | +1.75 | -1.72 | 67% vs 75% |
| `ftfc-full` | 1759 | +0.97 | 476 | +2.75 | -1.78 | 74% vs 72% |
| `in-force` | 1047 | -0.02 | 1188 | +2.56 | -2.58 | 75% vs 70% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Continuation | 593 | 66% | 389 | 62% | +1.50 | +0.99 | +584.59 |
| 2-2 Reversal | 592 | 72% | 427 | 78% | -0.05 | -0.04 | -22.70 |
| 2-1-2 Reversal | 264 | 68% | 180 | 72% | -0.02 | -0.01 | -3.26 |
| 2-1-2 Continuation | 245 | 73% | 178 | 78% | +3.40 | +2.47 | +604.53 |
| Rev Strat (1-2-2) Reversal | 167 | 57% | 96 | 83% | +0.02 | +0.01 | +2.21 |
| 3-1-2 Reversal | 110 | 64% | 70 | 84% | +18.70 | +11.90 | +1309.08 |
| 3-2-2 Reversal | 107 | 63% | 67 | 82% | +8.09 | +5.06 | +541.83 |
| 3-2 Continuation | 105 | 84% | 88 | 72% | +0.02 | +0.02 | +2.15 |
| 1-1-2 Continuation | 52 | 63% | 33 | 67% | +0.08 | +0.05 | +2.60 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1406 | 65% | 912 | 73% | -0.02 | -0.01 | -14.12 |
| W | 615 | 71% | 439 | 76% | +1.28 | +0.91 | +561.68 |
| M | 214 | 83% | 177 | 69% | +13.97 | +11.56 | +2473.47 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 1759 | 66% | 1156 | 74% | +1.48 | +0.97 | +1711.03 |
| Mixed | 474 | 78% | 372 | 72% | +3.52 | +2.76 | +1309.99 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 995 | 69% | 688 | 68% | +1.74 | +1.20 | +1193.86 |
| Reversal | 1240 | 68% | 840 | 78% | +2.18 | +1.47 | +1827.16 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1564 | 68% | 1067 | 72% | +1.04 | +0.71 | +1108.08 |
| Inside-bar compression (X-1-?) | 671 | 69% | 461 | 76% | +4.15 | +2.85 | +1912.94 |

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
| XRP-USD | 69 | 64% | 44 | 73% | +0.11 | +0.07 | +5.03 |
| HYPE-USD | 47 | 81% | 38 | 68% | +0.07 | +0.06 | +2.69 |
| ETH-USD | 56 | 77% | 43 | 72% | +0.07 | +0.05 | +3.02 |
| XLK | 66 | 67% | 44 | 77% | +0.07 | +0.05 | +3.11 |
| META | 69 | 62% | 43 | 74% | +0.05 | +0.03 | +2.20 |
| XLU | 72 | 71% | 51 | 67% | +0.03 | +0.02 | +1.74 |
| EURUSD=X | 68 | 7% | 5 | 60% | +0.28 | +0.02 | +1.40 |
| SMH | 65 | 68% | 44 | 77% | +0.03 | +0.02 | +1.26 |
| DIA | 73 | 84% | 61 | 80% | +0.01 | +0.01 | +0.79 |
| DOGE-USD | 59 | 73% | 43 | 63% | +0.01 | +0.01 | +0.53 |
| NVDA | 72 | 63% | 45 | 73% | +0.00 | +0.00 | +0.22 |
| XLI | 70 | 71% | 50 | 84% | -0.00 | -0.00 | -0.09 |
| GC=F | 71 | 62% | 44 | 80% | -0.01 | -0.01 | -0.42 |
| QQQ | 64 | 75% | 48 | 65% | -0.01 | -0.01 | -0.60 |
| AMZN | 64 | 80% | 51 | 82% | -0.02 | -0.02 | -1.05 |
| MSFT | 61 | 77% | 47 | 79% | -0.05 | -0.04 | -2.18 |
| SPY | 54 | 72% | 39 | 69% | -0.08 | -0.05 | -2.94 |
| XLP | 67 | 67% | 45 | 67% | -0.08 | -0.05 | -3.67 |
| IWM | 72 | 65% | 47 | 70% | -0.09 | -0.06 | -4.17 |
| XLC | 64 | 80% | 51 | 78% | -0.08 | -0.07 | -4.19 |
| XLV | 71 | 70% | 50 | 66% | -0.11 | -0.08 | -5.56 |
| AAPL | 63 | 71% | 45 | 71% | -0.15 | -0.10 | -6.60 |
| XLF | 76 | 79% | 60 | 65% | -0.13 | -0.11 | -7.98 |
| XLE | 73 | 74% | 54 | 63% | -0.14 | -0.11 | -7.78 |
| XLY | 63 | 78% | 49 | 76% | -0.14 | -0.11 | -6.74 |
| TSLA | 59 | 73% | 43 | 74% | -0.16 | -0.11 | -6.68 |
| GLD | 77 | 68% | 52 | 71% | -0.18 | -0.12 | -9.42 |
| GOOGL | 65 | 82% | 53 | 57% | -0.40 | -0.32 | -21.09 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
