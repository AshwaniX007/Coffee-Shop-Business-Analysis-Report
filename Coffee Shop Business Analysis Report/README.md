# ☕ Coffee Shop Business Analysis Report

## 1. Project Overview

This project analyzes sales transactions for a coffee shop across three locations in New York:

- Lower Manhattan  
- Hell's Kitchen  
- Astoria  

The data covers the period from **January to June 2023**.

###  Objective
The goal of this analysis is to:
- Identify sales trends
- Find top-performing products
- Evaluate store performance
- Provide business recommendations for growth

---

## 2. Data Workflow

###  Data Cleaning (Pandas)

- Loaded raw CSV data
- Checked for missing values (none found)
- Converted date columns to proper datetime format
- Created a new column:
  
  ```
  total_price = quantity × unit_price
  ```

---

###  Data Analysis (MySQL)

Used SQL queries to:

- Calculate monthly revenue growth
- Identify top-performing product categories
- Compare store-level performance
- Aggregate revenue and transaction metrics

---

###  Visualization (Power BI)

- Connected cleaned dataset to Power BI
- Created interactive dashboards
- Enabled filtering by:
  - Store location
  - Product category
  - Date
- Visualized daily sales trends and revenue spikes

---

## 3. Key Insights

### 1. Steady Revenue Growth

Revenue increased consistently every month:

- January Revenue: **$81,677**
- June Revenue: **$166,485**

This indicates strong seasonal growth, likely influenced by warmer weather.

---

### 2. Balanced Store Performance

All three stores performed almost equally:

- Hell's Kitchen: **$236K**
- Astoria: **$232K**
- Lower Manhattan: **$230K**

No single store is underperforming significantly.

---

### 3. Top-Selling Categories

- Coffee and Tea together contribute **66%+ of total revenue**
- These are the core revenue drivers of the business

---

### 4. Average Ticket Size

- Average Revenue per Transaction: **$4.69**

This metric is important for:
- Upselling pastries
- Promoting combo offers
- Selling branded merchandise

---

## 4. Technical Summary

| Metric                | Value         |
|--------               |--------       |
| Total Revenue         | $698,812.33   |
| Total Transactions    | $149,116      |
| Top Category          | Coffee        |
| Coffee Revenue        | $269,952.45   |

---

## Tools Used

- **Python (Pandas)** → Data Cleaning
- **MySQL** → Data Analysis
- **Power BI** → Dashboarding
- **Excel Pivot Tables** → Basic Aggregation

---

## Business Recommendation

- Focus on upselling to increase average ticket size
- Introduce seasonal offers during high-growth months
- Continue strengthening coffee & tea product lines
- Monitor store-level performance monthly

---

### Author - Ashwani Kumar
Coffee Shop Sales Analysis Project  
(End-to-End Data Analytics Project)
