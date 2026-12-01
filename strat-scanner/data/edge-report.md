# Edge Report — live signal record

_Generated 2026-12-01_ · **2214** settled signals from 2026-08-17 to 2026-12-01 · 36 open, 48 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **68%** of published signals actually triggered (1515 of 2214) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 22% stopped out, 4% timed out.
- **Expectancy +1.99R per trade taken**, +1.36R per signal published.
- Promised **0.70R** to target 1 on average; delivered **+1.99R**.
- Trades ran **2.70R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1035 | 64% | 663 | 81% | +1.92 | +1.23 | +1274.65 |
| 55–64 | 926 | 71% | 656 | 69% | +2.63 | +1.87 | +1728.55 |
| 65–74 (High) | 228 | 77% | 175 | 63% | +0.07 | +0.05 | +12.32 |
| 75+ (High) | 25 | 84% | 21 | 67% | +0.31 | +0.26 | +6.47 |

Spearman rank correlation between confidence and realised R: **0.010** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 666 | +2.87 | 1548 | +0.72 | +2.16 | 76% vs 72% |
| `ftfc-aligned` | 472 | +2.78 | 1742 | +0.98 | +1.79 | 72% vs 74% |
| `ftfc-opposed` | 472 | +2.78 | 1742 | +0.98 | +1.79 | 72% vs 74% |
| `base` | 2214 | +1.36 | 0 | +0.00 | +1.36 | 73% vs 0% |
| `rr-poor` | 1524 | +1.59 | 690 | +0.87 | +0.71 | 84% vs 41% |
| `reversal-backed` | 1224 | +1.49 | 990 | +1.21 | +0.28 | 78% vs 68% |
| `close-location` | 1169 | +1.49 | 1045 | +1.23 | +0.26 | 76% vs 70% |
| `rr-ok` | 639 | +0.92 | 1575 | +1.55 | -0.63 | 41% vs 83% |
| `rr-strong` | 51 | +0.30 | 2163 | +1.39 | -1.09 | 44% vs 74% |
| `volume` | 517 | +0.03 | 1697 | +1.77 | -1.74 | 67% vs 75% |
| `ftfc-full` | 1740 | +0.98 | 474 | +2.76 | -1.78 | 74% vs 72% |
| `in-force` | 1035 | -0.02 | 1179 | +2.58 | -2.59 | 75% vs 70% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Continuation | 589 | 66% | 386 | 62% | +1.52 | +0.99 | +585.09 |
| 2-2 Reversal | 585 | 72% | 422 | 77% | -0.05 | -0.04 | -23.07 |
| 2-1-2 Reversal | 262 | 68% | 179 | 72% | -0.02 | -0.01 | -3.26 |
| 2-1-2 Continuation | 243 | 73% | 177 | 78% | +3.42 | +2.49 | +604.53 |
| Rev Strat (1-2-2) Reversal | 164 | 58% | 95 | 83% | +0.02 | +0.01 | +2.17 |
| 3-1-2 Reversal | 109 | 64% | 70 | 84% | +18.70 | +12.01 | +1309.08 |
| 3-2-2 Reversal | 106 | 62% | 66 | 82% | +8.21 | +5.11 | +541.71 |
| 3-2 Continuation | 104 | 84% | 87 | 72% | +0.04 | +0.03 | +3.15 |
| 1-1-2 Continuation | 52 | 63% | 33 | 67% | +0.08 | +0.05 | +2.60 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1393 | 65% | 903 | 73% | -0.01 | -0.01 | -13.14 |
| W | 608 | 72% | 435 | 76% | +1.29 | +0.92 | +561.66 |
| M | 213 | 83% | 177 | 69% | +13.97 | +11.61 | +2473.47 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 1740 | 66% | 1144 | 74% | +1.50 | +0.98 | +1712.03 |
| Mixed | 472 | 79% | 371 | 72% | +3.53 | +2.78 | +1309.96 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 988 | 69% | 683 | 68% | +1.75 | +1.21 | +1195.36 |
| Reversal | 1226 | 68% | 832 | 78% | +2.20 | +1.49 | +1826.63 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1548 | 68% | 1056 | 72% | +1.05 | +0.72 | +1109.05 |
| Inside-bar compression (X-1-?) | 666 | 69% | 459 | 76% | +4.17 | +2.87 | +1912.94 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 93 | 18% | 17 | 100% | +178.61 | +32.65 | +3036.40 |
| AMD | 68 | 78% | 53 | 85% | +0.38 | +0.29 | +20.05 |
| TLT | 64 | 67% | 43 | 79% | +0.33 | +0.22 | +14.02 |
| LTC-USD | 47 | 81% | 38 | 84% | +0.19 | +0.15 | +7.11 |
| BTC-USD | 53 | 83% | 44 | 77% | +0.17 | +0.14 | +7.64 |
| SOL-USD | 59 | 75% | 44 | 75% | +0.11 | +0.08 | +4.97 |
| XRP-USD | 67 | 64% | 43 | 72% | +0.12 | +0.07 | +4.99 |
| HYPE-USD | 46 | 80% | 37 | 68% | +0.07 | +0.05 | +2.53 |
| ETH-USD | 56 | 77% | 43 | 72% | +0.07 | +0.05 | +3.02 |
| XLK | 66 | 67% | 44 | 77% | +0.07 | +0.05 | +3.11 |
| META | 69 | 62% | 43 | 74% | +0.05 | +0.03 | +2.20 |
| XLU | 72 | 71% | 51 | 67% | +0.03 | +0.02 | +1.74 |
| EURUSD=X | 67 | 7% | 5 | 60% | +0.28 | +0.02 | +1.40 |
| DIA | 73 | 84% | 61 | 80% | +0.01 | +0.01 | +0.79 |
| SMH | 63 | 67% | 42 | 76% | +0.02 | +0.01 | +0.68 |
| DOGE-USD | 59 | 73% | 43 | 63% | +0.01 | +0.01 | +0.53 |
| NVDA | 71 | 62% | 44 | 73% | +0.00 | +0.00 | +0.22 |
| XLI | 70 | 71% | 50 | 84% | -0.00 | -0.00 | -0.09 |
| GC=F | 70 | 63% | 44 | 80% | -0.01 | -0.01 | -0.42 |
| QQQ | 64 | 75% | 48 | 65% | -0.01 | -0.01 | -0.60 |
| AMZN | 62 | 79% | 49 | 82% | -0.02 | -0.02 | -1.07 |
| MSFT | 59 | 78% | 46 | 78% | -0.05 | -0.04 | -2.18 |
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
