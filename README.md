# Orbit 3D — Earth, Sun & Moon Visualizer

An interactive 3D Earth–Sun–Moon orbital, sunlight-path, and eclipse visualizer packaged as an offline-capable Progressive Web App (PWA) for mobile and desktop.

**Live App:** https://orbit-3d-visualizer-2bpxgica2q-nw.a.run.app

## Features

- **Coupled 3D Earth–Sun–Moon System:** Fixed Sun at the center with Earth and Moon orbiting along Keplerian ellipses (`Perihelion · Jan 3`, `Aphelion · Jul 4`, `Solstices & Equinoxes`, `Perigee & Apogee`). Dragging Earth or Moon moves the coupled system together.
- **High-Detail Cloudless Earth & Sculpted Moon:** 1024×512 procedural terrain-relief Earth (coastlines, shallow coastal shelves, inland seas, normal-mapped mountain ranges, night city lights) and 1024×512 normal-mapped Moon (named maria, ejecta ray systems, 270+ sculpted craters) with deep close-up zoom.
- **Real 3D Shadows & Eclipses:** Volumetric Earth umbra/penumbra shadow cone and Moon umbra cone onto Earth, plus built-in scenarios including **Total Solar Eclipse (Aug 12, 2026)** and **Total Lunar Eclipse (Mar 3, 2026)**.
- **First-Person Observer Sky View:** Live horizon sky canvas from any location showing Sun/Moon altitude, compass azimuth, daylight scatter, lunar phases, eclipse twilight, and solar corona.
- **Global Time Zones & Live Clock:** Starts in **London (`UTC+0`)** at live system date & time (no permissions required), with one key city for every hourly time zone (`UTC-11` through `UTC+12`), custom Lat/Lon, and `◎ Pick on Earth`.
- **Native Multi-Touch & Installable PWA:** 1-finger orbit/drag with inertia, 2-finger pinch zoom & screen-plane pan, `⤢ Full 3D` mobile mode, and offline service worker caching.

## Run Locally

Requires Node.js 22+ (zero external npm dependencies):

```bash
npm start
```

Then open `http://localhost:8080`.

## Project Structure

```text
├── package.json
├── server.js                  # Zero-dependency Node HTTP static server
├── public/
│   ├── index.html             # Complete self-contained 3D visualizer & UI
│   ├── manifest.webmanifest   # PWA manifest
│   ├── sw.js                  # Offline cache service worker
│   ├── icon-192.png
│   ├── icon-512.png
│   └── apple-touch-icon.png
├── .gcloudignore
└── .gitignore
```

## Deploy

- **Google Cloud Run (from source):**
  ```bash
  gcloud run deploy orbit-3d-visualizer --source . --region europe-west2 --allow-unauthenticated
  ```
- **Static hosting (GitHub Pages, Cloudflare Pages, Netlify, etc.):** Serve the `public/` directory directly — `public/index.html` has zero runtime build steps or external dependencies.
