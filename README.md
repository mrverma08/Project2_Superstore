# Superstore Sales Performance Dashboard (Power BI)

## Business Problem
Analysis of 9,994 retail orders (2014–2017) to identify revenue drivers, regional performance, and profit leaks across product categories and sub-categories.

## Dashboard Preview
### Executive Overview
![Executive Overview](Screenshots/Executive_overview.png)

### Detail Analysis
![Detail Analysis](Screenshots/Detailed_analysis.png)

### Data Model (Star Schema)
![Data Model](Screenshots/Data_model.png)

## Dataset
Superstore Sales dataset (Kaggle) — 21 columns, cleaned and modeled into a Star Schema in Power Query.
- **Fact_Sales**: Order-level sales, profit, quantity, discount
- **Dim_Products**: Product ID, Category, Sub-Category, Product Name
- **Dim_Customers**: Customer ID, Segment, City, State, Region
- **Dim_Date**: Calendar table with Year, Quarter, Month, MonthNum

## Business Questions
1. How do total sales, profit, and profit margin trend by month and year?
2. Which regions and sub-categories drive the most revenue?
3. Which high-sales products have negative or low profit margins (profit leaks)?

## Key Insights
- **Total Revenue & Margin:** $2,297,200.86 total sales (rounded to $2.30M on KPI card), $286.40K total profit, 12.47% overall profit margin across ~5K orders.
- **Last Year Regional Split:** West led with 33.53% ($524.4K), followed by East 26.17% ($409.25K), Central 22.06% ($344.95K), South 18.25% ($285.38K) of $1.56M sales last year.
- **Top Sub-Categories:** Phones ($330.01K), Storage ($223.84K), and Binders ($203.41K) are the highest-grossing sub-categories.
- **Profit Leak Alert:** Canon imageCLASS 2200 Copier generated $61,599.82 at 40.91% margin, while high-sales products like Cisco TelePresence (-8.00%), GBC DocuBind (-10.45%), and Lexmark MX611 (-27.27%) are losing money and need pricing/discount review.

## Tools & Skills
- **Power BI Desktop**: Power Query ETL, Star Schema modeling, DAX, Drillthrough, Conditional Formatting
- **DAX Measures**: Total Sales, Total Profit, Profit Margin %, Total Orders, Sales LY (`SAMEPERIODLASTYEAR`), YoY Growth %
- **Excel / Power Query**

## Repository Files
- `Superstore_Sales_Dashboard.pbix` — Power BI dashboard file
- `README.md` — Project documentation
- `screenshots/` — Dashboard pages and data model screenshots
