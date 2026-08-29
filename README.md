# HRGC Fatal Crash Dashboard (2018–2023)

A single-file interactive dashboard for 1,088 fatal U.S. highway–rail grade crossing crashes.

## Deploy to GitHub Pages

1. Put `index.html` at the root of a repository (or in `/docs`).
2. Repo → **Settings → Pages** → Source: *Deploy from a branch* → branch `main`, folder `/ (root)` or `/docs`.
3. The site is live at `https://<user>.github.io/<repo>/`.

No build step, no server, nothing else to upload — both CSVs are embedded in the file and parsed at load with PapaParse.

## What's inside

Four pages, one at a time — the tab bar switches between them and the masthead, filters and KPI strip stay put.

| Page | URL | Content |
| --- | --- | --- |
| 01 Demographics & conditions | `#general` | Day type, time of day, lighting, weather, driver age, sex, season, contributing action + both period maps |
| 02 Roadway characteristics | `#roadway` | Road type, setting, functional class, divided/undivided, posted speed, alignment + both period maps |
| 03 Cluster profiles | `#profiles` | Profile cards, full 18-variable × 89-level description table with filters + both period maps |
| 04 Cluster geography | `#geography` | Cluster selector, both period maps, top-10 state lists, cluster mix by state |

Each page has its own hash, so `…github.io/<repo>/#profiles` links straight to it. Left/right arrow keys move between tabs. Charts are drawn when their page opens — Plotly cannot measure a hidden container, so nothing is laid out until it is on screen.

Libraries loaded from CDN: PapaParse 5, D3 v7, Plotly.js 2.32, Google Fonts (Barlow Condensed, IBM Plex Sans/Mono).

## Controls

- **Cluster chips** filter every chart and map on every page (multi-select). Page 04's quick-select drives the same state.
- **Years chips** filter the bar charts only; the maps are fixed to 2018–20 and 2021–23 so the pair stays comparable.
- **Map scale** switches between one shared colour scale across a map pair (default, honest comparison) and an independent scale per map (matches the original R figures).
- Hovering a state highlights it in **every** map on the page and reports the change between periods.

## State assignment — please read

`DatawithCluster_3cluster.csv` has latitude and longitude but no state field, so states are derived in the browser: state boundaries are fetched at load and each crash is placed by point-in-polygon test. Consequences:

- The page needs internet access for the maps (fine on GitHub Pages). Charts and tables work regardless.
- Points that fall just outside every polygon — coastline and river-border rounding — are assigned to the nearest state and reported in the banner above the KPI strip.
- One record carries placeholder coordinates (77.7777 / 777.7777) and is excluded from the maps only; it stays in all charts and cluster counts.

If you have an authoritative state field, add a `STATE` column with two-letter codes to the embedded CSV and replace the body of `assignStates()` with `c.state = r.STATE` — everything else keeps working.

## Editing the data

The CSVs live at the bottom of `index.html` in `<script type="text/plain" id="crashCsv">` and `<script type="text/plain" id="clusterCsv">`. Replace their contents to refresh the dashboard. To load external files instead, swap the two `document.getElementById(...).textContent` reads for `fetch('data.csv').then(r => r.text())` and move the boot sequence into the promise.
