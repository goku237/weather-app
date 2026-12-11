# SkyCast

A responsive weather dashboard built with React that shows current conditions, hourly and 5-day forecasts, and key weather details for any city.

## Features

- City search with autocomplete suggestions (OpenWeather Geocoding API)
- Use current location via browser geolocation
- Current weather: temperature, feels-like, condition, high/low, humidity, wind
- Hourly forecast (next 24 hours) with precipitation chance
- 5-day forecast with daily min/max range visualization
- Weather details: feels like, humidity, wind, pressure, visibility, cloud cover, sunrise/sunset, air quality (AQI + PM2.5)
- °C / °F unit toggle
- Recent location chips (saved in `localStorage`)
- Auto-refresh every 10 minutes
- Dynamic background based on weather and day/night

## Tech Stack

- **Frontend:** React 18 (Create React App)
- **APIs:** OpenWeather (Current Weather, 5 Day / 3 Hour Forecast, Air Pollution, Geocoding)
- **Styling:** Custom CSS (glassmorphism UI)
- **Storage:** Browser `localStorage` (last location, units, recent searches)

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) and npm
- An [OpenWeather API key](https://openweathermap.org/api)

### Installation

```bash
git clone https://github.com/goku237/weather-app.git
cd weather-app
npm install
```

### Configure API Key

Set your OpenWeather API key in `src/lib/api.js`:

```js
const API_KEY = 'YOUR_OPENWEATHER_API_KEY';
```

### Run Locally

```bash
npm start
```

Open http://localhost:3000 in your browser.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm start` | Start the development server |
| `npm run build` | Create a production build in `build/` |
| `npm test` | Run tests in watch mode |

## Project Structure

```text
src/
  App.js                 # App state, data loading, layout
  App.css                # App styles
  index.js               # Entry point
  index.css              # Global styles
  components/
    SearchBar.js         # City search + geolocation
    CurrentWeather.js    # Current conditions hero
    HourlyForecast.js    # Next 24h forecast
    DailyForecast.js     # 5-day forecast
    WeatherDetails.js    # Detail cards (sun/air/wind/etc.)
    LoadingView.js       # Loading skeleton
    Icons.js             # SVG icon set
  lib/
    api.js               # OpenWeather API requests
    weather.js           # Formatting and forecast helpers
```

## Data Source

Weather data provided by [OpenWeather](https://openweathermap.org/).
