# Conversion_Rate_Challenge

![Python](https://img.shields.io/badge/python-3.8+-blue)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E)
![XGBoost](https://img.shields.io/badge/XGBoost-Ensemble-green)
![ML](https://img.shields.io/badge/ML-Stacking_Classifier-orange)

## 📌 Project Overview
This project was developed as part of my Data Science training. The goal is to build a high-performance machine learning model capable of predicting whether a website visitor will subscribe to a newsletter.

By analyzing user behavior (pages visited) and demographic data (age, country), this model helps identify "hot" leads and assists marketing teams in optimizing their conversion strategies through data-driven insights.

## 🎯 Project Goals
The analysis followed a rigorous four-phase data science workflow:
1. **Exploratory Data Analysis (EDA):** Identifying key conversion drivers such as the "engagement threshold" and user loyalty.
2. **Feature Engineering:** Creating domain-specific variables (`high_engagement`, `engagement_rate`) to capture non-linear behaviors.
3. **Baseline Modeling:** Training a Logistic Regression to establish a reference performance.
4. **Advanced Stacking:** Implementing an ensemble model (Stacking) combining XGBoost, Random Forest, and Logistic Regression to maximize the F1-Score.

## 📊 Dataset & Features
The dataset contains behavioral and demographic information from website visitors.
* **Target Variable:** `converted` (Binary: 1 if subscribed, 0 otherwise).
* **Numerical Features:** `age`, `total_pages_visited`.
* **Categorical Features:** `country`, `source`, `new_user`.
* **Engineered Features:** `high_engagement` (threshold at 13 pages), `engagement_rate` (ratio age/pages), `is_direct`.

## 🚀 Key Results
The transition from a simple baseline to an optimized Stacking model with threshold tuning significantly improved the detection of subscribers.

| Model | F1-Score (Test) | Status |
| :--- | :--- | :--- |
| **Logistic Regression** | 0.685 | Baseline |
| **XGBoost (Optimized)** | 0.758 | High Performance |
| **Stacking Classifier** | **0.764** | **Best Model** |

*Note: The decision threshold was optimized to **0.26** to maximize the F1-Score.*

## 💡 Main Insights
* **Engagement Threshold:** Conversion probability skyrockets after **12-13 pages visited**.
* **User Loyalty:** Returning users are significantly more likely to subscribe than new visitors.
* **Age Factor:** Younger segments (18-35) show the highest reactivity to subscription offers.

## 🛠️ Installation & Usage
1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/conversion-rate-challenge.git](https://github.com/YOUR_USERNAME/conversion-rate-challenge.git)
