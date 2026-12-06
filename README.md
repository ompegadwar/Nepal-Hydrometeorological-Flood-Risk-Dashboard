# 🌊 Nepal Hydrometeorological Risk & Flood Intelligence Dashboard (2023–2026)

**Decision Support System for Basin Infrastructure, Emergency Runoff Alerts, and Travel Advisory**

![Dashboard Preview](assets/dashboard_overview.png)

---

## 🔗 Project Links & Connect
* **📺 Full Project Video Walkthrough:** [Watch Explanation Video on YouTube/Loom]([YOUR_VIDEO_WALKTHROUGH_LINK])
* **💼 LinkedIn Profile:** [Connect with Me on LinkedIn]([YOUR_LINKEDIN_PROFILE_URL])
* **📊 Interactive Excel File:** [Download Dashboard (.xlsx)](dashboard/Nepal_Flood_Risk_Intelligence_Dashboard.xlsx)

---

## 📌 Project Overview
Nepal's topography makes its river basins highly vulnerable to flash floods, extreme precipitation, and rainfall-induced landslides. This project transforms multi-year hydrometeorological records (2023–2026) across **9 major river basins** into an interactive **Microsoft Excel Decision Support System (DSS)** designed for infrastructure planners, disaster response teams, and regional travel advisories.

---

## 🎯 Business & Analytical Objectives
1. **Monitor Extreme Hydrological Events:** Track peak river discharge surges ($m^3/s$) and maximum single-day rainfall (mm) across key monitoring stations.
2. **Assess Seasonal & Monthly Runoff Cycles:** Compare precipitation trends against river discharge lag across seasons (e.g., Pre-Monsoon vs. Winter) and months.
3. **Identify High-Risk Basins & Stations:** Pinpoint geographic flood hotspots and rank individual river stations by severity.
4. **Evaluate Landslide Susceptibility:** Analyze ground wetness (`soil_moisture`) alongside river discharge to flag saturated terrain prone to landslides.
5. **Automate Travel Safety Advisories:** Provide a dynamic status indicator (`SAFE TO TRAVEL` vs. risk alerts) driven by user-selected filters.

---

## 🛠️ Tools & Excel Techniques Used
* **Microsoft Excel:** Data cleaning, modeling, and dashboard design.
* **Pivot Tables & Pivot Charts:** Aggregated multi-year metrics across basins, stations, months, and seasons.
* **Combo Charts (Dual-Axis):** Visualized monthly rainfall (bars) against river discharge (line) to highlight hydrological lag.
* **Filled Map / Geospatial Bubble Overlay:** Mapped flood danger zones across Nepal's river network (Karnali, West Rapti, Babai, Narayani, Bagmati, Bhote Koshi, Kamala, Saptakoshi, Chamelia).
* **Interactive Slicers:** Multi-dimensional filtering by **Season**, **Month**, **Year (2023–2026)**, and **River Basin**.
* **Dynamic KPI Cards & Conditional Status Logic:** Formula-linked KPI headers and automated travel advisory indicators.

---

## 🔍 Key Analytical Insights
* **Basin Coverage & Extremes:** Across **9 monitored river basins**, the dataset captures a peak recorded surge of **3,175.87 $m^3/s$ (Kusum station)** and a maximum single-day rainfall event of **343.7 mm**.
* **Pre-Monsoon Rainfall & Discharge Dynamics:** During the Pre-Monsoon window (March–May), average rainfall rises sharply in **May (~3.4 mm)**, whereas average river discharge peaks early in **March (~3.55 mm)** due to snowmelt and baseflow dynamics before stabilizing in April and May.
* **Geographic Flood Hotspots:** Geospatial risk mapping highlights severe flood concentration around **West Rapti**, **Karnali**, and **Chamelia** in the west, alongside **Kamala** and **Saptakoshi** in the east.
* **Station-Level Danger Ranking:** **Belsot** emerges as the highest-risk monitoring station with a danger index/metric of **11.13**.
* **Ground Wetness & Landslide Risk:** In the **Kamala** basin, elevated average soil moisture (**58.78**) indicates high ground saturation, signaling heightened landslide vulnerability even when immediate surface runoff appears moderate.

---

## ✨ Dashboard Features
* **Executive KPI Ribbon:** Instant visibility into *Monitored River Basins (9)*, *Peak Recorded Surge (3,175.87 $m^3/s$)*, *Max Single-Day Rainfall (343.7 mm)*, and live *Travel Advisory Status*.
* **4-Tier Slicer Control Panel:** Filter the entire dashboard seamlessly by **Season** (Pre-Monsoon, Winter), **Month**, **Year** (2023–2026), and **Basin** (Babai, Bagmati, etc.).
* **5 Core Analytical Visuals:**
  1. *Monthly Water Cycle (Combo Chart)*
  2. *Flood Danger Map of Nepal (Geospatial Risk Map)*
  3. *Seasonal Rainfall Distribution (Donut Chart)*
  4. *Ground Wetness & Landslide Risk Level (3D Column Comparison)*
  5. *Most Dangerous Rivers by Station (Horizontal Bar Chart)*

---

## 🚀 How to Use This Project
1. Download `Nepal_Flood_Risk_Intelligence_Dashboard.xlsx` from the `dashboard/` folder.
2. Open the file in **Microsoft Excel (2019, 2021, or Microsoft 365)** and click **Enable Content** if prompted.
3. Use the left-hand **Slicers** (Season, Month, Year, Basin) to dynamically update all KPIs, charts, and the travel advisory banner.
   
