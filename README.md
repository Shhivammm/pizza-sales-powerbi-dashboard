# pizza-sales-powerbi-dashboard
An interactive Power BI dashboard built from a custom Excel dataset to analyze pizza store sales, delivery performance, and customer behavior. Created as part of my hands-on data analytics learning journey.

🍕 Pizza Sales Power BI Dashboard

This project is a Power BI dashboard I created as part of my hands-on learning in data analytics.
Starting from a raw Excel dataset (simulated pizza orders from multiple stores), I cleaned, structured, and visualized the data to uncover insights about sales, delivery performance, and customer trends.

🔍 Project Overview

The goal of this dashboard was to practice a complete analytics workflow —
from cleaning data in Excel to creating an interactive Power BI dashboard that answers key business questions such as:

Which store or city performs best in total sales and orders?

What are the most popular payment methods?

How do sales and orders trend over time?

How many deliveries were fast, average, or slow?

What is the customer satisfaction pattern (average rating)?

⚙️ Tools Used

Microsoft Excel – For data cleaning, transformation, and derived columns

Microsoft Power BI Desktop – For data visualization and dashboard creation

(No DAX measures used yet — all visuals are based on direct aggregations for a clear foundational understanding.)

🧹 Data Preparation Process

Before loading the data into Power BI, I performed several cleaning and transformation steps in Excel:

Split combined Order DateTime into separate Date and Time columns

Verified TotalAmount = Subtotal + Tax + DeliveryCharge - Discount

Handled missing values (DeliveryTime, DriverID, DriverRating, PromoCode) logically

Standardized text values (e.g., “UPI”, “Card”, “Cash”)

Checked for duplicates and outliers

Created derived columns:

Month, Weekday, Hour

DeliveryFlag (1 for Delivery, 0 for Dine-in/Takeaway)

DeliveryCategory (Fast / Average / Slow) based on store-wise average and STDEV

Calculated Store-wise Average and Standard Deviation for fair delivery speed comparison

📊 Dashboard Highlights
Section	Description
💰 KPI Cards	Total Sales, Total Orders, Total Delivery Orders, Avg Rating
📈 Monthly Sales Trend (Line Chart)	Sales performance month by month
🏪 Store-wise Sales Comparison (Column Chart)	Which store/city performs best
🍩 Distribution Charts (Donut)	Orders by Payment Method & Delivery Type
🎨 Dashboard Layout	KPI row at top, charts arranged for readability and insights
🧠 Key Learnings

This project helped me understand:

The importance of clean and consistent data before visualization

How to convert operational data into meaningful visuals

The step-by-step process from Excel transformation to Power BI dashboarding

Basic data storytelling — showing key business metrics clearly through visuals
