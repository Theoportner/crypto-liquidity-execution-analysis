# Crypto liquidity and execution costs

**Théo Portner** · Python · CCXT · pandas · Matplotlib

For a 100,000 USDT ETH purchase, OKX had the lowest simulated slippage, yet KuCoin offered the lowest estimated cost after fees. How can the ranking flip?

Slippage measures the distance from each venue’s own best quote. A buyer also cares about where that quote starts. The table compares each simulated fill with the same reference price.

## One recorded run

Estimated cost in basis points for a 100,000 USDT market buy, relative to the median of venue mid-prices.

| Pair | Kraken | KuCoin | OKX |
|---|---:|---:|---:|
| BTC/USDT | 41.6372 | 11.4805 | **11.0996** |
| ETH/USDT | 45.5132 | **13.1958** | 13.6595 |
| SOL/USDT | 45.2280 | 22.2900 | **16.0121** |

For ETH, OKX had 2.3708 bps of slippage versus 3.1926 on KuCoin. Both were assigned 10 bps in fees. KuCoin’s lower starting ask more than offset its higher slippage. Its final advantage was only 0.4637 bps. Sequential collection could affect a difference this small.

![Cost by venue](charts/cost.png)

## Design

- Nine spot books across Kraken, KuCoin and OKX. Six gross USDT notionals from 1,000 to 1 million, on both sides, yield 108 independent simulations.
- Each simulation walks visible price levels and partially consumes the last level as needed. A sell targets gross USDT proceeds. Base quantities can differ across venues.
- VWAP equals gross quote notional divided by filled base quantity. Slippage is measured against the best ask for buys and best bid for sells.
- For direction d (+1 buy, −1 sell), decimal quote-currency fee f and common benchmark B, effective price = VWAP × (1 + d × f). Cost in bps = 10,000 × d × (effective price / B − 1).
- Only full simulated fills enter rankings. A scenario needs at least two eligible venues for the win count. Tied venues each receive a win.

## Why fees matter

The illustrative taker rates were **40 bps for Kraken and 10 bps each for KuCoin and OKX**. These are scenario inputs, not verified account quotes. Of 108 simulations, 94 filled completely. Of 36 scenarios, four had only one eligible venue. The remaining 32 produced 34 first-place credits. KuCoin and OKX tied for both 1,000 USDT SOL directions. OKX earned 23 credits, KuCoin 11 and Kraken zero. Kraken nevertheless filled all 36 of its simulations within the displayed book. A 30 bp fee disadvantage can dominate small execution-price differences.

![Order size and buy slippage](charts/slippage.png)

## Run the study

Open [the Python notebook](Crypto_Liquidity_Execution_Analysis.ipynb) in Colab and run the cells in order. Alternatively, install dependencies with `pip install -r requirements.txt` in a Jupyter environment and skip the first install cell. No API credentials or orders are involved. Public API access varies by region. Check the collection report before comparing venues.

Section 9 reranks the same sample with equal 10 bp fees. Run it in the same session as sections 5–7. Its output is pending because the original session did not persist every venue’s VWAP. New live data will change the results. The included figures document the original run.

## Limits

BTC books were received about 6.5 seconds apart across venues. These are local receipt timestamps. Price moves can affect rankings. Each book contains up to 100 levels per side. Incomplete range coverage is flagged or omitted. Unfilled simulations indicate insufficient visible depth within that sample. The model excludes queue changes, latency, hidden liquidity and replenishment. The results describe one observation per venue and pair.

[Spreads](charts/spread.png) · [Cost components](charts/breakdown.png) · [First-place credits](charts/wins.png)
