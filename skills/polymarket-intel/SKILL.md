[skill.md](https://github.com/user-attachments/files/35913445/skill.md)
---
name: polymarket-intel
description: Fetch real-time Polymarket 5m/15m intraday odds shifts, CLOB L2 orderbook depth & slippage ($500/$2500), and live Polymarket vs. Kalshi cross-exchange arbitrage spreads via x402 USDC micropayments ($0.005-$0.01, zero API keys).
---

# Polymarket & Kalshi Prediction Market Intelligence (x402)

Use this skill whenever the user or trading workflow needs live Polymarket momentum (`5m`, `15m`, `1h`, `24h`), L2 orderbook wall imbalance / slippage estimates, or cross-exchange arbitrage against Kalshi.

## Endpoints (Base Mainnet USDC via `npx awal@latest x402 pay`)

1. **Intraday 5m/15m Alpha & Whale Movers ($0.005 USDC)**
   ```bash
   npx awal@latest x402 pay "https://polymarket-intel-x402.injured187.workers.dev/v1/polymarket/alpha-movers?sortBy=momentum5m&minLiquidity=5000&limit=12"
   ```
   - `sortBy`: `momentum5m` | `momentum15m` | `momentum24h` | `volumeSpike` | `volume24h`
   - `query`: optional topic filter (`bitcoin`, `fed`, `ethereum`, etc.)

2. **CLOB L2 Orderbook Imbalance & Slippage Simulator ($0.005 USDC)**
   ```bash
   npx awal@latest x402 pay "https://polymarket-intel-x402.injured187.workers.dev/v1/polymarket/orderbook-edge?query=bitcoin"
   ```
   - Pass either `query=<keyword>` or exact `slug=<market-slug>`.

3. **Polymarket vs. Kalshi Cross-Exchange Arbitrage ($0.01 USDC)**
   ```bash
   npx awal@latest x402 pay "https://polymarket-intel-x402.injured187.workers.dev/v1/prediction-markets/arbitrage?minEdgePct=1.5&limit=15"
   ```
   - Flags `isRiskFreeArb: true` when `YES_ask + NO_ask < $1.00` across venues.
