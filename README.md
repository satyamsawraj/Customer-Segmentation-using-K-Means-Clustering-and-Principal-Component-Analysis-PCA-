# Customer Segmentation using K-Means Clustering and Principal Component Analysis (PCA)

## Objective

The objective of this project is to segment mall customers into different groups based on their demographic information and spending behavior using the K-Means Clustering algorithm. Principal Component Analysis (PCA) is used to reduce the dimensionality of the dataset and visualize the customer clusters.

---

## Dataset

Mall Customer Segmentation Dataset

https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python

---

## Libraries Used

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Methodology

1. Loaded the dataset using Pandas.
2. Displayed the first five records.
3. Identified numerical and categorical features.
4. Displayed dataset information and summary statistics.
5. Checked for missing values.
6. Removed the unnecessary **CustomerID** column.
7. Encoded the **Gender** feature into numerical values.
8. Standardized the numerical features using **StandardScaler**.
9. Used the **Elbow Method** to determine the optimal number of clusters.
10. Trained a **K-Means Clustering** model using the selected value of **K**.
11. Assigned cluster labels to each customer.
12. Applied **Principal Component Analysis (PCA)** to reduce the dataset to two principal components.
13. Visualized the customer clusters and PCA-transformed data.

---

## Results

- Successfully identified **5 customer segments** using K-Means Clustering.
- The Elbow Method indicated that **K = 5** is the optimal number of clusters.
- PCA effectively reduced the dataset to **2 principal components** for visualization.
- The generated clusters clearly represent customers with different spending behaviors and income levels.

---

## Conclusion

The K-Means Clustering algorithm successfully segmented customers into meaningful groups based on their demographic and spending characteristics. The Elbow Method helped determine the optimal number of clusters, while Principal Component Analysis (PCA) provided an effective way to visualize the clusters in two dimensions. Customer segmentation can assist businesses in developing targeted marketing strategies, improving customer engagement, and enhancing business decision-making. Although K-Means requires the number of clusters to be specified beforehand and is sensitive to outliers, PCA simplifies high-dimensional data while preserving most of the important information.
