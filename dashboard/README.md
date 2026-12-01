# Dashboard

React + TypeScript frontend for [Bike-Sharing Analytics Mannheim](../README.md), built with Vite, Tailwind CSS, Leaflet, and Recharts.

| Route | Page |
|---|---|
| `/` | Network KPIs, station map, and station ranking |
| `/prediction` | Station recommendations based on GPS or a selected station |

## Development

Requires the API to be running at `http://localhost:8000` (see the [main README](../README.md#local-development)).

```bash
npm install
npm run dev
```

| Command | Purpose |
|---|---|
| `npm run dev` | Development server at `http://localhost:5173` |
| `npm run build` | Type check and production build |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview the production build |
