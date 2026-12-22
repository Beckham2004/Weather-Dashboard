# Solstice Weather — Weather Dashboard

A responsive live weather dashboard powered by the free **Open-Meteo** geocoding and forecast APIs (no API key required).

## Live Demo

* **GitHub Pages:** `https://<your-username>.github.io/<your-repo-name>/` *(replace with your published GitHub Pages URL)*

## Features

* **City Search (`async/await` + `fetch`):** Look up any city worldwide and display a loading indicator while waiting for live data.
* **Current Conditions:** Displays the resolved city and country, current weather condition, current temperature (`°C`), and wind speed (`km/h`).
* **5-Day Forecast Cards:** Responsive card grid (`1` column on mobile, `2–3` on tablet, `5` on desktop) showing daily condition, high/low temperatures (`°C`), and peak wind speed (`km/h`).
* **Recent Searches (`localStorage`):** Saves the last 5 searched cities in `localStorage` and renders them as quick-access pill buttons that persist across page refreshes.
* **Friendly Error Handling:**

  * Shows a clear message when a searched city is misspelt or not found.
  * Detects offline / network failures and provides a **Retry** action.

## APIs Used

* **Open-Meteo Geocoding API:** `https://geocoding-api.open-meteo.com/v1/search`
* **Open-Meteo Forecast API:** `https://api.open-meteo.com/v1/forecast`

