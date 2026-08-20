# Online-Retail-Python-PowerBI-Project

Data cleaning, EDA, data analysis through Python using pandas, numpy, matplotlib, seaborn. Visualizing business insights in PowerBI.

Overview
This project analyses the Online Retail II dataset (2009-2011) from a UK gift-ware based online retail store using Python for data cleaning and exploratory data analysis, and PowerBI for interactive business intelligence dashboards to display the results.
The goal is to uncover certain insights about customer behaviors, product performance, and sales trends over time periods and countries.

Python
The Python workflow in Jupyter notebook consisted of cleaning the data. This meant removing invalid rows, dealing with null values, removing duplicates, creating new columns, and converting datatypes. The EDA portion went more indepth and found revenue trends, distribution of quantity, top products, top customers, correlation between variables, and more. All of the cleaned tables were exported as a CSV for PowerBI usage.

PowerBI
Dashboard 1 in images consists of the overall business performance. This includes total revenue, items sold, number of customers, AOV, and orders placed. I also visualized the top customers, top products, revenue by country, order value categories, quantity categories, and customer segments.

Dashboard 2 in images consists of time-series trends. I wanted to visualize the company's revenue, quantity, and orders by month, as well as those by day. I also included the busiest hours to see the hours that customers buy the most frequently.

Insights: A small group of the customers actually contribute heavily to a large portion of the total revenue. Some products do extremely well in both quantity sold and revenue generated. Since the store is gift-based, strong seasonality exists around holiday months (November, December). Furthermore, 92% of their customers were from the UK. Daily trends reveal that Saturday has ver minimal sales compared to the other days.

Tech Stack:
Python (Pandas, numpy, seaborn, matplotlib)
PowerBI(Interactive dashboards, DAX)
