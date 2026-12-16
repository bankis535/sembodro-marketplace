# Sembodro — Marketplace & Layanan Lokal

Aplikasi web marketplace UMKM lokal dan layanan jasa dengan frontend statis (`index.html`), dukungan PWA (`manifest.json` + `/logo.png`), konfigurasi deployment Vercel (`vercel.json`), serta backend Google Apps Script (`gas/Code.gs`) dan Google Sheets.

## Struktur Proyek

```text
Sembodro-marketplace/
├── .gitignore
├── README.md
├── package.json
├── vercel.json
├── manifest.json
├── index.html
├── logo.png
├── scripts/
│   └── inject-env.mjs
└── gas/
    └── Code.gs
