# Edge Report — live signal record

_Generated 2026-12-09_ · **2353** settled signals from 2026-08-17 to 2026-12-09 · 57 open, 55 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1620 of 2353) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 22% stopped out, 4% timed out.
- **Expectancy +1.86R per trade taken**, +1.28R per signal published.
- Promised **0.70R** to target 1 on average; delivered **+1.86R**.
- Trades ran **2.57R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1093 | 65% | 705 | 81% | +1.81 | +1.17 | +1274.79 |
| 55–64 | 984 | 71% | 701 | 69% | +2.46 | +1.76 | +1727.20 |
| 65–74 (High) | 246 | 77% | 189 | 62% | +0.04 | +0.03 | +7.52 |
| 75+ (High) | 30 | 83% | 25 | 64% | +0.24 | +0.20 | +6.06 |

Spearman rank correlation between confidence and realised R: **0.003** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 722 | +2.65 | 1631 | +0.68 | +1.98 | 76% vs 72% |
| `ftfc-aligned` | 502 | +2.61 | 1851 | +0.92 | +1.68 | 71% vs 74% |
| `ftfc-opposed` | 502 | +2.61 | 1851 | +0.92 | +1.68 | 71% vs 74% |
| `base` | 2353 | +1.28 | 0 | +0.00 | +1.28 | 73% vs 0% |
| `rr-poor` | 1619 | +1.50 | 734 | +0.81 | +0.69 | 84% vs 40% |
| `reversal-backed` | 1303 | +1.40 | 1050 | +1.13 | +0.27 | 78% vs 68% |
| `close-location` | 1247 | +1.38 | 1106 | +1.17 | +0.22 | 75% vs 71% |
| `rr-ok` | 675 | +0.86 | 1678 | +1.45 | -0.59 | 41% vs 83% |
| `rr-strong` | 59 | +0.19 | 2294 | +1.31 | -1.12 | 40% vs 74% |
| `volume` | 532 | +0.03 | 1821 | +1.65 | -1.62 | 67% vs 75% |
| `ftfc-full` | 1849 | +0.92 | 504 | +2.60 | -1.67 | 74% vs 71% |
| `in-force` | 1109 | -0.02 | 1244 | +2.44 | -2.47 | 75% vs 71% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Reversal | 618 | 73% | 449 | 78% | -0.05 | -0.03 | -21.34 |
| 2-2 Continuation | 616 | 66% | 406 | 62% | +1.43 | +0.94 | +579.55 |
| 2-1-2 Reversal | 281 | 69% | 193 | 70% | -0.03 | -0.02 | -5.94 |
| 2-1-2 Continuation | 260 | 73% | 189 | 79% | +3.22 | +2.34 | +608.52 |
| Rev Strat (1-2-2) Reversal | 175 | 59% | 103 | 83% | +0.02 | +0.01 | +1.99 |
| 3-1-2 Reversal | 119 | 66% | 79 | 84% | +16.57 | +11.00 | +1309.05 |
| 3-2-2 Reversal | 112 | 63% | 70 | 83% | +7.74 | +4.84 | +542.03 |
| 3-2 Continuation | 110 | 84% | 92 | 70% | -0.01 | -0.01 | -0.68 |
| 1-1-2 Continuation | 62 | 63% | 39 | 69% | +0.06 | +0.04 | +2.40 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1458 | 65% | 951 | 73% | -0.02 | -0.01 | -15.61 |
| W | 653 | 72% | 468 | 76% | +1.20 | +0.86 | +560.11 |
| M | 242 | 83% | 201 | 69% | +12.29 | +10.21 | +2471.08 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 1849 | 66% | 1225 | 74% | +1.39 | +0.92 | +1707.39 |
| Mixed | 502 | 79% | 395 | 71% | +3.31 | +2.61 | +1308.18 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1048 | 69% | 726 | 68% | +1.64 | +1.14 | +1189.78 |
| Reversal | 1305 | 69% | 894 | 78% | +2.04 | +1.40 | +1825.79 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1631 | 69% | 1120 | 72% | +0.98 | +0.68 | +1101.55 |
| Inside-bar compression (X-1-?) | 722 | 69% | 500 | 76% | +3.83 | +2.65 | +1914.03 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 102 | 19% | 19 | 100% | +159.82 | +29.77 | +3036.65 |
| AMD | 72 | 79% | 57 | 82% | +0.33 | +0.26 | +18.56 |
| TLT | 64 | 67% | 43 | 79% | +0.33 | +0.22 | +14.02 |
| BTC-USD | 56 | 82% | 46 | 78% | +0.18 | +0.14 | +8.06 |
| LTC-USD | 50 | 80% | 40 | 83% | +0.15 | +0.12 | +6.16 |
| SOL-USD | 61 | 74% | 45 | 76% | +0.12 | +0.09 | +5.24 |
| XRP-USD | 72 | 64% | 46 | 72% | +0.12 | +0.08 | +5.53 |
| ETH-USD | 60 | 77% | 46 | 74% | +0.07 | +0.06 | +3.38 |
| DOGE-USD | 63 | 75% | 47 | 64% | +0.07 | +0.05 | +3.15 |
| XLK | 71 | 68% | 48 | 77% | +0.06 | +0.04 | +2.68 |
| HYPE-USD | 51 | 82% | 42 | 69% | +0.04 | +0.04 | +1.85 |
| EURUSD=X | 72 | 8% | 6 | 67% | +0.40 | +0.03 | +2.40 |
| SMH | 68 | 68% | 46 | 78% | +0.04 | +0.03 | +2.02 |
| META | 71 | 63% | 45 | 73% | +0.03 | +0.02 | +1.33 |
| XLU | 75 | 72% | 54 | 67% | +0.02 | +0.02 | +1.34 |
| DIA | 78 | 85% | 66 | 80% | +0.01 | +0.01 | +0.69 |
| NVDA | 76 | 62% | 47 | 74% | +0.01 | +0.01 | +0.66 |
| MSFT | 64 | 78% | 50 | 80% | -0.01 | -0.01 | -0.58 |
| AMZN | 65 | 80% | 52 | 83% | -0.01 | -0.01 | -0.63 |
| XLI | 77 | 74% | 57 | 82% | -0.02 | -0.01 | -0.87 |
| QQQ | 69 | 77% | 53 | 66% | -0.02 | -0.02 | -1.06 |
| GC=F | 72 | 63% | 45 | 78% | -0.04 | -0.02 | -1.70 |
| XLP | 72 | 69% | 50 | 68% | -0.04 | -0.03 | -2.13 |
| IWM | 76 | 66% | 50 | 70% | -0.09 | -0.06 | -4.62 |
| XLV | 75 | 72% | 54 | 69% | -0.09 | -0.07 | -5.09 |
| SPY | 55 | 73% | 40 | 68% | -0.10 | -0.07 | -3.99 |
| XLC | 66 | 80% | 53 | 75% | -0.11 | -0.09 | -5.85 |
| XLY | 66 | 79% | 52 | 77% | -0.13 | -0.10 | -6.53 |
| XLF | 78 | 79% | 62 | 66% | -0.12 | -0.10 | -7.73 |
| AAPL | 67 | 70% | 47 | 70% | -0.14 | -0.10 | -6.66 |
| XLE | 75 | 72% | 54 | 63% | -0.14 | -0.10 | -7.78 |
| GLD | 81 | 67% | 54 | 70% | -0.20 | -0.14 | -10.99 |
| TSLA | 65 | 75% | 49 | 71% | -0.23 | -0.17 | -11.09 |
| GOOGL | 68 | 81% | 55 | 58% | -0.38 | -0.31 | -20.85 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
