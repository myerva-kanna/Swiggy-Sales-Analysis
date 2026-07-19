🍔 Swiggy Sales & Business Analysis (SQL Project)
_______________________________________________________________________________________________________________________

📌 Project Overview
This project performs an end-to-end business analysis of Swiggy food delivery data using SQL. The objective is to clean raw transactional data, design a Star Schema, calculate core KPIs, and generate meaningful business insights related to orders, revenue, customer behavior, and food performance.
_______________________________________________________________________________________________________________________

🎯 Business Objectives

Ensure data quality through validation and cleaning                                                                Build an analytics-ready Star Schema                                                                                Track key performance indicators (KPIs)                                                                              Perform deep-dive analysis across time, location, food, and customer spend
Enable data-driven decision-making for growth and optimization
_______________________________________________________________________________________________________________________

🧹 Data Cleaning & Validation
The raw table swiggy_data was validated using SQL to ensure reliability:

Null checks on critical fields (State, City, Order Date, Restaurant, Dish, Price, Rating)
Blank/empty string detection
Duplicate detection using grouping on business-critical columns
Duplicate removal using ROW_NUMBER() while retaining one valid record per order
________________________________________________________________________________________________________________________

🏗️ Data Modeling – Star Schema
To optimize analytics and reporting, a Star Schema was designed.

Dimension Tables

1.dim_date → Year, Month, Quarter, Week
2.dim_location → State, City, Location
3.dim_restaurant → Restaurant Name
4.dim_category → Cuisine / Category
5.dim_dish → Dish Name

Fact Table
 fact_swiggy_orders
   1.Measures: Price_INR, Rating, Rating_Count
   2.Foreign keys linking all dimensions
This structure improves query performance, readability, and BI readiness.
________________________________________________________________________________________________________________________

📊 KPI Development
Core KPIs calculated using SQL:

1.Total Orders
2.Total Revenue (INR Millions)
3.Average Dish Price
4.Average Rating
________________________________________________________________________________________________________________________

🔍 Business Analysis Performed

📅 Date-Based Analysis
Monthly order trends
Quarterly order trends
Day-of-week ordering patterns

📍 Location-Based Analysis
Top 10 cities by order volume
Revenue contribution by state

🍕 Food Performance Analysis
Top 10 restaurants by orders
Top cuisines/categories
Most ordered dishes
Cuisine-wise performance (Orders + Avg Rating)

💰 Customer Spending Insights
Order value distribution across spend buckets:

Under ₹100
₹100–199
₹200–299
₹300–499
₹500+

⭐ Ratings Analysis
1.Distribution of dish ratings from 1 to 5
2.Identification of quality and customer satisfaction trends

🛠️ SQL Concepts & Techniques Used
1.Data cleaning & validation queries
2.ROW_NUMBER() for duplicate handling
3.Joins across multiple dimensions
4.Aggregations & grouping
5.Date-based analysis
6.Business KPI calculations
7.Star Schema–based querying
________________________________________________________________________________________________________________________

📂 Project Structure
 
 📁 Swiggy-SQL-Analysis
 ├── Swiggy Queries.sql
 ├── Swiggy Business Analysis.pdf
 └── README.md
 ________________________________________________________________________________________________________________________

🚀 Tools & Technologies
1.SQL (MySQL / PostgreSQL compatible)
2.Relational Data Modeling
3.Business Analytics
4.Star Schema Design
________________________________________________________________________________________________________________________

📈 Key Takeaways
1.Demonstrates real-world business-focused SQL analysis
2.Shows strong understanding of data modeling and KPI-driven insights
3.Suitable for Data Analyst / Business Analyst / SQL Developer portfolios
_______________________________________________________________________________________________________________________

👤 Author
Mamata Kanna Data Analyst
