# Water Quality Prediction and Analysis (Water Potability Test)

**VOIS – AICTE Internship Major Project (Batch 2: 2026–2027)**  
**Author:** Charlapally Divyani  

---

## 📌 Project Overview
Access to safe drinking water depends on complex interactions among chemical and physical water properties. This project builds a leak-free machine learning classification pipeline to predict whether a water sample is **Potable (`1`)** or **Non-Potable (`0`)** based on 9 physicochemical measurements.

---

## 📊 Dataset Summary
* **Source File:** `water_potability.csv`
* **Dimensions:** 3,276 samples × 10 columns (9 features + 1 binary target)
* **Duplicates:** 0
* **Class Distribution:** 1,998 Non-Potable (`61.0%`) | 1,278 Potable (`39.0%`)
* **Missing Values:**
  * `Sulfate`: 781 missing (`23.8%`)
  * `ph`: 491 missing (`15.0%`)
  * `Trihalomethanes`: 162 missing (`4.9%`)

### Features Included
`ph`, `Hardness`, `Solids`, `Chloramines`, `Sulfate`, `Conductivity`, `Organic_carbon`, `Trihalomethanes`, `Turbidity`

---

## ⚙️ Methodology & Workflow
1. **Exploratory Data Analysis (EDA):** Inspected summary statistics, missing value distributions, class imbalance, correlation heatmaps, and feature boxplots.
2. **Leakage-Free Preprocessing:** Performed a stratified 80/20 train-test split prior to applying `SimpleImputer(strategy='median')` and `StandardScaler()` inside `scikit-learn` `Pipeline` objects.
3. **Model Benchmarking:** Trained and compared **Logistic Regression**, **Decision Tree**, and **Random Forest** classifiers.
4. **Evaluation & Export:** Evaluated models using Accuracy, Precision, Recall, F1-Score, and Confusion Matrices; exported the best pipeline via `joblib`.

---

## 📈 Model Comparison Results (Test Set)

| Model | Accuracy | Precision (Class 1) | Recall (Class 1) | F1-Score (Class 1) |
| :--- | :---: | :---: | :---: | :---: |
| **Logistic Regression** | 60.98% | 0.00% | 0.00% | 0.00% |
| **Decision Tree** | 59.60% | 48.13% | 45.31% | **46.68%** |
| **Random Forest** | **66.77%** | **64.84%** | 32.42% | 43.23% |

* **Top Predictive Features (Random Forest):** `ph` (12.93%), `Sulfate` (12.76%), and `Hardness` (12.31%).

---

## ⚠️ Limitations & Disclaimer
* **No Biological/Pathogen Data:** Chemical and physical parameters cannot detect bacterial contamination (*E. coli*), viruses, or toxic heavy metals (arsenic, lead).
* **Imputation Noise:** High missingness in `Sulfate` and `ph` limits model ceiling performance.
* **Intended Use:** This tool is designed for **preliminary screening and educational analysis only** and must not replace official laboratory water safety certification.

---

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone [https://github.com/CharlapallyDivyani/](https://github.com/CharlapallyDivyani/)<your-repo-name>.git
