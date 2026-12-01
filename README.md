# Metrobus Next

A mobile-first rider app and service planning dashboard for Metrobus in St. John's, Newfoundland and Labrador, using public GTFS schedule data.

## Project status

Primary hosting is [GitHub Pages](https://not-prabhpreet.github.io/metrobus-app/), which opens without signing in.

The first implementation includes stop search, on-device nearby stops, saved stops, scheduled departure countdowns, full timetables, route directions and shape previews, offline PWA caching, dark mode, and responsive service insights.

Stop departures now exclude terminating arrivals. The route page uses a client-side Leaflet map with OpenStreetMap tiles, the actual route shape and stop markers, with the accessible stop list below. Background tiles need an internet connection; route/stop data stays available offline. Home search filters while typing with a 150 ms debounce. SQL ETL views compute unused-stop and stop-time-order quality checks. Headways display whole-minute estimates, headsigns use Title Case, and early-ending service is marked “Peak only”.

All routes, stops, times, and metrics come from the retained official feed, currently valid October 26, 2026 through January 3, 2027. Times are scheduled. This app does not provide live vehicle tracking.

## Run locally

Use Node.js 24 or newer.

```sh
npm ci
npm run dev
```

The development server prints its local URL. To test the production app, including offline behavior:

```sh
npm run build
npm run preview
```


