<!-- Banner -->
<p align="center">
  <img src="docs/banner.png" alt="Weather Dashboard Banner" width="100%">
</p>

# 🌦️ Live Weather & Air Quality Analytics Dashboard
### Real-time climate insights for smarter decisions | Powered by API + Power BI

[![Power BI](https://img.shields.io/badge/Tool-Power%20BI-yellow?logo=powerbi)](https://powerbi.microsoft.com/)
[![API](https://img.shields.io/badge/Data-Weather%20API-blue)](https://www.weatherapi.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 🎯 Overview
Weather impacts everything from **logistics** to **agriculture** to **daily planning**.  
But most weather apps are consumer-facing and not designed for **business intelligence workflows**.  

This project solves that gap by building a **real-time, API-powered weather and air quality dashboard in Power BI**.  
It transforms raw API feeds into structured, interactive analytics that help users plan better, save time, and respond to environmental conditions faster.

---

## ✨ Key Outcomes & Impact
- 📉 **Reduced friction**: no need for manual CSV imports or app-switching.  
- ⏱️ **Time saved**: consolidated multiple KPIs into one live dashboard.  
- 🌍 **Better decisions**: insights into rainfall, dry hours, and air quality for smarter activity planning.  
- 🔄 **Always updated**: auto-refresh configured in Power BI Service.  

---

## 📊 Features & Insights
- **Current Weather**: temperature, humidity, wind, visibility, UV index, pressure.  
- **3-Day Forecast**: daily + hourly view with interactive slicer.  
- **Sunrise & Sunset**: easy reference for outdoor planning.  
- **Dry Hours & Rain Probability**: highlights safe activity windows.  
- **Air Quality Index (AQI)**:  
  - Overall AQI gauge (color-coded).  
  - Pollutant-level metrics: PM10, PM2.5, CO, NO2, O3, SO2.  

---

## 🛠️ Tech Stack & Methodology
- **Power BI** → Data modeling, DAX measures, dashboard design.  
- **Power Query (M)** → Consuming API endpoints, transforming JSON, building tables.  
- **Weather API (JSON)** → Real-time weather + AQI data (3-day free forecast).  
- **Data Modeling** →  
  - `Current Data` table.  
  - `Forecast Data (Day)` table.  
  - `Forecast Hours` table.  
  - `Locations` dimension for clean relationships.  

📂 *Data Flow:*  
`Weather API → Power Query (JSON) → Clean Tables → Power BI Data Model → Interactive Dashboard`

---

## 🔗 Live Demo / Links
- 🔗 **GitHub Repo**: (this page)  
- 🌐 **Power BI Service Demo**: *https://app.powerbi.com/view?r=eyJrIjoiZDYyODkwOTYtNTMzZi00N2I0LThkOWItMzhlMzY2ZTExOTQ5IiwidCI6IjI1Y2UwMjYxLWJiZDYtNDljZC1hMWUyLTU0MjYwODg2ZDE1OSJ9*  
- 👔 **LinkedIn**: *https://www.linkedin.com/in/tushar-kshirsagar11/*  

---

## 📷 Screenshots
<p align="center">
  <img src="https://github.com/user-attachments/assets/afebafb6-8c9b-4da7-8bf9-e794542fa080" width="80%">
  <br><em>Dashboard Overview</em>
</p>


---

## 🔮 Future Enhancements
- ⚙️ Automate multi-city API calls with Power Query functions.  
- 📆 Extend forecast to 7–14 days (premium API).  
- 🤖 Add ML predictions for rainfall/temperature trends.  
- 📱 Mobile-responsive version for on-the-go insights.  

---

## 👨‍💻 Author
**[Tushar Kshirsagar]** – Data Analyst | Power BI Developer | API Integration Specialist  

- 💼 [LinkedIn](https://www.linkedin.com/in/tushar-kshirsagar11/)   
- 📧 kshirsagartushar335@gmail.com](mailto:your@email.com)  

---
