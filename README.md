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
- T-shirts contribute about 50% of the total revenue, while T-shirts and Shirts together contribute over 75%.
- Revenue decreased by approximately 20% from April to June (June has one missing day).
- Maharashtra (17%) and Karnataka (13.5%) are the top-performing states in terms of orders.
- T-shirts and Shirts have the highest cancellation rates, at approximately 14.5%.
- Around 99% of orders are placed by individual customers.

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
