Retail Sales & Profitability Performance Suite
📝 Project Overview
This Business Intelligence project transforms over 833,000 raw sales transactions into a strategic decision-making tool. It provides a 360-degree view of a global retail operation, tracking $1.76M in revenue and $1.05M in total profit. The goal of this analysis is to identify key profit drivers, monitor operational losses, and define high-value customer segments.

🛠️ Technical Stack
Power BI: Report Authoring & UI/UX Design.

Power Query: ETL processes (Data cleaning, merging 2017-2018 records).

DAX: Advanced measures for profitability, loss tracking, and demographic analysis.

Data Modeling: Multi-table relational schema linking Sales, Products, Stores, and Customers.

📊 Dashboard Architecture

1. Executive Summary
   Focuses on high-level KPIs to monitor the overall health of the business.

Key Metrics: Total Sales Quantity (833K), Revenue ($1.76M), and Profit Margin (59.67%).

Insights: Identification of the North West as the top-performing region and December as the peak profit month.

2. Product & Profitability Intelligence
   A deep dive into inventory efficiency and brand performance.

Strategic Mapping: A Scatter Chart correlating Revenue vs. Profit Margin to identify "Star" brands.

Loss Prevention: Tracking $17.43K in returns to calculate a accurate Net Profit After Returns ($1.04M).

Efficiency: Monitoring the Average Profit per Product ($674.88).

3. Customer Performance Analysis
   Profiling the "Ideal Customer" to optimize marketing spend.

Demographics: Analysis of the $102.40 average profit per customer.

Top Segment: Identification of "Professionals" as the highest-earning occupation group.

Education: Correlation between Bachelor’s Degree holders and consistent profitability.

4. Attribute Analysis (Fats & Recyclable)
   Using a Decomposition Tree to analyze how product-level attributes impact the $1.05M profit.

Insight: Discovering the specific profit contribution of Low Fat and Recyclable product categories.

🧮 Featured DAX Logic
Code snippet

// Calculating actual earnings after accounting for returns
Net Profit After Returns = [Total Profit] - [Total Return Value]

// Measuring individual product contribution
Avg Profit per Product = DIVIDE([Total Profit], DISTINCTCOUNT('Products'[Product_ID]))

// Tracking quality control through return frequency
Return Rate = DIVIDE([Total Returns], [Total Orders])
🚀 Key Business Findings

Regional Strength: The North West region is the primary revenue engine.

Brand Leader: Ebony products consistently deliver high margins and high revenue.

High-Value Profile: Married professionals with a Bachelor’s degree represent the most profitable customer segment.
