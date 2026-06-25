# Customer-Churn-Analysis

## Overview

This project analyzes customer churn data from a telecom company to identify the key factors that influence customer attrition. Using Python, Pandas, Matplotlib, and Seaborn, the analysis explores customer behavior, contract types, payment methods, tenure, and service usage patterns to uncover actionable business insights.

## Problem Statement

Customer churn is a major challenge for subscription-based businesses. The goal of this project is to understand why customers leave and identify the factors most strongly associated with churn so that companies can improve customer retention strategies.

## Dataset

The dataset contains customer information such as:

* Customer demographics
* Contract details
* Payment methods
* Internet and phone services
* Customer tenure
* Monthly and total charges
* Churn status

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

## Data Preprocessing

The following preprocessing steps were performed:

* Loaded and inspected the dataset
* Handled missing values in the `TotalCharges` column
* Converted data types where necessary
* Checked for duplicate records
* Improved readability of categorical variables (e.g., Senior Citizen status)

## Exploratory Data Analysis (EDA)

The analysis includes:

### Customer Churn Distribution

* Examined the overall churn rate.
* Identified the proportion of customers who left the service.

### Demographic Analysis

* Churn comparison by gender.
* Churn comparison between senior citizens and non-senior citizens.

### Customer Tenure Analysis

* Investigated the relationship between customer tenure and churn.
* Identified higher churn among newer customers.

### Contract Type Analysis

* Compared churn across:

  * Month-to-Month contracts
  * One-Year contracts
  * Two-Year contracts

### Service Analysis

* Studied the impact of:

  * Phone Service
  * Internet Service
  * Online Security
  * Online Backup
  * Device Protection
  * Tech Support
  * Streaming Services

### Payment Method Analysis

* Compared churn rates across different payment methods.
* Identified payment methods associated with higher churn.

## Key Findings

### Contract Type

* Customers with **Month-to-Month contracts** show the highest churn rates.
* Customers with **One-Year and Two-Year contracts** are significantly more likely to stay.

### Payment Methods

* Customers using **Electronic Check** as a payment method are more likely to churn than customers using other payment methods.

### Customer Tenure

* Customers with shorter tenure are more likely to leave.
* Long-term customers show much stronger retention.

### Senior Citizens

* Senior citizens exhibit a higher churn tendency compared to non-senior customers.

### Value-Added Services

* Customers using services such as **Online Security**, **Tech Support**, and **Online Backup** tend to have lower churn rates.

## Business Recommendations

1. Encourage customers to move from month-to-month plans to long-term contracts.
2. Improve onboarding and engagement during the first year of service.
3. Investigate issues associated with electronic check payments.
4. Offer targeted retention programs for senior citizens.
5. Promote value-added services such as Online Security and Tech Support to improve customer retention.

## Project Structure

```text
Customer-Churn-Analysis/
│
├── Customer Churn Analysis.ipynb
├── Customer Churn.csv
├── README.md
└── images/ (optional)
```

## Future Improvements

* Build machine learning models for churn prediction.
* Compare multiple classification algorithms.
* Perform feature importance analysis.
* Deploy the project as an interactive dashboard using Streamlit or Power BI.

## Author

Manvi

This project was created as part of a Data Analytics portfolio to demonstrate skills in data cleaning, exploratory data analysis, data visualization, and business insight generation.
