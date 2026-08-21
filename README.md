# RBI FREE-AI Digest

A single-page, static digest of the Reserve Bank of India's **FREE-AI Committee Report** — *Framework for Responsible and Ethical Enablement of Artificial Intelligence in the Financial Sector* (August 2025, chaired by Dr. Pushpak Bhattacharyya).

The 103-page report is condensed into one scannable HTML page: the 7 Sutras verbatim, all 6 pillars, all 26 recommendations with their action owners and timelines, RBI's own AI-adoption survey numbers, quotable lines, and annexure/gap notes — each claim carrying a page citation back to the source report.

**Live page:** https://mj78github.github.io/rbi-freeai-digest/

## What's inside

- **The frame** — how the report positions itself (a committee recommendation to the Governor, not a binding circular)
- **7 Sutras** — the report's guiding principles, quoted verbatim
- **6 Pillars** — the two sub-frameworks (Innovation Enablement and Risk Mitigation) and their sub-areas
- **26 Recommendations** — a searchable, filterable table with owner, horizon (short/medium term), and page reference for each
- **RBI's own numbers** — findings from RBI's January–May 2025 surveys of supervised entities and FinTechs
- **Quotable lines** — verbatim quotes with page citations
- **Annexures & what it doesn't do** — scope notes and open gaps

Every fact on the page links back to a specific page of the report, and each recommendation/sutra/quote has a "Copy citation" button for reuse.

## Tech

A single self-contained `index.html` file — no build step, no dependencies beyond Google Fonts. Deployed via GitHub Pages from the `main` branch.

To view locally, just open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Disclaimer

This is an independent, unofficial summary created for quick reference. It is not affiliated with, endorsed by, or produced by the Reserve Bank of India. For the authoritative text, always refer to RBI's original FREE-AI Committee Report.
