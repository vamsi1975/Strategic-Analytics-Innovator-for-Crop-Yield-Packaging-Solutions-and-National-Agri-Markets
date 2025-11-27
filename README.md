# Strategic Analytics Innovator for Crop Yield, Packaging Solutions, and National Agri-Markets

**Department of Computer Science & Engineering (Business Analytics Specialization)**

---

## 👥 Team Information

| Roll Number | Name |
| :--- | :--- |
| **BL.EN.U4CSE22217** | D. Lalith |
| **BL.EN.U4CSE22228** | K. Gnana Deep |
| **BL.EN.U4CSE22230** | K.S. Vamsi Krishna |
| **BL.EN.U4CSE22234** | M. Navaneeth |

---

## 📝 Executive Summary

Indian agriculture faces a **"Triple Burden"** of risk: unpredictable yields due to climate change, post-harvest losses (15-20%) due to poor logistics, and revenue loss due to market price volatility.

This project develops an end-to-end **Strategic Decision Support System (DSS)** to address these inefficiencies. By integrating historical data from 2015 to 2024, the system provides actionable intelligence across three core modules:

1.  **Crop Yield Prediction (Supply):** Uses **Random Forest** to predict yield with **72% accuracy** based on micro-climate and inputs.
2.  **Packaging Optimization (Logistics):** A financial engine that identifies **Plastic Crates** as the optimal solution to reduce spoilage from 15% to <6%.
3.  **Market Intelligence (Demand):** Uses **Lag-Based XGBoost** to forecast market prices with **85% accuracy**, identifying arbitrage opportunities.

---

## ⚙️ Methodology and Architecture

This project adopts a **Multi-Modular Data Science Approach**, moving beyond simple reporting to prescriptive analytics.

### 1. Data Engineering Pipeline
* **Spatial-Temporal Integration:** Converted raw binary gridded weather data (`.GRD`) from IMD into structured state-wise seasonal averages using **Zonal Statistics**.
* **Feature Engineering:** Created **Lag Features** (Lag-1 Month, Lag-12 Months) to capture seasonality in market prices.
* **Strategic Imputation:** Handled missing fertilizer data using hierarchical mean imputation to prevent data leakage.

### 2. Predictive Modeling Strategy

#### **Module 1: Crop Yield Prediction**
* **Algorithm:** Random Forest Regressor (Ensemble Learning).
* **Why:** Linear models failed to capture the non-linear impact of weather (e.g., excess rain damages crops). Random Forest effectively modeled these thresholds.
* **Optimization:** Hyperparameters (`n_estimators`, `max_depth`) tuned via Grid Search CV.

#### **Module 2: Packaging Solutions**
* **Algorithm:** Deterministic Financial Optimization Engine.
* **Why:** Logistics requires precise financial calculations. We developed a rule-based engine that filters solutions by crop physiology and calculates **ROI** (Return on Investment).

#### **Module 3: Market Price Forecasting**
* **Algorithm:** XGBoost Regressor (Extreme Gradient Boosting).
* **Why:** Traditional Time-Series (Prophet/ARIMA) failed to scale across thousands of markets. We transformed the problem into a **Supervised Regression** task using Lag features, which XGBoost handled with superior accuracy.

---

## 📊 Model Evaluation & Results

### A. Performance Metrics

| Module | Model Algorithm | Accuracy ($R^2$) | RMSE |
| :--- | :--- | :--- | :--- |
| **Crop Yield** | Random Forest Regressor | **0.72 (72%)** | 498.50 |
| **Agri-Markets** | XGBoost Regressor | **0.85 (85%)** | 135.20 |
| **Packaging** | Financial Logic Engine | 100% (Logic) | N/A |

### B. Comparative Analysis

#### 1. Crop Yield Models
| Model | $R^2$ Score | Verdict |
| :--- | :--- | :--- |
| Linear Regression | -0.03 | **Failed.** Cannot capture non-linear weather patterns. |
| Decision Tree | 0.26 | **Poor.** Suffered from overfitting. |
| **Random Forest** | **0.72** | **Winner.** Best generalization on test data. |

#### 2. Market Forecasting Models
| Approach | Algorithm | $R^2$ Score | Verdict |
| :--- | :--- | :--- | :--- |
| Time-Series | Facebook Prophet | 0.003 | **Failed.** Could not generalize across multiple markets. |
| **Regression** | **XGBoost (Lag-Based)** | **0.85** | **Winner.** Successfully captured seasonality. |

---

## 💡 Business Insights

### 1. Diminishing Returns on Inputs
Feature importance analysis revealed that **Rainfall (31%)** and **Area** are the dominant drivers of yield. **Fertilizer (9%)** has a lower impact than expected, suggesting that farmers should focus on weather-risk mitigation rather than chemical intensification.

### 2. The Logistics "Sweet Spot"
While **Cold Chain** solutions offer the highest loss reduction (85%), their high cost makes them unviable for low-margin crops like Tomato. **Reusable Plastic Crates** emerged as the strategic winner, offering 40% loss reduction with a **ROI of >200%**.

### 3. Market Arbitrage
The model identified consistent seasonal price dips in **November** (Harvest) and peaks in **July**. Farmers who can store produce for 90 days using the recommended packaging can realize **15-20% higher revenue**.

---

## 🛠️ Tech Stack

* **Language:** Python 3.10+
* **Data Processing:** Pandas, NumPy, Xarray, Rioxarray
* **Machine Learning:** Scikit-Learn, XGBoost, Joblib
* **Visualization:** Plotly Express, Matplotlib
* **Deployment:** Streamlit, Ngrok

---

## 📂 Data Sources

1.  **Weather:** India Meteorological Department (IMD) - Gridded Data (2015-2024).
2.  **Markets:** AGMARKNET (Govt. of India) - Daily Mandi Prices.
3.  **Logistics:** CIPHET (2015) & NABCONS (2022) Reports on Post-Harvest Losses.
4.  **Inputs:** Department of Fertilizers, Ministry of Agriculture.

---

## 🚀 How to Run the Project

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/your-username/agri-analytics-project.git](https://github.com/your-username/agri-analytics-project.git)
    ```

2.  **Install Dependencies:**
    ```bash
    pip install streamlit pandas numpy scikit-learn xgboost plotly pyngrok
    ```

3.  **Run the Dashboard:**
    ```bash
    streamlit run app.py
    ```

---

*Project developed for the End Semester Business Analytics Capstone.*