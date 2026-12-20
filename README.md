# My Expense Manager (PWA)

A local-first personal expense tracker. No account, bank connection, SMS permission, or server database is used. App records are stored in the browser's localStorage.

## Features in this first build
- Salary-cycle start date and cycle history
- Default daily budget with per-day override
- Manual income and expense entries
- Category budgets per salary cycle
- Daily closing and confirmed savings-wallet transfers
- Transaction filters, reports, JSON backup and restore
- PWA manifest and offline service worker

## Important limitations in this first build
- This is a functional first version, not a final audited financial product.
- Data is stored in the browser profile on this device. Clearing site data/browser storage can erase it. Export JSON backups regularly.
- PWA installation and service-worker offline caching require HTTPS (or localhost). Deploy the folder to a free HTTPS static host such as GitHub Pages, then open the URL in Chrome on Android and choose Install app / Add to Home screen.
- Savings wallet is an accounting ledger only; it does not move money between bank accounts.
- Salary cycle adjustment currently requires the new start date to be later than the active cycle start. Existing transactions remain attached to their original cycle.
- Review the code and test with sample data before relying on it for financial decisions.

## Deploy with GitHub Pages
1. Create a GitHub repository.
2. Upload all files from this folder to the repository root.
3. In repository Settings → Pages, publish from the `main` branch and `/ (root)`.
4. Open the published HTTPS URL in Chrome on Android.
5. Use the browser menu → Install app / Add to Home screen.

## Local testing
Serve this folder over localhost with any static web server. Opening `index.html` directly via `file://` will not enable service-worker installation/offline caching.
