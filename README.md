# PM Crypto Prediction Market Bot

PM Crypto Prediction Market Bot is a third-party automated trading and risk-monitoring project for crypto price-based prediction markets.

The project is designed for short-duration BTC, ETH, SOL, and other liquid crypto markets where stale or manipulated price inputs can create execution risk. The initial integration target is an offchain Rust backend that consumes low-latency, timestamped market data, maintains a local price cache, and runs risk checks before submitting orders to a prediction market CLOB.

This project is not affiliated with Polymarket, Chainlink, or any market operator. It is intended as an independent research and execution-risk system.

## Intended Use Case

- Offchain trading signal generation for crypto price prediction markets
- Price validation before order submission
- Stale-price protection for short-duration markets
- Risk checks around market cutoffs and settlement thresholds
- Internal monitoring of BTC/USD, ETH/USD, SOL/USD, and other major crypto pairs

## Chainlink Data Streams Integration Target

The preferred market data source is Chainlink Data Streams because it provides low-latency market data that can be consumed offchain and, when needed, verified onchain.

Planned integration path:

1. Request Chainlink Data Streams testnet access.
2. Discuss mainnet access, pricing, stream IDs, rate limits, and subscription options.
3. Consume reports through WebSocket for low-latency updates.
4. Use REST as a fallback path for latest-report retrieval and recovery.
5. Decode reports with the Rust SDK where possible.
6. Keep API credentials in environment variables and never commit secrets.

Requested streams:

- BTC/USD
- ETH/USD
- SOL/USD
- Additional liquid crypto pairs as strategy coverage expands

## Proposed Runtime Architecture

```text
Chainlink Data Streams WebSocket
        |
        v
Local price cache
        |
        v
Timestamp, staleness, bid/ask, and mid-price validation
        |
        v
Prediction market threshold and risk checks
        |
        v
Polymarket CLOB order submission
        |
        v
Fill, position, and exposure monitoring
```

## Access Request Summary

The initial request to Chainlink is for testnet access first, followed by mainnet pricing and subscription discussion.

Important points for the application:

- The project is a third-party trading and risk-monitoring tool.
- Data is used internally for signal generation and execution-risk checks.
- Chainlink data will not be publicly redistributed.
- WebSocket access is preferred, with REST as fallback.
- Rust backend integration is preferred.

## Security Notes

API keys and secrets must be stored outside source control:

```bash
export CHAINLINK_API_KEY="your_api_key"
export CHAINLINK_API_SECRET="your_api_secret"
```

Production servers should keep system time synchronized because Chainlink Data Streams authentication depends on closely synchronized request timestamps.

Example Ubuntu setup:

```bash
sudo apt update
sudo apt install -y chrony
sudo systemctl enable --now chrony
chronyc tracking
```

## References

- Chainlink Data Streams docs: https://docs.chain.link/data-streams
- Chainlink Data Streams billing: https://docs.chain.link/data-streams/billing
- Chainlink Data Streams authentication: https://docs.chain.link/data-streams/reference/data-streams-api/authentication
- Chainlink Data Streams REST API: https://docs.chain.link/data-streams/reference/data-streams-api/interface-api
- Chainlink Data Streams WebSocket API: https://docs.chain.link/data-streams/reference/data-streams-api/interface-ws
