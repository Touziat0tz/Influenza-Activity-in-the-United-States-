# Influenza-Activity-in-the-United-States-
*Data Analysis & Visualization Project | Python · Tableau · CDC Data (2009–2017)**

This project investigates patterns in influenza mortality across the United States from 2009 to 2017 using publicly available CDC data. The goal was to identify high-risk age groups and geographic hotspots to support more targeted public health planning and vaccine outreach strategies.

## 📊 Overview

- **Data Source:** CDC monthly influenza death records (2009–2017)
- **Granularity:** State-level + 10-year age group segmentation
- **Tools Used:**  
  - Python (pandas, matplotlib) for cleaning, wrangling, and analysis  
  - Tableau for interactive dashboards  
  - Excel for supplemental aggregation

## 🔍 Objectives

- Identify which **age groups** are most vulnerable to flu-related mortality
- Detect **regional trends** and state-level spikes in flu deaths
- Visualize trends year-over-year to inform preparedness planning
- Develop an **interactive dashboard** for real-time data exploration

## 📂 Project Structure

📁 influenza-analysis/
├── data/
│ └── flu_mortality_cdc_2009_2017.csv
├── notebooks/
│ └── 01_data_cleaning.ipynb
│ └── 02_analysis_visuals.ipynb
├── tableau/
│ └── influenza_dashboard.twbx
├── assets/
│ └── flu_by_age_chart.png
│ └── flu_by_state_chart.png
├── README.md
└── report/
└── Influenza_Case_Study_TouziatRahman.pdf

markdown
Copy code

## 📈 Key Findings

- 🧓 **Elderly (85+)** had the highest mortality across all years
- 👶 **Children under 5** face lower—but non-negligible—risk
- 🌎 **California and New York** had the highest total flu deaths
- 📉 Significant year-to-year variability in national death totals

## 📊 Dashboard

Explore the interactive Tableau dashboard here:  
🔗 [View on Tableau Public](https://public.tableau.com/views/story1re/UncoveringFluVulnerabilitybyAgeandGeography)

## 📄 Case Study

A detailed write-up of the project, including methodology, findings, and visuals, is available:  
📄 [Download Case Study (PDF)](./report/Influenza_Case_Study_TouziatRahman.pdf)

## 🧠 What I Learned

- How to wrangle real-world public health datasets
- Strategies for handling suppressed/missing data in mortality reporting
- Creating interactive dashboards for exploratory data analysis
- Communicating insights clearly to technical and non-technical audiences

## 🚀 Next Steps

- Integrate population data to calculate **age-adjusted mortality rates**
- Incorporate **vaccination coverage** to correlate protection with risk
- Update analysis with **2020–2024** flu seasons including COVID-19 overlap
- Automate Tableau data feeds for **seasonal real-time monitoring**
