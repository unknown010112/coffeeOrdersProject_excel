![image](project.png)

# 📊 Coffee Sales Analysis Portfolio Project

## 🎯 Project Objective

This project serves as a comprehensive case study analyzing a coffee company's sales data. The primary goal is to transform raw transactional data into strategic, actionable insights. The analysis focuses on identifying key growth drivers, understanding customer behavior, and evaluating sales performance across different regions and products.

---

## 🚀 Live Dashboard

All key findings and Key Performance Indicators (KPIs) have been summarized and visualized in a dynamic, interactive dashboard.

- **[Link to Live Interactive Dashboard (e.g., Power BI / Tableau Public)]**

---

## 💡 Key Business Questions Answered

As part of this analysis, I focused on answering the following critical business questions:

1.  Which geographic regions (countries) are the top performers in terms of sales?
2.  Who are the most valuable customers (Top 5) for the business?
3.  What are the month-over-month sales trends over the past four years?
4.  Which coffee types (products) are the best-sellers?

---

## 🛠️ My Process & Tools Used (Methodology)

To complete this project, I followed a structured data analysis workflow:

### 1. Data Collection & Understanding

- The project began with 3 raw data sources:
  - `orders.csv`: Detailed transaction records.
  - `customers.csv`: Customer demographic information.
  - `products.csv`: Product details (coffee types, prices).

### 2. Data Cleaning & Transformation (ETL)

- **Tool:** Microsoft Excel (and/or Power Query).
- **Process:**
  - Inspected data for missing values and duplicates.
  - Standardized data formats (especially dates) to ensure analytical accuracy.
  - Verified data consistency across all tables.

### 3. Data Modeling

- **Tool:** Excel (Data Model / Pivot Tables) or Power BI.
- **Process:**
  - An efficient data model was built by creating relationships between the tables.
  - **Relationships:**
    - `customers.csv` ↔ `orders.csv` (on `Customer ID`).
    - `products.csv` ↔ `orders.csv` (on `Product ID`).
  - This step was crucial for enabling multi-dimensional analysis (e.g., analyzing sales of a specific product to customers in a specific country).

### 4. Analysis & Aggregation

- **Tool:** Microsoft Excel (Pivot Tables).
- **Process:**
  - Created several pivot tables to aggregate the raw data and answer the key business questions. This process generated the summary files:
    - `TotalSales.csv`: A summary of sales by month, year, and coffee type.
    - `CountryBarChart.csv`: Total sales aggregated by country.
    - `Top5Customers.csv`: A list of the Top 5 customers by total sales.

### 5. Data Visualization

- **Tool:** Power BI (inferred from the dashboard image).
- **Process:**
  - Used the aggregated data (CSVs) to build the final interactive dashboard.
  - Selected appropriate charts (e.g., bar charts, line charts, KPIs) to clearly communicate each insight.

---

## 📈 Key Findings & Insights

The analysis revealed several significant insights:

- 🌍 **Geographical Dominance:**

  - The **United States** is the dominant market by a significant margin, generating **$35,638.88** in sales.
  - **Ireland** follows as the second-largest market (**$6,696.86**), with the **United Kingdom** in third (**$2,798.51**).
  - 💡 **Recommendation:** Focus marketing and sales efforts on the US market while exploring expansion opportunities in Ireland.

- 👥 **High-Value (VIP) Customers:**

  - The top customer is **Allis Wilmore**, with a total spend of **$317.07**.
  - Followed by **Brenn Dundredge** (**$307.04**) and **Terri Farra** (**$289.11**).
  - 💡 **Recommendation:** Launch a loyalty program or exclusive offers to target these high-value customers and ensure retention.

- ☕ **Product Performance Over Time:**
  - The `TotalSales.csv` file provides a granular view of the sales performance for Arabica, Excelsa, Liberica, and Robusta from 2019 to 2022.
  - 💡 **Recommendation:** This detailed data can be used as a foundation for building a forecasting model to predict future sales and optimize inventory management.

---

## 💼 Skills Demonstrated

- **Statistical & Data Analysis**
- **Data Cleaning & ETL (Extract, Transform, Load)**
- **Data Modeling & Relationships**
- **Advanced Pivot Tables**
- **Data Visualization & Dashboarding**
- **Tools:** Advanced Microsoft Excel, Power BI (or similar BI tool).
