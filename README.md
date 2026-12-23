# Amazon Sales Data Analysis.

Exploratory Data Analysis of Amazon sales data using Python.

## Project Overview
Exploratory Data Analysis of Amazon sales data using Python, Pandas, Matplotlib and Seaborn.

## Dataset
- **Dataset:** Amazon Sales Report
- **Original dataset:** 128,975 rows and 21 columns.
- **Final dataset after cleaning:** 128,808 rows and 17 columns.
- **Time coverage:** 31 March 2022 to 29 June 2022.
- **Source:** [Kaggle - Amazon Sales Report](https://www.kaggle.com/datasets/arpit2712/amazonsalesreport)

## Data Cleaning Summary
- Removed unnecessary columns.
- Handled missing values.
- Standardized City and State formats.
- Removed duplicate records.
- Identified outliers.

## Key Findings
- T-shirts contribute approximately 50% of revenue.
- T-shirts and Shirts together contribute over 75%.
- Maharashtra and Karnataka are the top-performing states.
- T-shirts and Shirts have cancellation rates of approximately 14.5%.

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## EDA Visualizations

### 1. Monthly Revenue
![Monthly Revenue](Images/monthly_sales_distribution.png)

### 2. Category-wise Sales
![Category Sales](Images/Category_wise_sales_distribution.png)

### 3. State-wise Orders
![State Orders](Images/Top_5_states.png)

### 4. Category-wise Cancellation
![Cancellation](Images/Cancellation_rate.png)

## Limitations
- Customer reviews are unavailable, limiting customer sentiment analysis.
- More than 60% of the `fulfilled_by` column contains missing values.

## Conclusion
This project explores Amazon sales data to identify sales trends, top-performing categories, customer ordering patterns and cancellations.
