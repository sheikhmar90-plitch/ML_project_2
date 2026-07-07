A machine learning project that predicts heart disease using patient medical data with Logistic Regression and Random Forest models, including data preprocessing, feature engineering, model evaluation, comparison, and testing on new patient records.

# Heart Disease Prediction using Machine Learning

## Overview

This project predicts whether a patient is likely to have heart disease based on medical and demographic information. It implements and compares two machine learning algorithms—Logistic Regression and Random Forest—to evaluate their performance on a heart disease dataset.

## Dataset

The dataset contains patient medical records with features such as:

* Age
* Sex
* Chest Pain Type
* Resting Blood Pressure
* Cholesterol
* Fasting Blood Sugar
* ECG Results
* Maximum Heart Rate
* Exercise-Induced Angina
* ST Depression (Oldpeak)
* Slope of Peak Exercise ST Segment

**Target Variable**

* **0** → No Heart Disease
* **1** → Heart Disease

## How It Works

The application takes a patient's medical information as input, including age, blood pressure, cholesterol level, chest pain type, ECG results, and other clinical features. The input data is preprocessed using the same steps applied during model training, including One-Hot Encoding and feature scaling where required. The processed data is then passed to the trained Logistic Regression and Random Forest models, which predict whether the patient is at risk of heart disease. Finally, the application displays the prediction along with the probability score, helping users understand the model's confidence in its prediction.

## Models Used

* Logistic Regression
* Random Forest Classifier

## Testing on New Patient

After training, both models were tested on a new patient record to verify their prediction capability.

### Logistic Regression

* **Prediction:** Heart Disease Detected
* **Probability:** 65.28%

### Random Forest

* **Prediction:** Heart Disease Detected
* **Probability:** 67.00%

The testing results demonstrate that both models successfully predict the patient's risk of heart disease, with Random Forest producing a slightly higher prediction probability for the given sample.

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Joblib


## Author

**Maryam Sheikh**

## Conclusion

This project demonstrates a complete machine learning workflow for heart disease prediction, including data preprocessing, feature engineering, model training, evaluation, model comparison, and testing on unseen patient data. Both Logistic Regression and Random Forest achieved strong performance, making them suitable models for heart disease risk prediction.
