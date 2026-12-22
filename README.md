# Air Quality & Weather Data Analysis

This project analyzes hourly air quality data (`AirQualityUCI.csv`) using Python to explore pollution trends and their relationship with weather conditions (Temperature & Humidity).

## Tools Used
* **Python** (Pandas, Matplotlib)
* **Jupyter Notebook**
* **AI Assistance** (Used for generating and refining visualization/chart code)

## Key Steps & Findings
* **Data Cleaning:** Removed empty columns/rows, replaced `-200` error values with `NaN`, dropped `NMHC(GT)`, and filled missing values using column medians.
* **Traffic Peak Hours:** Carbon Monoxide (`CO`) spikes during morning (**8–9 AM**) and evening (**6–8 PM**) rush hours.
* **Monthly & Weather Trends:** Analyzed monthly pollution patterns alongside Temperature (`T`) and Humidity (`RH`).

## Project Charts

### 1. Data Cleaning Check
![Cleaning Check](cleaning_check.png)

### 2. Hourly Pollution Trend
![Hourly Trend](hourly_chart.png)

### 3. Monthly Pollution Trend
![Monthly Trend](monthly_chart.png)
