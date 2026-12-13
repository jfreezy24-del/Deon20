# Edge Report — live signal record

_Generated 2026-12-13_ · **2431** settled signals from 2026-08-17 to 2026-12-13 · 48 open, 56 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1670 of 2431) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 23% stopped out, 4% timed out.
- **Expectancy +1.80R per trade taken**, +1.24R per signal published.
- Promised **0.70R** to target 1 on average; delivered **+1.80R**.
- Trades ran **2.51R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1132 | 64% | 730 | 80% | +1.74 | +1.12 | +1269.78 |
| 55–64 | 1015 | 71% | 718 | 69% | +2.40 | +1.70 | +1724.94 |
| 65–74 (High) | 254 | 78% | 197 | 63% | +0.06 | +0.05 | +12.80 |
| 75+ (High) | 30 | 83% | 25 | 64% | +0.24 | +0.20 | +6.06 |

Spearman rank correlation between confidence and realised R: **0.007** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 745 | +2.57 | 1686 | +0.65 | +1.92 | 75% vs 72% |
| `ftfc-aligned` | 518 | +2.53 | 1913 | +0.89 | +1.64 | 71% vs 73% |
| `ftfc-opposed` | 518 | +2.53 | 1913 | +0.89 | +1.64 | 71% vs 73% |
| `base` | 2431 | +1.24 | 0 | +0.00 | +1.24 | 73% vs 0% |
| `rr-poor` | 1675 | +1.44 | 756 | +0.79 | +0.65 | 84% vs 40% |
| `reversal-backed` | 1351 | +1.35 | 1080 | +1.10 | +0.24 | 78% vs 67% |
| `close-location` | 1291 | +1.34 | 1140 | +1.13 | +0.21 | 74% vs 70% |
| `rr-ok` | 696 | +0.85 | 1735 | +1.40 | -0.55 | 41% vs 82% |
| `rr-strong` | 60 | +0.17 | 2371 | +1.27 | -1.10 | 39% vs 74% |
| `volume` | 551 | +0.03 | 1880 | +1.59 | -1.56 | 66% vs 74% |
| `ftfc-full` | 1911 | +0.89 | 520 | +2.52 | -1.63 | 73% vs 71% |
| `in-force` | 1132 | -0.02 | 1299 | +2.34 | -2.37 | 74% vs 70% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Reversal | 637 | 73% | 463 | 78% | -0.05 | -0.04 | -25.08 |
| 2-2 Continuation | 632 | 66% | 420 | 61% | +1.38 | +0.92 | +579.77 |
| 2-1-2 Reversal | 290 | 69% | 201 | 71% | -0.03 | -0.02 | -5.79 |
| 2-1-2 Continuation | 269 | 72% | 195 | 78% | +3.13 | +2.27 | +610.77 |
| Rev Strat (1-2-2) Reversal | 182 | 58% | 105 | 84% | +0.02 | +0.01 | +2.27 |
| 3-1-2 Reversal | 122 | 66% | 81 | 83% | +16.15 | +10.72 | +1308.32 |
| 3-2-2 Reversal | 122 | 57% | 70 | 83% | +7.74 | +4.44 | +542.03 |
| 3-2 Continuation | 113 | 84% | 95 | 68% | -0.03 | -0.02 | -2.60 |
| 1-1-2 Continuation | 64 | 63% | 40 | 70% | +0.10 | +0.06 | +3.88 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1501 | 65% | 976 | 72% | -0.02 | -0.01 | -18.91 |
| W | 674 | 72% | 485 | 76% | +1.15 | +0.83 | +558.07 |
| M | 256 | 82% | 209 | 69% | +11.84 | +9.67 | +2474.42 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 1911 | 66% | 1259 | 73% | +1.35 | +0.89 | +1701.67 |
| Mixed | 518 | 79% | 411 | 71% | +3.19 | +2.53 | +1311.91 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1078 | 70% | 750 | 67% | +1.59 | +1.11 | +1191.82 |
| Reversal | 1353 | 68% | 920 | 78% | +1.98 | +1.35 | +1821.76 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1686 | 68% | 1153 | 72% | +0.95 | +0.65 | +1096.40 |
| Inside-bar compression (X-1-?) | 745 | 69% | 517 | 75% | +3.71 | +2.57 | +1917.18 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 108 | 18% | 19 | 100% | +159.82 | +28.12 | +3036.65 |
| AMD | 72 | 79% | 57 | 82% | +0.33 | +0.26 | +18.56 |
| TLT | 68 | 68% | 46 | 80% | +0.35 | +0.24 | +15.99 |
| BTC-USD | 59 | 83% | 49 | 73% | +0.16 | +0.13 | +7.74 |
| LTC-USD | 53 | 81% | 43 | 79% | +0.15 | +0.12 | +6.62 |
| XRP-USD | 73 | 64% | 47 | 72% | +0.15 | +0.10 | +7.00 |
| SOL-USD | 62 | 74% | 46 | 76% | +0.12 | +0.09 | +5.48 |
| DOGE-USD | 63 | 75% | 47 | 64% | +0.07 | +0.05 | +3.15 |
| ETH-USD | 63 | 78% | 49 | 71% | +0.06 | +0.05 | +3.07 |
| EURUSD=X | 73 | 8% | 6 | 67% | +0.40 | +0.03 | +2.40 |
| SMH | 69 | 67% | 46 | 78% | +0.04 | +0.03 | +2.02 |
| META | 73 | 63% | 46 | 74% | +0.04 | +0.02 | +1.61 |
| NVDA | 80 | 63% | 50 | 76% | +0.03 | +0.02 | +1.72 |
| HYPE-USD | 53 | 83% | 44 | 68% | +0.02 | +0.02 | +0.89 |
| XLU | 79 | 73% | 58 | 67% | +0.01 | +0.01 | +0.78 |
| XLK | 73 | 68% | 50 | 74% | +0.01 | +0.01 | +0.68 |
| DIA | 81 | 83% | 67 | 79% | -0.00 | -0.00 | -0.31 |
| XLI | 79 | 73% | 58 | 83% | -0.01 | -0.01 | -0.58 |
| MSFT | 64 | 78% | 50 | 80% | -0.01 | -0.01 | -0.58 |
| AMZN | 65 | 80% | 52 | 83% | -0.01 | -0.01 | -0.63 |
| XLP | 74 | 70% | 52 | 69% | -0.04 | -0.03 | -2.02 |
| GC=F | 75 | 61% | 46 | 76% | -0.06 | -0.04 | -2.70 |
| QQQ | 71 | 77% | 55 | 64% | -0.06 | -0.04 | -3.06 |
| XLV | 78 | 72% | 56 | 68% | -0.08 | -0.06 | -4.38 |
| IWM | 77 | 65% | 50 | 70% | -0.09 | -0.06 | -4.62 |
| XLE | 77 | 71% | 55 | 64% | -0.09 | -0.06 | -5.00 |
| XLF | 82 | 78% | 64 | 67% | -0.10 | -0.08 | -6.51 |
| XLC | 68 | 78% | 53 | 75% | -0.11 | -0.09 | -5.85 |
| XLY | 67 | 78% | 52 | 77% | -0.13 | -0.10 | -6.53 |
| SPY | 60 | 73% | 44 | 64% | -0.15 | -0.11 | -6.49 |
| AAPL | 70 | 70% | 49 | 69% | -0.16 | -0.11 | -7.63 |
| GLD | 83 | 66% | 55 | 69% | -0.22 | -0.14 | -11.99 |
| TSLA | 68 | 75% | 51 | 71% | -0.24 | -0.18 | -12.01 |
| GOOGL | 71 | 82% | 58 | 59% | -0.34 | -0.28 | -19.91 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
