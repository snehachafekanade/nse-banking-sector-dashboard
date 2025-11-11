# NSE Banking Sector Performance Analytics Dashboard

---

## Overview
This project analyzes the performance of major banking stocks listed on the NSE using historical market data. It provides insights into price trends, trading volumes, and investor sentiment through an interactive Power BI dashboard.

---

## 📌 Table of Contents
- [Problem Statement](#problem-statement)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Tools and Technologies](#tools-and-technologies)
- [Methods Used](#methods-used)
- [Dashboard Overview](#dashboard-overview)
- [Key Insights](#key-insights)
- [How to Use](#how-to-use)
- [Result & Conclusion](#result--conclusion)
- [Future Work](#future-work)
- [Author & Contact](#author--contact)

---

## Problem Statement
The objective is to analyze the performance of major banking stocks listed on the NSE and provide insights into trading activity, turnover trends, price movements, and quarterly performance to support data-driven investment understanding.

---

## Dataset
- File: `nse_banking_sector.csv`
- Source: NSE (National Stock Exchange) historical market data
- Provided as part of academic / training material
- Data includes: Date, Volume, Turnover, Price (Open, High, Low, Close), Trades, Deliverable Percentage

---

## Project Structure
'''bash
NSE-Banking-Sector-Performance-Analytics/
│
├─ README.md
├─ NSE_Banking_Sector_Analytics.pbix        ← Power BI Dashboard
│
├─ dataset/
│   └─ nse_banking_sector.csv               ← Dataset
│
└─ images/
    └─ dashboard_preview.jpg                ← Dashboard Screenshot
'''

---

## Tools and Technologies
- Power BI
- Excel / CSV for data preparation
- DAX (for calculated measures and KPI metrics)

---

## Methods Used
- Data Cleaning (handled missing values, removed invalid rows)
- Data Transformation (formatted dates, standardized bank symbols)
- Created calculated measures (Returns %, Avg Volume, Delivery Ratios)
- Visual analysis using charts and KPIs in Power BI

---

## Dashboard Overview
The dashboard visualizes:
- Price and returns trends for NSE-listed banks
- Trading volume and delivery insights
- Comparison of performance across banks
- Market behavior patterns in the banking sector

---

## Key Insights
- Identified stable vs volatile banking stocks
- Observed investor sentiment using delivery volume percentages
- Recognized sector-wide movement trends over time

---

## How to Use
1. Open `NSE_Banking_Sector_Analytics.pbix` in Power BI Desktop.
2. Ensure the `dataset` folder contains `nse_banking_sector.csv`.
3. Use filters to compare banks across time periods.

---

## Result & Conclusion
The dashboard provides a data-driven comparison of major NSE banking stocks, helping analysts and learners understand performance trends, volatility, and investor sentiment dynamics.

---

## Future Work
- Add NSE API for real-time auto-refresh data
- Analyze differences between Public vs Private banking groups
- Add NIFTY BANK index to benchmark sector performance

---

## Author & Contact
**Sneha Chafekanade**   
📧 Email: n.snehachafekar@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/sneha-chafekanade)  
