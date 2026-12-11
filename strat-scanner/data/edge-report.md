# Edge Report — live signal record

_Generated 2026-12-11_ · **2411** settled signals from 2026-08-17 to 2026-12-11 · 49 open, 55 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1666 of 2411) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 23% stopped out, 4% timed out.
- **Expectancy +1.81R per trade taken**, +1.25R per signal published.
- Promised **0.70R** to target 1 on average; delivered **+1.81R**.
- Trades ran **2.51R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1123 | 65% | 728 | 80% | +1.74 | +1.13 | +1268.82 |
| 55–64 | 1004 | 71% | 716 | 69% | +2.41 | +1.72 | +1725.86 |
| 65–74 (High) | 254 | 78% | 197 | 63% | +0.06 | +0.05 | +12.80 |
| 75+ (High) | 30 | 83% | 25 | 64% | +0.24 | +0.20 | +6.06 |

Spearman rank correlation between confidence and realised R: **0.008** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 741 | +2.59 | 1670 | +0.66 | +1.93 | 76% vs 72% |
| `ftfc-aligned` | 514 | +2.55 | 1897 | +0.90 | +1.66 | 71% vs 73% |
| `ftfc-opposed` | 514 | +2.55 | 1897 | +0.90 | +1.66 | 71% vs 73% |
| `base` | 2411 | +1.25 | 0 | +0.00 | +1.25 | 73% vs 0% |
| `rr-poor` | 1661 | +1.45 | 750 | +0.80 | +0.66 | 84% vs 40% |
| `reversal-backed` | 1338 | +1.36 | 1073 | +1.11 | +0.25 | 78% vs 67% |
| `close-location` | 1283 | +1.35 | 1128 | +1.14 | +0.21 | 75% vs 71% |
| `rr-ok` | 690 | +0.85 | 1721 | +1.41 | -0.56 | 40% vs 82% |
| `rr-strong` | 60 | +0.17 | 2351 | +1.28 | -1.11 | 39% vs 74% |
| `volume` | 545 | +0.03 | 1866 | +1.61 | -1.57 | 66% vs 75% |
| `ftfc-full` | 1895 | +0.90 | 516 | +2.54 | -1.64 | 73% vs 71% |
| `in-force` | 1128 | -0.02 | 1283 | +2.37 | -2.40 | 74% vs 70% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Reversal | 634 | 73% | 463 | 78% | -0.05 | -0.04 | -25.08 |
| 2-2 Continuation | 628 | 67% | 418 | 61% | +1.38 | +0.92 | +577.74 |
| 2-1-2 Reversal | 289 | 69% | 200 | 71% | -0.02 | -0.02 | -4.79 |
| 2-1-2 Continuation | 267 | 73% | 194 | 79% | +3.15 | +2.29 | +611.77 |
| Rev Strat (1-2-2) Reversal | 180 | 58% | 105 | 84% | +0.02 | +0.01 | +2.27 |
| 3-1-2 Reversal | 122 | 66% | 81 | 83% | +16.15 | +10.72 | +1308.32 |
| 3-2-2 Reversal | 115 | 61% | 70 | 83% | +7.74 | +4.71 | +542.03 |
| 3-2 Continuation | 113 | 84% | 95 | 68% | -0.03 | -0.02 | -2.60 |
| 1-1-2 Continuation | 63 | 63% | 40 | 70% | +0.10 | +0.06 | +3.88 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1486 | 65% | 972 | 72% | -0.02 | -0.01 | -18.94 |
| W | 672 | 72% | 485 | 76% | +1.15 | +0.83 | +558.07 |
| M | 253 | 83% | 209 | 69% | +11.84 | +9.78 | +2474.42 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 1895 | 66% | 1259 | 73% | +1.35 | +0.90 | +1701.67 |
| Mixed | 514 | 79% | 407 | 71% | +3.22 | +2.55 | +1311.87 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1071 | 70% | 747 | 67% | +1.59 | +1.11 | +1190.79 |
| Reversal | 1340 | 69% | 919 | 78% | +1.98 | +1.36 | +1822.76 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1670 | 69% | 1151 | 72% | +0.95 | +0.66 | +1094.37 |
| Inside-bar compression (X-1-?) | 741 | 70% | 515 | 76% | +3.73 | +2.59 | +1919.18 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 104 | 18% | 19 | 100% | +159.82 | +29.20 | +3036.65 |
| AMD | 72 | 79% | 57 | 82% | +0.33 | +0.26 | +18.56 |
| TLT | 68 | 68% | 46 | 80% | +0.35 | +0.24 | +15.99 |
| BTC-USD | 58 | 83% | 48 | 75% | +0.16 | +0.13 | +7.67 |
| LTC-USD | 51 | 80% | 41 | 80% | +0.14 | +0.11 | +5.66 |
| XRP-USD | 73 | 64% | 47 | 72% | +0.15 | +0.10 | +7.00 |
| SOL-USD | 62 | 74% | 46 | 76% | +0.12 | +0.09 | +5.48 |
| DOGE-USD | 63 | 75% | 47 | 64% | +0.07 | +0.05 | +3.15 |
| ETH-USD | 63 | 78% | 49 | 71% | +0.06 | +0.05 | +3.07 |
| HYPE-USD | 52 | 83% | 43 | 70% | +0.04 | +0.04 | +1.89 |
| EURUSD=X | 72 | 8% | 6 | 67% | +0.40 | +0.03 | +2.40 |
| SMH | 69 | 67% | 46 | 78% | +0.04 | +0.03 | +2.02 |
| META | 73 | 63% | 46 | 74% | +0.04 | +0.02 | +1.61 |
| NVDA | 80 | 63% | 50 | 76% | +0.03 | +0.02 | +1.72 |
| XLU | 79 | 73% | 58 | 67% | +0.01 | +0.01 | +0.78 |
| XLK | 73 | 68% | 50 | 74% | +0.01 | +0.01 | +0.68 |
| DIA | 80 | 84% | 67 | 79% | -0.00 | -0.00 | -0.31 |
| XLI | 78 | 74% | 58 | 83% | -0.01 | -0.01 | -0.58 |
| MSFT | 64 | 78% | 50 | 80% | -0.01 | -0.01 | -0.58 |
| AMZN | 65 | 80% | 52 | 83% | -0.01 | -0.01 | -0.63 |
| XLP | 74 | 70% | 52 | 69% | -0.04 | -0.03 | -2.02 |
| GC=F | 73 | 63% | 46 | 76% | -0.06 | -0.04 | -2.70 |
| QQQ | 71 | 77% | 55 | 64% | -0.06 | -0.04 | -3.06 |
| XLV | 77 | 73% | 56 | 68% | -0.08 | -0.06 | -4.38 |
| IWM | 76 | 66% | 50 | 70% | -0.09 | -0.06 | -4.62 |
| XLE | 77 | 71% | 55 | 64% | -0.09 | -0.06 | -5.00 |
| XLF | 80 | 80% | 64 | 67% | -0.10 | -0.08 | -6.51 |
| XLC | 67 | 79% | 53 | 75% | -0.11 | -0.09 | -5.85 |
| XLY | 66 | 79% | 52 | 77% | -0.13 | -0.10 | -6.53 |
| AAPL | 70 | 70% | 49 | 69% | -0.16 | -0.11 | -7.63 |
| SPY | 59 | 75% | 44 | 64% | -0.15 | -0.11 | -6.49 |
| GLD | 83 | 66% | 55 | 69% | -0.22 | -0.14 | -11.99 |
| TSLA | 68 | 75% | 51 | 71% | -0.24 | -0.18 | -12.01 |
| GOOGL | 71 | 82% | 58 | 59% | -0.34 | -0.28 | -19.91 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
