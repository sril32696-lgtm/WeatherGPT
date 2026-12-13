# WeatherGPT – Smart Weather. Safer Tomorrow.
### AI-Powered Multilingual Weather Intelligence Platform (Ministry of Earth Sciences - MoES)

WeatherGPT is a full-stack conversational meteorological intelligence platform designed for citizens, farmers, students, researchers, and disaster management teams across India.

---

## Key Capabilities

1. **Real-Time Weather Dashboard**
   - Live current temperature, feels-like, humidity, wind speed & compass direction, atmospheric pressure, visibility, UV index, sunrise & sunset, 24-hour interactive chart, and 7-day forecast.
   - Global & Indian city, district, mandal, and village search (Open-Meteo Geocoding + OpenStreetMap Nominatim) plus GPS geolocation detection.
   - Light/Dark mode and **Rural Easy Mode** (high-contrast, large touch targets, one-click voice readout).

2. **Grounded AI Weather Chatbot (`WeatherGPT`)**
   - Understands natural language queries, extracts locations, remembers active conversation location for follow-ups, and embeds live weather cards inside replies.
   - Supports **Gemini / OpenAI LLM** when API keys are set in `.env`, plus a **Zero-Key Grounded Multilingual NLU Engine** that never fabricates weather data and always cites forecast dates & data sources.

3. **Official Extreme Weather Alerts (IMD / NDMA SACHET CAP)**
   - Live feed from NDMA SACHET Common Alerting Protocol (`sachet.ndma.gov.in`) covering IMD, CWC, and INCOIS warnings.
   - 4-tier color severity (`Red – Severe`, `Orange – Moderate`, `Yellow – Advisory`, `Green – No active warning`) with issuing authority, affected area, validity period, browser push notifications, and emergency preparedness checklists.

4. **8-Language Indian Multilingual Support & Voice Assistant**
   - Full UI, alerts, and chatbot support in **English, Telugu (తెలుగు), Hindi (हिन्दी), Tamil (தமிழ்), Kannada (ಕನ್ನಡ), Malayalam (മലയാളം), Bengali (বাংলা), and Marathi (मराठी)**.
   - Web Speech API Speech-to-Text (`te-IN`, `hi-IN`, `en-IN`, etc.) and Text-to-Speech readout with automatic text-input fallback when microphone access is unavailable.

5. **Farmers Corner (Agro-Meteorological Advisory)**
   - Explicitly separates **Verified Agro-Met Standards (IMD GKMS / ICAR thresholds)** from **AI-Generated Crop Suggestions**.

6. **Climate Insights (10-Year ERA5 Historical Archive)**
   - Powered strictly by Open-Meteo ERA5 Historical Archive (`archive-api.open-meteo.com`) — short-term forecasts are never mixed into historical climate trends.

7. **Interactive Map, City Comparison & Reports**
   - Leaflet map with RainViewer live precipitation radar overlay + official IMD/SACHET alert pins.
   - Side-by-side comparison for up to 4 cities + downloadable **CSV, Printable HTML, and JSON** reports.

---

## Folder Structure

```text
weatherGPT/
├── docker-compose.yml
├── .env.example
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   ├── db/schema.sql                 # PostgreSQL schema
│   └── src/
│       ├── server.js                 # Express REST API + WebSocket (/ws)
│       ├── config.js                 # Environment variables
│       ├── db/store.js               # PostgreSQL + local JSON fallback store
│       ├── prompts/weatherGptPrompt.js
│       ├── routes/                   # weather, geocode, chat, alerts, climate, farm, locations, reports
│       └── services/                 # weather.js, geocode.js, imdAlerts.js, climate.js, farmAdvisory.js, llm.js, i18nResponse.js, cache.js
└── frontend/
    ├── Dockerfile
    ├── nginx.conf
    ├── package.json
    └── src/
        ├── App.jsx
        ├── api/client.js
        ├── i18n/                     # en, te, hi, ta, kn, ml, bn, mr
        ├── hooks/                    # useWeather, useVoice, useNotifications
        ├── components/               # Navbar, WeatherCard, HourlyStrip, Forecast7, AlertBadge, ChatPanel, VoiceButton, MapView
        └── pages/                    # Dashboard, Alerts, Farmers, Climate, Compare
```

---

## Local Setup & Run

### 1. Configure Environment
```bash
cp .env.example .env
# Optional: add GEMINI_API_KEY, OPENAI_API_KEY, OPENWEATHER_API_KEY, or DATABASE_URL
```
> **Note:** Open-Meteo (live forecasts + ERA5 historical climate), Nominatim geocoding, RainViewer radar, and NDMA SACHET/IMD official alerts work immediately with **zero API keys**.

### 2. Start Backend (`http://localhost:5000`)
```bash
cd backend
npm install
npm start
```

### 3. Start Frontend (`http://localhost:5173`)
```bash
cd frontend
npm install
npm run dev
```

### 4. Docker Compose (PostgreSQL + Backend + Nginx Frontend)
```bash
docker compose up --build
```
Access the production app at `http://localhost:8080`.
