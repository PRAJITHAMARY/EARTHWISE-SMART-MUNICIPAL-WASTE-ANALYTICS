
<div align="center">

# 🌍 EARTHWISE
## Smart Municipal Waste Analytics

<img src="https://readme-typing-svg.demolab.com?font=Georgia&weight=700&size=25&duration=3000&pause=1000&color=A75D45&center=true&vCenter=true&width=850&lines=Turning+Waste+Data+into+Insights;Machine+Learning+for+Smarter+Municipalities;Analyze+%7C+Predict+%7C+Understand" alt="Animated typing SVG" />

### Model Performance & Resource Insights

<img src="https://img.shields.io/badge/PROJECT-DATA%20SCIENCE-A75D45?style=for-the-badge"/>
<img src="https://img.shields.io/badge/MACHINE%20LEARNING-ENSEMBLE-633B32?style=for-the-badge"/>
<img src="https://img.shields.io/badge/STATUS-COMPLETED-CE8968?style=for-the-badge"/>

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy)](https://numpy.org/)
[![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)](https://colab.research.google.com/)

</div>

---

# 📊 PROJECT DASHBOARD

<div align="center">

<img src="Smart Municipal Waste Analytics Dashboard.png" width="100%" alt="EarthWise Smart Municipal Waste Analytics Dashboard"/>

**EarthWise | Municipal Waste Analytics & Model Performance Dashboard**

</div>

---

# 🌱 ABOUT THE PROJECT

**EarthWise – Smart Municipal Waste Analytics** is an end-to-end Data Science and Machine Learning project focused on understanding municipal waste management patterns and predicting important municipal indicators.

The project uses municipality-level data to develop predictive models for three targets:

- **TC:** Municipal Waste Management Cost
- **SOR:** Sorted Waste Share
- **Finance:** Municipal Financial Indicator

By combining data preprocessing, exploratory analysis, feature engineering, statistical analysis and ensemble learning, EarthWise transforms raw municipal data into meaningful predictive insights.

---

# 🎯 PROJECT OBJECTIVES

- Perform comprehensive Exploratory Data Analysis.
- Understand municipal waste management patterns.
- Identify missing values and statistical outliers.
- Analyze relationships between municipal indicators.
- Perform correlation and feature importance analysis.
- Engineer meaningful predictive features.
- Develop multiple Machine Learning models.
- Compare baseline and engineered models.
- Improve prediction performance through validation.
- Evaluate final models using independent test data.
- Analyze prediction errors and model limitations.

---

# 📂 DATASET OVERVIEW

| Dataset Information | Details |
|---|---|
| Dataset | Municipal Waste Management Cost Prediction |
| Original Records | 4,341 |
| Original Features | 39 |
| Data Level | Municipality-level |
| Prediction Targets | 3 |
| Data Format | CSV |

### Prediction Targets

| Target | Description |
|---|---|
| TC | Municipal waste management cost per capita |
| SOR | Share of sorted waste |
| Finance | Municipal financial indicator |

**Note:** Finance modeling uses 3,955 available target observations because 386 Finance target values are missing.

---

# 🛠️ TECHNOLOGY STACK

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Statistical Analysis | SciPy |
| Machine Learning | Scikit-learn |
| Model Saving | Joblib |
| Excel Export | OpenPyXL |
| Development | Google Colab |
| Version Control | Git, GitHub |

---

# ⚙️ PROJECT WORKFLOW

<div align="center">

```text
          DATASET COLLECTION
                  ↓
          DATA UNDERSTANDING
                  ↓
        DATA CLEANING & EDA
                  ↓
       MISSING VALUE ANALYSIS
                  ↓
         OUTLIER ANALYSIS
                  ↓
       CORRELATION ANALYSIS
                  ↓
          FEATURE SELECTION
                  ↓
         FEATURE ENGINEERING
                  ↓
         DATA PREPROCESSING
                  ↓
          TRAIN-TEST SPLIT
                  ↓
        BASELINE MODEL TRAINING
                  ↓
       FEATURE IMPORTANCE ANALYSIS
                  ↓
        MODEL VALIDATION
                  ↓
         MODEL COMPARISON
                  ↓
        FINAL MODEL SELECTION
                  ↓
        PREDICTION & EVALUATION
                  ↓
          ERROR ANALYSIS
                  ↓
        FINAL VISUALIZATIONS
```

</div>

---

# 🤖 MACHINE LEARNING MODELS

<div align="center">

Three separate regression models were selected for the three prediction targets.
          
| Prediction Target | Selected Algorithm |
|---|---|
| TC | Random Forest Regressor |
| SOR | Extra Trees Regressor |
| Finance | Random Forest Regressor |

</div>

### Final Model Performance

<div align="center">

| Target | Model | MAE | RMSE | R² Score |
|:---:|---|---:|---:|---:|
| TC | Random Forest | 30.5031 | 52.3404 | **0.6620** |
| SOR | Extra Trees | 8.4121 | 12.0974 | **0.5234** |
| Finance | Random Forest | 0.2463 | 0.3191 | **0.6754** |

</div>

### Performance Highlights

- **TC:** 66.20% test-set variance explained.
- **SOR:** 52.34% test-set variance explained.
- **Finance:** 67.54% test-set variance explained.

### Model Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score
- Residual Analysis
- Absolute Prediction Error

---

# 📈 MODEL VISUALIZATIONS

## 1. Actual vs Predicted

### TC Prediction

![TC Actual vs Predicted](earthwise_tc_actual_vs_predicted.png)

### SOR Prediction

![SOR Actual vs Predicted](earthwise_sor_actual_vs_predicted.png)

### Finance Prediction

![Finance Actual vs Predicted](earthwise_finance_actual_vs_predicted.png)

---

## 2. Residual Distribution

### TC

![TC Residual Distribution](earthwise_tc_residual_distribution.png)

### SOR

![SOR Residual Distribution](earthwise_sor_residual_distribution.png)

### Finance

![Finance Residual Distribution](earthwise_finance_residual_distribution.png)

---

## 3. Residuals vs Predicted

### TC

![TC Residuals vs Predicted](earthwise_tc_residuals_vs_predicted.png)

### SOR

![SOR Residuals vs Predicted](earthwise_sor_residuals_vs_predicted.png)

### Finance

![Finance Residuals vs Predicted](earthwise_finance_residuals_vs_predicted.png)

---

## 4. Final Model Performance Comparison

<div align="center">

![Final Model Performance](earthwise_final_model_performance.png)

</div>

---

## 5. Prediction Error Comparison

<div align="center">

![Prediction Error Comparison](earthwise_prediction_error_comparison.png)

</div>

---

# 🔍 KEY FINDINGS

1. TC demonstrated a strongly right-skewed distribution.
2. Feature engineering improved TC prediction performance.
3. Extra Trees outperformed the original Random Forest baseline for SOR.
4. Finance achieved the highest R² score among the final selected models.
5. Low-SOR municipalities showed higher prediction errors.
6. Extreme TC observations remained challenging to predict.
7. Permutation importance helped identify features contributing to predictive performance.

**Important:** Feature importance and correlation indicate predictive associations, not causal relationships.

---

# 📊 FINAL PREDICTION SUMMARY

| Target | Test Samples | Test MAE | Median Absolute Error | 95th Percentile Error |
|---|---:|---:|---:|---:|
| TC | 869 | 30.5031 | 18.3161 | 103.0871 |
| SOR | 869 | 8.4121 | 5.5105 | 25.1387 |
| Finance | 791 | 0.2463 | 0.1934 | 0.6139 |

**Total test predictions: 2,529**

---

# 📁 PROJECT STRUCTURE

```text
EARTHWISE-SMART-MUNICIPAL-WASTE-ANALYTICS/
│
├── README.md
├── requirements.txt
│
├── earthwise-dashboard.webp
│
├── EarthWise_Final_Model_Evaluation.xlsx
│
├── earthwise_tc_actual_vs_predicted.png
├── earthwise_sor_actual_vs_predicted.png
├── earthwise_finance_actual_vs_predicted.png
│
├── earthwise_tc_residual_distribution.png
├── earthwise_sor_residual_distribution.png
├── earthwise_finance_residual_distribution.png
│
├── earthwise_tc_residuals_vs_predicted.png
├── earthwise_sor_residuals_vs_predicted.png
├── earthwise_finance_residuals_vs_predicted.png
│
├── earthwise_final_model_performance.png
├── earthwise_prediction_error_comparison.png
│
└── Smart_Municipal_Waste_Analytics.ipynb
```

*Add the saved model files and model folder to this structure if you have successfully generated and uploaded them. Adjust the notebook filename to match your actual file.*

---

# 🚀 INSTALLATION & EXECUTION

### 1. Clone the Repository

```bash
git clone https://github.com/PRAJITHAMARY/EARTHWISE-SMART-MUNICIPAL-WASTE-ANALYTICS.git
```

### 2. Navigate to the Project Directory

```bash
cd EARTHWISE-SMART-MUNICIPAL-WASTE-ANALYTICS
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Open the Notebook

Open the `.ipynb` notebook using Google Colab or Jupyter Notebook.

### 5. Run the Project

Execute the notebook cells sequentially to reproduce the data analysis, preprocessing, model training and evaluation workflow.

---

# ⚠️ LIMITATIONS

- Prediction accuracy varies across the three targets.
- Extreme municipal cost values are harder to predict.
- Low sorted-waste-share observations have higher prediction errors.
- The dataset represents historical municipality-level observations.
- Model outputs should not be interpreted as guaranteed future outcomes.
- Further validation on new municipal data is required before real-world deployment.

---

# 🔮 FUTURE ENHANCEMENTS

- Develop an interactive Streamlit dashboard.
- Build a municipality-level prediction interface.
- Improve prediction performance for low-SOR municipalities.
- Explore advanced ensemble algorithms.
- Integrate additional environmental datasets.
- Deploy prediction models through an API.
- Introduce geographical and regional analytics.

---

# 👩‍💻 AUTHOR

<div align="center">

## PRAJITHA MARY

**Data Science | Machine Learning | Data Analytics**

[![GitHub](https://img.shields.io/badge/GitHub-PRAJITHAMARY-181717?style=for-the-badge&logo=github)](https://github.com/PRAJITHAMARY)

</div>

---

<div align="center">

## 🌍 EARTHWISE

### Turning Municipal Waste Data into Meaningful Insights.

**ANALYZE • PREDICT • UNDERSTAND • IMPROVE**

<img src="https://img.shields.io/badge/BUILT%20WITH-PYTHON%20%26%20MACHINE%20LEARNING-A75D45?style=for-the-badge"/>

⭐ If you find this project interesting, consider giving this repository a star!

</div>
