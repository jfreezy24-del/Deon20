# Universe Discovery — is this the right watchlist?

_Generated 2026-12-06_ · 282 of 318 candidates screened · 39 currently watched

Screened the committed candidate pools in `server/candidates/` plus every currently watched symbol, over 3 years of daily bars. Cheap gates — liquidity, volatility, history — are applied first; the Strat engine is replayed only over what survives, since structure quality is expensive to compute and irrelevant for a symbol already rejected on liquidity.

13 candidate(s) unavailable: SQ: SQ: HTTP 404 from data provider; WBD: 1 bars; BK: BK: no data returned; MMC: MMC: HTTP 404 from data provider; MATIC-USD: MATIC-USD: HTTP 404 from data provider; APT-USD: APT-USD: HTTP 404 from data provider; SUI-USD: SUI-USD: HTTP 404 from data provider; IMX-USD: IMX-USD: HTTP 404 from data provider; FTM-USD: FTM-USD: HTTP 404 from data provider; COMP-USD: COMP-USD: HTTP 404 from data provider; TAO-USD: TAO-USD: HTTP 404 from data provider; PUMP-USD: PUMP-USD: HTTP 404 from data provider …and 1 more.

**Candidates are scored on tradability, never on backtested profit.** Ranking a broad pool by historical returns and keeping the winners finds the symbols that happened to work over the sample, which is the property least likely to repeat. What is scored instead is liquidity, a volatility band, how often the symbol prints actionable structure, how often a real prior level exists to measure to, and how much it adds to what you already watch.

## Proposed additions

_Nothing cleared the gates. That is a real answer: the watchlist may already cover the tradable, uncorrelated names in the pool._

## Flagged for removal

A watchlist that only ever grows becomes a scan of everything. These are watched now and no longer qualify:

| Symbol | Score | Why it no longer qualifies |
| --- | --- | --- |
| SPY | 72 | 18% volatility — too quiet to pay for risk |
| DIA | 73 | 15% volatility — too quiet to pay for risk |
| XLI | 74 | 18% volatility — too quiet to pay for risk |
| XLV | 78 | 16% volatility — too quiet to pay for risk |
| XLP | 78 | 14% volatility — too quiet to pay for risk |
| ADA-USD | 78 | only 297 daily bars |
| JUP-USD | 79 | 1027% volatility — a lottery ticket |
| XLU | 82 | 17% volatility — too quiet to pay for risk |
| HYPE-USD | 82 | only 293 daily bars |
| TLT | 86 | 16% volatility — too quiet to pay for risk |
| EURUSD=X | 88 | 8% volatility — too quiet to pay for risk |

## Gates

| Gate | Threshold |
| --- | --- |
| Median daily dollar volume | ≥ $0M |
| Annualised volatility | 18% – 250% |
| Daily bars of history | ≥ 400 |
| Correlation to an existing member | ≤ 0.00 |

## Everything screened

| Symbol | Score | Volume | Vol | Setups/100d | Real targets | Max corr | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TRX-USD | 92 | $128M | 47% | 204.7 | 90% | 0.28 (ETH-USD) | 0.28 correlated to ETH-USD |
| DLTR | 90 | $274M | 41% | 219.2 | 88% | 0.37 (XLP) | 0.37 correlated to XLP |
| UNG | 90 | $236M | 63% | 223.4 | 91% | 0.21 (XLE) | 0.21 correlated to XLE |
| MKR-USD | 90 | $0M | 73% | 190.0 | 91% | 0.11 (XLP) | 0.11 correlated to XLP |
| DG | 89 | $285M | 39% | 217.9 | 90% | 0.41 (XLP) | 0.41 correlated to XLP |
| PANW | 88 | $2.1B | 45% | 218.3 | 90% | 0.51 (QQQ) | 0.51 correlated to QQQ |
| UBER | 88 | $1.2B | 44% | 217.9 | 93% | 0.54 (XLY) | 0.54 correlated to XLY |
| HPQ | 88 | $402M | 38% | 219.8 | 95% | 0.50 (SPY) | 0.50 correlated to SPY |
| CVS | 88 | $844M | 31% | 217.4 | 89% | 0.37 (XLV) | 0.37 correlated to XLV |
| EL | 88 | $319M | 46% | 218.3 | 90% | 0.49 (DIA) | 0.49 correlated to DIA |
| NOC | 88 | $452M | 26% | 217.4 | 90% | 0.29 (XLI) | 0.29 correlated to XLI |
| FXI | 88 | $633M | 31% | 224.7 | 94% | 0.40 (IWM) | 0.40 correlated to IWM |
| EURUSD=X | 88 | $0M | 8% | 217.0 | 98% | 0.14 (HYPE-USD) | **watched, failing** |
| IBM | 87 | $1.1B | 31% | 218.6 | 87% | 0.42 (DIA) | 0.42 correlated to DIA |
| PYPL | 87 | $541M | 44% | 218.7 | 91% | 0.56 (XLY) | 0.56 correlated to XLY |
| WDAY | 87 | $403M | 42% | 219.8 | 90% | 0.51 (MSFT) | 0.51 correlated to MSFT |
| NFLX | 87 | $2.4B | 45% | 218.8 | 92% | 0.58 (XLC) | 0.58 correlated to XLC |
| TGT | 87 | $581M | 37% | 218.2 | 89% | 0.48 (XLY) | 0.48 correlated to XLY |
| LULU | 87 | $368M | 44% | 219.2 | 89% | 0.56 (XLY) | 0.56 correlated to XLY |
| CMG | 87 | $528M | 36% | 220.3 | 94% | 0.51 (XLY) | 0.51 correlated to XLY |
| DPZ | 87 | $227M | 30% | 216.3 | 90% | 0.39 (XLY) | 0.39 correlated to XLY |
| LMT | 87 | $689M | 24% | 218.8 | 88% | 0.32 (XLI) | 0.32 correlated to XLI |
| FCX | 87 | $761M | 46% | 219.2 | 93% | 0.58 (SPY) | 0.58 correlated to SPY |
| DOW | 87 | $246M | 34% | 219.2 | 95% | 0.51 (XLE) | 0.51 correlated to XLE |
| T | 87 | $968M | 26% | 218.7 | 94% | 0.38 (XLP) | 0.38 correlated to XLP |
| XLE | 87 | $2.0B | 26% | 222.4 | 95% | 0.41 (XLF) | watched |
| EWZ | 87 | $1.3B | 30% | 220.6 | 94% | 0.42 (IWM) | 0.42 correlated to IWM |
| ADBE | 86 | $942M | 39% | 219.6 | 88% | 0.54 (XLC) | 0.54 correlated to XLC |
| CRM | 86 | $1.8B | 39% | 219.6 | 89% | 0.54 (MSFT) | 0.54 correlated to MSFT |
| ORCL | 86 | $3.8B | 45% | 219.7 | 87% | 0.59 (XLK) | 0.59 correlated to XLK |
| SNPS | 86 | $819M | 44% | 217.8 | 90% | 0.62 (QQQ) | 0.62 correlated to QQQ |
| NOW | 86 | $1.6B | 48% | 218.9 | 89% | 0.58 (MSFT) | 0.58 correlated to MSFT |
| INTU | 86 | $987M | 40% | 218.6 | 89% | 0.55 (XLC) | 0.55 correlated to XLC |
| SPOT | 86 | $819M | 48% | 219.0 | 89% | 0.57 (XLC) | 0.57 correlated to XLC |
| PGR | 86 | $533M | 26% | 217.4 | 87% | 0.41 (XLF) | 0.41 correlated to XLF |
| UNH | 86 | $2.1B | 34% | 217.7 | 89% | 0.47 (XLV) | 0.47 correlated to XLV |
| CI | 86 | $461M | 29% | 217.4 | 90% | 0.45 (XLV) | 0.45 correlated to XLV |
| HCA | 86 | $530M | 31% | 218.1 | 88% | 0.46 (XLV) | 0.46 correlated to XLV |
| VZ | 86 | $992M | 24% | 220.1 | 94% | 0.41 (XLP) | 0.41 correlated to XLP |
| TMUS | 86 | $881M | 27% | 217.5 | 89% | 0.43 (XLP) | 0.43 correlated to XLP |
| CMCSA | 86 | $677M | 28% | 217.7 | 97% | 0.50 (XLC) | 0.50 correlated to XLC |
| TLT | 86 | $3.1B | 16% | 222.8 | 88% | 0.27 (XLU) | **watched, failing** |
| CRWD | 85 | $2.3B | 53% | 218.2 | 92% | 0.57 (QQQ) | 0.57 correlated to QQQ |
| ABNB | 85 | $646M | 44% | 217.5 | 90% | 0.65 (XLY) | 0.65 correlated to XLY |
| OKTA | 85 | $688M | 61% | 219.4 | 90% | 0.49 (QQQ) | 0.49 correlated to QQQ |
| REGN | 85 | $633M | 32% | 217.2 | 88% | 0.50 (XLV) | 0.50 correlated to XLV |
| ELV | 85 | $513M | 30% | 219.1 | 89% | 0.51 (XLV) | 0.51 correlated to XLV |
| BSX | 85 | $692M | 27% | 216.9 | 89% | 0.46 (XLV) | 0.46 correlated to XLV |
| BIIB | 85 | $285M | 34% | 218.4 | 89% | 0.52 (XLV) | 0.52 correlated to XLV |
| SBUX | 85 | $781M | 32% | 218.5 | 88% | 0.53 (XLY) | 0.53 correlated to XLY |
| NKE | 85 | $1.0B | 37% | 217.5 | 89% | 0.56 (XLY) | 0.56 correlated to XLY |
| KR | 85 | $465M | 27% | 217.9 | 92% | 0.48 (XLP) | 0.48 correlated to XLP |
| BA | 85 | $1.2B | 37% | 219.0 | 88% | 0.56 (XLI) | 0.56 correlated to XLI |
| FDX | 85 | $379M | 33% | 218.2 | 90% | 0.55 (XLI) | 0.55 correlated to XLI |
| NUE | 85 | $318M | 37% | 220.1 | 88% | 0.57 (XLI) | 0.57 correlated to XLI |
| TAN | 85 | $42M | 40% | 220.6 | 91% | 0.61 (IWM) | 0.61 correlated to IWM |
| DDOG | 84 | $786M | 60% | 218.2 | 90% | 0.56 (QQQ) | 0.56 correlated to QQQ |
| SNOW | 84 | $1.3B | 61% | 219.3 | 90% | 0.55 (QQQ) | 0.55 correlated to QQQ |
| ZS | 84 | $600M | 60% | 219.2 | 87% | 0.54 (QQQ) | 0.54 correlated to QQQ |
| TEAM | 84 | $492M | 64% | 218.4 | 89% | 0.50 (XLY) | 0.50 correlated to XLY |
| DELL | 84 | $3.2B | 56% | 219.1 | 90% | 0.60 (XLK) | 0.60 correlated to XLK |
| RBLX | 84 | $448M | 70% | 217.8 | 92% | 0.48 (XLC) | 0.48 correlated to XLC |
| ALL | 84 | $395M | 26% | 219.5 | 90% | 0.52 (XLF) | 0.52 correlated to XLF |
| VRTX | 84 | $664M | 29% | 217.8 | 89% | 0.53 (XLV) | 0.53 correlated to XLV |
| ISRG | 84 | $886M | 35% | 218.3 | 88% | 0.61 (SPY) | 0.61 correlated to SPY |
| ZTS | 84 | $310M | 31% | 219.1 | 90% | 0.54 (XLV) | 0.54 correlated to XLV |
| ROST | 84 | $480M | 30% | 219.8 | 88% | 0.54 (XLY) | 0.54 correlated to XLY |
| STZ | 84 | $272M | 26% | 218.4 | 89% | 0.52 (XLP) | 0.52 correlated to XLP |
| UPS | 84 | $488M | 29% | 219.0 | 89% | 0.54 (XLI) | 0.54 correlated to XLI |
| APD | 84 | $284M | 27% | 219.2 | 88% | 0.48 (DIA) | 0.48 correlated to DIA |
| AMT | 84 | $496M | 28% | 219.2 | 89% | 0.50 (XLU) | 0.50 correlated to XLU |
| CCI | 84 | $307M | 29% | 219.4 | 88% | 0.50 (XLU) | 0.50 correlated to XLU |
| EQIX | 84 | $606M | 28% | 216.6 | 89% | 0.55 (SPY) | 0.55 correlated to SPY |
| USO | 84 | $694M | 38% | 220.2 | 91% | 0.63 (XLE) | 0.63 correlated to XLE |
| AVGO | 83 | $8.5B | 46% | 219.8 | 90% | 0.77 (SMH) | 0.77 correlated to SMH |
| CSCO | 83 | $1.9B | 27% | 217.8 | 90% | 0.57 (XLK) | 0.57 correlated to XLK |
| INTC | 83 | $9.4B | 59% | 218.2 | 93% | 0.64 (SMH) | 0.64 correlated to SMH |
| QCOM | 83 | $1.9B | 43% | 218.1 | 89% | 0.74 (SMH) | 0.74 correlated to SMH |
| DIS | 83 | $912M | 30% | 217.6 | 90% | 0.61 (XLC) | 0.61 correlated to XLC |
| SCHW | 83 | $802M | 32% | 217.5 | 89% | 0.64 (XLF) | 0.64 correlated to XLF |
| AON | 83 | $461M | 24% | 218.2 | 89% | 0.50 (XLF) | 0.50 correlated to XLF |
| LLY | 83 | $3.2B | 33% | 217.8 | 88% | 0.62 (XLV) | 0.62 correlated to XLV |
| PFE | 83 | $886M | 25% | 216.6 | 94% | 0.58 (XLV) | 0.58 correlated to XLV |
| BMY | 83 | $662M | 25% | 218.2 | 90% | 0.54 (XLV) | 0.54 correlated to XLV |
| GILD | 83 | $880M | 25% | 217.6 | 89% | 0.54 (XLV) | 0.54 correlated to XLV |
| MRNA | 83 | $2.8B | 81% | 217.9 | 91% | 0.37 (XLV) | 0.37 correlated to XLV |
| TJX | 83 | $1.0B | 23% | 220.2 | 88% | 0.52 (XLF) | 0.52 correlated to XLF |
| MO | 83 | $546M | 22% | 218.2 | 91% | 0.53 (XLP) | 0.53 correlated to XLP |
| PM | 83 | $952M | 24% | 218.9 | 88% | 0.54 (XLP) | 0.54 correlated to XLP |
| KHC | 83 | $347M | 24% | 219.4 | 96% | 0.60 (XLP) | 0.60 correlated to XLP |
| YUM | 83 | $330M | 21% | 218.6 | 89% | 0.51 (XLP) | 0.51 correlated to XLP |
| DE | 83 | $805M | 30% | 219.0 | 90% | 0.59 (XLI) | 0.59 correlated to XLI |
| RTX | 83 | $860M | 24% | 217.7 | 87% | 0.54 (XLI) | 0.54 correlated to XLI |
| MMM | 83 | $543M | 29% | 217.3 | 91% | 0.60 (DIA) | 0.60 correlated to DIA |
| NEM | 83 | $699M | 40% | 220.6 | 90% | 0.71 (GLD) | 0.71 correlated to GLD |
| SHW | 83 | $592M | 28% | 217.8 | 89% | 0.59 (DIA) | 0.59 correlated to DIA |
| PSA | 83 | $263M | 24% | 218.9 | 89% | 0.52 (XLP) | 0.52 correlated to XLP |
| BNB-USD | 83 | $892.6B | 47% | 204.4 | 92% | 0.74 (ADA-USD) | 0.74 correlated to ADA-USD |
| META | 82 | $11.7B | 46% | 219.5 | 88% | 0.80 (XLC) | watched |
| TXN | 82 | $1.9B | 35% | 219.0 | 88% | 0.72 (SMH) | 0.72 correlated to SMH |
| NXPI | 82 | $1.0B | 43% | 220.4 | 89% | 0.77 (SMH) | 0.77 correlated to SMH |
| CDNS | 82 | $704M | 38% | 219.0 | 89% | 0.73 (XLK) | 0.73 correlated to XLK |
| PLTR | 82 | $3.9B | 66% | 219.6 | 92% | 0.59 (QQQ) | 0.59 correlated to QQQ |
| HOOD | 82 | $1.8B | 68% | 217.9 | 93% | 0.60 (IWM) | 0.60 correlated to IWM |
| CB | 82 | $527M | 20% | 217.8 | 89% | 0.55 (XLF) | 0.55 correlated to XLF |
| TRV | 82 | $544M | 22% | 218.8 | 88% | 0.54 (XLF) | 0.54 correlated to XLF |
| MRK | 82 | $1.3B | 24% | 217.6 | 89% | 0.60 (XLV) | 0.60 correlated to XLV |
| DHR | 82 | $812M | 29% | 219.1 | 89% | 0.64 (XLV) | 0.64 correlated to XLV |
| AMGN | 82 | $1.1B | 25% | 218.6 | 89% | 0.61 (XLV) | 0.61 correlated to XLV |
| SYK | 82 | $775M | 26% | 218.8 | 90% | 0.61 (XLV) | 0.61 correlated to XLV |
| MDT | 82 | $946M | 23% | 218.0 | 88% | 0.56 (XLV) | 0.56 correlated to XLV |
| LOW | 82 | $663M | 27% | 217.7 | 88% | 0.61 (DIA) | 0.61 correlated to DIA |
| SLB | 82 | $561M | 37% | 220.2 | 92% | 0.77 (XLE) | 0.77 correlated to XLE |
| PLD | 82 | $456M | 27% | 217.2 | 89% | 0.60 (IWM) | 0.60 correlated to IWM |
| XLU | 82 | $1.1B | 17% | 219.3 | 97% | 0.56 (XLP) | **watched, failing** |
| JETS | 82 | $101M | 32% | 220.2 | 95% | 0.74 (IWM) | 0.74 correlated to IWM |
| EWY | 82 | $2.3B | 36% | 222.4 | 88% | 0.70 (SMH) | 0.70 correlated to SMH |
| GLD | 82 | $3.1B | 20% | 220.9 | 88% | 0.51 (GC=F) | watched |
| SLV | 82 | $906M | 39% | 222.5 | 94% | 0.80 (GLD) | 0.80 correlated to GLD |
| GDXJ | 82 | $453M | 44% | 221.8 | 90% | 0.82 (GLD) | 0.82 correlated to GLD |
| ARKK | 82 | $404M | 47% | 220.0 | 93% | 0.81 (IWM) | 0.81 correlated to IWM |
| HYPE-USD | 82 | $0M | 68% | 172.4 | 93% | 0.59 (ETH-USD) | **watched, failing** |
| GC=F | 82 | $660M | 20% | 218.0 | 87% | 0.51 (GLD) | watched |
| ADI | 81 | $1.5B | 37% | 218.3 | 89% | 0.79 (SMH) | 0.79 correlated to SMH |
| SHOP | 81 | $1.1B | 67% | 218.8 | 91% | 0.63 (XLY) | 0.63 correlated to XLY |
| NET | 81 | $1.1B | 70% | 220.3 | 90% | 0.60 (QQQ) | 0.60 correlated to QQQ |
| MDB | 81 | $505M | 72% | 219.0 | 90% | 0.55 (QQQ) | 0.55 correlated to QQQ |
| SPGI | 81 | $668M | 26% | 218.2 | 88% | 0.61 (XLF) | 0.61 correlated to XLF |
| TFC | 81 | $364M | 32% | 216.7 | 94% | 0.76 (XLF) | 0.76 correlated to XLF |
| ABBV | 81 | $1.4B | 24% | 217.5 | 88% | 0.60 (XLV) | 0.60 correlated to XLV |
| TMO | 81 | $1.4B | 28% | 218.5 | 89% | 0.65 (XLV) | 0.65 correlated to XLV |
| ABT | 81 | $853M | 23% | 217.9 | 89% | 0.61 (XLV) | 0.61 correlated to XLV |
| WMT | 81 | $2.5B | 23% | 219.5 | 90% | 0.61 (XLP) | 0.61 correlated to XLP |
| HD | 81 | $1.5B | 25% | 218.2 | 88% | 0.64 (DIA) | 0.64 correlated to DIA |
| GIS | 81 | $303M | 23% | 218.6 | 90% | 0.62 (XLP) | 0.62 correlated to XLP |
| CAT | 81 | $2.0B | 33% | 217.8 | 87% | 0.74 (XLI) | 0.74 correlated to XLI |
| GD | 81 | $417M | 21% | 215.6 | 89% | 0.58 (XLI) | 0.58 correlated to XLI |
| GE | 81 | $1.4B | 31% | 218.3 | 89% | 0.69 (XLI) | 0.69 correlated to XLI |
| UNP | 81 | $757M | 23% | 218.1 | 89% | 0.62 (XLI) | 0.62 correlated to XLI |
| CSX | 81 | $503M | 24% | 217.7 | 93% | 0.64 (XLI) | 0.64 correlated to XLI |
| NSC | 81 | $310M | 25% | 217.8 | 88% | 0.64 (XLI) | 0.64 correlated to XLI |
| ETN | 81 | $963M | 34% | 219.8 | 87% | 0.73 (XLI) | 0.73 correlated to XLI |
| VLO | 81 | $1.1B | 37% | 218.4 | 87% | 0.75 (XLE) | 0.75 correlated to XLE |
| OXY | 81 | $519M | 37% | 219.6 | 91% | 0.82 (XLE) | 0.82 correlated to XLE |
| HAL | 81 | $311M | 39% | 219.4 | 94% | 0.84 (XLE) | 0.84 correlated to XLE |
| LIN | 81 | $998M | 21% | 219.1 | 88% | 0.58 (DIA) | 0.58 correlated to DIA |
| SPG | 81 | $247M | 26% | 219.2 | 88% | 0.64 (IWM) | 0.64 correlated to IWM |
| O | 81 | $414M | 19% | 218.6 | 89% | 0.58 (XLU) | 0.58 correlated to XLU |
| XBI | 81 | $1.3B | 33% | 218.3 | 89% | 0.73 (IWM) | 0.73 correlated to IWM |
| XME | 81 | $148M | 33% | 220.9 | 88% | 0.72 (IWM) | 0.72 correlated to IWM |
| ITB | 81 | $211M | 30% | 219.4 | 89% | 0.70 (IWM) | 0.70 correlated to IWM |
| GDX | 81 | $1.8B | 39% | 222.1 | 91% | 0.83 (GLD) | 0.83 correlated to GLD |
| BTC-USD | 81 | $0M | 40% | 196.9 | 90% | 0.83 (ETH-USD) | watched |
| LTC-USD | 81 | $0M | 59% | 196.4 | 96% | 0.77 (ADA-USD) | watched |
| BCH-USD | 81 | $0M | 69% | 197.2 | 93% | 0.64 (BTC-USD) | 0.64 correlated to BTC-USD |
| AAPL | 80 | $13.1B | 28% | 221.4 | 87% | 0.70 (SPY) | watched |
| MSFT | 80 | $11.6B | 28% | 219.6 | 87% | 0.70 (QQQ) | watched |
| NVDA | 80 | $27.5B | 53% | 219.8 | 91% | 0.84 (SMH) | watched |
| AMZN | 80 | $9.5B | 37% | 221.0 | 88% | 0.80 (XLY) | watched |
| GOOGL | 80 | $9.1B | 33% | 219.1 | 88% | 0.75 (XLC) | watched |
| TSLA | 80 | $12.7B | 60% | 220.2 | 89% | 0.76 (XLY) | watched |
| KLAC | 80 | $1.8B | 49% | 219.0 | 93% | 0.88 (SMH) | 0.88 correlated to SMH |
| PARA | 80 | $0M | 169% | 212.0 | 84% | 0.10 (SMH) | 0.10 correlated to SMH |
| COF | 80 | $748M | 35% | 218.1 | 88% | 0.78 (XLF) | 0.78 correlated to XLF |
| USB | 80 | $415M | 30% | 218.1 | 92% | 0.76 (XLF) | 0.76 correlated to XLF |
| AIG | 80 | $309M | 26% | 218.1 | 90% | 0.69 (XLF) | 0.69 correlated to XLF |
| JNJ | 80 | $2.0B | 18% | 219.9 | 87% | 0.61 (XLV) | 0.61 correlated to XLV |
| COST | 80 | $2.2B | 23% | 217.5 | 88% | 0.63 (XLP) | 0.63 correlated to XLP |
| MCD | 80 | $1.3B | 18% | 218.1 | 87% | 0.61 (XLP) | 0.61 correlated to XLP |
| KMB | 80 | $561M | 22% | 217.4 | 88% | 0.64 (XLP) | 0.64 correlated to XLP |
| MPC | 80 | $918M | 34% | 219.2 | 86% | 0.76 (XLE) | 0.76 correlated to XLE |
| DVN | 80 | $493M | 40% | 221.0 | 92% | 0.87 (XLE) | 0.87 correlated to XLE |
| XLRE | 80 | $307M | 19% | 217.9 | 97% | 0.66 (XLU) | 0.66 correlated to XLU |
| DBC | 80 | $24M | 19% | 221.6 | 94% | 0.65 (XLE) | 0.65 correlated to XLE |
| ETH-USD | 80 | $0M | 56% | 198.8 | 91% | 0.83 (BTC-USD) | watched |
| AMD | 79 | $13.8B | 60% | 220.0 | 88% | 0.81 (SMH) | watched |
| MU | 79 | $24.2B | 60% | 221.0 | 88% | 0.79 (SMH) | 0.79 correlated to SMH |
| AMAT | 79 | $2.8B | 49% | 219.8 | 87% | 0.88 (SMH) | 0.88 correlated to SMH |
| LRCX | 79 | $2.6B | 52% | 219.0 | 90% | 0.89 (SMH) | 0.89 correlated to SMH |
| WFC | 79 | $1.0B | 29% | 218.8 | 89% | 0.80 (XLF) | 0.80 correlated to XLF |
| GS | 79 | $1.9B | 29% | 219.6 | 87% | 0.77 (XLF) | 0.77 correlated to XLF |
| MS | 79 | $1.1B | 29% | 218.7 | 88% | 0.79 (XLF) | 0.79 correlated to XLF |
| C | 79 | $1.2B | 30% | 218.1 | 89% | 0.78 (XLF) | 0.78 correlated to XLF |
| BLK | 79 | $648M | 27% | 221.1 | 88% | 0.77 (XLF) | 0.77 correlated to XLF |
| AXP | 79 | $908M | 29% | 221.0 | 88% | 0.80 (XLF) | 0.80 correlated to XLF |
| V | 79 | $2.4B | 22% | 217.5 | 89% | 0.69 (XLF) | 0.69 correlated to XLF |
| MA | 79 | $1.7B | 23% | 218.7 | 88% | 0.71 (XLF) | 0.71 correlated to XLF |
| HON | 79 | $576M | 23% | 218.1 | 89% | 0.69 (XLI) | 0.69 correlated to XLI |
| EMR | 79 | $433M | 28% | 218.6 | 88% | 0.78 (XLI) | 0.78 correlated to XLI |
| PSX | 79 | $786M | 33% | 220.6 | 87% | 0.80 (XLE) | 0.80 correlated to XLE |
| NEE | 79 | $961M | 27% | 217.6 | 89% | 0.76 (XLU) | 0.76 correlated to XLU |
| SRE | 79 | $286M | 23% | 218.2 | 90% | 0.72 (XLU) | 0.72 correlated to XLU |
| XHB | 79 | $185M | 29% | 220.4 | 89% | 0.78 (IWM) | 0.78 correlated to IWM |
| KRE | 79 | $1.1B | 29% | 218.4 | 91% | 0.78 (XLF) | 0.78 correlated to XLF |
| DOT-USD | 79 | $0M | 70% | 198.1 | 97% | 0.76 (AVAX-USD) | watched |
| JUP-USD | 79 | $0M | 1027% | 200.7 | 72% | 0.08 (XLV) | **watched, failing** |
| MRVL | 78 | $4.6B | 67% | 219.3 | 90% | 0.80 (SMH) | 0.80 correlated to SMH |
| SMCI | 78 | $1.2B | 90% | 219.0 | 95% | 0.52 (SMH) | 0.52 correlated to SMH |
| BAC | 78 | $1.9B | 27% | 219.8 | 92% | 0.84 (XLF) | 0.84 correlated to XLF |
| PNC | 78 | $417M | 27% | 217.7 | 88% | 0.80 (XLF) | 0.80 correlated to XLF |
| MET | 78 | $304M | 25% | 218.7 | 89% | 0.80 (XLF) | 0.80 correlated to XLF |
| PRU | 78 | $184M | 26% | 218.3 | 89% | 0.82 (XLF) | 0.82 correlated to XLF |
| MDLZ | 78 | $475M | 21% | 217.8 | 88% | 0.75 (XLP) | 0.75 correlated to XLP |
| PH | 78 | $565M | 29% | 218.4 | 87% | 0.82 (XLI) | 0.82 correlated to XLI |
| ITW | 78 | $318M | 22% | 219.5 | 89% | 0.75 (XLI) | 0.75 correlated to XLI |
| EOG | 78 | $446M | 32% | 219.5 | 89% | 0.89 (XLE) | 0.89 correlated to XLE |
| D | 78 | $295M | 23% | 217.3 | 90% | 0.75 (XLU) | 0.75 correlated to XLU |
| EXC | 78 | $302M | 21% | 218.3 | 94% | 0.76 (XLU) | 0.76 correlated to XLU |
| XLV | 78 | $1.6B | 16% | 219.4 | 89% | 0.70 (DIA) | **watched, failing** |
| XLP | 78 | $1.2B | 14% | 220.7 | 88% | 0.63 (XLV) | **watched, failing** |
| SMH | 78 | $4.5B | 39% | 220.9 | 87% | 0.93 (XLK) | watched |
| SOXX | 78 | $4.9B | 41% | 221.0 | 92% | 0.99 (SMH) | 0.99 correlated to SMH |
| IBB | 78 | $383M | 23% | 218.8 | 89% | 0.74 (XLV) | 0.74 correlated to XLV |
| XRT | 78 | $318M | 27% | 221.1 | 89% | 0.82 (IWM) | 0.82 correlated to IWM |
| EEM | 78 | $1.4B | 21% | 223.0 | 91% | 0.74 (SMH) | 0.74 correlated to SMH |
| EWJ | 78 | $372M | 19% | 222.4 | 89% | 0.72 (SPY) | 0.72 correlated to SPY |
| SOL-USD | 78 | $0M | 63% | 194.5 | 92% | 0.82 (ADA-USD) | watched |
| XRP-USD | 78 | $0M | 65% | 197.7 | 97% | 0.84 (ADA-USD) | watched |
| ADA-USD | 78 | $0M | 60% | 174.1 | 91% | 0.85 (DOGE-USD) | **watched, failing** |
| AVAX-USD | 78 | $0M | 73% | 197.8 | 98% | 0.78 (LINK-USD) | watched |
| LINK-USD | 78 | $0M | 69% | 198.9 | 98% | 0.80 (ADA-USD) | watched |
| ATOM-USD | 78 | $41M | 71% | 204.3 | 98% | 0.79 (DOT-USD) | 0.79 correlated to DOT-USD |
| XLM-USD | 78 | $20M | 68% | 205.3 | 91% | 0.75 (XRP-USD) | 0.75 correlated to XRP-USD |
| ETC-USD | 78 | $217M | 69% | 204.4 | 98% | 0.82 (ETH-USD) | 0.82 correlated to ETH-USD |
| ALGO-USD | 78 | $6M | 75% | 205.2 | 91% | 0.71 (AVAX-USD) | 0.71 correlated to AVAX-USD |
| ICP-USD | 78 | $118M | 82% | 205.0 | 98% | 0.65 (AVAX-USD) | 0.65 correlated to AVAX-USD |
| HBAR-USD | 78 | $4M | 78% | 204.4 | 90% | 0.66 (LINK-USD) | 0.66 correlated to LINK-USD |
| EGLD-USD | 78 | $16M | 73% | 203.6 | 97% | 0.75 (DOT-USD) | 0.75 correlated to DOT-USD |
| ARM | 77 | $1.1B | 76% | 212.1 | 90% | 0.70 (SMH) | 0.70 correlated to SMH |
| COIN | 77 | $1.3B | 87% | 220.0 | 90% | 0.57 (IWM) | 0.57 correlated to IWM |
| PG | 77 | $1.5B | 19% | 218.7 | 89% | 0.78 (XLP) | 0.78 correlated to XLP |
| PEP | 77 | $1.2B | 19% | 218.6 | 88% | 0.75 (XLP) | 0.75 correlated to XLP |
| CL | 77 | $471M | 19% | 218.2 | 88% | 0.74 (XLP) | 0.74 correlated to XLP |
| COP | 77 | $825M | 33% | 220.6 | 88% | 0.91 (XLE) | 0.91 correlated to XLE |
| XEL | 77 | $508M | 21% | 217.5 | 89% | 0.78 (XLU) | 0.78 correlated to XLU |
| ED | 77 | $246M | 19% | 219.5 | 89% | 0.75 (XLU) | 0.75 correlated to XLU |
| XLY | 77 | $784M | 24% | 221.0 | 93% | 0.87 (SPY) | watched |
| XLC | 77 | $685M | 21% | 219.6 | 90% | 0.81 (SPY) | watched |
| XLB | 77 | $551M | 19% | 220.2 | 96% | 0.81 (XLI) | 0.81 correlated to XLI |
| XOP | 77 | $501M | 33% | 221.6 | 89% | 0.94 (XLE) | 0.94 correlated to XLE |
| VGK | 77 | $192M | 18% | 223.8 | 87% | 0.75 (SPY) | 0.75 correlated to SPY |
| VIXY | 77 | $48M | 69% | 218.6 | 88% | 0.78 (SPY) | 0.78 correlated to SPY |
| MTUM | 77 | $276M | 23% | 220.4 | 95% | 0.87 (XLK) | 0.87 correlated to XLK |
| VET-USD | 77 | $0M | 71% | 204.5 | 88% | 0.78 (DOT-USD) | 0.78 correlated to DOT-USD |
| AXS-USD | 77 | $12M | 84% | 204.7 | 98% | 0.70 (DOT-USD) | 0.70 correlated to DOT-USD |
| 1INCH-USD | 77 | $0M | 70% | 204.6 | 90% | 0.80 (ADA-USD) | 0.80 correlated to ADA-USD |
| GOOG | 76 | $6.0B | 33% | 219.0 | 89% | 1.00 (GOOGL) | 1.00 correlated to GOOGL |
| JPM | 76 | $2.3B | 25% | 219.2 | 86% | 0.84 (XLF) | 0.84 correlated to XLF |
| XOM | 76 | $2.1B | 27% | 220.8 | 89% | 0.92 (XLE) | 0.92 correlated to XLE |
| CVX | 76 | $1.7B | 25% | 220.8 | 88% | 0.91 (XLE) | 0.91 correlated to XLE |
| DUK | 76 | $498M | 18% | 219.0 | 88% | 0.81 (XLU) | 0.81 correlated to XLU |
| SO | 76 | $544M | 19% | 218.6 | 88% | 0.81 (XLU) | 0.81 correlated to XLU |
| AEP | 76 | $436M | 20% | 218.6 | 88% | 0.82 (XLU) | 0.82 correlated to XLU |
| IWM | 76 | $6.8B | 22% | 220.7 | 88% | 0.85 (SPY) | watched |
| UNI-USD | 76 | $0M | 85% | 197.5 | 98% | 0.70 (ETH-USD) | 0.70 correlated to ETH-USD |
| RUNE-USD | 76 | $3M | 93% | 205.0 | 96% | 0.63 (LINK-USD) | 0.63 correlated to LINK-USD |
| AAVE-USD | 76 | $0M | 78% | 198.1 | 93% | 0.76 (ETH-USD) | 0.76 correlated to ETH-USD |
| GRT-USD | 76 | $0M | 78% | 198.0 | 90% | 0.76 (DOT-USD) | 0.76 correlated to DOT-USD |
| SAND-USD | 76 | $1M | 83% | 204.3 | 92% | 0.72 (DOT-USD) | 0.72 correlated to DOT-USD |
| MANA-USD | 76 | $1M | 77% | 204.7 | 91% | 0.78 (DOT-USD) | 0.78 correlated to DOT-USD |
| THETA-USD | 76 | $1M | 80% | 204.2 | 95% | 0.76 (DOT-USD) | 0.76 correlated to DOT-USD |
| XLK | 75 | $1.8B | 27% | 220.8 | 90% | 0.97 (QQQ) | watched |
| XLF | 75 | $2.0B | 18% | 220.3 | 90% | 0.87 (DIA) | watched |
| VLUE | 75 | $92M | 19% | 219.0 | 87% | 0.85 (SPY) | 0.85 correlated to SPY |
| DOGE-USD | 75 | $0M | 74% | 198.5 | 92% | 0.85 (ADA-USD) | watched |
| NEAR-USD | 75 | $2.7B | 90% | 205.0 | 98% | 0.74 (DOT-USD) | 0.74 correlated to DOT-USD |
| CRV-USD | 75 | $0M | 86% | 196.7 | 92% | 0.70 (LINK-USD) | 0.70 correlated to LINK-USD |
| QQQ | 74 | $26.7B | 24% | 220.7 | 85% | 0.97 (XLK) | watched |
| XLI | 74 | $1.4B | 18% | 219.8 | 86% | 0.87 (DIA) | **watched, failing** |
| IWF | 74 | $723M | 23% | 222.2 | 89% | 0.98 (QQQ) | 0.98 correlated to QQQ |
| INJ-USD | 74 | $805M | 93% | 205.0 | 98% | 0.75 (AVAX-USD) | 0.75 correlated to AVAX-USD |
| SEI-USD | 74 | $1M | 89% | 201.2 | 89% | 0.73 (ADA-USD) | 0.73 correlated to ADA-USD |
| SNX-USD | 74 | $1M | 94% | 204.3 | 95% | 0.70 (ETH-USD) | 0.70 correlated to ETH-USD |
| ENS-USD | 74 | $49M | 88% | 204.2 | 98% | 0.81 (ADA-USD) | 0.81 correlated to ADA-USD |
| DYDX-USD | 74 | $0M | 93% | 203.9 | 95% | 0.71 (DOT-USD) | 0.71 correlated to DOT-USD |
| DIA | 73 | $1.6B | 15% | 219.3 | 86% | 0.91 (SPY) | **watched, failing** |
| MDY | 73 | $460M | 20% | 221.5 | 88% | 0.96 (IWM) | 0.96 correlated to IWM |
| SPY | 72 | $34.2B | 18% | 221.7 | 84% | 0.95 (QQQ) | **watched, failing** |
| KAS-USD | 71 | $0M | 109% | 204.1 | 89% | 0.64 (SOL-USD) | 0.64 correlated to SOL-USD |
| UVXY | 69 | $158M | 101% | 220.4 | 86% | 0.78 (SPY) | 0.78 correlated to SPY |
| SHIB-USD | 63 | $0M | 73% | 194.6 | 7% | 0.82 (DOGE-USD) | 0.82 correlated to DOGE-USD |
| PEPE-USD | 59 | $0M | 87% | 187.4 | 3% | 0.85 (DOGE-USD) | 0.85 correlated to DOGE-USD |

---

_The candidate pool is a committed snapshot in `server/candidates/`, edit it freely. Being a snapshot of today's liquid names, it is itself survivorship-biased — it contains what survived to be listed — so treat it as a starting universe rather than an unbiased one. Nothing here places a trade or edits a watchlist; adding a symbol is still your call._
