# Airline Customer Segmentation

An unsupervised machine learning project applying K-Means clustering to segment airline loyalty customers based on their behavioral and transactional characteristics.

## Project Overview

Understanding customer behavior is essential for designing effective loyalty programs and targeted marketing strategies.

This project uses customer loyalty data to identify distinct customer segments based on their relationship with an airline, including membership tenure, flight activity, spending-related behavior and discount patterns.

## Objectives

- Explore airline customer characteristics and behavioral patterns.
- Engineer meaningful customer features using the LRFMC framework.
- Apply K-Means clustering to identify distinct customer segments.
- Evaluate clustering quality using the Elbow Method and Silhouette Score.
- Interpret cluster profiles and propose potential business strategies.

## Tools & Technologies

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Google Colab

## Methodology

1. **Exploratory Data Analysis:** Examined customer characteristics, missing values, anomalies and feature distributions.
2. **Feature Engineering:** Constructed LRFMC-related features:
   - Length: Customer tenure in the loyalty program.
   - Recency: Time since the most recent flight activity.
   - Frequency: Flight activity.
   - Monetary: Total flight distance as a spending-related proxy.
   - Coefficient: Average discount behavior.
3. **Data Preprocessing:** Handled missing values and anomalies, transformed skewed features, assessed correlations and standardized the data.
4. **Clustering:** Applied K-Means with different cluster counts.
5. **Model Evaluation:** Used the Elbow Method and Silhouette Score to assess clustering configurations.
6. **Visualization:** Used Principal Component Analysis (PCA) to visualize customer segments.
7. **Cluster Profiling:** Examined the characteristics of each segment to develop business-oriented interpretations.

## Model Evaluation

The number of clusters was explored across values of k from 2 to 8.

- The highest Silhouette Score was achieved at k = 2, with a score of 0.2899.
- A five-cluster solution was selected based on the combined consideration of the Elbow Method and business interpretability.
- The five-cluster solution achieved an overall Silhouette Score of 0.2154.

The selected solution prioritizes more detailed customer segmentation, while acknowledging that the separation between clusters is not especially strong.

## Key Findings

The five-cluster solution revealed different customer behavior profiles, including:

- High-value customers.
- Loyal but less active customers.
- Customers with potential for increased engagement.
- Less active, discount-oriented customers.
- Inactive customers with relatively higher historical fare-related characteristics.

The segments provide a basis for exploring differentiated customer engagement and loyalty strategies.

## Business Implications

Potential strategies include:

- Retaining high-value customers through personalized loyalty benefits.
- Encouraging loyal but less active customers to increase flight frequency.
- Targeting growth-potential segments with relevant engagement campaigns.
- Designing targeted promotions for discount-sensitive customers.
- Re-engaging inactive customers based on their historical behavior.

These recommendations are exploratory interpretations of the identified clusters, rather than outcomes validated through a deployed marketing campaign.

## Limitations & Future Improvements

- The five-cluster solution has a lower Silhouette Score than the two-cluster alternative, indicating a trade-off between cluster separation and business interpretability.
- Cluster labels are interpretations based on observed feature profiles and should not be treated as definitive customer identities.
- Future work could compare additional clustering algorithms, explore alternative feature definitions and validate segment stability.
- Business recommendations could be evaluated using actual campaign and customer-response data.

## Repository Contents

- `airline_customer_segmentation.ipynb` — Exploratory analysis, feature engineering, K-Means clustering, evaluation, visualization and cluster profiling.

## Dataset

The project uses an airline customer loyalty dataset sourced from Kaggle. Please refer to the original dataset source and its licensing terms before redistributing the data.

---

*This project was completed as part of the Dibimbing Data Science & Machine Learning program.*