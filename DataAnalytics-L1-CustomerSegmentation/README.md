# Customer Segmentation Analysis

Oasis Infobyte Data Analytics Internship — Level 1, Task 2

## Objective

Group mall customers into segments based on annual income and spending score, so the mall can understand each group and target them with suitable offers instead of sending the same offer to everyone.

## Dataset

Mall Customers dataset from Kaggle: 200 customers with CustomerID, Gender, Age, Annual Income (k$) and Spending Score (1-100). No missing or duplicated values.

## Steps

1. Explored the data: shape, types, missing values, distributions of age, income and spending score.
2. Selected annual income and spending score for clustering and scaled both columns with StandardScaler, since K-Means works with distances.
3. Chose the number of clusters with the elbow method and confirmed it with the silhouette score. Both pointed to k = 5 (silhouette 0.555).
4. Ran K-Means with five clusters and profiled each segment by size, average age, income and spending.
5. Named the segments, calculated each segment's share of total customer value, and wrote a `which_segment` function that assigns a new customer to a segment.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn.

## Outcome

Five customer segments were found: Average customers (81), Premium spenders (39), Young high spenders (22), High income, low spending (35) and Careful spenders (23). Premium spenders are only 19.5% of the customers but hold 45.5% of the total customer value. The analysis also showed that high income does not always mean high spending, which is why each segment needs a different marketing offer.