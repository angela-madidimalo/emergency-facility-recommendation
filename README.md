# AI-Driven Emergency Facility Recommendation System

**A case study of Molepolole, Botswana**

## Overview

This project explores how geospatial analysis and machine learning can support emergency healthcare facility recommendations in rural and semi-urban areas.

The prototype uses geographic data, road network information and machine learning models to explore emergency priority classification, estimated response times and facility recommendations.

## Project Report
[Read the Portfolio Project Report](docs/Portfolio_Project_Report.pdf)

## Project Objectives

- Identify nearby healthcare facilities using geographic data.
- Classify emergency cases into priority levels.
- Estimate potential emergency response times.
- Rank healthcare facilities and provide alternative recommendations.
- Visualise geographic information relevant to emergency response.

## Technologies

- Python
- Jupyter Notebook
- GeoPandas
- Shapely
- OSMnx
- NetworkX
- Scikit-learn
- Pandas
- Matplotlib

## Machine Learning

The project explores two machine learning approaches:

- **Decision Tree Classifier:** emergency priority classification.
- **Random Forest Regressor:** estimated emergency response time.

The academic report records 82.1% classification accuracy and an R² score of 0.848 for response-time estimation.

These results are based on synthetic emergency data and should not be interpreted as real-world clinical or operational performance.

## Study Area

Molepolole, Kweneng District, Botswana.

## Data Sources

The project uses geographic information from:

- Humanitarian Data Exchange (health facility data).
- OpenStreetMap / Geofabrik (road network data).
- GeoNames (geographic place-name data).

## Limitations

This is an academic prototype, not a live emergency dispatch system.

- Emergency training records and response-time labels are synthetic.
- Facility availability and workload are simulated.
- Travel-time estimates use simplified assumptions.
- Live traffic, ambulance availability and real-time hospital capacity are not integrated.
- The system has not undergone clinical or operational validation.

**This project must not be used to make actual emergency medical decisions.**

## Project Structure

```text
emergency-facility-recommendation/
├── data/
│   ├── raw/
│   └── processed/
├── docs/
├── notebooks/
├── outputs/
│   └── maps/
├── src/
└── .gitignore
