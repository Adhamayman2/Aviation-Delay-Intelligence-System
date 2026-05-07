# ✈️ US Airlines Flight Delay Intelligence System

## 📌 Project Overview
This project provides a comprehensive, end-to-end data solution analyzing **1.94 million flight records** from US airlines. The goal is to uncover the root causes of flight delays, identify geographical hotspots, and apply unsupervised machine learning to cluster flight patterns.

## 🛠️ Tech Stack
* **Data Engineering & Cleaning:** Python (Pandas, NumPy)
* **Machine Learning:** Scikit-Learn (K-Prototypes, DBSCAN)
* **Business Intelligence & Visualization:** Power BI (DAX, Custom Tooltips, Drill-throughs)

## 📂 Repository Contents
1. `flight cleaning data script.ipynb`: Complete ETL pipeline for handling missing values, standardizing formats, and feature engineering.
2. `unsupervised-learning...ipynb`: Advanced clustering model to group flights based on delay behaviors.
3. `cleaned_Airline_delays_sample.csv`: A 1000-row sample of the cleaned dataset.
4. `final Project.pbit`: The Power BI Template file containing the data model, DAX measures, and UI layout.

## 📊 Dashboard Highlights
* **Geo-Temporal Analysis:** Interactive heatmaps and spatial analysis identifying peak delay periods and worst-performing origin airports.
* **Root Cause Breakdown:** Decomposition of delay minutes into core reasons (Carrier, Weather, Security, NAS, Late Aircraft).
* **Corporate UI/UX:** Built with a custom 'Digital Blue' theme, featuring seamless page navigation and custom tooltips to maximize analytical real estate.

*(Note: The full 1.94M row dataset was excluded due to GitHub size limits. You can connect the `.pbit` file to your local dataset to restore the full dashboard).*
