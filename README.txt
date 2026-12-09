LIBAN OIL ACCOUNTING — starter application

Included:
- Responsive English PWA interface
- Dashboard, Sales Orders, Products & Inventory, Purchase Orders, Customers, Vendors, Marketing Expenses
- Analytics (daily/monthly/yearly income and expense bars)
- Cash Flow ledger
- Business/invoice settings and accounting settings
- Sales order line items, quantity, unit price, delivery, discount, payments, fulfillment status
- Invoice preview and browser Print / Save as PDF flow
- Local browser storage and JSON backup/export/import

Important production setup still required:
1. Google sign-in and cloud sync: create a Firebase project, enable Google Authentication and Firestore, then integrate the project credentials and security rules. This starter currently stores data locally in the browser on this device.
2. Bluetooth printing: direct Fomemo and NIIMBOT printing requires the exact printer model and supported Android SDK/app integration. Current print actions open the browser print/PDF flow; they do not yet guarantee direct Bluetooth printing.
3. Accounting: configure the accounting basis in Settings. This is a starter, not audited accounting software. Review the selected recognition rules before relying on reports.
4. Inventory: sales currently reduce stock when saved. Purchases are recorded, but stock receiving/adjustment workflow should be added before production use.
5. Back up data using Settings > Data & Backup.

Run:
- Open index.html in a browser for local testing.
- For installable PWA/service worker, host on HTTPS (e.g. GitHub Pages).


PWA INSTALLATION NOTES:
- Upload the CONTENTS of this folder to a website served over HTTPS.
- Open the published website URL in Chrome on Android.
- If Chrome shows the Install App button, tap it. Otherwise use Chrome menu (three dots) > Install app or Add to Home screen.
- Do not open index.html directly from the ZIP or file manager; service workers and PWA installation require an HTTPS website (or localhost).
- If the site was previously published, refresh after deployment. If an old version remains, close the site and reopen it after the service worker updates.
