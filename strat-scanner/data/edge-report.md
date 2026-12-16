# Edge Report — live signal record

_Generated 2026-12-16_ · **2504** settled signals from 2026-08-17 to 2026-12-16 · 46 open, 64 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **68%** of published signals actually triggered (1712 of 2504) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 23% stopped out, 4% timed out.
- **Expectancy +1.76R per trade taken**, +1.20R per signal published.
- Promised **0.70R** to target 1 on average; delivered **+1.76R**.
- Trades ran **2.46R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1169 | 64% | 754 | 80% | +1.69 | +1.09 | +1272.02 |
| 55–64 | 1044 | 70% | 732 | 69% | +2.35 | +1.65 | +1722.53 |
| 65–74 (High) | 261 | 77% | 201 | 63% | +0.07 | +0.06 | +14.60 |
| 75+ (High) | 30 | 83% | 25 | 64% | +0.24 | +0.20 | +6.06 |

Spearman rank correlation between confidence and realised R: **0.005** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 764 | +2.51 | 1740 | +0.63 | +1.87 | 75% vs 72% |
| `ftfc-aligned` | 537 | +2.44 | 1967 | +0.87 | +1.57 | 71% vs 74% |
| `ftfc-opposed` | 537 | +2.44 | 1967 | +0.87 | +1.57 | 71% vs 74% |
| `base` | 2504 | +1.20 | 0 | +0.00 | +1.20 | 73% vs 0% |
| `rr-poor` | 1727 | +1.40 | 777 | +0.78 | +0.62 | 84% vs 41% |
| `reversal-backed` | 1391 | +1.31 | 1113 | +1.07 | +0.24 | 78% vs 67% |
| `close-location` | 1336 | +1.30 | 1168 | +1.10 | +0.20 | 75% vs 70% |
| `rr-ok` | 716 | +0.83 | 1788 | +1.36 | -0.53 | 41% vs 82% |
| `rr-strong` | 61 | +0.16 | 2443 | +1.23 | -1.07 | 39% vs 74% |
| `volume` | 567 | +0.03 | 1937 | +1.55 | -1.52 | 66% vs 75% |
| `ftfc-full` | 1965 | +0.87 | 539 | +2.43 | -1.56 | 74% vs 71% |
| `in-force` | 1163 | -0.03 | 1341 | +2.27 | -2.30 | 74% vs 70% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Continuation | 656 | 66% | 435 | 62% | +1.34 | +0.89 | +583.25 |
| 2-2 Reversal | 654 | 73% | 475 | 77% | -0.06 | -0.04 | -26.39 |
| 2-1-2 Reversal | 298 | 68% | 203 | 70% | -0.03 | -0.02 | -6.11 |
| 2-1-2 Continuation | 276 | 71% | 197 | 78% | +3.10 | +2.21 | +610.00 |
| Rev Strat (1-2-2) Reversal | 189 | 58% | 109 | 84% | +0.04 | +0.03 | +4.76 |
| 3-2-2 Reversal | 127 | 58% | 74 | 84% | +7.33 | +4.27 | +542.52 |
| 3-1-2 Reversal | 125 | 66% | 82 | 82% | +15.94 | +10.46 | +1307.32 |
| 3-2 Continuation | 114 | 84% | 96 | 68% | -0.03 | -0.03 | -2.87 |
| 1-1-2 Continuation | 65 | 63% | 41 | 68% | +0.07 | +0.04 | +2.73 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1545 | 65% | 1000 | 72% | -0.02 | -0.01 | -21.31 |
| W | 698 | 71% | 499 | 76% | +1.12 | +0.80 | +560.64 |
| M | 261 | 82% | 213 | 69% | +11.62 | +9.49 | +2475.88 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 1965 | 66% | 1291 | 74% | +1.32 | +0.87 | +1704.62 |
| Mixed | 537 | 78% | 421 | 71% | +3.11 | +2.44 | +1310.59 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1111 | 69% | 769 | 67% | +1.55 | +1.07 | +1193.10 |
| Reversal | 1393 | 68% | 943 | 78% | +1.93 | +1.31 | +1822.11 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1740 | 68% | 1189 | 72% | +0.93 | +0.63 | +1101.27 |
| Inside-bar compression (X-1-?) | 764 | 68% | 523 | 75% | +3.66 | +2.51 | +1913.94 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 111 | 18% | 20 | 100% | +151.84 | +27.36 | +3036.74 |
| AMD | 73 | 79% | 58 | 83% | +0.32 | +0.26 | +18.67 |
| TLT | 71 | 66% | 47 | 81% | +0.34 | +0.23 | +15.99 |
| BTC-USD | 61 | 82% | 50 | 74% | +0.16 | +0.13 | +7.75 |
| LTC-USD | 55 | 80% | 44 | 80% | +0.15 | +0.12 | +6.65 |
| XRP-USD | 75 | 64% | 48 | 73% | +0.15 | +0.09 | +7.12 |
| SOL-USD | 64 | 73% | 47 | 74% | +0.10 | +0.07 | +4.48 |
| DOGE-USD | 64 | 75% | 48 | 65% | +0.07 | +0.05 | +3.25 |
| ETH-USD | 65 | 77% | 50 | 72% | +0.06 | +0.05 | +3.21 |
| EURUSD=X | 76 | 9% | 7 | 57% | +0.38 | +0.04 | +2.69 |
| SMH | 71 | 68% | 48 | 79% | +0.04 | +0.03 | +2.15 |
| HYPE-USD | 53 | 83% | 44 | 68% | +0.02 | +0.02 | +0.89 |
| MSFT | 67 | 76% | 51 | 80% | +0.02 | +0.01 | +0.92 |
| XLK | 74 | 69% | 51 | 75% | +0.02 | +0.01 | +0.97 |
| XLU | 82 | 72% | 59 | 68% | +0.01 | +0.01 | +0.78 |
| NVDA | 82 | 62% | 51 | 75% | +0.01 | +0.01 | +0.72 |
| META | 75 | 63% | 47 | 72% | +0.01 | +0.01 | +0.61 |
| DIA | 83 | 83% | 69 | 80% | -0.00 | -0.00 | -0.15 |
| XLI | 82 | 73% | 60 | 83% | -0.00 | -0.00 | -0.27 |
| AMZN | 66 | 79% | 52 | 83% | -0.01 | -0.01 | -0.63 |
| XLP | 78 | 71% | 55 | 69% | -0.03 | -0.02 | -1.87 |
| GC=F | 75 | 61% | 46 | 76% | -0.06 | -0.04 | -2.70 |
| QQQ | 73 | 77% | 56 | 64% | -0.05 | -0.04 | -3.05 |
| XLE | 83 | 71% | 59 | 66% | -0.07 | -0.05 | -3.92 |
| XLV | 81 | 73% | 59 | 68% | -0.07 | -0.05 | -4.11 |
| IWM | 79 | 66% | 52 | 71% | -0.08 | -0.06 | -4.36 |
| XLF | 83 | 77% | 64 | 67% | -0.10 | -0.08 | -6.51 |
| SPY | 63 | 75% | 47 | 64% | -0.11 | -0.09 | -5.40 |
| XLC | 70 | 77% | 54 | 74% | -0.13 | -0.10 | -6.85 |
| AAPL | 73 | 68% | 50 | 70% | -0.15 | -0.10 | -7.63 |
| XLY | 70 | 76% | 53 | 75% | -0.14 | -0.11 | -7.68 |
| GLD | 84 | 67% | 56 | 70% | -0.21 | -0.14 | -11.60 |
| TSLA | 69 | 74% | 51 | 71% | -0.24 | -0.17 | -12.01 |
| GOOGL | 73 | 81% | 59 | 59% | -0.33 | -0.27 | -19.64 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
