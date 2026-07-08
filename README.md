# 🛍️ Customer Shopping Behaviour Analysis

An end-to-end data analysis project exploring customer shopping behaviour using transactional data from **3,900 purchases**. This project covers data cleaning and feature engineering in Python, business analysis using SQL, and interactive visualization in Power BI — culminating in actionable business recommendations.

---

## 📌 Project Overview

This project analyzes customer shopping behaviour to uncover insights into spending patterns, customer segments, product preferences, and subscription behaviour, with the goal of guiding strategic business decisions.

**Workflow:** `Python (Cleaning & EDA)` → `MySQL (Business Analysis)` → `Power BI (Dashboard)`

---

## 🗂️ Dataset Summary

| Attribute | Details |
|---|---|
| **Rows** | 3,900 |
| **Columns** | 18 |
| **Missing Data** | 37 values in `review_rating` (imputed) |

**Key Features:**
- **Customer Demographics:** `age`, `gender`, `location`, `subscription_status`
- **Purchase Details:** `item_purchased`, `category`, `purchase_amount`, `season`, `size`, `color`
- **Shopping Behaviour:** `discount_applied`, `promo_code_used`, `previous_purchases`, `frequency_of_purchases`, `review_rating`, `shipping_type`

---

## 🧹 Data Cleaning & Feature Engineering (Python)

- **Data Loading:** Imported dataset using `pandas.read_csv()`.
- **Initial Exploration:** Used `df.info()` and `df.describe(include='all')` for structure and summary statistics.
- **Missing Data Handling:** Imputed missing `review_rating` values using the **median rating per product category**.
- **Column Standardization:** Renamed columns to `snake_case` for readability and consistency.
- **Feature Engineering:**
  - Created `age_group` column by binning customer ages.
  - Created `purchase_frequency_days` column from purchase data.
- **Data Consistency Check:** Verified redundancy between `discount_applied` and `promo_code_used`; dropped `promo_code_used`.
- **Database Integration:** Connected Python to **MySQL** using SQLAlchemy and loaded the cleaned DataFrame for SQL-based analysis.

**Tech stack:** `pandas`, `SQLAlchemy`, `mysql-connector-python`, `Jupyter Notebook`

---

## 🔍 Business Analysis (SQL)

Structured analysis was performed in **MySQL** to answer key business questions:

| # | Business Question | Key Finding |
|---|---|---|
| 1 | Revenue by gender | Male: **$157,890** vs. Female: **$75,191** |
| 2 | High-spending customers who used discounts | **839** customers spent above average despite discounts |
| 3 | Top 5 products by review rating | Gloves (3.86), Sandals (3.84), Boots (3.82), Hat (3.8), Handbag (3.78) |
| 4 | Standard vs. Express shipping spend | Express: **$60.48** avg vs. Standard: **$58.46** avg |
| 5 | Subscribers vs. non-subscribers | Non-subscribers generate **$170,436** total revenue vs. subscribers' **$62,645** |
| 6 | Top 5 discount-dependent products | Hat (50%), Sneakers (49.66%), Coat (49.07%), Sweater (48.17%), Pants (47.37%) |
| 7 | Customer segmentation (New/Returning/Loyal) | Loyal: **3,116** · Returning: **701** · New: **83** |
| 8 | Top 3 products per category | e.g., Clothing → Blouse, Pants, Shirt |
| 9 | Repeat buyers (>5 purchases) vs. subscription | 958 subscribed vs. 2,518 non-subscribed repeat buyers |
| 10 | Revenue by age group | Young Adult ($62,143) leads, followed by Middle-Aged, Adult, Senior |

**Techniques used:** Aggregations (`GROUP BY`, `SUM`, `AVG`), subqueries, `CASE WHEN` segmentation, and window functions (`RANK() OVER (PARTITION BY ...)`).

---

## 📊 Power BI Dashboard

An interactive dashboard was built to visualize customer behaviour, featuring:

- **KPI Cards:** Number of customers, average purchase amount, average review rating
- **Subscription Breakdown:** Donut chart of subscribed vs. non-subscribed customers
- **Revenue & Sales by Category**
- **Revenue & Sales by Age Group**
- **Interactive Filters:** Subscription status, gender, category, and shipping type


## 💡 Business Recommendations

- **Boost Subscriptions:** Only 27% of customers are subscribed — target the remaining 73% with incentives to drive recurring revenue.
- **Customer Loyalty Programs:** Reward repeat buyers to convert them into the "Loyal" segment.
- **Category Focus:** Clothing dominates revenue and sales — invest further here while investigating Outerwear's underperformance.
- **Targeted Marketing:** Prioritize high-revenue age groups (Young Adult, Middle-Aged) and express-shipping users.
- **Product Positioning:** Highlight top-rated and best-selling products in marketing campaigns.
- **Shipping Insights:** Add a revenue/satisfaction breakdown by shipping type to inform logistics strategy.

---

## 🛠️ Tools & Technologies

| Category | Tools |
|---|---|
| **Language** | Python |
| **Libraries** | pandas, SQLAlchemy, mysql-connector-python |
| **Database** | MySQL |
| **Visualization** | Power BI |
| **Environment** | Jupyter Notebook |

