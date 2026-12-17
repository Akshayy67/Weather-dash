<div align="center">

# Weather Dashboard

**Search any city for current conditions and a 5-day forecast, with favorites, recent searches and one-tap location lookup.**

[![Live demo](https://img.shields.io/badge/Live_demo-weather--dash--ten.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://weather-dash-ten.vercel.app)

![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite_7-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![OpenWeatherMap](https://img.shields.io/badge/OpenWeatherMap_API-EB6E4B?style=for-the-badge)

</div>

---

## What it does

- **Current weather for any city**: temperature, conditions, "feels like", humidity, pressure and wind speed.
- **5-day forecast**: OpenWeatherMap's 3-hourly data grouped into one card per day with the high, conditions and humidity.
- **Use my location**: browser geolocation plus OpenWeatherMap reverse geocoding finds your city in one click.
- **Favorites and recent searches**: star any city, and the last 5 searches stay one tap away. Both are saved in `localStorage`.
- **Clear feedback**: loading card, "city not found", and specific messages when location access is denied or times out.

## Built with

| Layer | Tech |
| --- | --- |
| Frontend | React 19, Vite 7, Tailwind CSS (Play CDN) |
| Weather data | OpenWeatherMap current weather, 5-day / 3-hour forecast and reverse geocoding APIs |
| Optional proxy | Node.js + Express (`server/server.js`), which keeps the API key server-side |
| Hosting | Vercel |

## Run it locally

You need Node.js and a free [OpenWeatherMap API key](https://openweathermap.org/api).

```bash
git clone https://github.com/Akshayy67/Weather-dash.git
cd Weather-dash/client
cp .env.example .env      # then set VITE_OWM_API_KEY to your key
npm install
npm run dev               # opens on http://localhost:5173
```

Other scripts in `client/`: `npm run build`, `npm run preview`, `npm run lint`.

**Optional: go through the Express proxy** so the key never reaches the browser (the proxy covers current weather and the forecast):

```bash
cd ../server
npm install
# create server/.env containing:
#   OPENWEATHER_API_KEY=<your key>
#   PORT=5174
npm run dev
```

Then set `VITE_USE_PROXY=true` and `VITE_PROXY_BASE=http://localhost:5174` in `client/.env`.

## How it works

- **`client/src/App.jsx`** holds the app state and fetches current weather and the forecast in parallel with `Promise.all`.
- **`client/src/api.js`** calls OpenWeatherMap directly, or the Express proxy when `VITE_USE_PROXY=true`.
- **`client/src/utils.js`** (`summarizeForecast`) buckets the 3-hourly forecast by day and tracks each day's min and max temperature.
- **`client/src/storage.js`** saves favorites and the 5 most recent cities to `localStorage`. The root **`vercel.json`** is set up to build the client and route `/api/*` to `server/server.js`.

## Project layout

```
client/
  src/
    App.jsx            app state, search, geolocation
    api.js             OpenWeatherMap / proxy calls
    utils.js           forecast grouping helpers
    storage.js         favorites + recent searches
    components/        SearchBar, WeatherCard, ForecastList, LoadingCard
server/
  server.js            Express proxy: /api/weather/:city, /api/forecast/:city
vercel.json            Vercel build + routing
```

---

<div align="center">

Made by [@Akshayy67](https://github.com/Akshayy67)

</div>
