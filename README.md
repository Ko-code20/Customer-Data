# Credit Card Customer Segmentation 💳

Unsuper The goal is to discover distinct behavioral000 credit card holders based on six months
of spending behavior. The goal is to discover distinct behavioral groups using
**balance, purchases, cash advances, payments, transaction frequency, and credit usage**.

## 📊 Dataset

`Customer_Data.csv` — 8,950 rows × 18 columns (spending behavior of credit card holders).

| Column | Description |
|--------|-------------|
| `CUST_ID` | Unique customer identifier (dropped before modeling) |
| `BALANCE` | Remaining balance available for purchases |
| `BALANCE_FREQUENCY` | How often balance is updated (0–1) |
| `PURCHASES` | Total purchase amount |
| `ONEOFF_PURCHASES` | One-off (non-installment) purchases |
| `INSTALLMENTS_PURCHASES` | Installment purchases |
| `CASH_ADVANCE` | Cash advance amount |
| `PURCHASES_FREQUENCY` | Overall purchase frequency |
| `ONEOFF_PURCHASES_FREQUENCY` | One-off purchase frequency |
| `PURCHASES_INSTALLMENTS_FREQUENCY` | Installment purchase frequency |
| `CASH_ADVANCE_FREQUENCY` | Cash advance frequency |
| `CASH_ADVANCE_TRX` | Number of cash advance transactions |
| `PURCHASES_TRX` | Number of purchase transactions |
| `CREDIT_LIMIT` | Card credit limit |
| `PAYMENTS` | Total payments made by the customer |
| `MINIMUM_PAYMENTS` | Minimum payments |
| `PRC_FULL_PAYMENT` | Percentage of full payment |
| `TENURE` | Membership tenure (usually in months) |

## 🛠️ Tech Stack

- Python 3
- pandas, numpy
- matplotlib, seaborn
- scikit-learn (`StandardScaler`, `KMeans`, `MiniBatchKMeans`,
  `AgglomerativeClustering`, `DBSCAN`, `GaussianMixture`)
- `hdbscan` (HDBSCAN)
- `kneed` (elbow-point detection)

## 🔍 Project Workflow

1. **Data Quality & Cleaning**
   - Handled missing values (`MINIMUM_PAYMENTS`: 313, `CREDIT_LIMIT`: 1).
   - Dropped `CUST_ID` (identifier, no analytical value).
   - Removed logical inconsistencies (e.g. `BALANCE > CREDIT_LIMIT`,
     `CASH_ADVANCE > CREDIT_LIMIT`, `ONEOFF_PURCHASES > PURCHASES`).

2. **Feature Engineering & Preparation**
   - Built four dataset variants (`x1`–`x4`) to test the effect of dropping
     problematic columns vs. filtering inconsistent rows.
   - Standardized all features with `StandardScaler`.

3. **Exploratory Analysis (EDA)**
   - Correlation heatmap of all numeric variables.
   - Scatter plots comparing balance, purchases, cash advances, payments,
     frequencies, and credit limits.

4. **Clustering Models Compared**
   - **Gaussian Mixture Model** (covariance `full`, 2–10 components).
   - **KMeans** (1–10 clusters) with elbow method + `KneeLocator`.
   - **MiniBatchKMeans**, **AgglomerativeClustering**, **DBSCAN**, **HDBSCAN**.

## 📏 Evaluation Metrics (Internal Validation)

| Metric | Best clusters |
|--------|---------------|
| **Silhouette Score** | 2–3 clusters |
| **Calinski–Harabasz** | 2 clusters (all variants) |
| **Dunn Index** | 4–7 clusters |
| **Elbow / Inertia** | via knee point |

> ⚠️ Different metrics disagree on the optimal number of clusters. A
> conservative choice of **2 clusters** is supported by Calinski–Harabasz and
> most Silhouette results, while Dunn Index suggests a finer split (up to 7).

## 💡 Key Findings

- **224** records had `BALANCE` exceeding `CREDIT_LIMIT` (inconsistent).
- **403** records had `CASH_ADVANCE` exceeding `CREDIT_LIMIT`.
- **2,447** records had `MINIMUM_PAYMENTS` exceeding `BALANCE` (~30% of data).
- One-off and installment purchases correlate positively with total purchases.
- Transaction counts rise with repeated-purchase frequency.
- Customer payments are typically below the card credit limit.
