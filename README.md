# Nafas | نفَس

A web app that shows live air quality for all **27 Egyptian governorates**.

**Live demo:** https://mmnwr1371-tech.github.io/Nafas-/

## What it does

Pick a governorate, press **شوف الهوا** (Check the air), and the app shows:

- The **European Air Quality Index (EAQI)** for the governorate capital, with a plain-language rating
- A breakdown of the main pollutants: **PM2.5**, **PM10**, **NO2**, and **O3**

## How it works

Each governorate is stored with the coordinates of its capital. When you pick one, the app sends those coordinates to the [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api) and displays the current values it returns.

> Note: Open-Meteo provides model-based estimates, not readings from official ground monitoring stations. Values are indicative, not regulatory measurements.

## Tech stack

- HTML
- CSS
- JavaScript (Fetch API)
- Open-Meteo Air Quality API
- Hosted on GitHub Pages

## Run it locally

No build step needed. Clone the repo and open `index.html` in your browser:

```bash
git clone https://github.com/mmnwr1371-tech/Nafas-.git
```

## Future improvements

- Air quality forecast for the coming hours
- Health recommendations based on the current index
- Arabic/English language toggle
- Map view of all governorates
