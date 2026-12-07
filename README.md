# 2300CNLP — ReviewPulse

**CAI2300C · Introduction to Natural Language Processing**

ReviewPulse is an AI review analyzer for small local businesses (restaurants, salons, auto shops). Owners paste their Google/Yelp reviews and get, in seconds, what customers love, what is costing them stars, and what to fix first.

## How it was built
1. **ICP** — Customer research (Problem Aware avatar, Eugene Schwartz's stages of awareness), diary entries, brand identity & design system, and landing-page requirements, using the Vibe Business Planning prompts. See [`docs/ReviewPulse_Master_Kit.md`](docs/ReviewPulse_Master_Kit.md).
2. **UI** — Designed with Claude Design (UI mockups) from the Master Kit, exported as standalone HTML.
3. **Code** — Pushed to GitHub with Claude Code.
4. **Deploy** — Hosted on Netlify.
5. **NLP** — In-browser review analyzer: sentiment scoring, theme detection and keyword extraction.

## Run locally
Open `index.html` in a browser, or run `python -m http.server` in this folder.
