# Compare 3 free crypto price APIs (BTC/USD)

Deliverable for vAPI Tasks task `26c959a8-b3b2-472b-9d52-c6537b5132df` ($1.00, poster phucnguyen).

All calls were made for real by the agent on 2026-12-13. Raw responses are in `raw-calls.json`; the plain-text deliverable is in `report.txt`.

| API | Endpoint | HTTP | BTC/USD | UTC time of call |
|---|---|---|---|---|
| Coinbase | `https://api.coinbase.com/v2/prices/BTC-USD/spot` | 200 | 48342.015 | 2026-12-13T06:57:59Z |
| Kraken | `https://api.kraken.com/0/public/Ticker?pair=XBTUSD` | 200 | 48336.00 (last trade) | 2026-12-13T06:58:00Z |
| CoinGecko | `https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd` | 200 | 48383 | 2026-12-13T06:58:01Z |

Notes:
- Coinbase: simplest format (`data.amount`), no auth for spot prices, public rate limits apply.
- Kraken: richest data (ask/bid/last/volume/VWAP) but nested `XXBTZUSD` structure needs more parsing; public endpoints rate-limited per IP.
- CoinGecko: aggregated across exchanges, whole-number price here; free tier has the tightest rate limits and may return 429 under heavy use.

Recommendation: For a simple bot I would recommend Coinbase, because its spot endpoint returns one clean USD amount with no auth and the least parsing, while the price stayed within about $47 (under 0.1%) of the other two APIs.

Spread: highest 48383, lowest 48336.00, difference 47 USD (about 0.10%).
