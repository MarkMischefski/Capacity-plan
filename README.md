# Capacity Plan

Production capacity planning and block stock tracking for Expol. It has two parts:

| File | App | For |
|---|---|---|
| `desktop.html` | **Machine Capacity** | Planners on desktop: capacity, scheduled jobs, block requirements, stock, analytics |
| `index.html` | **Product Planner** (PWA) | Floor staff on phone or desktop: stock forecast, production entry, stocktakes and projected stock for one branch |

Both are self-contained static HTML pages (inline CSS and JS, no build step) that read and write data in **Supabase** through its REST API (`/rest/v1/...`).

## Repository layout

```
desktop.html            Desktop planning app (single file)
index.html              Product Planner app (single file, PWA entry point)
manifest.json           PWA manifest for Product Planner
sw.js                   Minimal pass-through service worker (needed to make the PWA installable; no offline caching)
icon-*.png              PWA / home-screen icons (normal + maskable)
apple-touch-icon.png    iOS home-screen icon
```

## Desktop app — `desktop.html`

Navigation pages:

- **Dashboard**: block production, machine capacity tiles, unit products and stock alerts at a glance
- **Machine Capacity**: weekly utilisation per machine (planned hours against available capacity), filterable by branch and machine
- **Scheduled Jobs**: upcoming production schedule across all machines
- **Block Requirements**: blocks needed by grade, a 4-week forward view from planned jobs
- **Block Stock**: current stock by grade (opening count + production − job usage), with stock entry, production, adjustment and forecast-template modals, and an auto-forecast that projects stock over the next 10 working days against a minimum level
- **Unit Products**: products counted as units (e.g. pods): opening count + production − sales usage
- **Analytics**: actual block production against requirement over the last 4 weeks (Chart.js)
- **Settings**: Supabase connection, branch names, per-branch overrides, grade order and display preferences

External dependencies are loaded from CDNs: Chart.js 4.4.4 and Google Fonts (Inter, JetBrains Mono).

## Product Planner — `index.html`

An installable PWA locked to one branch per device. It uses a bottom tab bar on phones and a sidebar layout on screens 900px and wider. Pages:

- **Forecast**: current stock and a projected stock chart for one product (grade tabs), plus day-by-day production for last week, this week and next week. Entered production is green, a changed future forecast is blue, past days with nothing entered are dashed (stock assumes the template), today is ringed, and the latest stocktake's day is purple with its count. Today and future days show the quantity required that day.
- **Charts**: the projected stock chart for every product shown on the device. Tap one to open its forecast.
- **Stocktake**: enter stock counts. Shows the variance against the system figure as you type and after saving
- **Settings**: which products this device shows (unit products with no stock or orders at the branch yet start switched off), the shared unit products list, plus device setup (Supabase key, branch)

Current stock is the latest stocktake, plus production since (entered, or the template forecast for past days with nothing entered), plus adjustments and transfers, minus blocks used by completed jobs. Jobs on machines with **Block forecast** switched off in the desktop Settings are left out of both usage and requirement. Today's production counts once it is entered; until then its forecast is in the projection and balances but not in current stock. A stocktake is assumed to be taken in the morning, so after a later one, set today's production to only what was made after the count.

The projection starts at current stock, then for each working day to the end of next week adds forecast production and subtracts outstanding orders due that day (overdue orders count today). The line is green at or above 0 and red below.

To install, open the page in Chrome (Android) or Safari (iOS) and use *Add to Home Screen*. The service worker always goes to the network, so the app needs a connection.

## Data (Supabase)

Both apps use the same Supabase project. Tables they use:

| Area | Tables |
|---|---|
| ERP data (written by the [sync script](#erp-sync-script)) | `capacity_machines`, `capacity_schedule`, `capacity_sales_lines`, `capacity_stock_items`, `capacity_branch_locations`, `unit_stock_trans` |
| Settings | `capacity_app_settings` (shared, row `id=1`), `capacity_branch_settings` (per branch) |
| Block stock | `block_stock_entries`, `block_production`, `block_adjustments`, `block_production_template`, `block_auto_forecast` |
| Unit stock | `unit_stock_entries`, `unit_production`, `unit_adjustments`, `unit_production_template` |
| Desktop only | `capacity_cell_highlights` |
| Raw materials (desktop, filled by the raw material app's own sync) | `branches`, `materials`, `weeks`, `usage`, `orders`, `order_lines`, `transfers`, `stock_reconciliation` |

The block and unit stock tables, the settings tables and `capacity_cell_highlights` are written by the apps themselves. The apps only read the ERP tables, with one exception: the desktop app sets the `block_moulder` flag on `capacity_machines`. The sync doesn't overwrite it, because it doesn't send that column.

Large tables are fetched in pages of 1,000 rows. `capacity_stock_items` is cached in `localStorage` for 24 hours (`expol_stock_items_cache`).

### Local storage keys

| Key | App | Contents |
|---|---|---|
| `expol_capacity_settings` | desktop | Supabase URL and key |
| `expol_capacity_local_overrides` | desktop | Settings overrides for this browser only |
| `mobile_block_stock_settings` | mobile | Device settings (Supabase key, branch) |
| `expol_stock_items_cache` | both | Cached stock items (24-hour TTL) |

## ERP sync script

`sync_machine_capacity.py` copies ERP data from SQL Server (`expol-akl-sql01`, database `EXPOL`) into Supabase. It is not in this repo; it lives on the sync machine and runs on its own schedule (e.g. Windows Task Scheduler), separate from the raw material app's sync script.

Requirements: Python 3.9+, `pip install pyodbc requests`, and ODBC Driver 17 for SQL Server. Before running it, fill in `SQL_PASSWORD` and `SUPABASE_KEY` in the config block. If `SQL_USER` is empty, it connects with Windows authentication instead.

What it syncs, in order:

| Supabase table | ERP source | How |
|---|---|---|
| `capacity_machines` | `X_MACHINE` (excluding `SEQNO 10000`) | Upsert on `seqno` |
| `capacity_schedule` | `X_PRODUCTION_SCHEDULE`, `STARTDATE` from 4 weeks back to 12 weeks ahead | Diffed against Supabase so only changed rows are upserted. Rows outside the window, rows with `iscomplete` 3 or 5, and jobs deleted in the ERP are removed |
| `capacity_sales_lines` | `SALESORD_LINES` joined to scheduled jobs in the same window | Full replace |
| `capacity_stock_items` | `STOCK_ITEMS`, active items with an `X_GRADE`, one row per stock code | Full replace |
| `capacity_branch_locations` | `BRANCHES.X_MO_STOCK_LOCNO` | Upsert on `branch_no`. Maps `STOCK_TRANS.LOCATION` to a branch |
| `unit_stock_trans` | `STOCK_TRANS` | Upsert on `seqno`, rows older than 4 weeks pruned. Pulls transfers (type 2) for block stock codes, plus sales (type 0) and transfers for the unit product codes set in `capacity_app_settings` |

Notes:

- **Incremental runs:** after a fully successful run, the script writes the start time to `sync_watermark.txt` beside it. On the next run, `unit_stock_trans` only fetches rows posted since then. The schedule always pulls the whole window, because status changes don't reliably update `LAST_UPDATED` in the ERP. Run `python sync_machine_capacity.py --full` (or delete the watermark file) to force a full sync.
- **Timezones:** the ERP stores datetimes in NZ local time with no timezone. The script tags `completime`, `last_updated` and `posttime` as `Pacific/Auckland` before upload, so Supabase doesn't read them as UTC (which would shift them by 12 to 13 hours).
- **Completed jobs:** the schedule keeps `iscomplete` 1 and 2. When a sales order is fully supplied, the ERP flips its jobs to 2, and block usage history needs those jobs.
- **Log:** the script writes to `sync_machine_capacity.log` in the folder it runs from.

## Setup

1. Host the folder on any static web host (the PWA needs HTTPS), or open `desktop.html` directly in a browser.
2. In **Settings**, enter the Supabase project URL and anon key. The mobile app comes with the project URL already set and only asks for the key and branch.
3. Shared settings (branch names, grade names and order, excluded grades) are saved to `capacity_app_settings` and apply to every user.

## Development

There is no build or test tooling. Edit the HTML files directly and reload the browser. Both files are large single-page apps: `desktop.html` is about 5,500 lines and `index.html` about 2,000. Each starts with its CSS `:root` theme variables, then the markup, then one `<script>` block, with `init()` near the end of the file.
