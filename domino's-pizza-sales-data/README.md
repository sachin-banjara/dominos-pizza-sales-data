# Domino’s Pizza Sales Dashboard

![Domino's Pizza Sales Dashboard](dashboard-image.PNG)

## Project purpose

An interactive Excel dashboard that shows how pizza sales vary by month, day, hour, category and size, so that decisions about staffing, stock and offers can be based on data.

## Dataset information

Order-line level pizza sales data for 2024. Each row is one pizza item within an order, with order ID, date, time, quantity, price, pizza name, category and ingredients.

## Tools used

- **Power Query** for cleaning and helper columns
- **Power Pivot and DAX measures** for total sales, total orders and average order value
- **Pivot Tables and Pivot Charts** for analysis
- **Slicers** for filtering by month and time of day

## Data cleaning steps

1. Imported the CSV and promoted the first row to headers.
2. Fixed time values that used dots instead of colons, then set data types.
3. Extracted the size code from `pizza_name_id` and converted it to readable size names.
4. Removed “The” and “Pizza” from pizza names.
5. Added **Hour**, **Day Name** (3 letters), **Time of Day** and **Total_Sales** (quantity × price) columns.

## Analysis

- What is the total revenue from all pizza orders?
- What are the monthly sales trends?
- How are orders distributed across the hours of the day?
- Which days of the week have the highest and lowest sales?
- What is the average order value?
- What is the peak order time?
- Which pizza category generates the most revenue?
- What are the top 5 best-selling pizzas by quantity?
- Are there any seasonal trends?
- Which pizza size is ordered the most?

## Important findings

- Orders peak around lunch (12 PM to 2 PM), with a second rise in the early evening.
- Wednesday has the highest sales and Friday the lowest.
- July is the strongest month, while September and October are the weakest.
- Weekends do not show higher sales than midweek.
- The Classic category earns the most revenue.
- Classic Deluxe is the best-selling pizza.
- Large is the most ordered size, followed by Medium and Small. Extra large sizes are a very small share.

## How to use the project

1. Download `dominos-pizza-sales-data.xlsx` and open it in Excel 2016 or later.
2. Go to the **Dashboard** sheet.
3. Use the month and **Time of Day** slicers to filter the results.
4. To refresh with new data, change the CSV file path in Power Query to your own location, then click **Data → Refresh All**.
