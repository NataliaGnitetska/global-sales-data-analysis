[English](README.md) | [Українська](README.uk.md)

# Global Sales Data Analysis

Python • Pandas • NumPy • Matplotlib • Seaborn • SciPy • Google Colab • Data Cleaning • EDA • Statistical Analysis • Data Visualization

## 📌 Project Overview

An educational data analysis project based on sales data from an international company operating through brick-and-mortar and online stores.

The project covers data preparation and integration, analysis of key sales metrics, profitability, geographical distribution, order-to-shipment time, and sales trends. The results are used to identify business insights and formulate recommendations.

## 📌 Business Objective

To analyze the company's performance using historical sales data, identify key performance indicators, discover trends and patterns, and develop recommendations to support business decision-making.

## 📌 Google Colab

[Open the notebook in Google Colab](https://colab.research.google.com/drive/1JS7ymyhZR2019XzjrTLLvNPMExVO_fQt?usp=sharing)

## 📌 Dataset

The analysis uses three tables:

- `events.csv` — sales data covering several years, including order and shipment dates, product category codes, countries, sales channels, units sold, revenue, and costs.
- `products.csv` — a reference table containing product categories and their codes.
- `countries.csv` — a reference table containing countries, country codes, regions, and sub-regions.

## 📌 Project Workflow

### 1. Data Overview

The structure of the three tables was examined: `events` (sales), `products` (product categories), and `countries` (countries and geographical regions). Column names, data types, and missing values were reviewed, and the main fields and keys for joining the tables were identified:

- `events.product_id` ↔ `products.id` — links sales records to product categories.
- `events.country_code` ↔ `countries.alpha-3` — links sales records to the country reference table.

### 2. Data Cleaning

Missing values, duplicates, data types, extra whitespace, consistency of text values, and potential data anomalies were checked across all three tables.

- **`events`:** date columns were converted to the `datetime` data type, and `units_sold` was converted to the nullable integer type `Int64`. Column names were standardized, extra whitespace was removed, and sales channel values were converted to lowercase. The 82 missing country codes were replaced with `Unknown`. Two rows with missing `units_sold` values were removed. No duplicate order IDs or fully duplicated rows were found.
- **`products`:** missing values, duplicates, repeated codes, and extra whitespace were checked. No issues were identified, so no changes were required.
- **`countries`:** a missing `alpha-2` code for Namibia and missing `region` and `sub-region` values for Antarctica were identified. These values were left unchanged because they could not be reliably recovered from the available data. No duplicates or extra whitespace were found.

Additional checks were performed to verify date consistency, basic numerical constraints, and the correspondence of product and country codes across the tables. No issues requiring further corrections were identified.

The data was prepared for integration and further analysis. Missing values that could not be reliably recovered were retained, taking their limitations into account in subsequent calculations.

### 3. Data Integration

The three tables — `events`, `products`, and `countries` — were merged into a single dataset named `sales_data`.

- The sales table was joined with the product reference table using the product identifier (`product_id` ↔ `id`).
- Country information was added using the three-letter country code (`country_code` ↔ `alpha-3`).
- A left join was used to preserve all sales records.
- Redundant identifier and country code columns that were no longer needed for the analysis were removed.

The resulting dataset contains **1,328 rows and 14 columns**, including information about orders, products, countries, and geographical regions. Unknown countries were retained without assigning them a country name or region to avoid attributing sales to unverified locations.

### 4. Sales Analysis and Visualization

Key business metrics were calculated, including the number of orders, units sold, total revenue, costs, profit, and profit margin.

The results were analyzed by product category, country, geographical region, and sales channel (online and offline). Units sold, revenue, costs, profit, and profit margin were compared across these dimensions.

Data grouping and aggregation were performed using Pandas, while Matplotlib and Seaborn were used for data visualization. Tables and charts were created to compare performance across product categories, countries, regions, and sales channels.

Additional calculations included profit per unit sold and profitability analysis by product category and country. This made it possible to compare not only absolute financial results but also the relative profitability of different sales segments.

![Category Profitability](screenshots/category_profitability.png)

### 5. Order-to-Shipment Time Analysis

The distribution of the time between order placement and shipment was examined using a histogram. Average order-to-shipment times were compared across product categories, regions, and countries.

<img src="screenshots/distribution_of_shipping_time.png" width="400">

The 10 countries with the shortest and the 10 countries with the longest average order-to-shipment times were also identified. The number of orders used in each calculation is displayed next to the average values in the charts. This helps account for differences in the number of observations when comparing groups.

Among the countries analyzed, Croatia had the shortest average order-to-shipment time — **18.4 days based on 17 orders**, while Hungary had the longest — **32.6 days based on 25 orders**. These differences should be interpreted while taking the number of orders in each group into account.

### 6. Analysis of the Relationship Between Profit and Order-to-Shipment Time

A scatter plot was created to investigate the relationship between order-to-shipment time and profit for individual orders.
<img src="screenshots/profit_vs%20_shipping_time.png" width="700">

The Pearson correlation coefficient, coefficient of determination (R²), and p-value were calculated. Additionally, Spearman's rank correlation was performed, including its corresponding p-value.

Results:

- Pearson correlation — **0.0603**;
- R² — **0.36%**;
- Pearson p-value — **0.028**;
- Spearman correlation — **0.0581**;
- Spearman p-value — **0.03418**.

Both coefficients indicate a very weak positive relationship between the variables. Although the results are statistically significant at the 5% level, the practical strength of the relationship is very low. Therefore, the available data do not provide evidence that reducing order-to-shipment time on its own would increase profit.

### 7. Time Trend Analysis

The company's revenue trends were examined by month and year, as well as by product category, country, and geographical region. Line charts were created to visualize the results, including interactive charts that allow users to select a product category or country. The 10 countries with the highest total revenue over the analyzed period were selected for further analysis.
![Annual Revenue by Country](screenshots/annual_revenue_by_country.png)

To examine monthly revenue fluctuations, average revenue was calculated for each calendar month using complete years from 2010 to 2016. The highest average monthly revenue was observed in June (21.32 million), December (21.01 million), and March (20.94 million), while the lowest values were recorded in April (14.34 million) and October (15.40 million). However, the heatmap showed that the months with the highest revenue varied from year to year. No clear recurring monthly seasonality was identified in the analyzed data.
![Monthly Revenue by Year](screenshots/monthly_revenue_by_year.png)

Sales distribution by day of the week was also examined using bar charts. Potential weekly seasonality across product categories was investigated using a heatmap showing the share of sales by weekday and year. No consistent recurring weekly pattern was identified for most product categories.
![Orders by Weekday](screenshots/order_by_weekday.png)

In terms of weekdays, Monday had the highest total revenue, Friday had the highest average revenue per order, while Sunday had the highest number of orders and the lowest average revenue per order.

The 2017 data covers only the period up to July 23. Therefore, it was excluded from the comparison of average monthly revenue across complete years and should not be directly compared with full-year results.

## 📌 Key Findings & Business Insights

The analysis of **1,328 orders across 45 countries and 12 product categories** revealed total revenue of **1.70 billion**, total profit of **501.43 million**, and an overall profit margin of **29.46%**.

Key findings:

1. **Differences in product category profitability.** Office Supplies generated the highest revenue (402.2 million), but its profit margin was relatively low (19.39%). Meat had the lowest margin (13.56%), while Clothes achieved the highest (67.2%). This highlights opportunities to investigate product-level costs and profitability.

2. **Geographic concentration of revenue.** Europe accounted for **88.5% of total revenue** (1,505.65 million), confirming its dominant role in the company's sales. Other regions offer opportunities for further market analysis and potential expansion.

3. **Sales channel performance.** Offline sales generated slightly higher revenue and profit than online sales, while the online channel had a marginally higher profit margin (29.9% vs. 29.1%). This suggests that sales channels should be evaluated using profitability and operational costs, not revenue alone.

4. **Revenue trends and seasonality.** Revenue declined in 2015–2016 after earlier growth. Monthly revenue varied across years, with no consistent seasonal pattern identified. Further analysis of order volume and average order value could help explain these fluctuations.

## 📌 Results

Key metrics, tables, visualizations, findings, and business recommendations are presented in the full analysis notebook.

The source data files are not included in this repository. Re-running the complete analysis requires access to the original data files.

## 📌 Full Analysis

[View the complete analysis notebook](global_sales_analysis.ipynb)
