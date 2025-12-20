# Program Pricing (OpenSheet)

A mobile-friendly web app that reads live pricing data from Google Sheets via OpenSheet and supports search, sorting, totals, CSV export, and WhatsApp sharing.

## Live data source
- OpenSheet URL: `https://opensheet.elk.sh/1sHgPRmhq0cOrReC0fHvgjoZZ2tq_rr1ZJk2pGAm3QEo/Sheet1`
- Make sure the Google Sheet is shared as **Anyone with the link can view**.

## Deploy on GitHub Pages
1. Create a public repository (e.g., `program-pricing`).
2. Upload these files and keep `index.html` at the root.
3. Enable GitHub Pages: **Settings → Pages → Deploy from a branch → main → /(root)**.
4. Open your URL: `https://YOUR-USERNAME.github.io/program-pricing/`.

## Install as Mobile App (PWA)
- Android/iOS browsers support "Add to Home Screen" for installable PWAs when served over HTTPS with a valid `manifest.json`.

## Auto-refresh
- The app refetches data every 60 seconds. Adjust the interval in `index.html` if needed.

## Credits
- OpenSheet API: https://github.com/benborgers/opensheet
