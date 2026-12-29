# Polymarket 5-minute "Up or Down" backtest (tick-level data)

Backtest Polymarket's 5-minute crypto **Up or Down** markets (Bitcoin, Ethereum, Solana, XRP, Dogecoin, BNB, Hyperliquid) on real tick-level order book and trade data.

This repo contains:

- `backtest_polymarket_5m.ipynb`: a short, runnable notebook. It loads the book, trades and window results, takes the book state at any second of each window, and backtests "buy the favourite at the best ask, hold to settlement" with Polymarket's taker fee for that date (`0.07 × p × (1 − p)` per share in October 2026; since 21 November it is 0.05 for BTC and 0.01 for the other coins).
- The `btc_*_2026-10-16` files: one real hour of **Bitcoin Up or Down** data (16 Oct 2026, 12:00–13:00 UTC, 12 windows) in Parquet and CSV:

| File | Rows | One row per |
|---|---|---|
| `btc_book_2026-10-16` | 22,634 | change to the top two bid/ask levels on Up or Down |
| `btc_trades_2026-10-16` | 17,904 | trade |
| `btc_windows_2026-10-16` | 12 | window: price to beat, final price, result, condition and token IDs |

Every row carries `window_start` (UTC) and `elapsed_ms` (milliseconds into the 5-minute window), so book, trades and results join in one line.

## Run it

```bash
pip install pandas pyarrow jupyter
jupyter notebook backtest_polymarket_5m.ipynb
```

## Example output (sample hour)

```
bets 8  win rate 75%  P&L $2.19  (10 shares a bet, fees included)
```

Twelve windows is a demo, not evidence. Use it to check the method, then run it on more days.

## How these markets work

Polymarket lists a new market every five minutes per coin, titled like *"Bitcoin Up or Down - October 16, 8:00PM-8:05PM ET"*, with slug `btc-updown-5m-<start unix seconds>`. Up pays $1 if the price at the end of the window is at or above the price at the start. Details: [settlement guide](https://poly5mcrypto.com/guides/polymarket-5-minute-market-settlement/), [order book explained](https://poly5mcrypto.com/guides/polymarket-order-book-explained/), [fees](https://poly5mcrypto.com/guides/polymarket-5-minute-fees/).

## No-code version

[Free browser backtester](https://poly5mcrypto.com/polymarket-backtester/) on BTC's last 7 days, and [live results for all seven coins](https://poly5mcrypto.com/polymarket-5m-results/).

## Free results dataset

How 231,439 windows settled across all seven coins since August 2026: [poly5mcrypto/polymarket-5m-results on Hugging Face](https://huggingface.co/datasets/poly5mcrypto/polymarket-5m-results).

## Full data

Daily files for all seven coins, every window, are at **[poly5mcrypto.com](https://poly5mcrypto.com)** (from £2.99/month per coin; BTC £3.99). Field definitions: [data dictionary](https://poly5mcrypto.com/data-dictionary/).

## Licence

Code: MIT. Sample data: free to use for research and evaluation with attribution to Poly5MCrypto; see [terms](https://poly5mcrypto.com/terms/#sample). Not affiliated with Polymarket. Not financial advice.
