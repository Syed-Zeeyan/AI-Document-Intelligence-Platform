# Olive / AI — GCC Document Intelligence Investment Assessment

An interactive, frontend-only commercial assessment for a B2B AI-powered document intelligence platform, focused on the GCC and an initial Saudi Arabia / UAE entry hypothesis.

## What is included

- Executive recommendation and issue tree
- Bottom-up TAM / SAM / SOM model with editable assumptions
- Country prioritisation and customer segment scoring
- Competitor and substitute comparison
- Illustrative pricing architecture and company financial model
- Buyer ROI calculator, scenario selector and sensitivity discussion
- Staged go-to-market roadmap, risk register, and source register
- CSV export of model assumptions and outputs; print-friendly pages

## Evidence and model limitations

All organisation counts, workflow-fit percentages, ACV, conversion, churn, staffing, cost and penetration values are planning assumptions. They are not published GCC market statistics. The model calculates estimates from those assumptions and labels them accordingly. Competitor capability notes come from linked official vendor documentation; they are not independent product tests. Regulatory summaries are not legal advice. FX references are rounded only.

The financial model uses nominal USD and a five-year horizon. It excludes tax, financing, working capital and FX movement. EBITDA is gross profit less operating expense; the cumulative cash proxy starts with setup capital and adds annual EBITDA. CAC is a planning proxy (36% of operating expense divided by new logos); LTV uses ACV × gross margin × customer life, with customer life capped at five years. Replace these with cohort data before an investment decision.

## Requirements

- Node.js 20.19+ or 22.12+
- pnpm 10+ or npm

## Local development

```bash
pnpm install
pnpm dev
```

Open the local URL printed by Vite. With npm, use `npm install` and `npm run dev`.

## Production build

```bash
pnpm build
pnpm preview
```

The production site is written to `dist/`. The checked-in Vite output is not required; Vercel builds it from source.

## Vercel deployment

1. Import this project directory as a Vercel project.
2. Set the framework preset to **Vite** (or keep auto-detection).
3. Use `pnpm build` as the build command and `dist` as the output directory. Vercel can also use the included `pnpm-lock.yaml` automatically.
4. No environment variables or external services are required.

This is a client-side single-page application with no backend, database, authentication or API keys.

## Project structure

- `src/App.tsx` — navigation, section content, shared assumptions and centralized calculations
- `src/styles.css` — responsive olive / ivory presentation system and print styles
- `src/main.tsx` — React entry point
- `sources/` — reference material supplied with the project; kept read-only

