#  NYC Airbnb Data Pipeline: Production-Ready Cleaning & Advanced Feature Engineering

##  Project Overview
This project focuses on executing an end-to-end data engineering pipeline utilizing the **NYC Airbnb Open Data dataset**. The primary objective is to clean raw rental data, handle missing values, detect outliers, and execute structured feature engineering to prepare the dataset for robust predictive modeling.

---

##  Tech Stack & Libraries
 **Pandas**: Essential for data loading, data validation, cleaning, and structural manipulation.
 **NumPy**: Used for efficient numerical operations and vectorized mathematical calculations.
 **Matplotlib & Seaborn**: Employed for exploratory data analysis (EDA), generating statistical plots, and identifying neighborhood trends.
 **Scikit-Learn**: Industry-standard preprocessing tools used for feature scaling and encoding categorical variables.

---

  Project Structure
  **data/**: Contains the raw NYC Airbnb 2019 dataset (`AB_NYC_2019.csv`).
  **notebooks/**: Detailed Jupyter notebook covering step-by-step data preprocessing and feature engineering documentation.
  **Requirements.txt**: Documented environment dependencies and required library versions. 
  **README.md**: Core project documentation.

---

##  Key Pipeline Steps Implemented
1. **Data Exploration & Validation**: Checking shapes, data types, and structural integrity.
2. **Missing Value Treatment**: Systematically handling blank rows, missing rental prices, and null fields.
3. **Outlier Detection**: Statistical filtering to maintain clean feature bounds.
4. **Feature Engineering**: Transforming categorical locations, scaling variables, and preparing feature sets for predictive models.
