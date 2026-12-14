# Edge Report — live signal record

_Generated 2026-12-14_ · **2466** settled signals from 2026-08-17 to 2026-12-14 · 49 open, 50 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **68%** of published signals actually triggered (1685 of 2466) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 23% stopped out, 5% timed out.
- **Expectancy +1.79R per trade taken**, +1.22R per signal published.
- Promised **0.70R** to target 1 on average; delivered **+1.79R**.
- Trades ran **2.49R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1151 | 64% | 739 | 80% | +1.72 | +1.10 | +1270.19 |
| 55–64 | 1030 | 70% | 723 | 69% | +2.39 | +1.67 | +1724.49 |
| 65–74 (High) | 255 | 78% | 198 | 63% | +0.06 | +0.05 | +12.53 |
| 75+ (High) | 30 | 83% | 25 | 64% | +0.24 | +0.20 | +6.06 |

Spearman rank correlation between confidence and realised R: **0.008** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 752 | +2.55 | 1714 | +0.64 | +1.91 | 75% vs 72% |
| `ftfc-aligned` | 531 | +2.47 | 1935 | +0.88 | +1.59 | 71% vs 74% |
| `ftfc-opposed` | 531 | +2.47 | 1935 | +0.88 | +1.59 | 71% vs 74% |
| `base` | 2466 | +1.22 | 0 | +0.00 | +1.22 | 73% vs 0% |
| `rr-poor` | 1699 | +1.42 | 767 | +0.78 | +0.64 | 84% vs 40% |
| `reversal-backed` | 1373 | +1.33 | 1093 | +1.09 | +0.24 | 78% vs 67% |
| `close-location` | 1312 | +1.32 | 1154 | +1.11 | +0.21 | 75% vs 70% |
| `rr-ok` | 706 | +0.83 | 1760 | +1.38 | -0.54 | 40% vs 82% |
| `rr-strong` | 61 | +0.16 | 2405 | +1.25 | -1.08 | 39% vs 74% |
| `volume` | 561 | +0.03 | 1905 | +1.57 | -1.54 | 66% vs 75% |
| `ftfc-full` | 1933 | +0.88 | 533 | +2.46 | -1.58 | 74% vs 71% |
| `in-force` | 1147 | -0.02 | 1319 | +2.31 | -2.33 | 74% vs 70% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Reversal | 645 | 72% | 467 | 78% | -0.05 | -0.04 | -24.74 |
| 2-2 Continuation | 644 | 66% | 425 | 61% | +1.36 | +0.90 | +579.82 |
| 2-1-2 Reversal | 295 | 68% | 202 | 70% | -0.03 | -0.02 | -6.79 |
| 2-1-2 Continuation | 269 | 72% | 195 | 78% | +3.13 | +2.27 | +610.77 |
| Rev Strat (1-2-2) Reversal | 185 | 57% | 106 | 84% | +0.02 | +0.01 | +2.39 |
| 3-2-2 Reversal | 126 | 58% | 73 | 84% | +7.43 | +4.31 | +542.49 |
| 3-1-2 Reversal | 124 | 65% | 81 | 83% | +16.15 | +10.55 | +1308.32 |
| 3-2 Continuation | 114 | 84% | 96 | 68% | -0.03 | -0.03 | -2.87 |
| 1-1-2 Continuation | 64 | 63% | 40 | 70% | +0.10 | +0.06 | +3.88 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1527 | 65% | 986 | 72% | -0.02 | -0.01 | -18.94 |
| W | 683 | 72% | 490 | 76% | +1.14 | +0.82 | +557.79 |
| M | 256 | 82% | 209 | 69% | +11.84 | +9.67 | +2474.42 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 1933 | 66% | 1270 | 74% | +1.34 | +0.88 | +1702.09 |
| Mixed | 531 | 78% | 415 | 71% | +3.16 | +2.47 | +1311.18 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1091 | 69% | 756 | 67% | +1.58 | +1.09 | +1191.60 |
| Reversal | 1375 | 68% | 929 | 78% | +1.96 | +1.32 | +1821.68 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1714 | 68% | 1167 | 72% | +0.94 | +0.64 | +1097.09 |
| Inside-bar compression (X-1-?) | 752 | 69% | 518 | 75% | +3.70 | +2.55 | +1916.18 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 109 | 18% | 20 | 100% | +151.84 | +27.86 | +3036.74 |
| AMD | 73 | 79% | 58 | 83% | +0.32 | +0.26 | +18.67 |
| TLT | 70 | 67% | 47 | 81% | +0.34 | +0.23 | +15.99 |
| BTC-USD | 61 | 82% | 50 | 74% | +0.16 | +0.13 | +7.75 |
| LTC-USD | 53 | 81% | 43 | 79% | +0.15 | +0.12 | +6.62 |
| XRP-USD | 75 | 64% | 48 | 73% | +0.15 | +0.09 | +7.12 |
| SOL-USD | 64 | 73% | 47 | 74% | +0.10 | +0.07 | +4.48 |
| DOGE-USD | 64 | 75% | 48 | 65% | +0.07 | +0.05 | +3.25 |
| ETH-USD | 65 | 77% | 50 | 72% | +0.06 | +0.05 | +3.21 |
| EURUSD=X | 73 | 8% | 6 | 67% | +0.40 | +0.03 | +2.40 |
| SMH | 70 | 67% | 47 | 79% | +0.04 | +0.03 | +2.07 |
| META | 74 | 62% | 46 | 74% | +0.04 | +0.02 | +1.61 |
| NVDA | 81 | 62% | 50 | 76% | +0.03 | +0.02 | +1.72 |
| HYPE-USD | 53 | 83% | 44 | 68% | +0.02 | +0.02 | +0.89 |
| XLK | 74 | 69% | 51 | 75% | +0.02 | +0.01 | +0.97 |
| XLU | 81 | 73% | 59 | 68% | +0.01 | +0.01 | +0.78 |
| DIA | 82 | 83% | 68 | 79% | -0.00 | -0.00 | -0.26 |
| XLI | 80 | 73% | 58 | 83% | -0.01 | -0.01 | -0.58 |
| MSFT | 65 | 77% | 50 | 80% | -0.01 | -0.01 | -0.58 |
| AMZN | 66 | 79% | 52 | 83% | -0.01 | -0.01 | -0.63 |
| XLP | 76 | 70% | 53 | 68% | -0.04 | -0.03 | -2.30 |
| GC=F | 75 | 61% | 46 | 76% | -0.06 | -0.04 | -2.70 |
| QQQ | 72 | 76% | 55 | 64% | -0.06 | -0.04 | -3.06 |
| XLV | 78 | 72% | 56 | 68% | -0.08 | -0.06 | -4.38 |
| IWM | 77 | 65% | 50 | 70% | -0.09 | -0.06 | -4.62 |
| XLE | 79 | 71% | 56 | 64% | -0.09 | -0.06 | -5.00 |
| XLF | 83 | 77% | 64 | 67% | -0.10 | -0.08 | -6.51 |
| XLC | 69 | 77% | 53 | 75% | -0.11 | -0.08 | -5.85 |
| XLY | 68 | 76% | 52 | 77% | -0.13 | -0.10 | -6.53 |
| AAPL | 72 | 69% | 50 | 70% | -0.15 | -0.11 | -7.63 |
| SPY | 60 | 73% | 44 | 64% | -0.15 | -0.11 | -6.49 |
| GLD | 83 | 66% | 55 | 69% | -0.22 | -0.14 | -11.99 |
| TSLA | 69 | 74% | 51 | 71% | -0.24 | -0.17 | -12.01 |
| GOOGL | 72 | 81% | 58 | 59% | -0.34 | -0.28 | -19.91 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
