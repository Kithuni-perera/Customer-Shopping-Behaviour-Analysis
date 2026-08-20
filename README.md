# Customer Shopping Behaviour Analysis

An end-to-end data analytics project exploring customer shopping behavior using **SQL**, **Python**, and **Power BI**. The pipeline takes raw transactional data, cleans and transforms it, stores it in a relational database, extracts business insights via SQL, and visualizes the results in an interactive Power BI dashboard.

## Dashboard Preview

<img width="1288" height="697" alt="image" src="https://github.com/user-attachments/assets/b966e408-0ab5-42ac-8d2d-f56ace26cac9" />


## Project Overview

This project analyzes a dataset of ~3,900 customer shopping records to answer key business questions such as:
- Do subscribed customers spend more than non-subscribers?
- Which products have the highest average review ratings?
- How does revenue break down by age group and category?
- Are repeat buyers more likely to subscribe?

## Tech Stack

| Tool | Purpose |
|------|---------|
| **Python (Pandas)** | Data cleaning and transformation |
| **PostgreSQL** | Data storage |
| **SQL** | Business insight extraction |
| **Power BI** | Interactive data visualization |

## Data Pipeline

```
CSV (raw data) → Python (clean & transform) → PostgreSQL (storage) → SQL (analysis) → Power BI (visualization)
```

## Project Structure

```
├── customer_shopping_behavior.csv              # Raw dataset
├── Customer_Shopping_Behavior_Analysis.ipynb    # Data cleaning & transformation
├── customer_behavior_sql_queries.sql            # Business analysis queries
├── customer_behavior_dashboard.pbix             # Power BI dashboard
├── Business Problem Document.pdf                # Business context & objectives
├── Customer Shopping Behavior Analysis.pdf       # Full written analysis
└── Customer-Shopping-Behavior-Analysis.pptx      # Presentation slides
```

## Key Steps

1. **Data Cleaning (Python)** — Loaded the CSV, handled missing review ratings via median imputation, standardized column names, and engineered new features (`age_group`, `purchase_frequency_days`).
2. **Data Storage** — Loaded the cleaned dataset into a PostgreSQL database using SQLAlchemy.
3. **Analysis (SQL)** — Wrote 10 queries covering revenue trends, customer segmentation, discount behavior, and subscription impact.
4. **Visualization (Power BI)** — Built an interactive dashboard with KPIs and filterable charts by subscription status, gender, category, and shipping type.

## Dashboard Highlights

- **1,053** customers analyzed (subscribed segment)
- **$59.49** average purchase amount
- **3.75 / 5** average review rating
- Revenue and sales breakdown by category and age group

## Author

**Kithuni Perera**
