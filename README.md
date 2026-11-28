# 🌦️ Real-Time Weather Dashboard

An interactive weather dashboard built with **Python** and **Streamlit**. It pulls live data from the OpenWeatherMap API and lets you compare major Indian cities or search for any Indian city.

🔗 **Live demo:** https://sundari928-real-time-weather-dashboard-dashboard-43tpsm.streamlit.app/

---

## Features

- **Live weather cards** for Delhi, Mumbai, Bangalore, Chennai and Kolkata (temperature, humidity, wind speed, weather condition)
- **Humidity comparison chart** across all cities
- **City search** for any Indian city using the Open-Meteo Geocoding API, with temperature, "feels like", humidity, wind speed and a weather icon
- **Data caching** (5-minute refresh) to reduce API calls and keep the app fast
- **Error handling** for failed API calls and unknown city names
- **Raw data table** for the cities shown on the dashboard

## Tech Stack

| Area | Tools |
|------|-------|
| Language | Python |
| Dashboard | Streamlit |
| Data handling | Pandas |
| APIs | OpenWeatherMap (weather), Open-Meteo Geocoding (city search) |
| HTTP | Requests |
| Deployment | Streamlit Community Cloud |

## How It Works

1. The dashboard calls the OpenWeatherMap API for each city and builds a Pandas DataFrame.
2. Results are cached for 5 minutes using `st.cache_data`.
3. For the search feature, the city name is sent to the Open-Meteo Geocoding API to get coordinates. Those coordinates are then used to fetch the weather.

## Project Structure

```text
├── dashboard.py       # Main Streamlit app (weather cards, chart, city search)
├── requirements.txt   # Python dependencies
├── fetch_data.py      # Script that fetches weather every 5 minutes and stores it in SQLite
├── database.py        # SQLite setup and queries
├── api_server.py      # FastAPI server exposing stored data at /latest
├── app.py             # Entry point to run the FastAPI server
├── render.yaml        # Render deployment config
└── .gitignore
```

> **Note:** `fetch_data.py`, `database.py` and `api_server.py` form a separate data-collection pipeline (SQLite + FastAPI). It is not yet connected to the dashboard.

## Run Locally

1. Clone the repository
   ```bash
   git clone https://github.com/Sundari928/Real-time-weather-dashboard.git
   cd Real-time-weather-dashboard
   ```

2. Create and activate a virtual environment
   ```bash
   python -m venv venv
   venv\Scripts\activate        # Windows
   source venv/bin/activate     # macOS / Linux
   ```

3. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```

4. Get a free API key from [OpenWeatherMap](https://openweathermap.org/api) and create `.streamlit/secrets.toml`:
   ```toml
   OPENWEATHER_API_KEY = "your_api_key_here"
   ```

5. Run the dashboard
   ```bash
   streamlit run dashboard.py
   ```
   Open http://localhost:8501 in your browser.

## Optional: Run the Data Pipeline

To collect weather history in SQLite and expose it through an API:

```bash
# Create a .env file with: OPENWEATHER_API_KEY=your_api_key_here
python fetch_data.py                      # fetches data every 5 minutes
uvicorn api_server:app --port 8000        # in a second terminal
```

The API is available at http://127.0.0.1:8000/latest

## Future Improvements

- Temperature trend chart using stored SQLite history
- Connect the dashboard to the FastAPI endpoint
- 5-day forecast view
- Temperature unit toggle (°C / °F)

