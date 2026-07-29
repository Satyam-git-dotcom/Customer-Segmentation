# Customer Segmentation using K-Means Clustering and Principal Component Analysis (PCA)

**Assignment:** Assignment - 7  
**Name:** Satyam  
**Registration Number:** 23BAI10557  
**Application Number:** IN26011304
**Topic:** Unsupervised Machine Learning & Dimensionality Reduction  
**Dataset:** Mall Customer Segmentation Dataset  
**Kaggle Dataset Link:** [Mall Customer Segmentation Dataset on Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)  

---

## 🎯 Objective
The primary objective of this project is to divide mall customers into distinct groups based on their demographic profiles, annual income, and spending behavior. By building an unsupervised **K-Means Clustering** model and reducing dimensionality using **Principal Component Analysis (PCA)**, management can design tailored marketing strategies, optimize promotional budgets, and enhance customer retention.

---

## 📊 Dataset Overview
The dataset contains 200 customer records with the following features:
- `CustomerID`: Unique identifier for each customer (removed during preprocessing).
- `Gender`: Categorical feature (`Male` / `Female`).
- `Age`: Continuous numerical feature (years).
- `Annual Income (k$)`: Continuous numerical feature (annual earnings in thousands of dollars).
- `Spending Score (1-100)`: Numerical score assigned by mall management based on customer behavior and purchasing patterns.

*Note: The raw dataset can be downloaded from the Kaggle link provided above.*

---

## 🛠️ Libraries Used
- **Pandas**: Data loading, manipulation, and summary statistics.
- **NumPy**: Matrix operations and numerical computing.
- **Scikit-Learn**:
  - `StandardScaler`: Feature standardization.
  - `KMeans`: Unsupervised clustering algorithm.
  - `PCA`: Dimensionality reduction to 2 principal components.
- **Matplotlib & Seaborn**: High-quality data visualisations, Elbow curves, and 2D scatter plots.

---

## 🔬 Methodology

### Task 1: Data Understanding
- Loaded the dataset using Pandas and inspected the first 5 records.
- Identified continuous numerical features (`Age`, `Annual Income (k$)`, `Spending Score (1-100)`) and categorical features (`Gender`).
- Analyzed dataset info, dimensions (200 rows $\times$ 5 columns), and summary statistics (`mean`, `std`, `min`, `max`, percentiles).

### Task 2: Data Preprocessing
- Checked for missing/null values (verified 0 null values across all columns).
- Removed non-informative column `CustomerID`.
- Encoded categorical variable `Gender` (`Male` = 1, `Female` = 0).
- Standardized all feature vectors using `StandardScaler` to ensure zero mean and unit variance for distance-based clustering.

### Task 3: Model Development
- Evaluated Within-Cluster Sum of Squares (WCSS / Inertia) across $K = 1$ to $10$.
- Selected **$K = 5$** as optimal using the **Elbow Method**.
- Trained `KMeans(n_clusters=5, init='k-means++', random_state=42)` and assigned cluster labels.
- Applied **PCA** (`n_components=2`) to project the 4-dimensional feature space into 2 Principal Components ($PC_1$ and $PC_2$).

### Task 4: Visualization and Evaluation
- Generated **Elbow Curve Plot** highlighting the optimal elbow point at $K = 5$.
- Rendered **2D Scatter Plot** of Annual Income vs. Spending Score with cluster centroids.
- Rendered **2D PCA Projection Plot** showing customer segments in PCA component space.
- Computed detailed cluster profile statistics.

---

## 📈 Results & Cluster Analysis

The K-Means algorithm ($K = 5$) identified 5 distinct customer personas:

1. **Cluster 0 — Sensible Buyers (Low Income, Low Spend)**:
   - *Profile:* Average Income ~\$26.3k, Spending Score ~20.9.
   - *Behavior:* Budget-conscious customers who limit discretionary spending.
2. **Cluster 1 — Standard Customers (Moderate Income, Moderate Spend)**:
   - *Profile:* Average Income ~\$55.3k, Spending Score ~49.5.
   - *Behavior:* Represents the median customer density with balanced spending habits.
3. **Cluster 2 — Target / High Rollers (High Income, High Spend)**:
   - *Profile:* Average Income ~\$86.5k, Spending Score ~82.1.
   - *Behavior:* High disposable income and high mall spend. Primary revenue driver; key target for VIP loyalty & luxury product marketing.
4. **Cluster 3 — Careless / Impulsive Buyers (Low Income, High Spend)**:
   - *Profile:* Average Income ~\$25.7k, Spending Score ~79.4.
   - *Behavior:* Younger demographic with aggressive spending habits despite lower earnings; highly responsive to flash sales and trends.
5. **Cluster 4 — Careful / Saver Customers (High Income, Low Spend)**:
   - *Profile:* Average Income ~\$88.2k, Spending Score ~17.1.
   - *Behavior:* High earning potential with conservative spending; prime opportunity for targeted luxury value propositions and exclusive offers.

### PCA Variance Explanation
- **$PC_1$ Variance Explained:** ~32.8%
- **$PC_2$ Variance Explained:** ~32.2%
- **Total Variance Retained:** ~65.0%

---

## 💡 Conclusion & Business Impact

This project successfully segmented 200 mall customers into 5 actionable clusters using **K-Means Clustering** and **PCA**. 

- **Business Applications:** Mall management can deploy customized marketing strategies—such as VIP membership programs for High Rollers, budget-friendly discount notifications for Impulsive Buyers, and value-oriented luxury showcases for High-Income Savers—to maximize customer retention and overall sales conversion.
- **K-Means Limitation:** K-Means is sensitive to initial random centroid initialization and assumes spherical, equal-variance clusters, making it less robust to non-globular or complex non-linear cluster geometry.
- **PCA Advantage:** PCA effectively projects high-dimensional data into orthogonal components while retaining maximum variance, overcoming the curse of dimensionality and enabling clear 2D visual interpretability.

---

## 📁 Repository Structure
```
Customer Segmentation/
├── Assignment-7.ipynb   # Main Jupyter Notebook with code, plots, and analysis
├── README.md            # Project documentation and summary
└── .gitignore           # File exclusion list (ignores dataset)
```
