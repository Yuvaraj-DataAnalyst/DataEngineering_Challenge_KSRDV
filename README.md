🍽️ Swiggy Food Delivery Data Engineering Project
<p align="center"> <img src="https://img.shields.io/badge/Platform-Microsoft%20Fabric-blue?style=for-the-badge&logo=microsoft" /> <img src="https://img.shields.io/badge/Language-PySpark-orange?style=for-the-badge&logo=apache-spark" /> <img src="https://img.shields.io/badge/Query-SQL-green?style=for-the-badge&logo=postgresql" /> <img src="https://img.shields.io/badge/Storage-Delta%20Lake-purple?style=for-the-badge" /> <img src="https://img.shields.io/badge/Version%20Control-GitHub-black?style=for-the-badge&logo=github" /> </p>
📌 Project Overview

🚀 End-to-end Data Engineering Pipeline built using Microsoft Fabric to transform raw Swiggy food delivery data into actionable insights.

🔍 This project covers:

➡️Data Ingestion

➡️Data Cleaning (PySpark)

➡️Data Transformation

➡️Data Warehousing

➡️SQL Analytics

| Layer        | Description                               |
| ------------ | ----------------------------------------- |
| Data Source  | CSV File                                  |
| Bronze Layer | Raw data stored in Lakehouse              |
| Processing   | PySpark Notebook                          |
| Silver Layer | Cleaned data stored as Delta Tables       |
| Pipeline     | Data movement from Lakehouse to Warehouse |
| Gold Layer   | Data Warehouse tables                     |
| Analytics    | SQL-based reporting and insights          |

| 🧩 Category     | 🚀 Tools         |
| --------------- | ---------------- |
| Platform        | Microsoft Fabric |
| Processing      | PySpark          |
| Storage         | Delta Lake       |
| Query Engine    | SQL              |
| Version Control | GitHub           |

    
## 🧹 Data Cleaning (PySpark)

- ✅ **Missing Values**
  - Fill categorical columns with `"Unknown"`
  - Fill numerical columns with `0` or median

- ✅ **String Cleaning**
  - Use `trim()`, `initcap()`, `regexp_replace()`

- ✅ **Rating Conversion**
  - Convert `"4.5/5"` format into `Float`

- ✅ **Data Validation**
  - Remove or filter negative values

- ✅ **Conditional Logic**
  - Set `delivery_time` and `distance_km` to `NULL` if `online_order = 'No'`

## 📊 Data Analysis - 💰 Sales & Revenue

💵 Total Revenue | 🍜 Top 5 Cuisines | 📍 Revenue by Location | 🧾 Average Order Value | 🔝 Top 10 High Orders

## 🚚 Operational Efficiency

⏱️ Avg Delivery Time | ⚡ Fastest Restaurants | 📍 Location Delays | 🛣️ Distance Impact | ✅ Delivery Success Rate

## 👥 Customer Behavior

📱 Online vs Offline Orders | 🍽️ Booking Impact | 🕒 Peak Hours | 📍 Popular Locations | 📦 Quantity Trends

## ⭐ Quality & Ratings

🌟 Top Rated Restaurants | 🍛 Best Cuisine | 📊 Rating vs Spend | ⚠️ Low Rating Audit | 🏙️ City-wide Rating

## 🧱 Data Model (Star Schema)

### 📌 Fact Table

| 📊 Table | 🧾 Columns |
|---------|------------|
| Fact_Orders | order_id (PK), restaurant_key (FK), location_key (FK), time_key (FK), total_amount, ordered_qty, distance_km, rating_numeric |

### 📌 Dimension Tables

| 📂 Table | 🧾 Columns |
|----------|------------|
| Dim_Restaurant | restaurant_key, restaurant_name, cuisine_type |
| Dim_Location | location_key, area_name, city_name |
| Dim_Time | time_key, full_timestamp, hour, day_name, is_weekend |

📈 Key Highlights

✨ Built a complete ETL Pipeline
✨ Implemented real-world data cleaning techniques
✨ Designed Star Schema Data Model
✨ Generated business insights using SQL


📢 Let's Connect!

If you found this project useful:

⭐ Star this repo

🍴 Fork it

📢 Share it
