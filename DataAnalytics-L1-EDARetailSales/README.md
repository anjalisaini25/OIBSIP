# Exploratory Data Analysis on Retail Sales Data

## Project Overview
This project performs Exploratory Data Analysis (EDA) on retail sales data using Python to understand sales trends, customer demographics, and purchasing patterns.

## Objectives
- Inspect and clean the retail sales dataset.
- Analyse monthly and quarterly sales trends.
- Understand customer age and gender distribution.
- Analyse revenue across product categories.
- Explore correlations between numerical variables.
- Identify useful business insights and recommendations.

## Dataset Information
- Total records: 1,000 transactions
- Time period: January 2023 to January 2024
- Key columns: Date, Customer ID, Gender, Age, Product Category, Quantity, Price per Unit, and Total Amount.
- Missing values: None found.
- Duplicate records: None found.

## Tools and Technologies
- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn

## Project Structure
- `dataset/` – Original and cleaned datasets.
- `notebooks/` – Jupyter Notebook containing the EDA.
- `visualizations/` – Exported charts and graphs.
- `requirements.txt` – Required Python libraries.

## Key Analysis
- Monthly and quarterly sales trends.
- Customer age-group and gender distribution.
- Revenue by product category.
- Correlation heatmap.
- Average transaction spending across age groups.

## Important Data Limitations
The dataset does not contain an individual product name or item ID column. Therefore, the top 10 individual best-selling products could not be identified. Product performance was analysed at the category level instead.

January 2024 contains data only for January 1, so it should not be compared directly with complete months or quarters.

## How to Run
1. Install the required libraries:
   `pip install -r requirements.txt`
2. Open Jupyter Notebook.
3. Open `notebooks/retail_sales_eda.ipynb`.
4. Run all cells.

## Conclusion
The analysis provides insights into retail sales trends, customer demographics, and category-level revenue. These findings can help businesses improve customer segmentation, plan sales activities, and make informed product and pricing decisions.
