# STARK Personal Finance Command Center v3

## Files to publish at the root of the GitHub Pages repository
- `index.html` — the application
- `manifest.webmanifest` — PWA install metadata
- `sw.js` — service worker and cache update rules
- `icon-192.png` and `icon-512.png` — app icons
- `icon.svg` — optional vector icon

## Deploy
1. Back up the current `index.html` and PWA files.
2. Upload/replace all files above in the repository root on the `main` branch.
3. Commit the changes.
4. Wait for GitHub Pages to publish.
5. Open the site in Safari. Use Share → Add to Home Screen to install it.

## Data and privacy
- The app starts with empty transaction, plan, asset, and goal data. Category names are starter labels only; amounts are blank.
- Data is stored in this browser's Local Storage. It does not sync between devices automatically.
- Use Backup & Data → Export Backup regularly.
- The new app uses its own storage namespace (`stark_command_v3`) and does not automatically import data from earlier STARK versions.

## Accounting rules
- Cash expense: increases expense and reduces cash.
- Credit-card expense: increases expense and card debt, but does not reduce cash immediately.
- Card payment: reduces cash and card debt; it is not counted as a second expense.
- Savings/investment: reduces cash and is tracked separately from consumption expenses.
- The 12-month projection uses the monthly budget, actual transactions already entered, and the separate planned card-payment amount.
