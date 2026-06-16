# 📊 Business Sales & Profit Dashboard

> An interactive Excel dashboard analysing **8,314 sales transactions** across 4 years (2021–2024), covering revenue trends, profit margins, category performance, and state-wise distribution across 49 US states.

---

## 📸 Preview
![Dashboard](dashboard_preview.png)

## 📁 File

| File | Description |
|---|---|
| `Business Sales & Profit.xlsx` | Raw data + interactive dashboard with charts, slicers, and pivot tables |

---

## 📌 Dataset Overview

| Metric | Value |
|---|---|
| **Total Records** | 8,314 transactions |
| **Time Period** | Jan 2021 – Dec 2024 |
| **Total Revenue** | $1,928,887 |
| **Total Profit** | $247,961 |
| **Profit Margin** | ~12.9% |
| **States Covered** | 49 US states |
| **Categories** | 3 (Furniture, Office Supplies, Technology) |
| **Sub-Categories** | 17 |

---

## 🗂️ Dataset Columns

| Column | Description |
|---|---|
| `Order Date` | Date of the transaction |
| `Customer Name` | Name of the customer |
| `State` | US state where order was placed |
| `Category` | Product category (Furniture / Office Supplies / Technology) |
| `Sub-Category` | Product sub-category (Chairs, Binders, Phones, etc.) |
| `Product Name` | Full product name |
| `Sales` | Revenue from the order ($) |
| `Quantity` | Units ordered |
| `Profit` | Profit from the order (can be negative) |
| `Month` | Month of order (Jan–Dec) |
| `Year` | Year of order (2021–2024) |

---

## 📊 Dashboard Features

- **KPI Summary** — Total Sales, Total Profit, Profit Margin, Order Count
- **Monthly Sales Trend** — Line chart showing revenue movement across all months
- **Sales by Category** — Comparing Furniture vs Office Supplies vs Technology
- **Profit by Sub-Category** — Identifies most and least profitable product lines
- **State-wise Sales** — Geographic distribution across 49 states
- **Year-over-Year Comparison** — 2021 vs 2022 vs 2023 vs 2024 performance
- **Interactive Slicers** — Filter by Year, Month, Category, and State

---

## 🔍 Key Insights

- **Technology** has the highest average order value
- **Furniture** shows the most negative-profit transactions (discounting risk)
- **Office Supplies** generates the highest volume of orders
- **Q4 (Oct–Dec)** consistently peaks in sales across all years
- Several states show high sales but low profit — indicating discount-heavy regions

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| **Microsoft Excel** | Data cleaning, Pivot Tables, Charts, Dashboard |
| **Excel Slicers** | Interactive filtering by Year / Month / Category |
| **Conditional Formatting** | Highlighting profit vs loss rows |
| **Pivot Charts** | Visual summaries of aggregated data |

---

## 🚀 How to Use

1. Download `Business_Sales_and_Profit.xlsx`
2. Open in **Microsoft Excel** (2016 or later recommended)
3. Navigate to the **Dashboard** sheet
4. Use the **slicers** to filter by Year, Month, or Category
5. Charts update automatically based on your selection

---

## 📂 Repo Structure

```
business-sales-profit-dashboard/
├── Business_Sales_and_Profit.xlsx    ← main file (data + dashboard)
```

---

## 💡 Skills Demonstrated

- Data cleaning and preparation in Excel
- Pivot Tables and Pivot Charts
- Dashboard design with slicers and dynamic charts
- Business KPI reporting (Revenue, Profit, Margin)
- Year-over-Year and Month-over-Month trend analysis
