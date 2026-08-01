# Zepto-Inventory-Analysis
End-to-end SQL project analyzing Zepto inventory, pricing, discounts, and stock availability with data cleaning, EDA, and business insights.
# 🛒 Zepto Inventory & Pricing Analysis using SQL

#📌 Project Overview

This project analyzes Zepto's product inventory and pricing data using SQL. The objective is to clean the dataset, perform exploratory data analysis (EDA), and answer business questions that help understand pricing strategies, discounts, inventory status, and product performance.

The project demonstrates practical SQL skills required for Data Analyst roles, including data cleaning, aggregation, filtering, sorting, business analysis, and query optimization.

# 🎯 Business Problem

E-commerce companies manage thousands of products with different prices, discounts, and stock availability.

The business wants to answer questions such as:

- Which products provide the highest discounts?
- Which categories have the most products?
- How many products are out of stock?
- Are there duplicate product listings?
- Which products provide the best value for customers?
- How should pricing data be cleaned before analysis?

# 🛠 Technologies Used

- SQL (MySQL)
- MySQL Workbench


## Dataset

The dataset contains Zepto product information including:

- Product Name
- Category
- MRP
- Discounted Selling Price
- Discount Percentage
- Available Quantity
- Stock Status
- Product Weight


# Data Cleaning

The following cleaning operations were performed:

- Added Auto Increment Primary Key
- Removed invalid records
- Deleted rows where MRP = 0
- Converted prices from paise to rupees
- Checked duplicate products
- Verified missing or invalid values

# Exploratory Data Analysis (EDA)

Performed analysis such as:

- Total number of products
- Product categories
- Duplicate product detection
- Stock availability analysis
- Price validation
- Discount distribution

# Business Questions Solved

Examples include:

- Top 10 products with the highest discount percentage
- Products currently out of stock
- Categories with the highest number of products
- Most expensive products
- Cheapest products
- Products offering the best value
- Inventory analysis by category
- Pricing comparison using MRP and discounted prices

# Key Insights

- Identified duplicate product listings.
- Removed incorrect pricing records to improve data quality.
- Converted prices into a readable currency format.
- Evaluated inventory availability across categories.
- Compared original prices with discounted prices to identify the best-value products.

# Skills Demonstrated

- SQL Query Writing
- Data Cleaning
- Data Validation
- Exploratory Data Analysis
- Business Problem Solving
- Inventory Analytics
- Pricing Analysis
- Retail Data Analytics
