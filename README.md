# Online-Retail-Business-Analysis
This project covers end to end analysis for a retail store, providing insights on the best performing areas over months and which places should receive more attention
# Project Overview
For this project I took the perspective of business owners. To expand a business, what kind of insights from available data should be produced by an analyst?
The business needed metrics to make decisions on what area to expand, which kind of products to have a large stock of and to have a clear focus on what was working.
I drafted the relevant analytics and insights that would help evaluate the current business performance and suggest metrics that would enable them to make business related decisions.
The dataset was sourced from Forage Job simulation under Tata Insights Company.
# Business Problem
Some of the critical questions that would answer management questions regarding growth of the company
Which region is generating the highest revenue, and which region is generating the lowest?
What is the monthly trend of revenue, which months have faced the biggest increase/decrease?
Is there a seasonality in sales according to the monthly trend of revenue?
Which products produce the highest revenue?
which countries should we do more sales promotion?
# Data loading and transformation
All data cleaning and structuring was done entirely in Power Query before loading into the Power BI data model. Key transformation steps included:

Removed duplicate rows and null values
Standardized column data types (dates, currency, integers)
Created calculated columns for inventory value and days on hand
Filtered out inactive or discontinued product records
Renamed columns for dashboard-ready labelling
Created a check that the quantity should not be below 1 unit
Created a check that the Unit price should not be below $0
# Dax Measures
Key DAX measures built to power the dashboard KPIs and dynamic visuals:

Revenue = 'Online Retail'[Quantity] * 'Online Retail'[UnitPrice]
Total Countries = DISTINCTCOUNT('Online Retail'[Country])
Avg sales per customer = DIVIDE([Total Revenue],DISTINCTCOUNT('Online Retail'[CustomerID]))
Year Month = FORMAT('Date'[Date], "YYYY-MM")
Year = YEAR('Date'[Date])
# Dashboard Features
KPI Cards contains the total revenue, total customers and total quantity of products sold within the time period of the dataset
Slicers, of the year and month so we can filter out according to the month or year that we want specific analysis of
On business insights page, it contains three charts showing business trend over the months, top ten products and the top 5 countries with the highest revenue.
The customer insights page contains kpi cards of total number of customers, total number of countries and average sale per customer. The charts indicate the bottom 5 countries, quantity of products bought by country descending, and quantity of products bought each month. 
Each chart strives to answer the questions outlined on the business problem section.
# Key Insights and Recommendations
The top country in generating revenue is Netherlands, while Saudi Arabia is the lowest country.-The analysis
shows that countries such as the Netherlands, Ireland, Germany and France have high volumes
of units bought and revenue generated. I would suggest that these countries should be focused
on to ensure that measures are taken to capture these markets even more.

My analysis shows that there are some months of the year where exceptional growth is witnessed. The data shows that the revenue in the first 8 months is fairly constant as the average revenue generated for these 8 months is around $685k. The increase in revenue starts in the month of September, where the revenue increases by 40% over the previous month. This trend continues till the month of November the peak being October with 216 thousand dollars, the highest during the entire year. The data is incomplete for the month of December, therefore, no conclusion can be drawn from it, unfortunately. This analysis shows that the retail store sales are impacted by the seasonality which usually occurs in the last 4 months of the year.

