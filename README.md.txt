# Customer Segmentation Analysis

**OASIS INFOBYTE – Data Analytics Internship**  
**Task 2: Customer Segmentation Analysis**

## Project Overview
This project focuses on segmenting customers based on their purchasing behaviour using the Online Retail dataset. RFM (Recency, Frequency, Monetary) analysis and K-Means clustering are used to identify different customer groups.

## Objectives
- Analyse customer purchasing behaviour.
- Perform data cleaning and preprocessing.
- Calculate RFM metrics.
- Apply K-Means clustering.
- Identify customer segments.
- Develop targeted marketing recommendations.

## Dataset
- **Source:** UCI Machine Learning Repository – Online Retail
- **Original records:** 541,909
- **Features used:** InvoiceNo, Quantity, InvoiceDate, UnitPrice and CustomerID.

## Tools and Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Methodology
1. Data loading and exploration.
2. Data cleaning and preprocessing.
3. Calculation of Recency, Frequency and Monetary values.
4. Feature scaling using StandardScaler.
5. Optimal cluster exploration using the Elbow Method.
6. Customer segmentation using K-Means clustering.
7. Cluster visualization and profiling.
8. Marketing recommendations.

## Customer Segmentation
Customers are grouped into three clusters based on purchasing behaviour. The segments are profiled using their average recency, frequency and monetary values.

## Visualizations
The `visualizations` folder contains customer segmentation and customer count charts.

## Project Structure
```text
DataAnalytics-L1-Task2-CustomerSegmentation/
├── dataset/
├── notebooks/
├── visualizations/
├── README.md
└── requirements.txt
```

## Conclusion
This project demonstrates how RFM analysis and K-Means clustering can help businesses understand customer purchasing patterns and develop targeted marketing strategies.

**Created by: ANJALI SAINI**  
**OASIS INFOBYTE – Data Analytics Internship**