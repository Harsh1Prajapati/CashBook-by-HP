# 📒 CashBook : https://cashbookhp.netlify.app/

**A private, offline-first cash ledger that lives in a single HTML file.**

No sign-up. No server. No tracking. Your books never leave your device.

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Offline First](https://img.shields.io/badge/Offline-First-12B76A)
![PWA Ready](https://img.shields.io/badge/PWA-Installable-4A4ECC)
![Zero Backend](https://img.shields.io/badge/Backend-None-D97706)

<!--
  📸 Add a real screenshot or short screen-recording GIF here before you publish —
  it's the single biggest factor in whether people stop scrolling. See "Adding a screenshot" below.
  Example once you have one:
  ![CashBook screenshot](docs/screenshot.png)
-->

## Why CashBook

Most small shop owners, freelancers, and household budgets still run on a paper notebook or a spreadsheet that breaks the moment two people touch it. CashBook is a drop-in replacement: open the file, start logging credits and debits, and get a running balance — with the reporting, backup, and privacy tools a real ledger needs, and none of the setup a real app usually demands.

## ✨ Features

- **Multiple books** — keep separate ledgers (e.g. Shop, Home, Side Project) with independent running balances
- **Credit / debit entries** with automatic running balance, grouped by month — tap or click any entry to edit it in place
- **Live search**, with instant filtering across every entry's particulars
- **Reports & analytics** — 6-month credit vs. debit trend, and a "where your money goes" spending breakdown
- **Import** existing records from PDF, Excel, or CSV — drag-and-drop on desktop, tap to browse on mobile
- **Export** any book to PDF, Excel, or CSV
- **Full backup & restore** — export every book and entry as one JSON file, restore it on any device
- **App Lock** — optional 4-digit PIN so the app stays private if someone else picks up your phone
- **Responsive on every device** — a touch-first phone layout below 900px, and a genuine desktop layout above it: persistent sidebar navigation, a tabular ledger view, two-column reports, and centered dialogs instead of bottom sheets — not just a stretched phone screen
- **Keyboard shortcuts** for laptop/desktop use (`/` search, `N` new entry, `1`–`4` to switch tabs, `?` for the full list)
- **Installable PWA** — add it to your home screen on iOS/Android or install it from Chrome/Edge; works fully offline afterward
- **Light & dark mode**, tuned for both
- **Liquid Glass UI** — a translucent, depth-based interface (floating glass navigation, frosted cards, adaptive light/dark materials) inspired by Apple's Liquid Glass design language

## 🔒 Privacy & data

CashBook stores everything in your browser's `localStorage`. There is no server, no account, and no analytics — the app has no way to see your data even if it wanted to. The App Lock PIN is a convenience against casual snooping, not encryption; treat it as a screen lock, not a vault. **Back up regularly** (More → Backup All Books) since clearing browser data or switching devices will not carry your books over automatically.

## 🚀 Getting started

**Option A — just open it**
1. Download `index.html`
2. Open it in any modern browser (Chrome, Safari, Edge, Firefox)
3. Create your first book and start logging entries

**Option B — install it as an app**
- **iOS (Safari):** open the file → Share → *Add to Home Screen*
- **Android (Chrome):** open the file → ⋮ menu → *Add to Home screen* / *Install app*
- **Desktop (Chrome/Edge):** open the file → click the install icon in the address bar

**Option C — host it live**
This repo is set up for [GitHub Pages](https://pages.github.com/) out of the box:
1. Repo → **Settings** → **Pages**
2. Source: **Deploy from a branch** → Branch: **main**, folder: **/ (root)**
3. Save — your live link will appear at `https://<your-username>.github.io/<repo-name>/` within a minute or two

Once that's live, drop the link into your LinkedIn post and README so people can try it without downloading anything.

## 🛠️ Tech stack

Vanilla HTML, CSS, and JavaScript — no framework, no build step, no `node_modules`. The entire app, including its bundled parsers, is one file you can read top to bottom.

| Purpose | Library |
|---|---|
| Excel import/export | [SheetJS (xlsx)](https://sheetjs.com/) |
| PDF export | [jsPDF](https://github.com/parallax/jsPDF) + [jsPDF-AutoTable](https://github.com/simonbengtsson/jsPDF-AutoTable) |
| PDF import/parsing | [PDF.js](https://mozilla.github.io/pdf.js/) (Mozilla) |
| Storage | Browser `localStorage` |
| Styling | Hand-written CSS with custom properties — no Tailwind/Bootstrap |

## 📁 Project structure

```
.
├── index.html   # the entire app — markup, styles, and logic
├── README.md
└── LICENSE
```

It's intentionally a single file: no install step, easy to audit, trivial to self-host, and simple to drop into any static file host.

## 🗺️ Ideas for contributions

Not commitments, just directions that would build well on the current architecture:

- CSV/OCR import for handwritten or scanned ledger photos
- Multi-currency support
- Recurring/scheduled entries
- Optional end-to-end encrypted cloud sync (opt-in, would need real thought given the privacy stance above)

Issues and PRs are welcome — open an issue first for anything larger than a bug fix so we can align on approach.

## 🙏 Acknowledgments

CashBook bundles the following open-source libraries directly in `index.html`; each retains its own license:

- [SheetJS/xlsx](https://sheetjs.com/) — Apache License 2.0
- [jsPDF](https://github.com/parallax/jsPDF) — MIT License
- [jsPDF-AutoTable](https://github.com/simonbengtsson/jsPDF-AutoTable) — MIT License
- [PDF.js](https://mozilla.github.io/pdf.js/) — Apache License 2.0, © Mozilla Foundation

## 📄 License

CashBook's own code is released under the [MIT License](LICENSE). Bundled third-party libraries above keep their original licenses.

---

<sub>Built by HP. If this saved you from another spreadsheet, a ⭐ on the repo is always appreciated.</sub>
