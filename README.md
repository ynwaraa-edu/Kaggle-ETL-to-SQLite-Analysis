# Kaggle-ETL-to-SQLite-Analysis

## Project Overview

This repository documents a complete mini-project covering the essential steps of a data analysis pipeline: **Extract, Transform, Load (ETL)**, followed by targeted SQL querying.

The goal is to demonstrate proficiency in handling external data sources, performing data cleaning and feature engineering in Python, and finally structuring the data for efficient relational analysis.

## 🛠️ Technologies Used

* **Data Source:** Kaggle API
* **Transformation (T):** Python (Pandas)
* **Environment:** Jupyter Notebook
* **Database (L):** SQLite (`.db` file)
* **Analysis:** SQL (performed using DB Browser for SQLite)

## 🚀 Workflow

The project follows these stages:

1.  **Extraction:** Data is downloaded directly from a specified Kaggle dataset using the `kaggle` Python API.
2.  **Transformation:** The data is loaded into a Pandas DataFrame inside the main Jupyter Notebook. Cleaning, handling missing values, and adding new features (like extracting year/month) are performed here.
3.  **Loading:** The cleaned DataFrame is exported and written to a local **`Retail_Orders.db`** SQLite file using the `to_sql()` method.
4.  **Analysis:** The SQL database is opened in **DB Browser for SQLite** to perform various analytical queries (aggregations, filtering) to derive key insights.

