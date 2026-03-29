Diabetes Prediction Using Logistic Regression

This project builds a machine learning model that predicts whether a patient is likely to have diabetes based on health and diagnostic features. The goal is to understand how data cleaning, exploratory analysis, and logistic regression work in a practical medical-prediction scenario.
Project Overview

This machine learning workflow includes:

✅ 1. Data Cleaning
Handling missing values
Feature transformation
Normalization & scaling
Detecting outliers
Converting categorical data
Train–Test split
✅ 2. Exploratory Data Analysis (EDA)
Distribution plots
Correlation heatmap
Feature-target relationships
✅ 3. Logistic Regression Model
Fitted on training data
Evaluated using:
Accuracy
Precision
Recall
F1-score
ROC-AUC
Confusion Matrix
✅ 4. Model Interpretation
Coefficient analysis
Odds ratio
What features increase risk
🧼 Data Cleaning Steps
✔ Remove Impossible Values

e.g., zero BMI, zero glucose, etc.

✔ Replace Missing Values
Median imputation (numeric)
✔ Scale the Data

Logistic Regression works better when features are on the same scale.
Used: StandardScaler()

✔ Train-Test Split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
📊 Model Training: Logistic Regression

Model implemented using:

from sklearn.linear_model import LogisticRegression

model = LogisticRegression(max_iter=200)
model.fit(X_train, y_train)

Logistic Regression was chosen because:

It is simple and interpretable
Suitable for binary classification
Works well on structured medical data
🧪 Model Evaluation Metrics
✔ Accuracy

Percentage of correct predictions.

✔ Precision

Out of all predicted diabetic patients, how many were actually diabetic?

✔ Recall (Sensitivity)

Out of all actual diabetic patients, how many did the model detect?

✔ F1 Score

Balance between precision and recall.

✔ Confusion Matrix

Shows true positives, true negatives, false positives, false negatives.

✔ ROC-AUC Curve

Measures how well the model separates the two classes.

🧬 Model Interpretation
Most influential features:
Glucose level
BMI
Age
Insulin
Skin thickness

Coefficients show how each feature contributes to diabetes risk (positive = increases risk, negative = decreases risk).
