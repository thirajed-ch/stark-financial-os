# STARK Command Center v3.1 — Audited build

## Files to publish
Upload all files to the ROOT of the GitHub Pages repository (same level as index.html):
- index.html
- manifest.webmanifest
- sw.js
- icon-192.png
- icon-512.png
- icon.svg

## Release steps
1. Export a backup from the existing app before replacing files.
2. Keep a copy of the current index.html and PWA files.
3. Replace index.html and sw.js; upload/replace the manifest and icons.
4. Commit all changed files to the publishing branch and wait for GitHub Pages.
5. Open the site in Safari Private Browsing once to avoid the previous service-worker cache.

## Accounting rules
- Cash expense: increases expenses and reduces cash.
- Credit-card expense: increases expenses and card liability; it does not reduce cash at purchase time.
- Card payment: reduces cash and card liability; it is not counted as a second expense.
- Savings/investment: reduces cash and is tracked separately from consumption expenses.
- Month-end cash is not shown as a numeric amount until an opening cash balance is entered or carried forward.
- Expense plan totals are derived from the sum of expense category budgets. Cash/card allocations are derived from each category's payment method or recognized aggregate categories.
- Forecast card payment uses the greater of the planned payment and actual payment already recorded.

## Data
The app stores data in browser Local Storage; it does not sync across devices. Export JSON backup regularly.
The audited app keeps the existing v3 storage namespace (`stark_command_v3`).
