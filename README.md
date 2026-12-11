# 📱 Mobile Sales Analysis Dashboard (Power BI)

An interactive **Power BI dashboard** that analyzes mobile phone sales across brands, cities, payment methods, and time periods (2021–2024). It helps uncover sales trends, top-performing brands, customer behavior, and regional performance.

---

## 📊 Dashboard Preview

![Dashboard Preview](Mobile%20sales%20analysis%20dashboard.png)

> If your preview file is a PDF, link it instead: [View Dashboard PDF](Mobile%20sales%20analysis%20dashboard.pdf)

---

## 🎯 Objectives

- Track overall sales performance with key KPIs
- Identify top-selling brands and best-performing cities
- Analyze yearly and daily sales trends
- Understand customer payment preferences
- Study customer ratings and age-wise purchasing behavior

---

## 📈 Key Insights

| Metric | Value |
|---|---|
| **Total Sales** | 307.79M |
| **Average Sales** | 203.30K |
| **Max Sale** | 625.52K |
| **Min Sale** | 10.50K |

- **Top brand:** Apple leads with ~66.96M in sales, followed by OnePlus (63.59M), Vivo (60.94M), Samsung (60.72M) and Xiaomi (55.57M).
- **Yearly trend:** Sales peaked in **2022 (~105M)**, followed by 2023 (~101.7M) and 2024 (~80.6M).
- **Payment methods:** Fairly even split – Credit Card (25.98%), UPI (25.89%), Debit Card (24.9%), Cash (23.16%).
- **Customer ratings:** Most customers gave high ratings (5★), showing strong satisfaction.
- **Geography:** Sales are spread across major cities including Delhi, Mumbai, Bangalore, Chennai, Kolkata, Lucknow, Ludhiana and more.

---

## 🧩 Dashboard Features

- **KPI cards** – Total, Average, Max and Min sales
- **Sales by Year** – Column chart of yearly performance
- **Sales & Units Sold by Day** – Combo chart (bars + line)
- **Sales by City** – Map visual
- **Sales by Payment Method** – Pie chart
- **Customer Ratings** – Funnel chart
- **Brand-wise Sales** – Summary table
- **Interactive slicers** – Month, Mobile Model, Brand, Year, Customer Age

---

## 🗂️ Dataset

The dataset contains mobile sales transactions with fields such as:

| Column | Description |
|---|---|
| Transaction ID | Unique ID for each sale |
| Date | Date of purchase |
| Brand | Apple, OnePlus, Samsung, Vivo, Xiaomi |
| Mobile Model | Model purchased |
| Units Sold | Quantity sold |
| Price Per Unit | Price of one unit |
| Total Sales | Units Sold × Price Per Unit |
| Customer Name | Name of the buyer |
| Customer Age | Age of the buyer |
| City | City of purchase |
| Payment Method | Credit Card, Debit Card, UPI, Cash |
| Customer Ratings | Rating given (1–5) |

---

## 🛠️ Tools & Technologies

- **Power BI Desktop** – Dashboard design & visualization
- **Power Query** – Data cleaning & transformation
- **DAX** – Measures and calculations

---

## 🔄 Data Preparation (Power Query)

- Imported raw data and checked data types
- Cleaned and formatted date columns
- Removed duplicates and handled null values
- Created a calculated `Total_Sales` column

See [`Power Query.png`](Power%20Query.png) for the transformation steps.

---

## 📁 Repository Structure

```
power-bi-dashboard/
├── Mobiles sales deshboard.pbix          # Power BI project file
├── Mobile sales analysis dashboard.pdf   # Dashboard export
├── Power Query.png                       # Power Query steps screenshot
└── README.md                             # Project documentation
```

---

## 🚀 How to Use

1. Clone or download this repository
   ```bash
   git clone https://github.com/<your-username>/power-bi-dashboard.git
   ```
2. Open **`Mobiles sales deshboard.pbix`** in **Power BI Desktop**
3. Use the slicers (Month, Brand, Year, Model, Customer Age) to explore the data

---

## 👤 Author

**Your Name**
🔗 [LinkedIn](https://www.linkedin.com/in/your-profile) | 📧 your.email@example.com

---

⭐ If you found this project useful, consider giving it a star!
