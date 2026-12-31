# TerraScope AI — Hackathon Prototype

A frontend-only React + Vite prototype for a flood-monitoring and disaster-response intelligence platform.

## Run locally

```bash
cd web
npm install
npm run dev
```

Open the URL printed by Vite (normally http://localhost:5173).

## Production build

```bash
npm run build
npm run preview
```

## What's included

- Overview dashboard with region selector, sample indicators, priority zones and workflow navigation
- Flood risk assessment with interactive rainfall and water-level scenario controls
- Satellite change detection comparison slider
- Impact analysis and ranked priority locations
- Early-warning indicator feed
- Field observation form with an in-memory verification queue
- Recovery tracking with an interactive timeline slider
- Sample assessment briefing and a demo assistant
- Methodology, data provenance and limitations

## Prototype note

This build intentionally runs without a backend. The displayed values, map overlays, satellite imagery and assistant answers are illustrative demo content. Field submissions are stored only in browser memory and reset on refresh. There is no live satellite feed, live weather connection, authentication, persistent database or official emergency alerting.
