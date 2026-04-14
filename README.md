# SmartCart Customer Segmentation

This project explores customer segmentation for SmartCart, a growing e-commerce platform that wants to move away from one-size-fits-all marketing.

The notebook uses unsupervised learning to group customers by spending behaviour, engagement patterns, and household profile so the business can identify high-value users, low-engagement users, and customers who may need targeted retention efforts.

## Project idea

SmartCart has customer-level data, but no clear view of how different users actually behave. That makes campaign planning noisy: loyal customers are treated the same as occasional buyers, and customers drifting away are harder to spot early.

The goal of this analysis is to build meaningful customer clusters from historical data and turn those clusters into something a marketing or CRM team can act on.

## Dataset

- Records: 2240 customers
- Raw attributes: 22 columns
- File used: `smartcart_customers.csv`

The dataset includes:

- Demographics such as birth year, education, and marital status
- Purchase history across product categories
- Shopping channel behaviour such as web, catalog, and store purchases
- Website activity, complaints, recency, and campaign response

## What the notebook does

The full workflow lives in `smartcart.ipynb`.

### 1. Data cleaning

- Loaded the customer dataset with pandas
- Checked shape and missing values
- Filled 24 missing values in `Income` using the median

### 2. Feature engineering

Several business-friendly features were created before clustering:

- `Age` from `Year_Birth`
- `Customer_Tenure_Days` from `Dt_Customer`
- `Total_Spending` as the sum of all product spend columns
- `Total_Children` from `Kidhome` and `Teenhome`
- Simplified `Education` into undergraduate, graduate, and postgraduate groups
- Simplified relationship status into `Living_With` = alone or partner

### 3. Feature selection and outlier handling

- Dropped identifier and raw columns that were no longer needed after feature engineering
- Reviewed pairplots for numerical features
- Removed a small number of obvious outliers
- Dataset size changed from 2240 to 2236 records after outlier filtering

### 4. Encoding, scaling, and dimensionality reduction

- One-hot encoded categorical features
- Standardized the feature matrix
- Reduced the data to 3 principal components using PCA for visualization and clustering

### 5. Choosing the number of clusters

Two methods were used:

- Elbow method
- Silhouette score

Both supported choosing `k = 4`.

### 6. Clustering models tried

- K-Means
- Agglomerative Clustering

The final cluster characterization in the notebook is based on Agglomerative Clustering with 4 clusters.

## Cluster snapshot

The clusters are not given marketing names inside the notebook, but the summary statistics make the segments fairly interpretable.

### Cluster 0

- Mostly customers living with a partner
- Lower income and lower total spending
- More children on average
- Higher website visits, but relatively weak campaign response

Possible reading: price-sensitive family households that browse often but do not convert heavily.

### Cluster 1

- Mostly partner households
- Highest income band
- Highest average total spending
- Strong catalog and store purchase behaviour
- Lower website visits than low-spend groups

Possible reading: stable, high-value households with strong purchasing power.

### Cluster 2

- Mostly customers living alone
- Lower income and lowest spending levels
- High web visits and low purchase volume
- Moderate campaign response

Possible reading: lighter buyers who stay active on the site but are not deeply monetized.

### Cluster 3

- Mostly customers living alone
- High income and high total spending
- Strongest campaign response among all clusters
- High purchase activity across channels

Possible reading: premium, high-engagement customers who are the most responsive to promotions.

## Business use

These segments can support more targeted actions, for example:

- Retention campaigns for lower-spend but active browsers
- VIP handling for high-income, high-spend clusters
- Different promotion styles for family households versus single high-value buyers
- Better budget allocation across web, store, and catalog campaigns

## Tools used

- Python
- Jupyter Notebook
- pandas
- matplotlib
- seaborn
- scikit-learn
- kneed

## Repository structure

```text
.
├── README.md
├── smartcart.ipynb
└── smartcart_customers.csv
```

## Running the notebook

1. Create a Python environment.
2. Install the required libraries:

```bash
pip install pandas matplotlib seaborn scikit-learn kneed notebook
```

3. Launch Jupyter:

```bash
jupyter notebook
```

4. Open `smartcart.ipynb` and run the cells in order.

## Notes

- This repository is notebook-first, so the analysis, visualizations, and clustering workflow are all kept in a single notebook.
- The cluster names above are interpretations of the summary statistics, not labels produced by the model itself.
- A natural next step would be exporting the final cluster assignments and building a small recommendation layer for marketing actions per segment.