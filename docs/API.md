# Public API / Öffentliche API

Base URL: `https://minerchainlist.com/api/v1`

The API exposes public directory data and observed metrics using read-only HTTPS GET requests. It is not a mining protocol, a wallet API, or a mechanism for publishing a pool.

## Endpoints

| Path | Example |
|---|---|
| `/coins` | [Coin directory](https://minerchainlist.com/api/v1/coins) |
| `/coins/{slug}` | [Bitcoin](https://minerchainlist.com/api/v1/coins/bitcoin) |
| `/coins/{slug}/metrics` | [Bitcoin historical metrics](https://minerchainlist.com/api/v1/coins/bitcoin/metrics) |
| `/pools` | [Pool directory](https://minerchainlist.com/api/v1/pools) |
| `/pools/{coinSlug}/{poolSlug}/metrics` | [MiningHashPool BTC history](https://minerchainlist.com/api/v1/pools/bitcoin/mininghashpool-btc/metrics) |
| `/spotlights` | [Public spotlights](https://minerchainlist.com/api/v1/spotlights) |
| `/markets/vmesh-usdt` | [VMESH market data](https://minerchainlist.com/api/v1/markets/vmesh-usdt) |

Use the slugs returned by the directory rather than guessing them. Examples were verified against the public service on 1 January 2027.

```sh
curl -fsS 'https://minerchainlist.com/api/v1/pools'
curl -fsS 'https://minerchainlist.com/api/v1/coins/bitcoin/metrics'
curl -fsS 'https://minerchainlist.com/api/v1/pools/bitcoin/mininghashpool-btc/metrics'
```

## Interpretation

Coin and pool listing endpoints return a `data` array and `generated_at`. Historical metrics expose time-stamped rows; each sample has its own `sampled_at`. Fields such as `pool_hashrate`, `network_hashrate`, `difficulty`, `miners`, `workers`, or `blocks_24h` can be `null` when unavailable. Numeric quantities may be returned as decimal strings; preserve their precision. Hashrate values use hashes per second.

Do not convert missing observations into zero, treat a stale sample as live, confuse workers with unique people, or interpret sponsored placement as a measured ranking. Verify the [data status](https://minerchainlist.com/status) for freshness. Poll responsibly and cache responses; do not generate unnecessary traffic.

## Betreiber / Operators

Use the [pool application](https://minerchainlist.com/submit/pool) or [coin application](https://minerchainlist.com/submit/coin) for listings. Supply public read-only metrics endpoints when available. External endpoints are reviewed; private-network addresses and credentials must never be supplied. Public API routes are read-only and do not approve submissions.

Use [Issues](https://github.com/ati1993de/MinerChainList/issues) for incorrect metrics, broken documented endpoints, and functional feedback.
