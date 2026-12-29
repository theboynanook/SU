# Inventory Investigation PWA

Upload the contents of this ZIP to the root of a GitHub repository and enable GitHub Pages (Deploy from branch, main, root). Open the HTTPS Pages URL to install the app.

The service worker caches the app shell. The app currently uses external CDN scripts (Tailwind, SheetJS, QRCode, JsBarcode, html2pdf) and Google Fonts, which are **not included** in the offline cache. Features relying on those resources require connectivity unless they are already available in the browser cache. CSV parsing and local investigation data handling are implemented in the HTML.

Investigation data uses browser localStorage on each device; publishing to GitHub does not synchronize users or upload spreadsheet data. Do not commit confidential inventory exports to a public repository.
