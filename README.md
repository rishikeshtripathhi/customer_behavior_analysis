# 🛍️ Customer Shopping Behavior Analysis

## 📌 Overview

This project focuses on analyzing customer shopping behavior using transactional data from **3,900 purchases** across multiple product categories.

The objective is to identify customer spending patterns, purchasing preferences, customer segments, discount usage, and subscription behavior to generate meaningful business insights.

The project follows an end-to-end data analytics workflow, starting with data loading and cleaning in Python, followed by SQL analysis, Power BI dashboard development, and business reporting.

## 📂 Dataset

The dataset contains **3,900 rows and 18 columns**, covering customer demographics, purchase information, and shopping behavior.

### Key Features

- **Customer Demographics:** Age, Gender, Location, Subscription Status
- **Purchase Details:** Item Purchased, Category, Purchase Amount, Season, Size, Color
- **Shopping Behavior:** Discount Applied, Promo Code Used, Previous Purchases, Purchase Frequency, Review Rating, Shipping Type

### Data Quality

- Identified 37 missing values in the Review Rating column.
- Handled missing values using the median review rating for each product category.
- Standardized column names for consistency.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data loading, cleaning, and EDA |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical operations |
| Matplotlib / Seaborn | Data visualization |
| SQL | Business data analysis |
| PostgreSQL / MS SQL Server | Database querying |
| Power BI | Interactive dashboard development |
| Gamma | Presentation creation |

## 🔄 Project Workflow

### 1. Data Loading & Exploration (Python)

- Imported the dataset using Pandas.
- Explored the dataset using `df.info()` and `df.describe()`.
- Checked data types, missing values, and data distribution.
- Performed Exploratory Data Analysis (EDA) to understand customer purchasing patterns.

### 2. Data Cleaning & Preprocessing

- Handled missing values in the Review Rating column using category-wise median imputation.
- Renamed columns using snake_case naming conventions.
- Created an `age_group` column to categorize customers by age.
- Created a `purchase_frequency_days` feature.
- Checked redundancy between discount and promotional code columns.
- Removed the redundant `promo_code_used` column.

### 3. SQL Analysis

Connected the cleaned dataset to a SQL database and performed business-oriented queries to answer important questions.

Key SQL analyses included:

1. Revenue comparison by gender.
2. Identification of high-spending customers using discounts.
3. Top 5 products based on average review ratings.
4. Comparison of average purchase amounts by shipping type.
5. Subscription vs. non-subscription customer analysis.
6. Identification of products with the highest discount dependency.
7. Customer segmentation into New, Returning, and Loyal customers.
8. Top 3 most-purchased products within each category.
9. Analysis of repeat buyers and subscription behavior.
10. Revenue contribution by customer age group.

### 4. Power BI Dashboard
<img width="1201" height="652" alt="Screenshot 2026-12-13 153837" src="https://github.com/user-attachments/assets/37855eec-a8bb-487f-822c-45ea12b704c4" />

Developed an interactive Power BI dashboard to visualize customer shopping behavior and business performance.

**Dashboard Highlights:**

- Total number of customers
- Average purchase amount
- Average review rating
- Subscription status distribution
- Revenue by product category
- Sales by product category
- Revenue by age group
- Sales by age group

Interactive filters allow users to explore customer behavior based on subscription status, gender, category, and shipping type.

### 5. Reporting & Presentation

- Prepared a project report documenting the workflow, analysis, findings, and recommendations.
- Created a PowerPoint presentation using **Gamma** to communicate the project objectives, methodology, dashboard insights, and business recommendations.
- Organized the findings into a clear, business-focused presentation.

## 📊 Key Results & Insights

The analysis generated several useful business insights:

- **Customer Base:** Analyzed 3,900 customer transactions.
- **Average Purchase Amount:** Approximately $59.76.
- **Average Review Rating:** Approximately 3.75.
- **Gender Analysis:** Male customers generated higher total revenue than female customers in the analyzed dataset.
- **Shipping Analysis:** Express shipping customers had a slightly higher average purchase amount than standard shipping customers.
- **Product Ratings:** Gloves, Sandals, and Boots were among the top-rated products.
- **Customer Segmentation:** Identified 3,116 Loyal, 701 Returning, and 83 New customers.
- **Age Group Analysis:** Young Adult customers generated the highest revenue among the analyzed age groups.

## 💡 Business Recommendations

Based on the analysis, the following recommendations were identified:

1. **Boost Subscriptions:** Promote exclusive benefits and incentives to encourage subscription adoption.
2. **Customer Loyalty Programs:** Reward repeat customers and strengthen long-term customer relationships.
3. **Review Discount Policy:** Evaluate discount strategies to balance sales growth and profit margins.
4. **Product Positioning:** Highlight highly rated and best-selling products in marketing campaigns.
5. **Targeted Marketing:** Focus marketing campaigns on high-revenue age groups and customer segments.


## 🎯 Conclusion

This project demonstrates an end-to-end data analytics workflow, combining Python, SQL, and Power BI to transform raw customer shopping data into meaningful business insights.

It highlights practical skills in data cleaning, exploratory data analysis, SQL querying, dashboard development, business reporting, and data storytelling.

**The ultimate goal is to support data-driven decision-making through customer behavior analysis.**

---

**Project:** Customer Shopping Behavior Analysis  
**Domain:** Data Analytics | Business Intelligence
