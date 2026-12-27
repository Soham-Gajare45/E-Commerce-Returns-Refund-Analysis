# 🛒 E-Commerce Returns & Refund Analysis | Power BI

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/DAX-22%20Measures-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Pages-2-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Domain-E--Commerce-orange?style=for-the-badge" />
</p>

## 📌 Project Overview

This project focuses on analyzing e-commerce order returns, refund amounts, product return behaviour, and return patterns using **Microsoft Power BI**.

The objective is to understand why customers return products, identify categories and return reasons contributing to high returns, evaluate the financial impact of refunds, and monitor return performance over time.

I developed an interactive **two-page Power BI dashboard** using Power Query, data modelling, DAX measures, and time intelligence to transform raw e-commerce data into meaningful business insights.

## 📊 Dashboard Preview

### 1️⃣ Returns Overview

![Returns Overview](Screenshots/power_bi.png)

This page provides an overview of order performance, return trends, refund amounts, and return reason analysis.

**Key Metrics:**
- 📦 Total Orders
- 🔄 Returned Orders
- 📉 Return Rate %
- 💰 Refund Amount
- 📊 Returned Units
- 🏆 Return Reason Ranking
- 📈 Cumulative Return Units
- 📅 Month-over-Month (MoM) Analysis

### 2️⃣ Return Insights

![Return Insights](Screenshots/power_bi_pg2.png)

This page focuses on deeper analysis of product returns, return duration, and product-level performance.

**Key Metrics:**
- ⏱️ Average Return Days
- 📈 Average Return Days MoM Variation
- 🏷️ Top Return Category
- 🔍 Top Return Reason
- 💸 Average Discount %
- 🎨 Product Return Colour (Conditional Formatting)

## 🗂️ Data Model

The project uses a structured data model consisting of a fact table and dimension tables.

| Table | Description |
|---|---|
| `Fact_Orders` | Main order and return transaction data |
| `Dim_Date` | Custom date dimension for time intelligence |
| `Dim_Products` | Product and category information |
| `Dim_ReturnReason` | Return reason information |

📅 The custom date table contains Year, Month, Quarter, Year-Month, Day, Week Number, and other date attributes.

🔗 A one-to-many relationship connects `Dim_Date[Date]` with `Fact_Orders[Order_Date]` for time-based calculations.

## 🧮 DAX Measures

A total of **22 DAX measures** were developed across two report pages.

| Dashboard Page | Measures |
|---|---:|
| 📊 Page 1 – Returns Overview | 16 |
| 🔍 Page 2 – Return Insights | 6 |
| **Total** | **22** |

**⚙️ Key DAX Functions Used:**

`CALCULATE()` · `SUMX()` · `DIVIDE()` · `DISTINCTCOUNT()` · `RANKX()` · `FILTER()` · `ALL()` · `ALLSELECTED()` · `DATEADD()` · `SWITCH()` · `TOPN()` · `CONCATENATEX()` · `REMOVEFILTERS()` · `AVERAGE()`

📁 Detailed DAX documentation is available in the `DAX` folder.

## 💡 Business Questions Addressed

1. What percentage of total orders are returned?
2. What is the financial impact of product refunds?
3. Which return reasons contribute the highest number of returned units?
4. Which product category has the highest return volume?
5. How are orders, returns, return rates, and refunds changing month over month?
6. How long does it take customers to return products?
7. What is the average discount offered on products?
8. Which products have return rates higher than the overall return rate?

## 🛠️ Tools & Technologies

<p>
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Power%20Query-217346?style=flat-square&logo=microsoft-excel&logoColor=white" />
  <img src="https://img.shields.io/badge/DAX-4479A1?style=flat-square" />
  <img src="https://img.shields.io/badge/Data%20Modeling-6A5ACD?style=flat-square" />
  <img src="https://img.shields.io/badge/Data%20Visualization-FF8C00?style=flat-square" />
</p>

- 📊 Microsoft Power BI
- 🔄 Power Query
- 🧮 DAX (Data Analysis Expressions)
- 🗂️ Data Modelling
- 📅 Time Intelligence
- 📈 KPI Development
- 🎯 Data Visualization

## 🎓 Key Learning Outcomes

- Developed interactive multi-page Power BI dashboards.
- Created custom date tables.
- Built DAX measures for business KPIs.
- Performed month-over-month analysis.
- Implemented ranking and cumulative percentage calculations.
- Applied conditional formatting for product performance.
- Understood e-commerce return and refund metrics.
- Converted business questions into analytical insights.

## 📁 Repository Structure

```text
E-Commerce-Returns-Refund-Analysis/
│
├── 📂 DAX/
│   ├── Dim_Date_Measures
│   ├── Page1_Measure.txt
│   └── Page2_Measures
│
├── 📂 Dataset/
│   └── Ecommerce_Returns_Refunds_Raw_Dataset_2025.xlsx
│
├── 📂 PowerBI/
│   └── E-Commerce_Returns_Refund_Analysis.pbix
│
├── 📂 Screenshots/
│   ├── power_bi.png
│   └── power_bi_pg2.png
│
├── 📄 LICENSE
└── 📄 README.md
```

## 👨‍💻 Author

**Soham Gajare**

🎯 Aspiring Data Analyst | Product Analytics Enthusiast

🐙 GitHub: [Soham-Gajare45](https://github.com/Soham-Gajare45)

---

<p align="center">
  ⭐ If you find this project interesting, feel free to explore the repository!
</p>

<p align="center">
  <i>Turning data into meaningful business insights. 📊</i>
</p>
