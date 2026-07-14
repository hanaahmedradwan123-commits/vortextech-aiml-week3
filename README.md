# Vortex Tech AI/ML Internship — Week 3: Regression and Clustering on Real Data

This repository contains the deliverables for **Week 3** of the Vortex Tech AI & ML Internship Track. The objective of this project is to apply both supervised and unsupervised machine learning techniques to a real-world dataset. 

Using the **California Housing Dataset**, this project implements:
1. **Regression:** Predicting continuous median housing values (`MedHouseVal`) using a Random Forest Regressor.
2. **Clustering:** Identifying geographical housing regions using K-Means Clustering on coordinates.


## 📋 Project Requirements & Deliverables

* **Dataset:** California Housing Dataset (20,640 samples, 9 features, 0 missing values).
* **Regression Model:** `RandomForestRegressor` evaluated with Root Mean Squared Error (RMSE) and R-squared ($R^2$).
* **Clustering Model:** `KMeans` clustered using scaled Latitude and Longitude.
* **Hyperparameter Selection:** The Elbow Method to determine the optimal number of clusters ($k$).
* **Visualization:** 2D spatial scatter plot of the final clusters.



## 📈 Key Results

### 1. Supervised Learning (Regression)
* **Model:** Random Forest Regresso
* **Root Mean Squared Error (RMSE):** `0.5063` (indicating an average prediction error of ~$50,630)
* **R-squared ($R^2$):** `0.8044` (the model successfully explains **80.44%** of the variance in California home prices)

### 2. Unsupervised Learning (Clustering)
* **Optimal Clusters ($k$):** **4** (determined via the Elbow Method)
* **Interpretation:** The K-Means algorithm naturally segmented California into its major distinct geographic/economic regions:
  * **Cluster 0 (Red):** Northern Coast & Bay Area
  * **Cluster 1 (Blue):** Southern California Coastal Hub (LA/Orange County)
  * **Cluster 2 (Green):** Central Valley agricultural belt
  * **Cluster 3 (Purple):** Southeastern Inland / Desert region

---

