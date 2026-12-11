# Retail Sales Forecasting System

## Overview

Making informed business decisions requires more than understanding past sales. Businesses also need to anticipate what lies ahead.

This project provides a data-driven forecasting solution that transforms historical retail and food services sales data into future sales projections. Built with Python, Facebook Prophet, and Streamlit, the system helps users explore sales trends, understand seasonal patterns, and generate forecasts through an interactive dashboard.

By making time-series forecasting more accessible, the solution supports forward-looking decisions around budgeting, inventory planning, resource allocation, and business performance monitoring.

## The Problem

Retail sales are rarely constant. Changes in consumer demand, seasonal patterns, and broader economic conditions can make future sales difficult to anticipate.

Without reliable forecasts, businesses may struggle with:
- **Inventory Planning:** Overstocking or running out of products due to inaccurate demand expectations.
- **Budgeting:** Making financial plans without a clear picture of expected sales.
- **Resource Allocation:** Difficulty aligning staffing and operational resources with anticipated demand.
- **Business Planning:** Relying heavily on historical performance without accounting for projected trends.

Traditional manual forecasting can also be time-consuming and difficult to maintain.

## The Solution

The Retail Sales Forecasting System provides an automated approach to analysing historical sales patterns and generating future projections.

Using Facebook Prophet, the system models historical trends and yearly seasonality to estimate future sales. A Streamlit dashboard makes these predictions accessible through an interactive interface, allowing users to explore forecasts without needing to write or execute Python code.

The solution bridges the gap between historical sales analysis and forward-looking business planning.

## What the System Offers

- **Sales Forecasting:** Generate future retail and food services sales projections for configurable periods of 1–36 months through the application.
- **Trend Analysis:** Examine long-term sales movements and identify underlying growth or decline patterns.
- **Seasonality Insights:** Explore recurring yearly patterns that influence sales performance.
- **Forecast Uncertainty:** View upper and lower prediction intervals to understand the uncertainty surrounding projected values.
- **Interactive Dashboard:** Explore historical sales and future projections through visualisations.
- **Data Export:** Download forecast results in CSV format for further analysis and reporting.

## Forecasting Performance

The forecasting engine uses Facebook Prophet and was evaluated against a held-out test dataset using an 80:20 chronological split.

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error | 76,741.46 |
| Mean Absolute Percentage Error | 11.70% |

These metrics provide an indication of the model's forecasting error on historical observations excluded from training.

## How It Works

The system consists of three main components:

**1. Historical Sales Data**

Monthly U.S. retail and food services sales data provides the historical foundation for identifying trends and seasonal patterns.

**2. Forecasting Engine**

Facebook Prophet processes historical observations, models underlying trends and yearly seasonality, and generates future sales estimates with uncertainty intervals.

**3. Interactive Application**

Streamlit provides the interface through which users can select forecasting periods, explore predictions, visualise trends, and export results.

## Technology Stack

- Python
- Facebook Prophet
- Streamlit
- Pandas and NumPy
- Matplotlib and Seaborn
- Plotly
- Scikit-learn
- Joblib

## Dataset

The system uses the U.S. Census Bureau's Monthly Retail Trade and Food Services Sales dataset, accessed through Federal Reserve Economic Data (FRED).

- **Series ID:** RSAFS
- **Frequency:** Monthly
- **Observations:** 403
- **Coverage:** January 1992 – July 2025

Sources:
- [FRED Dataset](https://fred.stlouisfed.org/series/RSAFS)
- [Download Dataset](https://fred.stlouisfed.org/graph/fredgraph.csv?id=RSAFS)

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/CodeWithNafisat/Profit-Forecasting-.git
cd Profit-Forecasting-/RetailAndSales
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch the Application

```bash
streamlit run app.py
```

Open `http://localhost:8501` in your browser to access the forecasting dashboard.

To explore the underlying forecasting implementation, open `Sales.ipynb` using Jupyter Notebook.

## Project Structure

```text
RetailAndSales/
    ├── app.py
    ├── Sales.ipynb
    └── Us_Retail_Sales.pkl
Profit-Forecasting/
   ├── requirements.txt
   ├── README.md
   └── LICENSE
```
## License

MIT License. See the `LICENSE` file for details.
