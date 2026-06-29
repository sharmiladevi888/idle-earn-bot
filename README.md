# IDLE Protocol — Earnings Bot

> Standalone Python client that automates [IDLE Protocol](https://earnidle.com) — the Solana DePIN that pays you for idle resources.

## How It Works

IDLE Protocol routes your idle capacity (compute, agents, data, APIs, GPUs) to the highest-paying venue every 5 minutes on Solana. This bot:

1. Registers a resource (compute/agent/wallet)
2. Fetches live pricing from the backend
3. Submits inference or compute work
4. Reports earnings to the partner endpoint
5. Routes automatically every 5 min

## Quick Start

```bash
# Python
pip install aiohttp
python bot.py

# Or use the authentication link from the bot
```

## Architecture

```
src/
├── bot.py          — Main loop: health → register → price → submit → earn
├── config.ts       — API endpoints, wallet, privy config
├── auth.ts         — Privy OAuth (Solana wallet)
├── portfolio.ts    — Fetch available routes
├── metrics.ts      — Submit inference/compute events
└── index.ts        — Main farm loop
```

## API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| /health | GET | Backend status |
| /api/partner/register | POST | Register a resource |
| /api/partner/earnings | POST | Report earnings |
| /api/public/pricing | GET | Current route prices |
| /api/inference/submit | POST | Submit inference work |
| /v1/compute/fetch | GET | Fetch available compute |

## Event Flow

```
register → health → pricing → submit_earnings → fetch_compute → route
```

Each cycle: 5min (real-time), 0.5s (simulated). Earnings: $0.001-$0.05 per call.

## License

MIT
## How It Works

IDLE Protocol routes your idle capacity (compute, agents, data, APIs, GPUs) to the highest-paying venue every 5 minutes on Solana. This bot:

1. Registers a resource (compute/agent/wallet)
2. Fetches live pricing from the backend
3. Submits inference or compute work
4. Reports earnings to the partner endpoint
5. Routes automatically every 5 min

## Quick Start

```bash
# Python
pip install aiohttp
python bot.py

# Or use the authentication link from the bot
```

## Architecture

```
src/
├── bot.py          — Main loop: health → register → price → submit → earn
├── config.ts       — API endpoints, wallet, privy config
├── auth.ts         — Privy OAuth (Solana wallet)
├── portfolio.ts    — Fetch available routes
├── metrics.ts      — Submit inference/compute events
└── index.ts        — Main farm loop
```

## API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| /health | GET | Backend status |
| /api/partner/register | POST | Register a resource |
| /api/partner/earnings | POST | Report earnings |
| /api/public/pricing | GET | Current route prices |
| /api/inference/submit | POST | Submit inference work |
| /v1/compute/fetch | GET | Fetch available compute |

## Event Flow

```
register → health → pricing → submit_earnings → fetch_compute → route
```

Each cycle: 5min (real-time), 0.5s (simulated). Earnings: $0.001-$0.05 per call.

## License

MIT