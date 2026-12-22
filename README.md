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
<img width="285" height="372" alt="image" src="https://github.com/user-attachments/assets/a2b17786-16ab-47b4-ad79-7e8bcc44772f" />

### 2. Hourly Pollution Trend
![Hourly Trend](hourly_chart.png)
<img width="1122" height="503" alt="image" src="https://github.com/user-attachments/assets/b66c27d3-2473-4d1d-b9b1-48760e20577e" />

### 3. Monthly Pollution Trend
![Monthly Trend](monthly_chart.png)
<img width="900" height="488" alt="image" src="https://github.com/user-attachments/assets/b43b8ea3-5e13-4a71-8c6f-9bee4e7db55c" />

