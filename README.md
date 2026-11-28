# Sales Performance Analytics Dashboard (Power BI)

An interactive, 17-page Power BI report that analyses sales performance across time, products, categories, customers and countries. It tracks growth (YoY, QoQ, MoM), discounts, customer ranking, pricing, seasonality and delivery performance using a relational data model and custom DAX measures.

**Tools:** Power BI Desktop, DAX, Data Modeling
**Dataset:** Northwind sales dataset
**Role:** Sole developer (data modeling, DAX measures, dashboard design, analysis)

---

## Objectives

- Track key sales KPIs (net sales, orders, average order value, discount %) in one place
- Compare performance over time (year, quarter, month) and against the previous period
- Identify top and bottom products, categories, customers and countries
- Understand how discounts and pricing relate to sales volume
- Highlight seasonality and customer-retention risk

---

## Data Model

The model has 7 related tables and a custom date table:

| Table | Purpose |
|---|---|
| `orders` | Order-level information (dates, customer, employee, shipper) |
| `order_details` | Line items: product, quantity, unit price, discount |
| `customers` | Customer name and country |
| `products` | Product details |
| `categories` | Product categories |
| `employees` | Sales employees |
| `shippers` | Shipping companies |
| `Dim_Date_Table` | Custom date dimension (Year, Quarter, Month) for time intelligence |
| `measures` | Dedicated table holding all DAX measures |

Relationships follow a star-style layout, with the date table used for all time-based analysis.

---

## Key DAX Measures

- **Sales:** Net Sales, Total Sales, Average Selling Price, Total Quantity
- **Orders and customers:** Total Orders, Average Order Value, Customer Count, Churned Customers
- **Time intelligence:** Sales MTD / QTD / YTD, Previous Year Sales, Previous Year YTD, Last Month Sales, Rolling 3-Month Sales
- **Growth:** YoY Change, YoY Growth %, QoQ Growth %, MoM Growth %
- **Discounts:** Total Discount, Discount %, Discounted Orders %
- **Ranking and share:** Customer Rank, Category Rank, Net Sales % of Total
- **Pareto / ABC:** Product Cumulative %, ABC Class
- **Operations:** Sales per Employee, On-Time Delivery %
- **Conditional formatting measures:** colour logic for YoY and QoQ growth, top 10 customers, top 3 categories and ABC classes

---

## Report Pages

| Page | What it shows |
|---|---|
| Overview | KPI cards (net sales, orders, AOV, discount %, customers, on-time delivery %) with slicers for year, country and category, plus navigation buttons |
| Yearly / Quarterly Sales | Net sales by year and quarter with YoY and QoQ growth |
| Current vs Previous Year | Monthly sales against previous-year sales, YoY KPI card and rolling 3-month trend |
| Time Intelligence | MTD, QTD and YTD sales cards with year slicer |
| MoM Growth | Month-over-month growth chart and last-month comparison |
| Seasonality | Monthly heat map of sales by year |
| Orders | Total orders by month |
| Sales by Country | Treemap of net sales by country |
| UK vs USA | Side-by-side comparison of sales per employee, AOV, discount % and orders |
| Top 10 Customers | Customer ranking with share of total sales and orders |
| Category Performance | Category ranking, sales share, quantity and discount % |
| Top and Bottom Products | Best and worst products by net sales |
| Pareto Chart | Product ABC analysis with cumulative sales % |
| Pricing | Average selling price vs quantity sold by category and product |
| Discount | Average discount % by category |
| Discount Effectiveness | Relationship between discount level and quantity sold |
| Customer Churn by Country | Churned customers by country |

---

## Key Insights

> Replace the placeholders below with findings from your own dashboard.

1. **[Top category / product]** contributed **[X]%** of total net sales.
2. Net sales grew / declined **[X]%** year over year in **[year]**.
3. The top 10 customers accounted for **[X]%** of net sales.
4. **[Country]** was the highest-selling country; **[month]** was the peak sales month.
5. Discounts of **[range]** were associated with **[higher / no change in]** order quantity.

---

## Screenshots

> Add images to a `screenshots/` folder and update the file names below.

![Overview](screenshots/overview.png)
![Sales Trend](screenshots/sales-trend.png)
![Pareto Analysis](screenshots/pareto.png)
![Customer Ranking](screenshots/top-customers.png)

A full PDF export of the report is available in this repository: `Power_BI_Report.pdf`

---

## How to Open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Download `power_bi_final_project.pbix` from this repository.
3. Open it in Power BI Desktop and use the slicers and navigation buttons to explore.

---

## Skills Demonstrated

Data modeling, DAX, time intelligence, KPI design, dashboard design, conditional formatting, Pareto (ABC) analysis, growth analysis (YoY / QoQ / MoM), discount and pricing analysis, customer ranking, data storytelling.

---

## Author

**Abhijith V V**
[LinkedIn](https://www.linkedin.com/in/abhijith2002) | [GitHub](https://github.com/Abhijithkklm) | vvabhijith64@gmail.com
