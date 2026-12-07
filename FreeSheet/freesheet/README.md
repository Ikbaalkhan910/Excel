# FreeSheet – free spreadsheet app (Excel-style)

No install, no account, no cost, works offline. All data stays in your browser.

## Run it
1. **Easiest:** unzip and double-click `index.html` (opens in your browser; no offline/install features in this mode).
2. **As an installable app (recommended):** serve the folder over http, then install from the browser:
   - Python:  `python3 -m http.server 8000`  → open http://localhost:8000
   - or upload the folder to any free static host (GitHub Pages, Netlify, Cloudflare Pages).
   - Chrome/Edge: click the install icon in the address bar. Phone: menu → "Add to Home Screen".

## Features
Multiple sheets, formulas (SUM, AVERAGE, MIN, MAX, COUNT, MEDIAN, ROUND, IF, AND/OR/NOT, SUMIF, COUNTIF, VLOOKUP, CONCAT, UPPER/LOWER, LEN, LEFT/RIGHT, TODAY/NOW, RAND…), cross-sheet refs (=Sheet2!A1), $ absolute refs,
bold/italic/underline, alignment, text & fill colors, number formats, undo/redo, copy/cut/paste with formula shifting,
Ctrl+D fill down, sort, bar/line/pie charts, status-bar sum/avg/count, CSV import/export, JSON backup/restore, auto-save.

## Shortcuts
Ctrl+Z/Y undo/redo · Ctrl+B/I/U · Ctrl+D fill down · Ctrl+A select all · F2 edit · Tab/Enter move · Delete clear

## Files
index.html (the whole app) · manifest.json + sw.js (install & offline) · icons/ · README.md

## Not included
Insert/delete rows/cols, column resize, conditional formatting, pivot tables, merged cells, .xlsx files, 26×100 grid limit.
