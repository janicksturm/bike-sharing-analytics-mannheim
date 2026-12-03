# Bike-Sharing Analytics Mannheim

A data application for the Nextbike network in Mannheim. It collects station data every 30 minutes, stores the history in PostgreSQL, and serves station metrics and location-based recommendations through a REST API and a React dashboard.

The recommendations are rule-based: stations are ranked by a transparent weighted score.

## Features

- **Data pipeline**: Fetches and validates a snapshot every 30 minutes and persists it to PostgreSQL.
- **REST API**: Serves KPIs, station data, and recommendations.
- **KPI monitoring**: Total bikes, empty stations, and average occupancy, each compared with the previous snapshot.
- **Maps**: Interactive Leaflet maps of the stations and recommendations.
- **Station ranking**: Bar chart of the ten stations with the most bikes.
- **Recommendations**: Top five nearby stations, based on GPS or a station selected on the map.

## Screenshots

![Dashboard Status Page](assets/status-page-screenshot.png)
*Status page*

![Recommendation Page](assets/recommendation-page-screenshot.png)
*Recommendation page with a selected station and its recommended alternatives*

## Architecture

```mermaid
flowchart LR
    source[Mannheim \nOpen Data API] -->|every 30 min| pipeline[Python pipeline]
    pipeline --> db[(PostgreSQL)]
    db --> api[FastAPI]
    api --> dashboard[React dashboard]
```

## How recommendations work

Each candidate station must have at least one bike. Its score combines four components:

| Component | Weight | Meaning |
|---|---:|---|
| Distance | 40% | Closer stations score higher (straight-line distance) |
| Available bikes | 25% | More bikes score higher, with diminishing returns |
| Trend | 25% | Change in bikes compared with a snapshot 60–90 minutes earlier |
| Reliability | 10% | Stations that are rarely empty score higher |

- **Reliability** uses the same hour of day on weekdays or weekends. With fewer than four observations in that slot, it falls back to the overall rate.
- **Missing trend data** is treated as neutral.
- **The search radius** starts at 800 m and widens to 1,500 m and 3,000 m if no station qualifies.


## Getting started

### Docker

Requires Docker with Docker Compose.

```bash
git clone https://github.com/janicksturm/bike-sharing-analytics-mannheim.git
cd bike-sharing-analytics-mannheim
docker compose up -d --build
```

- Dashboard: `http://localhost:3000`
- API: `http://localhost:8000`

The pipeline creates the database tables and fetches the first snapshot on startup, so data may take a moment to appear. Stop the services with `docker compose down`.

## Data source

Data comes from the `free_bike_status` dataset on the [City of Mannheim Open Data Portal](https://mannheim.opendatasoft.com/explore/dataset/free_bike_status/), provided through a public [Opendatasoft](https://www.opendatasoft.com/) API without authentication.

## Limitations

- Snapshots are 30 minutes apart, so shorter-term changes are not captured.
- The score weights are chosen by hand and have not been evaluated against real trips.
- The setup is intended for local use: API URLs and development database credentials are hardcoded.

## Future work

- **Availability forecasting**: Use the collected history to predict whether a station will still have bikes in about 30 minutes. The model will be tested on more recent data than it was trained on and compared with a simple baseline that assumes availability stays the same.
- **Forecast-based recommendations**: If the forecast beats the baseline, include the predicted availability in the recommendation score.
- **Mobile app**: Potentially offer the recommendations as a mobile app, starting with an installable progressive web app (PWA) based on the existing dashboard.
