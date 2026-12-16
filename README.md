# Household Ledger

A single-file budgeting app: Budget, Ledger, Loans/Invest, Profile and Analytics tabs.

- Everything lives in `index.html` (HTML, CSS and JavaScript). No build step.
- Run locally: open `index.html` in a browser, or `python3 -m http.server` in this folder.
- Host free: GitHub repo > Settings > Pages > deploy from the `main` branch, root folder.
- Data is saved in the browser's local storage (per device). Use Profile > "Back up, restore and app settings" to move data between devices.
- Fonts load from Google Fonts; the app falls back to system fonts offline.
