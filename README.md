# Fallout 76 Pullable Misc Catalog

A static, mobile-friendly collector catalog built from the uploaded `Fallout 76 Pullable Misc Items.xlsx` workbook. Each visitor's checkmarks are stored locally in that visitor's browser; they are not shared or synced between devices.

## Publish free with GitHub Pages

1. Sign in to GitHub and create a **public** repository, for example `fallout76-pullable-catalog`.
2. Upload **all four site files** from this folder (`index.html`, `style.css`, `app.js`, `data.js`) to the repository root. Include this README if desired.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main**, folder **/(root)**, then click **Save**.
6. Wait for GitHub Pages to publish. The public address will be shown on the Pages settings screen, typically `https://YOUR-USERNAME.github.io/fallout76-pullable-catalog/`.

## Updating the catalog

Edit `data.js` (the `window.F76_ITEMS` array) and commit the change. GitHub Pages will republish automatically. Keep item IDs stable so visitors do not lose their locally saved checkmarks after ordinary text edits.

## Important data notes

- The catalog imports the five item tabs from the supplied workbook; Master Overview is a summary sheet, not a separate item category.
- Imported pull instructions are displayed as supplied and are **not independently verified**.
- Added discussion items are labelled user-reported or placeholder when their exact name/method is uncertain. The unidentified fourth Union Dues item is intentionally a placeholder, not a guessed item.
- The existing Abraxodyne case entry is annotated with the user's clarification about Dirty Laundry, collectability, and C.A.M.P. displayability; no exact spawn count is asserted.
- The Vox Box disguise/server-hop sequence is included as a community-reported method reference, not as a confirmed collectible.
- This is a static site. Community submissions are copied as a template; there is no shared submission database or account system yet.
