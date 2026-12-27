# WeatherFlow Analytics — Multi-City End-to-End ETL & Dashboard Project

A complete Python → SQL → Dashboard project using Open-Meteo weather data for 10 global cities across Europe, Asia, Africa, North America, South America, and Oceania.

## Cities Included

London, Paris, New York, Toronto, Dhaka, Dubai, Tokyo, Sydney, Cape Town, and Sao Paulo.

## Skills Demonstrated

Python, Pandas, REST API integration, ETL, SQL, SQLite, Streamlit, Plotly, dashboarding, country-level analytics, continent-level analytics, analytics storytelling.

## Architecture Diagram
```mermaid
flowchart TD
    A[Open-Meteo REST API] --> B[10 Global Cities]
    B --> C[Python Data Extraction]
    C --> D[Pandas Data Transformation]
    D --> E[SQLite Database]
    E --> F[SQL Analytics and KPIs]
    F --> G[Streamlit Dashboard]
    G --> H[City Comparison]
    G --> I[Country Comparison]
    G --> J[Continent Comparison]
```
```mermaid
flowchart TD
    A[Open-Meteo REST API] --> B[10 Global Cities]
    B --> C[Python Data Extraction]
    C --> D[Pandas Data Transformation]
    D --> E[SQLite Database]
    E --> F[SQL Analytics and KPIs]
    F --> G[Streamlit Dashboard]
    G --> H[City Comparison]
    G --> I[Country Comparison]
    G --> J[Continent Comparison]
```



## Architecture

```text
Open-Meteo API → Python Extract → Pandas Transform → SQLite Load → SQL Queries → Streamlit Dashboard
```

## Run Locally

```bash
python -m venv venv
venv\Scripts\activate   # Windows
# source venv/bin/activate # Mac/Linux
python3.11 -m venv .venv  
source .venv/bin/activate   
pip install --upgrade pip  
pip install -r requirements.txt
python run_etl.py
streamlit run app.py
```

## Dashboard Features

- Continent, country, and city filters
- KPI cards
- City temperature comparison
- Continent temperature comparison
- Rainfall comparison
- Wind speed trend
- SQL summary tables
- Raw data explorer

## CV Description

**WeatherFlow Analytics — Multi-City End-to-End ETL & Dashboard Project**  
Built a full ETL pipeline using Python, Pandas, SQL, SQLite, and Streamlit. Extracted multi-city weather data from Open-Meteo API across Europe, Asia, Africa, North America, South America, and Oceania. Cleaned and transformed JSON data, stored city, country, and continent-level records in a relational database, wrote SQL queries for KPIs, and created an interactive dashboard to compare temperature, rainfall, and wind-speed trends across global cities.
