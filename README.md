# Ember: Morphology of Global Wildfires

An interactive visualization of the **morphology of global wildfires, 2002–2026**. Each of the 483 non-duplicative megafires is drawn as a luminous crimson silhouette with nested isochrone expansion rings and botanical leaf venation, and can be smoothly morphed between analytical views to reveal how wind, drought, terrain, and firestorms shape burn footprints.

**Live demo:** https://rigal-dev.github.io/Ember/

## Inspiration

This project takes large inspiration from **[Shapes of Rivers](https://dominicroye.github.io/shapes-of-rivers/)** by [Dominic Royé](https://dominicroye.github.io/), which turns river courses into abstract, comparable shapes. Ember applies the same idea (strip away geography, compare form) to wildfire spread footprints — alongside its sibling visualizations **[Vortex](https://rigal-dev.github.io/Vortex/)** (global cyclones) and **[Deluge](https://rigal-dev.github.io/Deluge/)** (global floods). Full credit for the concept goes to Dominic Royé's work; the code, data pipeline, and interaction design here are independent.

## Features

- **483 global wildfires (2002–2026)** compiled from curated iconic megafires, **USFS/USGS MTBS** (`≥ 45,000 acres`), **NASA EONET**, and **Copernicus EFFIS**, paired with **NASA FIRMS** Fire Radiative Power and **ECMWF ERA5** fire-weather forcing.
- **Five views** with smooth shape-to-shape morphing between positions, scales, and rotations:
  - **Direct**: every fire pinned at its ignition origin and rotated to a common upward axis so spread shapes can be compared directly (prevailing ERA5 wind arrow shown on hover).
  - **True**: origin-pinned spreads at their true geographic compass bearings (`N / E / S / W`).
  - **Flare**: real fire silhouettes arranged by total burned area (left → right) and peak Fire Radiative Power (bottom → top).
  - **Wind**: horizontal wind tunnel pushing each real fire silhouette right by peak ERA5 wind speed and rising by atmospheric dryness (VPD), with cyan wind streamlines.
  - **Map**: actual burned-area silhouettes plotted in true geography on an equirectangular map with Natural Earth land outlines.
- **Three spread scales**: **Actual** (default, true kilometres with `10 / 25 / 50 km` rings), **Area** (equal-area normalized footprints), and **Distance** (fixed start-to-end reach along the active spread direction).
- **Three shape directions**: align fires by **Wind** (prevailing ERA5 wind), **End point** (final start-to-end apex), or **Initial** (initial spread heading).
- **Isochrone progression (`0%–100%`)** and **chronological timelapse playback** from 2002 to 2026.
- **Botanical fire venation**: petiole, tapered midrib, and curved lateral veins tracing how each fire branched outward from ignition.
- **Unified or split small multiples** by **Region**, **Driver Regime**, **Biome**, **Severity**, **Era**, or **ERA5 VPD**.
- **Filters**: global region, driver regime (Wind, PyroCb, Drought, Topography), year range, and burn severity (dNBR tiers).
- **Hover** any fire to isolate it with its full telemetry card and ERA5 wind vector; **zoom and pan** with wheel, pinch, drag, or double-click to reset.
- **Responsive layout**: docked side panel on desktop; canvas-above-controls switcher on mobile.
- Adjustable **thermal intensity** with density-aware opacity so overlapping fire leaves build crimson depth instead of washing out to white.

## Tech stack

React 19 · TypeScript · Vite 7 · Tailwind CSS v4 · HTML5 Canvas (single `requestAnimationFrame` loop, `screen` compositing, DPR-aware). No backend: the dataset is a static JSON file.

## Getting started

```bash
npm install
npm run dev      # local dev server
npm run build    # type-check and production build into dist/
npm run preview  # preview the production build
```

Requires Node 18+.

### Rebuilding the data

`public/wildfires.json` is committed, and can be regenerated with live ECMWF ERA5 Archive weather data (via Open-Meteo's ERA5 Reanalysis API, cached in `scripts/.cache/`):

```bash
npm run data     # fetches/synthesizes multi-source wildfire telemetry -> public/wildfires.json
```

## Project structure

```text
src/engine.ts    Canvas engine: morphing geometry, venation, tweens, camera, rendering, hover
src/App.tsx      UI: controls, responsive layout, hover card, methodology dialog
src/types.ts     Types, severity tiers, region groups, validators
src/land.ts      Natural Earth 110m land outlines with supplemental wildfire islands
scripts/         Multi-source wildfire & ERA5 data builder
public/          wildfires.json
```

## Deployment

The site is static. Build with `npm run build` and serve `dist/` from any static host. For GitHub Pages, `vite.config.ts` uses a relative base (`./`) and the data is fetched relative to `import.meta.env.BASE_URL`, so it works cleanly under `/Ember/`.

## Data and credits

- **Fire perimeters & events:** Curated global megafire catalog combined with [USFS/USGS MTBS](https://www.mtbs.gov/) (Monitoring Trends in Burn Severity), [NASA EONET](https://eonet.gsfc.nasa.gov/), and [Copernicus EFFIS](https://effis.jrc.ec.europa.eu/).
- **Radiative power & biomass:** [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/) (MODIS C6.1 & VIIRS S-NPP/NOAA-20) FRP calibration; dry biomass consumption via Wooster et al. (2005).
- **Fire weather:** [ECMWF ERA5 Reanalysis](https://www.ecmwf.int/en/forecasts/dataset/ecmwf-reanalysis-v5) via Open-Meteo Archive API; Fosberg Fire Weather Index (FFWI, 1978) and NOAA Hot-Dry-Windy Index (Srock et al., 2018).
- **Land outlines:** [Natural Earth](https://www.naturalearthdata.com/) 110m, public domain.
- **Concept inspiration:** [Shapes of Rivers](https://dominicroye.github.io/shapes-of-rivers/) by Dominic Royé.
- **Sibling visualizations:** [Vortex](https://rigal-dev.github.io/Vortex/) (Shapes of Cyclones) · [Deluge](https://rigal-dev.github.io/Deluge/) (Morphology of Global Floods).

Event geometries and fire-weather series are analytical reconstructions synthesized for comparative visual exploration, not an operational fire-behavior forecast.
