# Volt Map

A web page for finding electric vehicle charging stations in Yerevan, shown on an interactive map and in a list.

> This is a demo project. Station data and availability are hard-coded sample values, and sign-in is simulated.

## Features

- Interactive map with station markers (Leaflet)
- Station list sorted by distance
- Search by city or station name
- Filters by connector type (CCS, Type 2, CHAdeMO) and availability
- "My location" using the browser's Geolocation API
- Three languages: Armenian, English, Russian
- Demo sign-in stored in `localStorage`
- Responsive layout

## Tech stack

HTML, CSS, JavaScript, [Leaflet 1.9.4](https://leafletjs.com/), Esri World Street Map tiles.

## Run locally

No build step or installation is needed. An internet connection is required for the map.

1. Clone or download this repository.
2. Open `index.html` in a browser.

## Project structure

```
volt-map/
├── index.html
├── style.css
├── app.js
├── .gitignore
└── README.md
```
