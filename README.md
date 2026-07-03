A machine learning project that predicts heart disease using patient medical data with Logistic Regression and Random Forest models, including full preprocessing, feature engineering, and performance comparison using accuracy and AUC-ROC.

#  Heart Disease Prediction using Machine Learning

##  Overview
This project predicts the likelihood of heart disease using patient medical data and compares two machine learning models: Logistic Regression and Random Forest.

##  Dataset Features
- Age, Sex  
- Chest Pain Type  
- Blood Pressure, Cholesterol  
- ECG Results  
- Heart Rate, Oldpeak  
- Target: Heart Disease (0 = No, 1 = Yes)

##  Workflow
- Data Cleaning  
- Missing Value Handling  
- One-Hot Encoding  
- Train-Test Split  
- Feature Scaling  
- Model Training  
- Model Evaluation (Accuracy, Precision, Recall, F1-score, ROC-AUC)

##  Models Used
- Logistic Regression  
- Random Forest Classifier  

##  How It Works
- The dataset is loaded containing patient medical records.
- Missing values are handled and data is cleaned.
- Categorical features are converted into numerical format using One-Hot Encoding.
- Data is split into training and testing sets.
- Feature scaling is applied where required.
- Two models are trained:
  - Logistic Regression  
  - Random Forest Classifier  
- Models make predictions on test data.
- Performance is evaluated using Accuracy and ROC-AUC Score.



##  Author
Maryam Fatima  

##  Conclusion
This project demonstrates a complete machine learning pipeline for heart disease prediction including preprocessing, model training, evaluation, and comparison.
