# E-commerce Customer Segmentation & Churn Analysis

A data analytics project focused on understanding customer purchasing behavior, identifying valuable customer segments, analyzing retention patterns, and exploring customer churn using Python.

## Project Overview

This project analyzes e-commerce transaction data to discover meaningful customer insights and support data-driven business decisions.

The analysis uses RFM (Recency, Frequency, Monetary) customer segmentation, purchase pattern analysis, cohort-based retention analysis, and churn analysis.

## Objectives

- Clean and preprocess customer transaction data.
- Perform feature engineering to extract useful information.
- Segment customers using RFM analysis.
- Identify high-value, loyal, new, and at-risk customers.
- Analyze product categories and purchasing patterns.
- Measure customer retention using cohort analysis.
- Analyze customer churn behavior.

## Dataset Information

The dataset contains 250,000 transaction records and 13 original columns.

Key features include:

| Column | Description |
|---|---|
| Customer ID | Customer identifier |
| Purchase Date | Transaction date |
| Product Category | Purchased product category |
| Product Price | Product price |
| Quantity | Quantity purchased |
| Total Purchase Amount | Transaction purchase amount |
| Payment Method | Payment method |
| Customer Age | Customer age |
| Returns | Product return information |
| Gender | Customer gender |
| Churn | Existing customer churn indicator |

Note: The raw dataset is not included in this public repository to avoid exposing customer-level information.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- VS Code

## Project Workflow

### 1. Data Cleaning
- Checked missing values.
- Identified duplicate records.
- Converted purchase dates into datetime format.
- Removed redundant columns.
- Handled missing return information.

### 2. Feature Engineering
Created additional features:
- Purchase Year
- Purchase Month
- Purchase Day
- Purchase Hour
- Revenue
- Return Status

### 3. Customer Segmentation (RFM Analysis)

Used three important metrics:

- **Recency:** How recently a customer purchased.
- **Frequency:** How frequently a customer purchased.
- **Monetary:** How much a customer spent.

Customer segments identified:
- Champions
- Loyal Customers
- New Customers
- At Risk
- Hibernating

### 4. Purchase Pattern Analysis

Analyzed:
- Monthly sales trends.
- Revenue by product category.
- Payment method distribution.
- Purchase behavior by hour.

### 5. Customer Retention Analysis

Performed cohort analysis to understand repeat purchasing behavior and monthly customer retention.

### 6. Customer Churn Analysis

Analyzed the existing churn indicator to calculate churn rate and compare churn across customer segments.

Note: This project analyzes an existing churn label; it does not build a predictive churn model.

## Key Dataset Statistics

| Metric | Value |
|---|---:|
| Total Transactions | 250,000 |
| Unique Customers | 49,661 |
| Total Revenue | 681,346,299 |
| Average Transaction Amount | 2,725.39 |
| Customer Churn Rate | 19.99% |

## Project Structure

```text
Ecommerce-Customer-Analysis/
│
├── Ecommerce_Customer_Analysis.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation & Usage

1. Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/Ecommerce-Customer-Analysis.git
```

2. Navigate to the project folder:

```bash
cd Ecommerce-Customer-Analysis
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook in VS Code.

5. Add your authorized, appropriately anonymized dataset as `ecommerce_customer.csv` in the project folder.

6. Run the notebook cells sequentially to perform the analysis.

## Results & Insights

The project provides insights into:

- Customer purchasing behavior.
- High-value customer identification.
- Customer segmentation and profiling.
- Product category revenue.
- Customer retention trends.
- Customer churn distribution.

## Future Improvements

- Build a machine learning model for churn prediction.
- Apply K-Means clustering for advanced customer segmentation.
- Develop an interactive Power BI dashboard.
- Create customer lifetime value analysis.
- Develop targeted customer retention strategies.

## Author

**Varsha Kushwah**

Aspiring Data Analyst | Python | SQL | Data Visualization

