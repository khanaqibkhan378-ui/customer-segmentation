# Customer Segmentation with Unsupervised Learning

Internship Task 4: grouping credit card holders by their behaviour with K-Means and Hierarchical Clustering.

## Objective
There is no target column. The goal is to discover natural customer groups that a bank can use for targeted marketing, risk management and personalised services.

## Dataset
[Credit Card Dataset for Clustering](https://www.kaggle.com/datasets/arjunbhasin2013/ccdata)

- 8,950 customers and 18 columns (17 features after dropping `CUST_ID`)
- About six months of behaviour: balance, purchases, cash advances, credit limit, payments and tenure

## Project Structure
```
├── data/CC_GENERAL.csv
├── notebooks/week4_clustering.ipynb
├── images/
├── README.md
└── requirements.txt
```

## Method
1. **Cleaning:** dropped `CUST_ID`; filled `MINIMUM_PAYMENTS` (313 missing) and `CREDIT_LIMIT` (1 missing) with the median.
2. **Scaling:** applied `StandardScaler`, because clustering is distance based and large-valued features would otherwise dominate.
3. **K-Means:** tested k = 2 to 10 and recorded inertia and silhouette score.
4. **Profiling:** compared the mean of each feature per cluster with a heatmap.
5. **Hierarchical clustering:** Ward linkage on a random sample of 300 customers, with a dendrogram.
6. **Comparison:** used `pd.crosstab` and the Adjusted Rand Index.

## Choosing the Number of Clusters
The silhouette score is highest at k = 3 (0.251), while the elbow curve bends at k = 4. **k = 4** was chosen (silhouette 0.198) because it separates a small premium group that matters to the business. The low scores show that the clusters overlap.



## Customer Segments
| Segment | Customers | Behaviour (averages) | Suggested action |
|---|---|---|---|
| Low-activity users | 3,977 (44%) | Low balance (~1,013), few purchases (~270) | Activation offers |
| Regular small-ticket buyers | 3,367 (38%) | Frequent purchases, often instalments, little cash advance | Instalment offers |
| Cash advance users | 1,197 (13%) | Cash advance ~4,522, balance ~4,602, rarely pay in full | Monitor credit risk |
| Premium high spenders | 409 (5%) | Purchases ~7,682, credit limit ~9,697 | Loyalty benefits |



## K-Means vs Hierarchical Clustering
!

- Agreement is moderate (Adjusted Rand Index about 0.51).
- Low-activity and cash advance customers mostly match.
- Hierarchical clustering puts premium and many regular buyers in one group.

**Recommendation:** K-Means, because it gives clearer segments, scales to all customers and can assign new ones.

## Limitations
- Clusters overlap, so boundaries are not sharp.
- Data is skewed with outliers, which affects K-Means.
- The hierarchical comparison uses only 300 customers.

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/week4_clustering.ipynb
```

## Tools
Python, pandas, NumPy, scikit-learn, SciPy, Matplotlib, Seaborn
