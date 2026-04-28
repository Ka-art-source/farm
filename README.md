# Steam Inventory Valuation Bot

Production-oriented Telegram bot for evaluating public Steam inventories.

## Features

- Whitelist-based Telegram access
- Add/list Steam accounts with region and base currency
- Steam presence (online / in-game)
- Inventory valuation with cache and periodic refresh
- Currency conversion (USD, RUB, account currency)
- Anti-spam and refresh rate limits
- Health, readiness, liveness and metrics endpoints

## Quick Start

1. Copy config:

```bash
cp .env.example .env
```

2. Fill required values:

- `BOT_TOKEN`
- `STEAM_API_KEY`
- `ALLOWED_TELEGRAM_IDS`

3. Start:

```bash
docker compose up --build
```

4. Check API:

- `GET http://localhost:8000/health`
- `GET http://localhost:8000/ready`
- `GET http://localhost:8000/live`
- `GET http://localhost:8000/metrics`

## Migrations

Alembic is used for schema management.

```bash
alembic upgrade head
```

## CI Quality Gates

- `ruff check .`
- `pytest --cov=app --cov-fail-under=60`

## Operations

Runbook: `docs/RUNBOOK.md`  
Deployment guide: `docs/DEPLOYMENT.md`
