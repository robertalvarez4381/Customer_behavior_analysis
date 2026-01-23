# 📊 Customer Shopping Behavior Analysis

## Project Overview

This project demonstrates an end-to-end data analytics pipeline designed to transform raw consumer data into actionable business intelligence. By integrating Python for ETL, PostgreSQL for relational modeling, and Power BI for visualization, the analysis identifies the key drivers of revenue and segments the customer base into high-value archetypes.

## 🚀 Key Insights and Executive Summary: The analysis of 3,900+ customer records revealed that revenue is driven by specific demographic clusters and purchasing habits:
1. **🧥 The Anchor Category:** Clothing is the primary revenue driver, contributing $104,264 to total sales.
2. **📍 Regional Powerhouse:** Montana emerged as the top-performing location by purchase frequency, indicating a highly loyal customer base.
3. **💳 Digital Preference:** PayPal is the most utilized payment method, suggesting that digital wallet integration is critical for checkout conversion.
4. **📈 The Spending Core:** The average transaction value across all segments is $59.76, providing a baseline for future upselling strategies.

### 🎯 Actionable Recommendation: Segmented Growth Plan
Using Quantile-Based Binning, we defined four distinct demographic segments to prioritize marketing and inventory spend:

Segment | Characteristic | Action Plan
| :--- | :--- | :--- |
**Seniors** | Highest consistent spend | **Loyalty Focus:** Implement "Preferred Member" rewards to maintain retention.
**Middle-aged** | Most stable and predictable purchasing frequency. | **Cross-Selling:** Use personalized email campaigns to suggest complementary categories based on their "Anchor Category" purchases.
**Adults** | Most likely to use discounts | **Promotional Target:** Focus seasonal discount campaigns on this high-volume group.
**Young Adults** | High frequency / lower per-item spend | **Volume Growth:** Use "Bundle" discounts to increase Average Transaction Value (ATV).

## 📊 Exploratory Data Analysis (EDA) Highlights
The following factors were found to be most critical in understanding shopping behavior:

Feature | Insight | Recommendation
| :--- | :--- | :--- |
Age Grouping | Binning revealed that "Seniors" and "Middle-aged" groups represent the most stable revenue streams. | Align inventory levels to cater to the style preferences of these older demographics.
Review Rating | There is a high correlation between category-specific ratings and repeat purchase frequency. | Prioritize quality control in categories with ratings below the 3.75 median.
Subscription Status | Subscribed members show a higher overall lifetime value than non-subscribers. | Implement a "first-purchase discount" specifically to drive new user sign-ups.

## 🤖 Data Engineering & Database Integration
### 1. The ETL Pipeline (Python)
I utilized Pandas to perform rigorous data cleaning and feature engineering to ensure downstream accuracy:
   * Data Normalization: Standardized all column headers and handled null values using category-based medians.
   * Feature Engineering: Applied pd.qcut for Quantile-Based Binning of age groups to ensure statistically balanced segments.
### 2. Relational Analytics (PostgreSQL)
Processed data was migrated to a PostgreSQL environment for advanced querying:
   * Complex Aggregations: Calculated total revenue by gender and identified customers who spent above average despite using discounts.
   * Database Optimization: Structured the schema to allow for seamless integration with Power BI.

## 💻 Repository Contents

File | Description
| :--- | :--- |
Customer_behavior.ipynb | The primary Jupyter Notebook containing data cleaning (ETL), EDA, and statistical binning.
customer_behavior_SQL_queries.sql | The SQL script used to perform relational analysis and extract key KPIs from PostgreSQL.
Customer_behavior_dashboard.pbix | The interactive Power BI dashboard featuring customer segmentation and trend visuals.
customer_shopping_behavior.csv | The raw dataset containing 3,900+ customer records.
