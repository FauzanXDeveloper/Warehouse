# Warehouse — Static Query Editor

Browser-only SQL query editor (Retail Credit Risk), deployed to
**GitHub Pages** via the `Deploy to GitHub Pages` action
(`.github/workflows/deploy.yml`). Every push to `main` redeploys.

## First run (no database is bundled — by design)

1. `CREATE DATABASE demo;` then `USE demo;`
2. **Load Data** → pick a CSV / TSV / JSON / SQL / Excel / SQLite `.db` file from your PC (stays in the browser).
   Files open in the Power Query-style transform editor first; nothing lands in the database until **Close & Apply**.
   If you chose a workspace folder at registration, resulting databases/tables are synced there automatically.
3. `SELECT * FROM your_table LIMIT 100;`

History, saved queries, notebooks, charts, settings and editor tabs
persist in the browser via `localStorage`; databases autosave to IndexedDB.

## Features

- **SQL editor**: Monaco with tabs, Run / Stop, row-limit toggle (uses *Settings → Default Row Limit*),
  Format SQL (also used by *Auto-format on save*), Explain (`EXPLAIN QUERY PLAN`) and Analyze.
  **Alias-aware autocomplete**: after `alias.` or `table.` only that table's columns are suggested;
  unqualified column suggestions are limited to tables referenced in `FROM` / `JOIN`; `FROM ` suggests tables
  as `database.table` (for example `mydatabase.credit`), and `database.` suggests tables in that database
  replacing the prefix with the full `database.table` reference.
- **SQL engine**: SQLite compiled to WASM via `sql.js`, with MySQL / T-SQL / Oracle compatibility shims.
- **SQLite type names**: types are shown and offered as `INTEGER`, `REAL`, `NUMERIC`, `TEXT`, `BLOB`,
  `BOOLEAN`, `DATE` in Transform and `DESCRIBE` / metadata views. Common SQL aliases (`INT`, `VARCHAR(n)`,
  `CHAR(n)`, `DECIMAL(p,s)`, `FLOAT`, `DOUBLE`, `STRING`, …) are accepted in `CREATE TABLE` and normalized to
  their SQLite affinity (`INTEGER`, `TEXT`, `NUMERIC`, `REAL`). `DATE` columns are normalized on import/load:
  Excel serial numbers (e.g. `45292`) and common date strings are stored as ISO text (`YYYY-MM-DD`), so they
  no longer come back as Excel numbers when queried. Creating a database connects it automatically — no
  username/password prompt.
- **Workspace folder**: right after registration you can choose a local folder (Chrome / Edge desktop,
  File System Access API). Databases you create or import are written there as `<database>.db` files,
  auto-synced with browser autosave (about every 30 s after changes, immediately after Load Data / Transform),
  and restored from that folder on reload when permission is granted. Saved **queries** (`queries/<name>.sql`),
  **charts** (`charts/<name>.json`) and **notebooks** (`notebooks/<name>.json`) are written to the same
  workspace folder whenever you save, rename or delete them (built-in system notebooks are skipped).
  Manage it in *Settings → Workspace Folder* (Sync now, Reconnect, Change, Disconnect). If the browser needs
  permission again after a restart, click **Reconnect**. Without a folder, databases stay in browser storage
  (IndexedDB).
- **Theme**: light mode uses the modern OpenCode-inspired palette; dark mode keeps the original classic
  dark theme. Settings uses the redesigned card layout with minimal helper text.
- **Results**: paged grid, column & row search, per-column sorting across all result rows,
  multi-statement and multi-result-set tabs (including partial results when one statement fails),
  CSV / JSON / TSV / Excel export and copy.
- **Error reporting**: friendly SQLite errors with suggested fixes, approximate line/column hint,
  per-statement error list in Messages and partial results kept visible.
- **Load Data / Transform**: CSV, TSV, JSON, Excel, SQL scripts and SQLite files; type inference;
  staged transform steps (filter, group-by, split, dedupe, safe custom-column formulas, …).
  Files over 50 MB ask for confirmation before parsing.
  Right-click any table in the sidebar → **Transform** to open it in the Transform editor.
  The **Append** step combines rows from another table in any database (choose database + table, columns
  match by name, new columns are added and missing values become `NULL`); appended sources are reloaded when a
  saved recipe is opened. The Transform workspace and Settings use a cleaner OpenCode-style layout with
  minimal helper text. The Transform window can be dragged by its title bar (double-click the title bar to
  re-center it). The step builder is a stable fixed-height layout: controls shrink to fit their area so the
  Add button stays pinned on the right without overlapping parameters. Multi-column operations
  (Keep/Remove columns, Remove duplicates, Unpivot) open a centered searchable column-picker dialog with
  Select all/Select none. **Unpivot columns** produces Attribute/Value rows (with an Exclude null values option);
  **Fill up** fills empty cells from below. Auto-detect and Advanced JSON tools appear in the step bar when
  **Change column type** is selected. Load Data no longer shows a separate “Connect a folder” button — use the
  workspace folder chosen at registration or in Settings.
- **Charts**: 12 Recharts types with aggregations, Excel-style formatting and PNG/SVG export (input capped at
  20,000 rows; saved chart snapshots store the first 200 rows). New charts pick the first numeric column as the
  measure by default (named after the column), use theme-aware readable axis/title/legend colors for light and
  dark mode, start bar/histogram axes at zero, and support chart-level number formats (auto/compact/number/
  currency/percent/integer), Y-axis min/max bounds, working data-label positions, colorblind-safe and modern
  palette presets, and named quick layouts. Exports use the current theme’s colors/background.
- **Scheduled queries (local mode)**: schedules are stored in the browser and due jobs run automatically
  when the app is opened and every minute while it stays open. Jobs can be run on demand with a preview and
  CSV / JSON / TSV download. **Email delivery is not available in this static build** — email fields are metadata only.
- **Workspace backup**: *Settings → Workspace Backup* exports and imports saved queries, history, notebooks,
  charts, settings and schedules as JSON (database files are not included).

## Static-mode limits

- There is no backend in this repository: `/api/*` features (server databases, remote scheduler, SMTP email)
  are not available. Local SQLite databases run entirely in the browser.
- Database credentials are kept in memory for the current session only and are no longer written to
  `localStorage`. Reconnect server databases after a reload if you run a backend.
- Login accounts are local to the browser (cosmetic access control, not server-side security).

## Repo layout

Pure static files — `index.html`, `_next/`, `monaco/` (editor),
`sql-wasm.wasm` (in-browser SQLite), logos + `.nojekyll`.

## Rebuilding from source

This site was exported from a Next.js (`output: 'export'`) codebase.
To rebuild after UI changes:

```powershell
node ./node_modules/next/dist/bin/next build
```

then publish the fresh `out/` contents to `main`.
