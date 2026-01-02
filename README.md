# Predicting In-Hospital Mortality for Hypotension Patients using MLP

## 📖 Project Overview
This project applies Deep Learning to predict **in-hospital mortality** for critically ill patients suffering from profound hypotension. Using a cohort derived from clinical data, I developed and evaluated a **Multi-Layer Perceptron (MLP)** to classify patients based on their risk of death.

The project demonstrates the end-to-end machine learning workflow: from Exploratory Data Analysis (EDA) to hyperparameter tuning and evaluating the impact of model non-linearity.

## 📊 Dataset Description
The dataset includes demographics and clinical scores for hypotension patients:
* **anchor_age**: Patient age.
* **gender**: Biological sex.
* **apsiii**: Severity of illness score.
* **charlson_comorbidity_index**: Comorbidity index.
* **dod (Date of Death)**: Used to derive the target variable (Mortality).
* **LoS**: Length of stay in ICU.



## 🛠️ Implementation Steps

### 1. Exploratory Data Analysis (EDA)
Calculated summary statistics (mean and standard deviation) for all numerical features and visualized distributions using histograms to understand the overall patient population.

### 2. Linear MLP & Hyperparameter Tuning
Developed a **Linear MLP** (no non-linear activation functions) to act as a baseline classifier. I systematically tuned the following hyperparameters using a grid search:
* **Hidden Layers**: 1, 2, 3.
* **Neurons per Layer**: 16, 32, 64.
* **Learning Rate**: 1e-2, 1e-3, 1e-4.

### 3. Non-Linear MLP Evaluation
Introduced non-linearity (e.g., **ReLU activation**) to the best-performing architecture from Step 2. I compared the non-linear model against the linear baseline using:
* Accuracy, Precision, Recall, and F1-score.
* Confusion Matrix analysis.
