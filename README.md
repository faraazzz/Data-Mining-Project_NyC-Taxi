# NYC Taxi Trip Data Mining & Predictive Modeling

> Uncovering urban mobility patterns from 2024 NYC TLC taxi trip data using machine learning, time series forecasting, clustering, and association rule mining.

![Dashboard](NYC_Taxi.jpg)

---

## Overview

This project applies a full data science pipeline to NYC Yellow Taxi trip data (January–March 2024) sourced from the Taxi and Limousine Commission (TLC). The goal is to predict key trip metrics, segment demand, and surface actionable insights for taxi operators and urban planners.

---

## Project Structure

```
.
├── Time_series_modelling.ipynb    # ARIMA-based demand forecasting
├── DM_Taxi_2024.twb               # Tableau workbook (interactive dashboard)
├── pickup_heatmap.html            # Folium pickup density heatmap
├── NYC_Taxi.jpg                   # Dashboard screenshot
└── LICENSE.txt
```

> **Note:** The remaining notebooks (EDA, clustering, classification, prediction models) are large files stored via Git LFS and are not included in this repository directly. They cover the full pipeline from preprocessing through predictive modeling.

---

## Key Tasks & Techniques

| Task | Methods |
|---|---|
| Fare & Duration Prediction | Linear Regression, MLP, XGBoost |
| Tip Probability | Logistic Regression, Random Forest, SVM |
| Demand Segmentation | K-Means, Hierarchical Clustering, GMM |
| Time Series Forecasting | ARIMA |
| Dimensionality Reduction | PCA |
| Pattern Mining | Apriori, Association Rule Mining |
| Visualization | Tableau, Folium (pickup heatmap) |

---

## Key Findings

- **Peak demand** occurs weekdays 5–8 PM, with the highest trip counts on Fridays and Saturdays.
- **Manhattan dominates** — zones 236, 237, 161, 107, and 132 account for the largest share of all trips. Queens–Manhattan inter-borough routes are also high-traffic.
- **Cashless payments dominate short trips** — over 90% of trips under 4 miles in key zones are paid digitally, generating higher revenue per mile than longer trips.
- **Weekday vs. weekend patterns** in trip duration and passenger count provide clear signals for fleet management and dynamic pricing strategies.

---

## Tech Stack

- **Language:** Python 3
- **Data & ML:** Pandas, NumPy, scikit-learn, XGBoost, statsmodels
- **Visualization:** Matplotlib, Seaborn, Folium, Tableau
- **Storage:** AWS S3, Parquet format

---

## Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/faraazzz/Data-Mining-Project_NyC-Taxi.git
cd Data-Mining-Project_NyC-Taxi
```

### 2. Install dependencies

```bash
pip install pandas numpy scikit-learn xgboost statsmodels matplotlib seaborn folium
```

### 3. Run the notebooks

Open the notebooks in order for the full pipeline:

1. `Preprocessing and EDA.ipynb`
2. `EDA_Cleaning_PCA_Clustering.ipynb`
3. `Clustering_PatternMining_Classification.ipynb`
4. `Prediction_Models.ipynb`
5. `Time_series_modelling.ipynb`

> **Note:** The raw trip data is stored in AWS S3 in Parquet format. Update the S3 bucket path in the notebooks to point to your own data source.

---

## Data Source

NYC TLC Yellow Taxi Trip Records (Jan–Mar 2024)
[https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

---

## License

Licensed under the [Apache License 2.0](LICENSE.txt).
