# Index Strikes — Documentation

Stock index options strike price recommendations based on historical volatility analysis.

## What it does

Index Strikes fetches daily OHLC data for configured stock indices (DAX, Nasdaq100, S&P500, etc.)
from Yahoo Finance, calculates quantiles of historical daily returns over several periods,
and recommends option strike prices (call/put boundaries) for the current trading day.

The dashboard shows:
- **Strike prices today** — upper and lower strike boundaries based on 30Y, 20Y, and 10Y
  return quantiles plus a weekday-specific 10Y basis
- **Weekly strikes** — strike boundaries for the next weekly options expiry
  (exchange-calendar aware, expiry date can be overridden)
- **Statistics** — return statistics for 180D, 10Y, 20Y, and 30Y periods
  (daily and weekly returns)
- **Weekday volatility** — day-of-week comparison (long-term vs. recent history;
  default 20 years vs. 180 days, both configurable)
- **Breach history** — how often actual prices exceeded the calculated strikes
  (30-day rolling window)
- **Historical data table** — full history with breach highlights

## Installation

1. Add this repository to your Home Assistant add-on store:
   - Go to **Settings → Apps → Install app → ⋮ → Repositories** (older Home Assistant
     versions, which call apps "add-ons": **Settings → Add-ons → Add-on Store → ⋮ → Repositories**)
   - Add: `https://github.com/Freakandi/ha-apps`

2. Install the **Index Strikes** add-on.

3. Configure the add-on options (see below).

4. Start the add-on and click **Open Web UI**. To keep it in the sidebar, turn on
   **Show in sidebar** on the **Info** tab.

## Prerequisites

A PostgreSQL database accessible from your Home Assistant instance. See the
[PostgreSQL setup guide](#postgresql-setup) below.

## Configuration

| Option | Default | Description |
|--------|---------|-------------|
| `db_host` | `192.168.1.100` | PostgreSQL server hostname or IP |
| `db_port` | `5432` | PostgreSQL server port |
| `db_name` | `index_strikes` | Database name |
| `db_user` | `index_strikes` | Database username |
| `db_password` | *(required)* | Database password |
| `update_schedule` | `16:00` | Daily data update time (HH:MM, server local time) |
| `log_level` | `info` | Log verbosity: `debug`, `info`, `warning`, `error` |
| `timezone` | *(auto-detected)* | IANA timezone (e.g., `Europe/Berlin`). Fallback only: used if the timezone cannot be read from the HA Supervisor; if neither is available, UTC |

### Configuration validation

When the add-on starts, it validates the configuration. Empty database fields fall back to
the defaults listed below. A `db_port` or `update_schedule` value that is not valid stops the
start with a validation error in the add-on log; it names the option, the value and the
expected format. The options dialog accepts any text for `update_schedule`, so a typo such as
`25:00` only shows up at this point. If the database cannot be reached, the
add-on still starts and `/health` reports `degraded`.

The add-on log then names the setting to check, or the possible settings if it cannot tell
which one is wrong (see "Alembic migration failed after 3 attempts" below). Only the first
obstacle shows: if several settings are wrong, the next one appears after you have fixed the
first and restarted the add-on. A different database that exists and that the user may write to
is not detected.

A whole connection address (`postgresql://user:password@host/…` or `host=… password=…`) in
`db_host`, `db_user` or `db_name` is not used: the add-on does not connect and names the field.
A plain `@` or `/` in a user or database name is fine. The values are taken literally: `%40`
is not read as `@`, and options such as `?ssl=require` are not read from `db_name`.

A user or database name that contains a colon is used as entered, but the add-on log shows
`<not shown>` for it and no database error text, as it could be `user:password`.

**Check the log for passwords before you share it.** A password entered in the host field, or
alone in the user or database field, cannot be told apart from a valid value and appears in the
log. Change such a password, and also one entered as `user:password`: the log of the database
server can contain it too.

**Required fields:**
- `db_host` — PostgreSQL server hostname or IP (default: `localhost`)
- `db_user` — PostgreSQL user name (default: `dev`)
- `db_name` — Database name (default: `index_strikes`)
- `db_port` — PostgreSQL port, must be 1–65535 (default: `5432`)
- `db_password` — Password (can be empty for no-auth connections; default: `dev`)

**Optional fields:**
- `update_schedule` — HH:MM format, must be valid time (default: `16:00`)
- `log_level` — `debug`, `info`, `warning`, or `error` (default: `info`)

### Example configuration

```yaml
db_host: 192.168.1.100
db_port: 5432
db_name: index_strikes
db_user: index_strikes
db_password: your_secure_password
update_schedule: "16:30"
log_level: info
timezone: "Europe/Berlin"
```

## PostgreSQL Setup

Run these commands on your PostgreSQL server (e.g., via pgAdmin or psql on your Synology NAS):

```sql
-- 1. Create a dedicated user
CREATE USER index_strikes WITH PASSWORD 'your_secure_password_here';

-- 2. Create the database
CREATE DATABASE index_strikes OWNER index_strikes;

-- 3. Grant privileges
GRANT ALL PRIVILEGES ON DATABASE index_strikes TO index_strikes;

-- 4. Grant schema access (connect to index_strikes DB first)
\c index_strikes
GRANT ALL ON SCHEMA public TO index_strikes;
```

The add-on will automatically create all required tables on first startup via Alembic migrations.

## First Run

On first startup, the add-on will:
1. Run database migrations (creates tables, seeds 6 default indices)
2. Start the web server
3. Fetch an index's history from Yahoo Finance on first use: the first time its dashboard is
   opened or the scheduled update runs, whichever comes first (opening the web UI shows the
   first active index, so that first load can take a few seconds)

After that, data is fetched by:
- The scheduled update (configured via `update_schedule`) for all active indices
- The **↻** button (tooltip "Refresh data") on an index dashboard, for that index

Initial data fetch downloads ~30 years of history per index (~5 seconds per index).

## Managing Indices

Click **Manage Indices** in the top navigation to:
- View all configured indices
- Add new indices (use Yahoo Finance ticker symbols, e.g., `^GDAXI` for DAX)
- Enable/disable individual indices
- Delete indices

Futures symbols are supported as well: Yahoo Finance futures
tickers contain `=`, e.g. `GC=F` for Gold futures.

Default indices: DAX (`^GDAXI`), Nasdaq100 (`^NDX`), S&P500 (`^GSPC`),
EuroStoxx50 (`^STOXX50E`), SMI (`^SSMI`), CAC40 (`^FCHI`)

## Troubleshooting

**Dashboard shows "No data available"**
→ Click **↻** (tooltip "Refresh data") to trigger a manual fetch. Check add-on logs for errors.

**Yahoo Finance data missing**
→ yfinance is an unofficial API; occasional failures are normal. The scheduled update retries daily.

**Scheduler fires at the wrong time**
→ The cron trigger uses the container's local time. The add-on sets it at startup from the HA Supervisor, else from the `timezone` option, else UTC (see the `Timezone` line in the add-on logs).
→ If the logs show the UTC fallback, set the `timezone` option (e.g., `Europe/Berlin`).

### Error: "db_port must be a valid integer"

**Cause:** The `db_port` value is not an integer (an empty value falls back to `5432`).

**Solution:**
1. Go to **Settings → Apps → Index Strikes → Configuration** (older versions: **Add-ons** instead of **Apps**)
2. Check that `db_port` is set to a valid number (default: `5432`)
3. Restart the add-on

### Error: Database shows `dev@localhost:5432` or empty values in logs

**Cause:** Configuration values are not being read from Home Assistant.

**Solution:**
1. Open the add-on's **Log** tab and look for the `Config source:` line
   - If it says `"environment variables"`, the add-on is not detecting HA Supervisor config
   - If it says `"/data/options.json"`, configuration is being read correctly
2. Check the **Configuration** tab — all database fields must be filled in
3. If you see all empty defaults, fill in your PostgreSQL connection details
4. Restart the add-on

### Error: "Alembic migration failed after 3 attempts"

**Cause:** The app cannot connect to the PostgreSQL database or cannot set up its tables.

**Solution:** Read the sentence after "app continues without DB.": it names the setting to check,
for example `Check the setting "db_name" (Database Name): …`, followed by the error class and
code. The same sentence follows each failed attempt and "Health check: database unavailable.".
If there is no such sentence, the cause could not be attributed; the traceback follows the line.
With `log_level: debug` the traceback is logged for attributed causes too. Then:

1. Verify PostgreSQL is running and reachable from Home Assistant host
2. Check `db_host` is the correct hostname/IP (test with `ping` from HA host)
3. Check `db_port` is correct (usually `5432`)
4. Check `db_user` and `db_password` are correct (test with `psql` client)
5. Ensure the database exists and the user has access to schema `public` (the add-on
   creates no schema of its own):
   ```sql
   CREATE DATABASE index_strikes OWNER index_strikes;
   \c index_strikes
   GRANT ALL ON SCHEMA public TO index_strikes;
   ```
6. Restart the add-on

### Debugging with the `/health` endpoint

The add-on exposes a `/health` endpoint that reports the actual configuration and database state.
Port `8099` is not published on the host (the add-on is reached via Ingress only), so call it
from inside the add-on container — the image's own health check uses the same URL:

```bash
curl http://localhost:8099/health
```

The request succeeds (HTTP 200) even without a database. A container shown as `healthy` only
means that the app answers, not that the database is reachable; `status` and `database` in the
response tell you that.

Expected output (healthy):
```json
{
  "status": "ok",
  "config_valid": true,
  "config_errors": [],
  "database": "connected"
}
```

If `config_valid` is `false`, the `config_errors` list will show exactly what is wrong.
Fix the reported fields in the add-on **Configuration** tab and restart.
