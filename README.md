# 🍕 Domino's Pizza Sales Dashboard (Excel Project)

An interactive Excel dashboard that tracks pizza sales (revenue, orders, peak hours, best sellers, categories and sizes) on a single screen, filtered by month and time of day.

![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?logo=microsoftexcel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-blue)
![Power Pivot](https://img.shields.io/badge/Power%20Pivot-Data%20Model-orange)

![Domino's Pizza Sales Dashboard](dominos-pizza-dashboard.png)

*Preview: full year 2024.*

*This is a personal learning project and is not affiliated with or endorsed by Domino's.*

## 📌 Table of Contents

- [Project Purpose](#-project-purpose)
- [Dataset Information](#-dataset-information)
- [Tools Used](#-tools-used)
- [Data Cleaning Steps](#-data-cleaning-steps)
- [Analysis](#-analysis)
- [Key Findings](#-key-findings)
- [How to Use](#-how-to-use)
- [Known Limitations](#-known-limitations)

## 🎯 Project Purpose

A pizza business needs to know when demand peaks and what sells. This dashboard answers:

- What is the total revenue and the average order value?
- How do sales change month by month?
- At what times of day do orders peak?
- Which weekdays have the highest and lowest sales?
- Which pizza category earns the most?
- What are the top 5 pizzas by quantity sold?
- Which pizza size sells the most?

## 📊 Dataset Information

| Property | Detail |
|---|---|
| File | `dominos-pizza-sales-data.csv` |
| Records | 48,620 order lines (21,350 orders) |
| Pizzas sold | 49,574 |
| Period | January to December 2024 |
| Raw columns | 10 |
| Data quality | No blank values or duplicate rows |

| Column | Description |
|---|---|
| `pizza_id` | Unique identifier for each order line |
| `order_id` | Order identifier; one order can have several lines |
| `pizza_name_id` | Pizza code, ending in a size code (`s`, `m`, `l`, `xl`, `xxl`) |
| `quantity` | Number of pizzas |
| `order_date` | Date of the order (`DD-MM-YYYY`) |
| `order_time` | Time of the order, separated by dots (`HH.MM.SS`) |
| `price` | Price per pizza in ₹ |
| `pizza_category` | Chicken, Classic, Supreme or Veggie |
| `pizza_ingredients` | List of ingredients |
| `pizza_name` | Full pizza name |

## 🛠 Tools Used

- **Microsoft Excel**: dashboard design and reporting
- **Power Query**: CSV import, cleaning and added columns
- **Power Pivot (Data Model)**: data modelling and calculations
- **PivotTables and PivotCharts**: summaries and visuals
- **Slicers**: month and time of day filtering

## 🧹 Data Cleaning Steps

All steps are performed in Power Query, so they can be re-applied on refresh. The source file location is set through a `FilePath` parameter.

1. Imported the CSV file and promoted the first row to headers.
2. Replaced dots with colons in `order_time` and set the data types.
3. Created a `Sizes` column (Small to Extra Extra Large) from the code in `pizza_name_id`.
4. Removed "The" and "Pizza" from pizza names for shorter labels.
5. Added `Hour` and short `Day Name` columns.
6. Added a `Time of Day` column (see table below).
7. Calculated `Total_Sales` as quantity × price.

| Time of Day | Order Time |
|---|---|
| Morning | Before 12:00 |
| Afternoon | 12:00 to 15:59 |
| Evening | 16:00 to 19:59 |
| Night | 20:00 onwards |

## 📈 Analysis

| Area | Metric | Visual |
|---|---|---|
| Headline figures | Total sales, average order value and total orders | KPI cards |
| Monthly trend | Sales by month | Line chart with linear trendline |
| Peak hours | Order lines by hour | Line chart with moving average |
| Best sellers | Top 5 pizzas by quantity | Bar chart |
| Weekdays | Sales by day | Line chart |
| Categories | Revenue by pizza category | Column chart |
| Sizes | Share of pizzas sold by size | Pie of pie chart |

## 💡 Key Findings

Based on all 48,620 order lines (2024).

| Metric | Value |
|---|---|
| Total sales | ₹2,45,35,802 |
| Total orders | 21,350 |
| Average order value | ₹1,149 |
| Pizzas sold | 49,574 |

- **Lunch is the biggest rush.** 12:00 to 13:59 accounts for about 26% of order lines, with a second peak from 17:00 to 18:59.
- **Wednesday leads and Friday trails.** Sales are ₹40,20,537 on Wednesday and ₹29,98,614 on Friday.
- **Friday gets about 24% fewer orders than Wednesday,** mostly at lunch (11 to 2) and after 8 pm, while average order value stays close (about ₹1,139 versus ₹1,161). So the gap is a traffic problem, not a basket-size problem.
- **July is the best month** (₹21,76,737) and October the lowest (₹19,20,828). The gap is small, so sales are fairly steady.
- **Classic is the top category,** with 26.9% of revenue, followed by Supreme (25.5%), Chicken (24.0%) and Veggie (23.7%).
- **Classic Deluxe sells the most** (2,453 pizzas), but **Thai Chicken earns the most** (₹13,03,028).
- **Large is the favourite size,** with 38.2% of pizzas sold and 45.9% of revenue. XL and XXL together are about 1%.
- **XL and XXL are offered on only one pizza each,** so their low share reflects limited choice, not necessarily low demand.

### Suggested Actions

- Schedule extra staff and prepare ingredients ahead of the lunch and evening peaks.
- Test a Friday offer to lift the weakest day.
- Review the XL and XXL sizes before removing them: compare revenue share, the number of pizzas offered in these sizes, and preparation and packaging costs.

## 🚀 How to Use

**Requirements:** Microsoft Excel for Windows with Power Query and Power Pivot (Microsoft 365 recommended).

1. Clone or download this repository.
2. Open `dominos-pizza-sales-dashboard.xlsx` and go to the **Dashboard** sheet.
3. Use the **Month** and **Time of Day** slicers to filter the report.

**To refresh the data:** the CSV location is stored in a Power Query parameter named `FilePath`. Update it once to match your computer.

1. Go to **Data → Get Data → Launch Power Query Editor**.
2. In the editor, click **Home → Manage Parameters**.
3. Select `FilePath` and set **Current Value** to the full path of the CSV file, without quotes. For example:
   `E:\Excel Projects\dominos-pizza-sales-data\dominos-pizza-sales-data.csv`
4. Click **OK**, then **Home → Close & Load**.
5. Click **Data → Refresh All**.

### Repository Structure

```
├── README.md
├── dominos-pizza-dashboard.png
├── dominos-pizza-sales-dashboard.xlsx
└── dominos-pizza-sales-data.csv
```

## ⚠️ Known Limitations

- **One year of data:** seasonal patterns cannot be confirmed from a single year.
- **The data covers:** 358 of 366 days in 2024. No records exist for 29 Feb, 24–25 Sep, 5, 12, 19 and 26 Oct, and 25 Dec, so monthly and weekday totals are affected.
