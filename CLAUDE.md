# Abshr member registry (ابشر للتنمية والتطوير)

Single-page Arabic (RTL) PWA for the Abshr foundation's member registry. Live at https://abshr-iq.github.io (GitHub Pages, deploys on push to `main`). Backend: Firebase project `abshr-members` (Auth email/password + Firestore). No build step.

## Layout
- `index.html` — the whole app (HTML, CSS, inline JS). Libraries from CDN: SheetJS (xlsx), JSZip, html2canvas, jsPDF, Firebase compat SDK.
- `sw.js` — service worker (network-first). Bump `CACHE` (`abshr-vN`) whenever shipping changes.
- `manifest.json`, `icon-*.png` — PWA files.

## Roles
- Owner (first account, stored in `config/owner`) and `admin`: full dashboard.
- `employee`: data-entry form only; can add members/photos/log, cannot read them.
- `pending` / `disabled`: locked out. New sign-ups start as `pending`; admin approves.

## Data (Firestore)
`members`, `photos` (base64 JPEG in field `data`, under 1 MB), `log`, `users`, `config/owner`. Members reference photos via `photoAssetId` and `idPhotoAssetId`; the ID photo is mandatory.
Security rules live only in the Firebase console, not in this repo. Do not loosen them. Review any change that adds a collection or field access.

## Conventions and gotchas
- UI text is Arabic (Iraqi dialect, short and clear). Everything rendered via `innerHTML` must go through `esc()`.
- iOS installed-app mode: `window.print()` and `<a download>` do not work. Files go through `showFileSheet` (Share sheet); printing builds a PDF (`buildPdfReport`). Desktop downloads directly and has webcam capture for photos.
- Backup button produces a zip (members.json + photos). Excel export embeds photos by injecting OOXML drawings.
- Syntax check before pushing: extract the inline `<script>` blocks and run `node --check`.
- Never put credentials, test passwords or personal data in the repo. The Firebase `apiKey` in the page is public by design.

## Workflow
Make changes on a branch or directly on `main` only when the owner asked; commit with a clear message; after pushing, tell the owner to hard-refresh (installed iPhone app: close and reopen twice).
