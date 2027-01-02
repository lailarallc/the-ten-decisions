Archived January 2027. The figures here come from the earlier Cinderhaven data and are no longer updated. The current figures are on lailarallc.com.

# The Ten Decisions — the operational blind spots in a growing specialty food brand, three of them costing $508K-$674K a year

> *Ten Decisions You're Making Blind — and What the Frameworks Look Like*

**Archived January 2027.** This repo is kept for reference and is no longer
updated. The current version is the page at
https://lailarallc.com/the-ten-decisions.

The flagship positioning piece for a specialty food consulting practice: a
long-form manifesto and a companion executive summary, written for founders and
CEOs of brands in the $3M–$50M revenue range, rendered to print-quality PDF
with Quarto.

## What it does

This project produces two documents:

- **`manifesto.qmd`** — the full manifesto (~4,000 words). Walks through ten
  operational decisions — SKU rationalization, product data readiness,
  deduction recovery, fulfillment failure tracking, EDI compliance, channel
  profitability, revenue lifecycle, retail readiness, launch economics, and
  weekly operational discipline — and quantifies what making each one without
  data costs at $25M revenue.
- **`exec-summary.qmd`** — a 1,000-word, 3-minute brief covering the same
  thesis for the quick-scan reader.

Both render to PDF (output in `dist/`) using the Lailara design system:
CSS-based theming (`lailara.scss`), web fonts, and a Chromium-based PDF
pipeline so the print output matches the web design exactly.

## Why it matters

This is the capstone of a consulting portfolio. Every other portfolio piece
(tools, case studies, audits, diagnostics) maps to one of the ten decisions;
this piece ties them into a single practice thesis a prospect can grasp in one
read.

**The thesis:** a specialty food brand at $25M revenue makes ten structural
decisions blind. At Cinderhaven, the fictional brand built from synthetic data,
three of them cost $508K-$674K a year, each component traced to a canon key:
product data ($93K/yr), deductions unrecovered ($119K-$285K/yr), and
fulfillment failures that vanish from the records when the legacy system
overwrites the original PO quantity ($296K/yr). Breakdown:
https://lailarallc.com/the-ten-decisions#how-the-range-is-built

The success metric is deliberately not a vanity metric: the piece exists to
make a qualified executive reader recognize their own blind spots and start a
conversation — not to collect page views.

## Quick start

Prerequisites: [Quarto](https://quarto.org) and
[pagedjs-cli](https://www.npmjs.com/package/pagedjs-cli) (the Chromium-based
PDF engine configured in `_quarto.yml`).

```bash
# Render both documents to PDF in dist/
quarto render

# Or render one document
quarto render manifesto.qmd
quarto render exec-summary.qmd
```

`quarto render` writes `dist/manifesto.pdf` and `dist/exec-summary.pdf`.
`dist/` and `*.pdf` are gitignored, so rendered PDFs are not in the repo.

## Tech stack

- **Quarto** — authoring and rendering (`.qmd` source, `_quarto.yml` config)
- **Paged.js (`pagedjs-cli`)** — Chromium-based PDF engine, so print output
  uses the same CSS as the web design system
- **SCSS** — `lailara.scss`, the Lailara design system theme, with bundled
  web fonts in `fonts/`

## Project structure

```
manifesto.qmd       Full manifesto (~4,000 words)
exec-summary.qmd    3-minute executive brief
_quarto.yml         Render config (PDF via pagedjs-cli)
lailara.scss        Design-system theme
fonts/              Bundled web fonts
research/           Source findings and phrasing notes behind the figures
dist/               Rendered PDFs (gitignored)
```

## License

MIT

---
Built by [Lailara LLC](https://lailarallc.com): data operations, data and process hygiene, and business intelligence.
