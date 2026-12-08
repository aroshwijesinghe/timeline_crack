# Timeline Crack

[![Live demo](https://img.shields.io/badge/demo-live-84cc16?style=flat-square)](https://timeline-theta-three.vercel.app)
[![MIT License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Leaflet](https://img.shields.io/badge/Leaflet-1.9-199900?style=flat-square&logo=leaflet&logoColor=white)](https://leafletjs.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

**A privacy-first browser app that turns a Google Maps `Timeline.json` export into an interactive map of where you went.**

Drop in your Timeline export. The app parses visits, travel legs, and raw GPS points in the browser, then draws them on a Leaflet map with day navigation and travel stats. The file itself is never uploaded.

**Live demo:** [timeline-theta-three.vercel.app](https://timeline-theta-three.vercel.app)

## What it does

Google Maps can export Timeline as JSON. Timeline Crack reads that file locally and lets you browse one day, a date range, a month, or the full history. Stops are numbered on the map, routes show direction, and an analytics panel breaks distance down by transport mode. A built-in sample trip (Colombo → Kandy → Peradeniya) is included so the map works before you export your own data.

## Features

- **Interactive map, no Google Maps API key.** Basemaps are Dark and Streets (Esri), Satellite (Esri World Imagery), and OpenStreetMap.
- **Numbered stops** with arrival, departure, dwell time, and a link that opens the point in Google Maps. The first stop is marked as departure and the last as destination.
- **Routes with direction arrows.** Shuffle path colors, and when a trip doubles back the map separates outbound and return corridors.
- **Raw GPS breadcrumbs.** Toggle `rawSignals` on the map; each point shows time and speed.
- **Calendar navigation.** Previous and next day, or pick a single day, a range, the visible month, or every recorded date. On load, the busiest day is selected from distance, trip count, and stops.
- **Travel analytics** for the selected window or the full history: distance (km and miles), stops, active days, GPS fix count, and a per-mode breakdown (driving, walking, cycling, motorcycle, bus, train, and other labels in the export) with distance, duration, and share of the path.
- **Client-side privacy.** The file is read with `FileReader` and parsed in memory. `Timeline.json` is gitignored. Map tiles still load from Esri and OpenStreetMap; the timeline file is not sent to a server.
- **Two export shapes.** Current Google Maps JSON (`semanticSegments`, `rawSignals`, including `latLng` strings with degree symbols) and older Takeout `timelineObjects` (`placeVisit`, `activitySegment`). Coordinates are accepted as degree strings, `lat`/`lng`, `latitude`/`longitude`, or E7 integers.

## Getting started

Requires [Node.js](https://nodejs.org/) and npm.

```bash
git clone https://github.com/aroshwijesinghe/timeline_crack.git
cd timeline_crack
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). Use **Try Demo Timeline** on the start screen, or drop in your own `Timeline.json`.

Production build (typecheck, then static output in `dist/`):

```bash
npm run build
npm run preview
```

The live demo is deployed on Vercel. `vercel.json` rewrites every route to `index.html`.

## Export your Timeline.json

### Android

1. Open **Settings**.
2. Go to **Location** → **Location Services**.
3. Open **Timeline** and pick the Google account if asked.
4. Tap **Export Timeline data**.
5. Tap **Continue**. The phone saves `Timeline.json`.

### iPhone

1. Open the **Google Maps** app.
2. Tap your profile icon → **Settings**.
3. Open **Personal content**.
4. Tap **Export Timeline data** and save `Timeline.json`.

The same steps are shown on the upload screen.

## Project structure

```text
src/
  App.tsx                              Upload screen, day selection, modals
  components/Map/TimelineMap.tsx       Leaflet map, routes, markers, GPS layer
  components/Calendar/CalendarModal.tsx
  components/Stats/StatsModal.tsx
  utils/timelineParser.ts              semanticSegments, rawSignals, timelineObjects
  utils/geoUtils.ts                    Coordinates, haversine, directions, stats
  demo/sampleTimeline.ts               Colombo–Kandy–Peradeniya sample
  types/timeline.ts
index.html
vite.config.ts                         Dev server on port 5173
vercel.json
```

## Tech stack

| | |
| --- | --- |
| UI | React 18, TypeScript |
| Build | Vite 6 |
| Style | Tailwind CSS, Nunito and Outfit |
| Map | Leaflet 1.9, Esri and OpenStreetMap tiles |
| Icons | Lucide React |

## Author

[Arosh Wijesinghe](https://github.com/aroshwijesinghe) — AI undergraduate at the University of Moratuwa, Sri Lanka.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Arosh Wijesinghe.
