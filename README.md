# Midnight Sparkle: Office I Spy (2027)

Festive New Year's Eve hidden-object web game built for DTW & PHX office coworkers, complete with a live Dec 31 local-timezone countdown, midnight fireworks finale, and Google Sheets leaderboard.

## Files Included

- **`index.html`** — Complete self-contained standalone web game (works directly on **GitHub Pages** with zero build step).
- **`Code.gs`** — Google Apps Script backend connecting to **Sheet 2 (`NYE High Scores`)** and automatically locking the season on **January 8, 2027** (`LOCK_DATE = '2027-01-08'`).
- **`Index.html`** — Apps Script web app entry file (served prior to Jan 8).
- **`construction.html`** — Seasonal lock screen displaying the **Top 3 Midnight Honors** podium (`Monarch of Midnight`, `Captain of the Countdown`, `Star of the Night`), automatically served starting Jan 8, 2027.

## Quick Setup on GitHub Pages

1. Add `index.html` (and optionally `construction.html` and `Code.gs`) to your GitHub repository.
2. Open **Settings → Pages** in your GitHub repo.
3. Under **Build and deployment**, select **Deploy from a branch** (`main` / `root`) and click **Save**.

## Google Apps Script Deployment

1. Open your Google Spreadsheet → **Extensions → Apps Script**.
2. Add `Code.gs`, `Index.html`, and `construction.html`.
3. Click **Deploy → New deployment → Web app**.
