# Water Quality Prediction and Analysis

**VOIS AICTE Batch 2 (2026–2027) Major Project**  
**Student:** Rahul Dubey  
**AICTE Student ID:** `STU6a2bc8d9c5b161781254361`  
**College:** JC Bose University of Science and Technology  

---

## Overview
This project builds an end-to-end, leakage-free machine learning workflow to classify whether water samples are potable (`1`) or non-potable (`0`) using physicochemical measurements. It covers exploratory data analysis, missing-value imputation inside scikit-learn pipelines, model comparison across three classifiers, feature importance inspection, and sample water reading inference.

---

## Dataset Summary
* **File:** `water_potability.csv`
* **Dimensions:** 3,276 samples × 10 columns (9 physicochemical features + 1 binary target)
* **Features:** `ph`, `Hardness`, `Solids`, `Chloramines`, `Sulfate`, `Conductivity`, `Organic_carbon`, `Trihalomethanes`, `Turbidity`
* **Target (`Potability`):** `0` = Non-potable (1,998 samples / 60.99%), `1` = Potable (1,278 samples / 39.01%)
* **Data Quality Notes:** 0 duplicate rows; missing values present in `Sulfate` (781), `ph` (491), and `Trihalomethanes` (162)

---

## Repository Structure
```text
├── Water_Quality_Prediction_Analysis.ipynb   # Main EDA, preprocessing, training, and evaluation notebook
├── water_potability.csv                      # Prescribed dataset
├── VOIS_Major_Project_PPT_Submission.pptx    # Project presentation deck
├── water_potability_rf_model.pkl             # Saved Random Forest pipeline (generated on notebook run)
└── README.md                                 # Project documentation
