# Heart Failure Clinical Records Analysis

## Project Overview

This project analyzes the **Heart Failure Clinical Records dataset** to identify key medical factors associated with patient survival and mortality. The analysis focuses on understanding how clinical indicators such as age, ejection fraction, serum creatinine, and blood pressure influence the likelihood of death in heart failure patients.

The project demonstrates **exploratory data analysis (EDA), data visualization, and healthcare data interpretation using Python.**

---

## Objective

The main objective of this project is to analyze clinical data of heart failure patients and identify patterns that may indicate a higher risk of mortality.

---

## Dataset

The dataset contains **299 patient records and 13 clinical features**, including:

* Age
* Anaemia
* Diabetes
* High Blood Pressure
* Ejection Fraction
* Platelets
* Serum Creatinine
* Serum Sodium
* Smoking
* Follow-up Time
* Death Event (Target Variable)

Target Variable:

* **DEATH_EVENT**

  * 0 → Patient survived
  * 1 → Patient died

---

## Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Project Workflow

### 1. Data Loading

The dataset is loaded using pandas and basic inspection is performed to understand the structure of the data.

### 2. Data Exploration

Initial analysis includes:

* Checking dataset shape
* Data types
* Summary statistics
* Missing values

### 3. Exploratory Data Analysis (EDA)

Visualization techniques were used to analyze relationships between clinical variables and patient survival.

Examples include:

* Distribution plots
* Count plots
* Box plots
* Correlation heatmap

### 4. Feature Analysis

Key clinical indicators were analyzed to understand their relationship with patient mortality.

---

## Key Insights

Some clinical factors show stronger relationships with patient mortality:

* **Low ejection fraction** is associated with higher death risk
* **High serum creatinine** indicates increased mortality risk
* **Older patients** show higher chances of death
* **High blood pressure and diabetes** can contribute to increased risk

---

## Future Improvements

* Build machine learning models to predict mortality risk
* Perform feature importance analysis
* Deploy a predictive model for clinical decision support

---

## Author

Rutuja Fulzele

Aspiring Data Analyst interested in data analysis, visualization, and healthcare data insights.
