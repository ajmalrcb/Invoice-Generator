# Invoice Studio

Single-file invoice builder (HTML + JavaScript, no build step).

## Run

Open `index.html` in Chrome or Edge. Data autosaves in the browser.

Internet is needed once per session for PDF export (html2canvas and jsPDF load from cdnjs).

For fully offline use, download these two files, put them in a `vendor/` folder and
change the two `<script src>` tags in `index.html`:

- https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js
- https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js

## Features

Brand name, logo, colour, font; custom columns (show, rename, reorder, add); items; CGST/SGST or IGST;
round-off; amount in words; notes; A4 multi-page layout; export to `.docx` and PDF; template save/load (JSON).

## Files

- `index.html`: the whole app (UI, A4 pagination, docx writer, PDF export)
- `assets/default-logo.svg`: placeholder logo (also embedded in `index.html` as `LOGO`)

## Make it a desktop app (Tauri)

1. Install Rust and Node, then `npm create tauri-app@latest` (vanilla template).
2. Replace the template's `index.html` with this one (keep it as the frontend entry).
3. `npm run tauri dev` to test, `npm run tauri build` for an installer.

For native Save dialogs and a client database later, add Tauri's fs/dialog plugins and SQLite.