# Polymarket 5m/15m Alpha, CLOB Slippage & Kalshi Arbitrage API (x402)

Zero-API-key, pay-per-request prediction market intelligence for autonomous trading bots and AI agents (**Claude Code**, **Cursor**, **OpenClaw**, **Coinbase AgentKit**). Powered by **x402 v2 (USDC on Base)** — no accounts, no subscriptions, no rate-limit keys.

- **Base URL:** `https://polymarket-intel-x402.injured187.workers.dev`
- **Health & Discovery:** `GET /health` · `GET /.well-known/x402.json`
- **Network:** Base Mainnet (`eip155:8453`) · **Asset:** USDC · **Provider:** SK Data Labs

## Tools & Pricing

| Endpoint | Price (USDC) | What It Returns |
|---|---:|---|
| `GET /v1/polymarket/alpha-movers` | **$0.005** | Top liquid Polymarket markets enriched with **1-minute CLOB candles** (`priceChange5mPct`, `priceChange15mPct`, `range60mPct`), volume-to-liquidity ratio, and `FLASH_SPIKE_5M` / `WHALE_ACCUMULATION` signals. |
| `GET /v1/polymarket/orderbook-edge` | **$0.005** | Live Polymarket CLOB L2 orderbook depth, buy/sell wall imbalance (`-1..+1`), spread in bps, 5m/15m/60m tape, and exact **$500 / $2,500 USDC slippage simulation**. |
| `GET /v1/prediction-markets/arbitrage` | **$0.010** | Real-time **Polymarket vs. Kalshi** cross-exchange arbitrage scanner (`YES + NO < $1.00` risk-free arb detection + probability divergence). |

*Fail-safe settlement: if an upstream exchange API is unavailable, on-chain payment settlement is never executed and the agent is not charged.*

## Quick Start (Coinbase Agentic Wallet / `awal`)

```bash
# 1. Scan 5-minute flash probability spikes ($0.005)
npx awal@latest x402 pay "https://polymarket-intel-x402.injured187.workers.dev/v1/polymarket/alpha-movers?sortBy=momentum5m&limit=10"

# 2. Inspect L2 orderbook walls & $500/$2,500 slippage ($0.005)
npx awal@latest x402 pay "https://polymarket-intel-x402.injured187.workers.dev/v1/polymarket/orderbook-edge?query=bitcoin"

# 3. Scan Polymarket vs Kalshi arbitrage spreads ($0.01)
npx awal@latest x402 pay "https://polymarket-intel-x402.injured187.workers.dev/v1/prediction-markets/arbitrage?minEdgePct=1.5"
```

## Install as an AI Agent Skill (Claude Code, Cursor, Codex, OpenClaw)

```bash
npx skills add Stayfinmatch/polymarket-intel-x402
```

## More Data Tools by SK Data Labs
- **25+ Zero-Proxy European & UK B2B Registry Scrapers (Apify Store):** https://apify.com/skdatalabs
- **Full Registry Catalog:** https://stayfinmatch.github.io/european-b2b-directory-scrapers/
g: https://stayfinmatch.github.io/european-b2b-directory-scrapers/[readme.md](https://github.com/user-attachments/files/35912909/readme.md)
