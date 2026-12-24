# Superstore Sales Performance Dashboard

## Business Problem
Analysis of 9,994 retail orders (2014–2017) to identify revenue drivers, regional performance, and profit leaks across product categories.

## Dataset
Superstore Sales dataset (Kaggle) — 21 columns, single flat table cleaned and modeled into a Star Schema in Power Query.

## Business Questions
1. How have sales trended year-over-year across months and regions?
2. Which categories and sub-categories drive the most revenue?
3. Which products generate high sales but negative or low profit margins?

## Key Insights
- **Total Revenue & Margin:** $2.30M in total sales and $286.40K in profit (12.47% overall profit margin) across 5K orders.
- **Regional Split (Last Year):** West led with 33.53% ($524.4K) of $1.56M sales last year, followed by East (26.17%), Central (22.06%), and South (18.25%).
- **Top Revenue Sub-Categories:** Phones ($330K), Chairs, and Storage ($223.8K) are the highest-grossing sub-categories.
- **Profit Leak Alert:** Top revenue product Canon imageCLASS 2200 Copier generated $61.6K at 40.9% margin, while several high-sales products (e.g., Cisco TelePresence at -8.0%, GBC DocuBind at -10.45%, Lexmark MX611 at -27.27%) are losing money and require discount/pricing review.

## Tools & Skills
- Power BI Desktop (Power Query ETL, Star Schema modeling, DAX, Drillthrough, Conditional Formatting)
- DAX Measures: Total Sales, Total Profit, Profit Margin %, Sales LY (SAMEPERIODLASTYEAR), YoY Growth %
- Excel / Power Query

## Visuals
- Page 1: Executive Overview (KPI cards, Monthly Trend, Last-Year Regional Donut, Sub-Category Treemap, Year Slicer)
- Page 2: Detail Analysis (Product Matrix sorted by Sales with conditional formatting + Sales vs Profit Margin Scatter)
