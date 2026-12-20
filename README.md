# Exploratory Data Analysis on Retail Sales Data

## 1. Project Overview
This project focuses on Exploratory Data Analysis (EDA) of retail sales data using Python. The objective is to identify sales trends, understand customer purchasing behaviour, and analyse product category performance.

## 2. Objectives
- Analyse retail sales data.
- Identify monthly and quarterly sales trends.
- Understand customer age and gender distribution.
- Analyse revenue across product categories.
- Study correlations between numerical variables.
- Generate actionable business insights.

## 3. Dataset Information
The dataset contains 1,000 transactions and 9 columns:
- Transaction ID
- Date
- Customer ID
- Gender
- Age
- Product Category
- Quantity
- Price per Unit
- Total Amount

## 4. Tools and Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 5. Project Structure
- `dataset/` – Original and cleaned datasets.
- `notebooks/` – Jupyter Notebook containing the EDA.
- `visualization/` – Exported charts and graphs.
- `README.md` – Project documentation.
- `requirements.txt` – Required Python libraries.

## 6. Key Analysis and Findings
- The dataset contains 1,000 records with no missing values or duplicate rows.
- May 2023 recorded the highest monthly sales in the analysed period.
- Customer transactions were distributed almost equally between female and male customers.
- The 46–55 age group recorded the highest number of transactions.
- Price per Unit showed a strong positive correlation with Total Amount (0.85).
- Age had a very weak correlation with Total Amount (-0.06).

## 7. Data Limitations
The dataset does not contain individual product names. Therefore, the top 10 best-selling individual products could not be identified. Product performance was analysed at the category level instead.

January 2024 contains data only for January 1, so it should not be compared directly with complete months or quarters.

## 8. How to Run the Project
1. Install the required libraries using `pip install -r requirements.txt`.
2. Open Jupyter Notebook.
3. Open `notebooks/retail_sales_eda.ipynb`.
4. Run all cells to reproduce the analysis.

## 9. Conclusion and Recommendations
The analysis provides insights into retail sales trends, customer demographics, and category-level revenue.

Recommendations:
1. Use customer age and gender patterns to plan targeted marketing campaigns.
2. Review monthly sales trends to improve inventory and promotional planning.
3. Analyse category-level revenue to identify strong-performing product categories.
4. Collect individual product names in future datasets for more detailed product-level analysis.

## 10. Author
Anjali Saini

Data Analytics Internship – OASIS INFOBYTE
