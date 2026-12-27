# WeatherFlow Analytics — Multi-City End-to-End ETL & Dashboard Project

Developed an end-to-end global weather analytics platform integrating the Open-Meteo REST API, Python, Pandas, SQL, SQLite and Streamlit.

The platform processes weather forecast data across 10 international cities and six continents, implementing ETL pipelines, data transformation, relational database storage, analytical SQL queries and interactive dashboards.

The project demonstrates practical skills in data engineering, business intelligence, API integration, data visualisation and analytics storytelling.

## Cities Included

London, Paris, New York, Toronto, Dhaka, Dubai, Tokyo, Sydney, Cape Town, and Sao Paulo.

## Key features

Real-world weather API integration

Multi-city ETL pipeline

Data cleaning and transformation

Relational database storage

SQL-based analytical queries and KPIs

Interactive weather dashboards

City, country and continent-level comparisons

Temperature, precipitation and wind-speed analysis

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

## Architecture

```text
Open-Meteo API → Python Extract → Pandas Transform → SQLite Load → SQL Queries → Streamlit Dashboard
```


## Installations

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

**WeatherFlow Analytics — Global Weather ETL & Business Intelligence Platform**

Developed an end-to-end ETL pipeline integrating Open-Meteo REST API, Python, Pandas and SQLite to process weather forecast data across 10 cities and six continents. Implemented analytical SQL queries and interactive Streamlit dashboards for geographical comparisons, temperature trends, precipitation and wind-speed analysis.

Technologies: Python, SQL, Pandas, SQLite, SQLAlchemy, REST API, Streamlit, Plotly, ETL, Git.

This project complements your existing AI and telecommunications portfolio by demonstrating traditional data engineering, SQL and Business Intelligence skills, making it particularly relevant to Data Analyst, BI Analyst and Junior Data Engineer positions.

**Future improvements**
Historical Weather Data Integration next, because analysing historical data alongside forecasts will make this a considerably stronger data analytics portfolio project. Future enhancements include historical data integration, PostgreSQL, Apache Airflow, machine learning forecasting and cloud deployment.

