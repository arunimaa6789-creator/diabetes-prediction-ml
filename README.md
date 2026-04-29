Diabetes Prediction using Machine Learning
Predicting whether a patient has diabetes based on medical attributes using the Pima Indians Diabetes Dataset.

📌 Problem Statement
Early detection of diabetes can significantly improve patient outcomes. This project applies machine learning classification models to predict diabetes risk from routine medical measurements.

📂 Dataset

Source: Pima Indians Diabetes Dataset
Records: 768 patients
Features: 8 medical attributes + 1 target variable

FeatureDescriptionPregnanciesNumber of pregnanciesGlucosePlasma glucose concentrationBloodPressureDiastolic blood pressure (mm Hg)SkinThicknessTriceps skinfold thickness (mm)Insulin2-Hour serum insulinBMIBody mass indexDiabetesPedigreeFunctionDiabetes likelihood based on family historyAgeAge in yearsOutcome1 = Diabetic, 0 = Not Diabetic

🔧 Steps Followed

Import Libraries
Load Dataset
Check Missing Values
Data Cleaning (replace biological zeros with median)
Exploratory Data Analysis
Feature Engineering (AgeGroup)
Split Data (80/20)
Scale Features (StandardScaler)
Decision Tree Model
Random Forest Model
Confusion Matrix
Classification Report
Feature Importance
ROC Curve


📊 Results
ModelAccuracyDecision Tree76.62%Random Forest79.87%

AUC Score: 0.87
Top Feature: Glucose, followed by BMI and Age
Random Forest outperforms Decision Tree due to ensemble learning


📈 Visualizations

Correlation Heatmap
Feature Importance (bar chart)
Confusion Matrix
ROC Curve


🌍 Real-World Application

Assists doctors in early diabetes detection
Supports preventive healthcare planning
Can be integrated into hospital diagnostic systems


🚀 How to Run

Clone the repository

bashgit clone https://github.com/your-username/diabetes-prediction.git
cd diabetes-prediction

Install dependencies

bashpip install pandas numpy matplotlib seaborn scikit-learn

Open the notebook

bashjupyter notebook Diabetes_Prediction.ipynb
Or open directly in Google Colab.

🛠️ Tech Stack
Python 3 · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn
