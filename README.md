# 🏠 UK Property Price Analysis (2010–2024)

## 📖 Overview
This project analyses **UK Property Price Analysis** across regions and property types from **2010–2024**, using the official **HM Land Registry UK House Price Index (HPI)** data.  
It includes **cleaning, transformation, exploratory data analysis (EDA), forecasting, and Tableau visualization** to identify market insights and long-term trends.

---

## 🎯 Objectives
- Understand **how average house prices** evolved over time (regionally and nationally).
- Compare **property type performance** (Detached, Semi-Detached, Terraced, Flat).
- Measure **yearly growth rates** by region.
- Build an **interactive Tableau dashboard** to visualize insights.

---

## 🗂️ Data Source
Data sourced from [HM Land Registry – UK House Price Index](https://www.gov.uk/government/collections/uk-house-price-index-reports).

Files included:
- `UK-HPI-full-file-2024-09.csv` (Raw official dataset)
- Processed files (generated via Python):
  - `summary_insights_yearly.csv`
  - `yearly_growth_per_region.csv`
  - `property_type_price.csv`
  - `all_in_one_tableau.csv`

---

## 🧰 Tools & Libraries

| Tool | Use |
|------|-----|
| **Python (Pandas, Seaborn, Matplotlib)** | Data cleaning, transformation, and visualization |
| **Tableau** | Dashboard and storytelling |
| **GitHub** | Version control and portfolio hosting |
| **HM Land Registry Data** | Official UK housing data source |

---

## ⚙️ Workflow Summary

### **1. Data Cleaning**
- Standardized column names
- Removed missing and invalid rows
- Filtered for valid regions and years
- Converted date fields and extracted year

### **2. Transformation**
- Aggregated average prices by region and property type
- Computed yearly growth rates
- Generated clean, analysis-ready tables

### **3. Analysis & Insights**
- UK-wide yearly average and growth summary
- Regional growth patterns
- Top/bottom 5 regions by average price (latest year)
- Comparative property type analysis

### **4. Visualization (Tableau)**
Interactive dashboard includes:
- 🗺️ **UK Map** – Average Price by Region  
- 📈 **Line Chart** – UK Price Trend Over Time  
- 🔥 **Heatmap** – Growth % by Region & Year  
- 🏡 **Bar Chart** – Property Type Comparison  
- 🎚️ **Dashboard Filters** – Year, Property Type, Region  

[👉 View Tableau Dashboard (sample link)](https://public.tableau.com/views/UK_Property_Price_Analysis2010-2024/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)  
*(replace with your own Tableau Public link)*

---

## 📊 Example Visuals

### **1️⃣ UK Average Price Trend**
![UK Average Price Trend](images/uk_avg_price_trend.png)

### **2️⃣ Heatmap – Yearly Growth % by Region**
![Yearly Growth Heatmap](images/heatmap_top15_growth.png)

---

## 💡 Key Insights

| Insight | Description |
|----------|--------------|
| **London & South East** | Remain the most expensive regions with steady long-term growth. |
| **North East & Northern Ireland** | Show affordability but slower appreciation. |
| **Flats** | Experienced slower growth than detached/semi-detached homes since 2020. |
| **Post-2020 trend** | Price acceleration peaked during the pandemic, followed by stabilization. |

---

## 🏁 How to Run

1️⃣ Clone this repository  
```bash
git clone https://github.com/Safeer0786/UK_Property_Price_Analysis_2010-2024.git
cd UK_Property_Price_Analysis_2010-2024

## Contact
Safeer Ahmad — Data Analyst  
LinkedIn: linkedin.com/in/safeerzaid