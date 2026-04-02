# Cirrhosis Patient Survival Prediction using CatBoost

## Overview

This project focuses on predicting the survival status of patients with liver cirrhosis using a multi-class classification approach.
The model estimates probabilities for three possible outcomes: **C**, **CL**, and **D**.

## Dataset

The dataset includes clinical and laboratory features of patients.
Target variable:

* **C** – censored (alive at N_Days)
* **CL** – censored (alive with liver transplant)
* **D** – death

## Approach

* Data preprocessing (handling missing values, cleaning target)
* Categorical feature processing
* Model training using **CatBoostClassifier**
* Evaluation with **Stratified K-Fold Cross Validation**
* Metric: **Multi-class Log Loss**

## Results

* Mean CV Log Loss: **~0.385**
* Model showed stable performance across folds

## Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* CatBoost

## Output

The final output is a `submission.csv` file containing predicted probabilities:

* `Status_C`
* `Status_CL`
* `Status_D`

## Notes

* Class imbalance is present (especially for `CL`)
* Further improvements can be achieved with feature engineering and hyperparameter tuning
