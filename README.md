# Titanic Survival Prediction using Logistic Regression

## Project Overview
This project uses the Titanic dataset to predict whether a passenger survived or not using Logistic Regression.

The model uses passenger information such as passenger class, gender, age, family details, fare, and embarkation point.

## Problem Statement
Build a Logistic Regression classification model to predict passenger survival based on passenger attributes.

## Dataset Information
The original dataset contains 891 records and 12 columns.

Important features used:
- Survived
- Pclass
- Gender
- Age
- SibSp
- Parch
- Fare
- Embarked

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow
1. Loaded the Titanic training dataset.
2. Performed Exploratory Data Analysis (EDA).
3. Removed unnecessary columns such as Name, Ticket, and Cabin.
4. Handled missing values in Age and Embarked.
5. Identified and removed duplicate records.
6. Performed univariate and bivariate analysis.
7. Detected and removed outliers using the IQR method.
8. Applied categorical encoding.
9. Split the dataset into training and testing sets.
10. Applied StandardScaler.
11. Built a Logistic Regression model.
12. Evaluated the model using classification metrics.
13. Predicted survival for a new passenger.

## Data Cleaning
- Original dataset: 891 rows
- After duplicate removal: 775 rows
- After outlier removal: 601 rows

## Model Evaluation

| Metric | Result |
|---|---:|
| Accuracy | 69.42% |
| Precision | 75.00% |
| Recall | 45.28% |
| F1 Score | 56.47% |

## New Passenger Prediction
The notebook predicts the class for a sample passenger.

- Predicted class: 0 (Not Survived)
- Predicted survival probability: 34.87%

## Conclusion
This project demonstrates the use of Logistic Regression for a binary classification problem.

It includes data cleaning, exploratory analysis, feature encoding, feature scaling, model training, and evaluation using classification metrics.

**Note:** The current notebook has an issue in Gender encoding: the mapping produces missing values for the Gender column. The notebook fills these values during preprocessing, so the reported model results should be treated as results from this particular notebook run. Correct the encoding and retrain the model before treating the metrics as final.
