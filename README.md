# Task-2-Rishitha
# Data Analytics Project 2 – Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on performing **Exploratory Data Analysis (EDA)** on an e-commerce dataset using Python. The goal is to understand the dataset, calculate statistical measures, identify monthly trends, and detect outliers.

---

## Objective

* Load and explore dataset
* Generate statistical summaries
* Analyze monthly sales trends
* Detect outliers
* Extract useful insights from data

---

## Technologies Used

* Python
* Pandas
* NumPy
* Jupyter Notebook / Google Colab

---

## Dataset

Input Dataset:

`Dataset for Data Analytics (1).xlsx`

---

## Project Steps

### 1. Load Dataset

```python
import pandas as pd

df = pd.read_excel("Dataset for Data Analytics (1).xlsx")
```

---

### 2. Basic Statistics

Generated:

* Mean
* Median
* Minimum
* Maximum
* Count
* Summary Statistics

Example:

```python
df.describe()
```

---

### 3. Monthly Trend Analysis

Converted Date column and calculated monthly revenue trends.

Example:

```python
df["Date"]=pd.to_datetime(df["Date"])

monthly_sales=(
df.groupby(
df["Date"].dt.to_period("M")
)["TotalPrice"]
.sum()
)
```

---

### 4. Outlier Detection

Used IQR (Interquartile Range) method.

Example:

```python
Q1=df["TotalPrice"].quantile(0.25)

Q3=df["TotalPrice"].quantile(0.75)

IQR=Q3-Q1
```

---

## Insights

* Calculated average order values
* Identified monthly revenue patterns
* Detected extreme order values
* Extracted meaningful business insights

---

## Output

* Statistical summary
* Monthly trend report
* Outlier records

---

## Conclusion

Exploratory Data Analysis helped understand dataset structure, detect anomalies, and identify trends. The analysis produced useful insights that can support business decisions and further analytics work.

---

## Repository Structure

```text
Project-2/
│
├── Dataset for Data Analytics (1).xlsx
├── project2.ipynb
└── README.md
```
