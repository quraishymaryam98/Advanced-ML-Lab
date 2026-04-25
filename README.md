# Advanced ML Lab — Customer Segmentation with K-Means Clustering

A beginner-friendly machine learning lab that demonstrates how to segment e-commerce customers based on their purchase behaviour using the K-Means clustering algorithm.

---

## Overview

This notebook walks through a complete, end-to-end ML workflow on a simulated Amazon-style order dataset (50 orders). It covers everything from data creation and exploration to model training, cluster analysis, and professional visualization — making it ideal for learners who are just getting started with unsupervised machine learning.

---

## What You Will Learn

- How to build a structured dataset using Python dictionaries and pandas DataFrames
- How to perform exploratory data analysis (EDA) with descriptive statistics
- How to apply K-Means clustering to group customers by spending behaviour
- How to interpret cluster centers and assign business meaning to each segment
- How to create scatter plots and bar charts with matplotlib to visualize results

---

## Tech Stack

| Library | Purpose |
|---|---|
| `pandas` | Data creation, manipulation, and analysis |
| `scikit-learn` | K-Means clustering model (`sklearn.cluster.KMeans`) |
| `matplotlib` | Data visualization (scatter plots, bar charts) |

---

## Dataset

The dataset is synthetically generated within the notebook and contains **50 orders** with the following columns:

| Column | Description |
|---|---|
| `OrderID` | Unique order identifier (1–50) |
| `Amount` | Purchase amount in USD (100, 150, 200, 350, or 400) |
| `Category` | Product category (Electronics, Clothing, Home) |

---

## Lab Structure

### 1. Setup & Library Import
Imports pandas, scikit-learn's KMeans, and matplotlib. Confirms all libraries are loaded successfully.

### 2. Data Creation
Builds three lists — order IDs, purchase amounts, and product categories — and combines them into a pandas DataFrame.

### 3. Exploratory Data Analysis (EDA)
Computes and prints:
- Total number of orders
- Minimum and maximum purchase amounts
- Average (mean) purchase amount
- Order count per product category
- Full statistical summary via `df.describe()`

### 4. Feature Selection & Model Training
- Selects the `Amount` column as the clustering feature
- Initialises a `KMeans` model with **3 clusters** (`random_state=42`, `n_init=10`)
- Fits the model and assigns a cluster label to every order
- Appends the `Cluster` column to the DataFrame

### 5. Cluster Analysis
- Prints the **cluster center** (average spending) for each of the 3 clusters
- Counts the number of orders in each cluster
- Displays sample orders from selected clusters

### 6. Visualization
Produces two charts:
- **Scatter plot** — Order ID vs. Purchase Amount, points coloured by cluster, with a professional colour scheme and grid
- **Bar chart** — Number of orders per cluster, with count labels on top of each bar

### 7. Business Segmentation Report
Automatically classifies each cluster into a business-friendly customer type:

| Cluster Type | Avg. Spending | Marketing Suggestion |
|---|---|---|
| 💰 Budget Customers | ≤ $150 | Offer discounts and deals to encourage bigger purchases |
| 🛒 Regular Customers | $151–$250 | Send loyalty rewards and personalized recommendations |
| ⭐ Premium Customers | > $250 | Offer VIP treatment, exclusive products, and priority service |

### 8. Export (Optional)
Includes a commented-out line to save the final DataFrame (with cluster labels) as a CSV file.

---

## How to Run

1. Open the notebook in **Jupyter Notebook**, **JupyterLab**, or **Google Colab**.
2. Install dependencies if needed:
   ```bash
   pip install pandas scikit-learn matplotlib
   ```
3. Run all cells from top to bottom (`Kernel → Restart & Run All`).

---

## Key Results

- The K-Means model successfully separates orders into **3 distinct spending tiers**.
- Cluster centers correspond to low ($100–$150), mid ($200), and high ($350–$400) spending brackets.
- The segmentation can directly inform targeted marketing strategies for each customer group.

---
