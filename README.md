# WATTINFO
Smart meter monitoring and data-quality web app.

> Browser-only build using `localStorage` and
> fictional sample data (no live utility feed).

## What It Does
- **Dashboard:** KPIs and Chart.js charts
- **Meters:** Search, filter, add, inspect logs
- **CSV Upload:** Validates batches and lists errors
- **Comms:** Threshold-based status rules
- **Alerts:** Severity, workflow, deduplication
- **Reports:** Availability and CSV exports

## Stack
- HTML5, Tailwind CSS, JavaScript
- Chart.js
- Browser `localStorage`

## Run Locally
1. Open `index.html` in a browser.
2. Upload `sample_readings.csv` in CSV Upload.

## Next Steps
- Port storage to Flask + SQLite/PostgreSQL
- Add auth and scheduled API/MQTT ingest
