# 📊 Task 5: Data Analysis on CSV Files

## 🎯 Objective

Analyze sales data using **Python (Pandas & Matplotlib)** to extract insights and create visualizations.

---

## 🛠️ Tools & Libraries

* Python
* Pandas
* Matplotlib
* Jupyter Notebook / Google Colab

---

## 📂 Files in this Repository

* **Sales.csv** → Dataset used for analysis
* **SalesAnalysis.ipynb** → Jupyter Notebook with step-by-step code
* **Charts (generated inside notebook)** → Visualizations of sales data

---

## 📑 Steps Performed (Detailed)

### 1. Data Loading

* Imported the required libraries: **Pandas** for data handling and **Matplotlib** for plotting.
* Loaded the CSV file (`Sales.csv`) into a Pandas DataFrame.
* Used `encoding="ISO-8859-1"` to handle special characters.

### 2. Data Exploration

* Used `df.head()` to preview the first 5 rows.
* Checked dataset structure with `df.info()` (data types, non-null values, columns).
* Generated statistical summary with `df.describe()` to understand numerical columns.

### 3. Data Cleaning (if required)

* Converted the `Date` column into proper datetime format using `pd.to_datetime()`.
* Verified column names (`Region`, `Product`, `Sales`, `Date`).

### 4. Data Analysis using `groupby()`

* **Sales by Region**:

  * Grouped data by `Region` → `df.groupby("Region")["Sales"].sum()`.
  * Visualized with a **bar chart** to compare sales across regions.

* **Sales by Product**:

  * Grouped data by `Product` → `df.groupby("Product")["Sales"].sum()`.
  * Plotted as a **bar chart** (orange color) to identify top products.

* **Monthly Sales Trend**:

  * Extracted month-year from `Date` column.
  * Grouped sales data by month using `df["Date"].dt.to_period("M")`.
  * Plotted as a **line chart** to see sales performance over time.

### 5. Visualization & Insights

* Created **bar charts** for categorical comparisons (Region, Product).
* Created a **line chart** for time series analysis (Monthly Trend).
* Added titles, labels, and formatting for clarity.

---

## 📊 Visualizations

* **Bar Chart** → Total Sales by Region
* **Bar Chart** → Total Sales by Product
* **Line Chart** → Monthly Sales Trend

---

## ✅ Outcome

* Identified **which regions** generated the highest revenue.
* Found the **best-performing products** by total sales.
* Observed **monthly sales patterns** (trends, peaks, or drops).
* Learned to apply `groupby()`, aggregation (`sum()`), and visualizations for business insights.

---

✨ This project demonstrates how to use **Pandas for analysis** and **Matplotlib for visualization** on real-world CSV datasets.

---
