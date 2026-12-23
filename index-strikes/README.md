# Index Strikes

Stock index options strike price recommendations based on historical volatility analysis.

A Home Assistant add-on that fetches daily OHLC data for major stock indices, calculates
rolling quantile-based strike prices, and presents an interactive dashboard with breach
detection and weekday volatility analysis.

## What it does

- **Daily strike prices** — calculates upper (call) and lower (put) boundaries from
  quantiles of historical returns (10/20/30-year and weekday bases), applied to the
  previous close; breach history uses a 30-day rolling window
- **Breach detection** — tracks intraday and close breaches against calculated strikes
- **Weekday volatility** — day-of-week return comparison (long-term history vs. recent days; default 20 years vs. 180 days)
- **Interactive dashboard** — per-index statistics tables, strike recommendations, and historical data
- **Home Assistant integration** — runs as a native add-on with ingress (optional sidebar entry)

## Supported indices

| Index | Ticker |
|-------|--------|
| DAX | `^GDAXI` |
| Nasdaq 100 | `^NDX` |
| S&P 500 | `^GSPC` |
| Euro Stoxx 50 | `^STOXX50E` |
| SMI | `^SSMI` |
| CAC 40 | `^FCHI` |

Additional indices can be added via the **Manage Indices** page using any Yahoo Finance
ticker — including futures symbols containing `=` (e.g. `GC=F` for Gold futures).

## Quick Start

### Home Assistant add-on

You need a PostgreSQL server that Home Assistant can reach. Create a user and a database on it:

```sql
CREATE USER index_strikes WITH PASSWORD 'your_secure_password_here';
CREATE DATABASE index_strikes OWNER index_strikes;
```

1. Go to **Settings → Apps → Install app → ⋮ → Repositories** (older Home Assistant versions,
   which call apps "add-ons": **Settings → Add-ons → Add-on Store → ⋮ → Repositories**)
2. Add: `https://github.com/Freakandi/ha-apps`
3. Install **Index Strikes**.
4. On the **Configuration** tab set `db_host`, `db_port` (default `5432`), `db_name` and
   `db_user` (default `index_strikes` for both) and `db_password`. Optional: `update_schedule`
   (daily update time, default `16:00`), `log_level` and `timezone`.
5. Start the add-on and click **Open Web UI**. To keep it in the sidebar, turn on
   **Show in sidebar** on the **Info** tab. The tables are created on the first start. If
   something fails, check the **Log** tab and see "Troubleshooting" in [DOCS.md](DOCS.md).

### Local development (Docker Compose)

This and the developer documents named below need a checkout of the source repository, which
is private.

```bash
cd docker
cp .env.example .env        # adjust APP_BIND_IP / APP_PORT as needed
docker compose up
```

The app is available at `http://${APP_BIND_IP}:${APP_PORT}`.

See `DEVELOPMENT.md` for the full developer workflow.

## Architecture

```
Browser  ──HTMX──▶  FastAPI (port 8099)
                       │
                  Jinja2 templates + Pico CSS
                       │
                  SQLAlchemy (async)  ──▶  PostgreSQL
                       │
                  APScheduler  ──▶  yfinance (daily fetch)
```

- **Backend:** Python 3.13, FastAPI, SQLAlchemy 2.x (async), Alembic, APScheduler
- **Frontend:** Jinja2 templates, HTMX, Pico CSS — no build step required
- **Database:** PostgreSQL (external); database `index_strikes`, no schema of its own
  (tables go to the first schema on the search path, normally `public`)
- **Data source:** Yahoo Finance via `yfinance` (daily fetch, ~30 years of history)
- **Deployment:** Docker container, HA add-on (aarch64 + amd64), ingress-ready

## Project structure

```
index_strikes/          # Python package — FastAPI app, models, services
  routers/              # API and page route handlers
  services/             # Business logic (statistics, strikes, market data)
  templates/            # Jinja2 HTML templates
  static/               # CSS, JS assets
alembic/                # Database migrations
tests/                  # pytest test suite
scripts/                # Utility scripts (dev, deploy, container helpers)
docker/                 # docker-compose.yml and .env.example for local dev
translations/           # HA add-on UI translations (en.yaml, de.yaml)
config.yaml             # HA add-on manifest
Dockerfile              # Container image definition
run.sh                  # HA add-on entrypoint (bashio)
```

## Technology stack

| Component | Technology |
|-----------|-----------|
| Language | Python 3.12+ |
| Web framework | FastAPI |
| ORM | SQLAlchemy 2.x (async) |
| Migrations | Alembic |
| Scheduler | APScheduler |
| Data source | yfinance |
| Templating | Jinja2 |
| UI interaction | HTMX |
| CSS | Pico CSS |
| Database | PostgreSQL |

## Documentation

Except for `DOCS.md` and the changelog, these files are in the private source repository.

| Document | Description |
|----------|-------------|
| [DOCS.md](DOCS.md) | HA add-on installation, configuration, and troubleshooting |
| `DEVELOPMENT.md` | Developer setup, workflow, Docker, migrations |
| `TESTING.md` | Test strategy, running tests, writing new tests |
| `DEPLOYMENT.md` | Docker, HA add-on, and Raspberry Pi deployment |
| `CONTRIBUTING.md` | Contribution workflow, code conventions, PR process |
| [CHANGELOG.md](CHANGELOG.md) | Version history |
| `DOCUMENTATION_MAINTENANCE.md` | Doc inventory and update triggers |

## License

All rights reserved. The add-on is published so that you can install and run it in Home Assistant;
no permission to modify or redistribute it is granted. Third-party components keep their own licenses.
