# TS-academy-5 (Mall Customer Segmentation — K-Means Clustering)

 Mall customer segmentation using K-Means clustering on Annual Income and Spending Score. Includes EDA, Elbow Method, and Silhouette Score evaluation on 200 customers.
```

##  Overview
This project applies K-Means clustering to segment mall customers
based on their Annual Income and Spending Score. The goal is to
identify distinct customer groups to help businesses better understand
their customers and design targeted marketing strategies.

---

##  Dataset
- **Source:** Mall Customer Segmentation Dataset
- **Rows:** 200 customers
- **Features:** 5 columns

| Column | Description | Type |
|---|---|---|
| `CustomerID` | Unique identifier for each customer | int64 |
| `Gender` | Customer gender (Male/Female) | object |
| `Age` | Customer age (years) | int64 |
| `Annual Income (k$)` | Annual income in thousands of dollars | int64 |
| `Spending Score (1-100)` | Score assigned based on spending behaviour | int64 |

---

##  Objectives
- Explore and understand the distribution of spending Score by gender
- Identify patterns between Annual Income and Spending Score
- Apply K-Means clustering to group customers into segments
- Determine the optimal number of clusters using the Elbow Method
- Evaluate cluster quality using Silhouette Score
- Interpret each customer segment for business insights

---

## Tech Stack
| Tool | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation |
| NumPy | Numerical computing |
| Matplotlib / Seaborn | Data visualization |
| Scikit-learn | K-Means clustering & Silhouette Score |
| Jupyter Notebook | Development environment |

---

##  Analysis Workflow

### 1. Exploratory Data Analysis (EDA)
- Distribution of Age, Annual Income, and Spending Score
- Gender distribution
- Relationship between Annual Income and Spending Score
- Checking for missing values and outliers

### 2. Feature Selection
- Selected `Annual Income (k$)` and `Spending Score (1-100)`
  as clustering features

### 3. K-Means Clustering
- Elbow Method to determine optimal number of clusters (k)
- Fitting K-Means model with optimal k
- Assigning cluster labels to customers

### 4. Model Evaluation
- Silhouette Score to measure cluster quality
- Visualising clusters with scatter plot

### 5. Cluster Interpretation
- Analysing income and spending characteristics per cluster
- Labelling customer segments for business insights

---

##  Results
| Metric | Value |
|---|---|
| Optimal K (clusters) | 5 |
| Silhouette Score | 0.554 |

---

##  Customer Segments
| Cluster | Annual Income | Spending Score | Label |
|---|---|---|---|
| Cluster 0 | 55.296296		 | 49.518519 | Middle Income, Moderate Spenders |
| Cluster 1 | 86.538462	 | 82.128205 |  High Income, High Spenders |
| Cluster 2 | 25.727273	 | 79.363636 |  Low Income, High Spenders |
| Cluster 3 | 88.200000 | 17.114286 | High Income, Low Spenders |
| Cluster 4 | 26.304348 | 20.913043 | Low Income, Low Spenders |

---

##  Key Findings
- 4 distinct customer segments were identified
- High income, high spending customers are the most valuable target group
- Low income, high spending customers may be at risk of overspending

---

## Future Work
- Include Age and Gender as additional clustering features
- Apply Hierarchical Clustering for comparison
- Use clusters to design targeted marketing campaigns

---
