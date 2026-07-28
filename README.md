# Country Tool

A single-file country factbook, styled as a cold-war intelligence dossier ("midnight
archive" dark theme). Search for any country — or open a shared link like
[`index.html#/jp`](index.html) — and get a one-page file: identity, practical travel
facts, a world locator map, live weather, economic charts, development indices,
exchange rates, holidays and cross-references to neighbouring countries.

## Running it

The entire app is **one `index.html` file** — no build step, no dependencies, no keys.

- Open `index.html` directly in a browser (`file://` works), or
- host it on any static host (GitHub Pages, etc.).

The selected country lives in the URL hash (`#/jp`, `#/ar`, `#/us`), so back/forward
and shared links work. There's a keyboard-navigable typeahead (names and codes:
"Japan", "UK", "Ivory Coast"), a random-file button, and a copy-link button.

## Data

**Embedded (works offline):** country core data is a trimmed snapshot of the
REST Countries v3.1 open-source dataset (the live API was retired behind API keys in
2026), plus hand-compiled power-plug types/voltages, emergency numbers, and a
2° land-dot world basemap derived from Natural Earth (public domain). A second
snapshot dataset (compiled July 2026) covers ~44 high-HDI countries with national
days, tap-water advice, national symbols, UNESCO World Heritage counts, all-time
Olympic medals, Corruption Perceptions Index 2025 and RSF Press Freedom Index 2025.

**Live (free, keyless, CORS-friendly, fetched from the browser):**

| Source | Used for |
|---|---|
| Wikipedia REST API | overview paragraph + lead image |
| Open-Meteo (+ air-quality API) | capital weather, 5-day outlook, sunrise/sunset, EAQI |
| World Bank Open Data | population census panel + 6 indicator sparklines |
| Our World in Data | HDI, CO₂/capita, life satisfaction, median age |
| Frankfurter (ECB rates) | FX rates + 1-year sparkline (~30 major currencies) |
| Nager.Date | upcoming public holidays |
| Nobel Prize API | live count of laureates born in the country |
| flagcdn.com | flag images |

Responses are cached in `localStorage` (1 h for weather/FX, 24 h+ for the rest) with
stale-while-revalidate refresh. Every section loads independently; a failing API
shows a stamped **DATA UNAVAILABLE** placeholder without affecting anything else.
With the network blocked, the identity/practical sections still render for every
country from the embedded data.

## Notes

- Charts are hand-rolled inline SVG sparklines (hover crosshair + arrow-key support).
- No cookies, no analytics, no external JS/CSS — icons, logo and favicon are inline SVG.
- Details on regenerating the embedded datasets are in the comment at the top of
  `index.html`.
