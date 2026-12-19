# WATTINFO
Smart meter monitoring and data-quality web app.

> Browser-only build using `localStorage` and
> fictional sample data (no live utility feed).

## What It Does
Simulates how utility IT support teams monitor
smart electricity meters, catch communication
dropouts (Non-Comm and Never-Comm), validate
reading batches for bad or duplicate rows,
manage incidents without alert spam, and export
health reports.

## Screenshots

### Dashboard
![WATTINFO Dashboard](dashboard.png)
### Reports
![Wattinfo reports](Reports.png)

## Components
- **Dashboard:** Live KPIs and Chart.js charts
- **Meters:** Search, filter, add, inspect logs
- **CSV Upload:** Batch validation and error lists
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
