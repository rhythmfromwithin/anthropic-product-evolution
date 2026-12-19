# Anthropic Product Evolution Case Study — Research & Drafting Workbench

This repository holds the research notes, chapter source drafts, visual assets, and HTML prototypes for the longitudinal **Anthropic Product Evolution (2023–2026)** case study.

> **Live Published Site:** [`https://agentproductnews.com/case-studies/anthropic`](https://agentproductnews.com/case-studies/anthropic)
>
> The production Astro + Vercel codebase lives in [`/Users/tao/0_Projects/agentproductnews`](../../agentproductnews) (`rhythmfromwithin/agentproductnews`). The standalone duplicate `index.html` Portfolio Overview that previously lived here has been removed so there is a single source of truth for the live site.

## Directory Layout

- `chapters/`
  - `01-claude-apps/` — Research drafts (`v1`–`v3`), `decode.md`, feedback, and strategy visuals for Chapter 01 (published at `/case-studies/anthropic/claude-apps`).
  - `02-dev-platform/` — Source drafts (`index.html`, `competitor-landscape.html`, `pricing.html`, and markdown launch/competitor notes) for Chapter 02 (`02A` & `02B` published at `/case-studies/anthropic/dev-platform`).
  - `03-claude-code/` — Work-in-progress HTML and markdown drafts for Chapter 03 (Claude Code & Ship).
- `research/`
  - `the-evolution-of-anthropic-case-study.md`
  - `Anthropic-Website-Review.md`
- `assets/`
  - `charts/` — Rendered chart assets and refined PNGs.
  - Overview visual exports (`From Chatbot to Workspace.png`, `Seven product lines on shared AI models.png`).

## Publishing Workflow

1. Draft data, markdown notes, and HTML prototypes here under `chapters/<nn-slug>/`.
2. Port finished interactive chapters into `/Users/tao/0_Projects/agentproductnews/src/pages/case-studies/anthropic/`.
3. Run `npm run build` and verify inlined CSS, `<head>`/`<body>` structure, and multi-viewport Chrome renders (`1440px`, `1280px`, `520px`).
4. Push `agentproductnews` to GitHub (`rhythmfromwithin/agentproductnews`) to deploy to Vercel.
