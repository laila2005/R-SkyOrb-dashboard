# 🎈 R-SkyOrb Mission Dashboard

A mission-control style dashboard for a high-altitude balloon: subsystem status, health diagnostics, live-updating telemetry charts and a GPS map, with a dark mode. Plain HTML, CSS and JavaScript, no build step.

> **Note:** this is a front-end prototype. All telemetry values are **simulated in the browser** (`js/script.js`). It is not connected to real hardware or a data feed.

![Dashboard overview with subsystem status and system health](docs/screenshots/dashboard.webp)

<details>
<summary>Full page</summary>

![Full dashboard page](docs/screenshots/full-page.webp)

</details>

## Features

- **Mission status overview:** power, communication, navigation, thermal control, payload interface and balloon system, each with a live state (Nominal, Connected, Calibrating, …).
- **System diagnostics:** overall health score with trend, per-component pass / warning status, and a "Run Full Diagnostic" action.
- **Tabbed views:** All, Power, Comms, Navigation, Thermal, Telemetry, plus search.
- **Live telemetry charts** drawn with Chart.js and refreshed on a timer.
- **GPS tracking map** using Leaflet.
- **Dark / light theme** toggle, remembered in `localStorage`.
- **Responsive layout** built on Bootstrap 5.

## Tech stack

HTML5 · CSS3 · vanilla JavaScript (ES6) · Bootstrap 5 · Chart.js · Leaflet · Bootstrap Icons · `live-server` for development

## Run it

**Requirements:** Node.js (any recent version).

```bash
git clone https://github.com/laila2005/R-SkyOrb-dashboard.git
cd R-SkyOrb-dashboard/r-skyorb-dashboard
npm install
npm start        # serves on http://localhost:3000
```

Or skip Node and serve the `r-skyorb-dashboard/` folder with any static server (for example `python -m http.server`) and open `index.html`.

## Project structure

```
r-skyorb-dashboard/
├── index.html      # dashboard markup
├── css/style.css   # layout and light/dark theming
└── js/script.js    # simulated telemetry, charts, map, theme toggle
```

## What I would do next

Replace the simulated data with a real source (a WebSocket or REST feed from a ground station) and add tests for the data layer.

---

Built by [Laila Mohamed Fikry](https://my-portfolio-mm2c.vercel.app/)
