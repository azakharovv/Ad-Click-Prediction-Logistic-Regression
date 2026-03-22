# Ad-Click Prediction using Logistic Regression

## Project Goal
The objective of this project is to predict whether a consumer will click on an advertisement based on their demographic and behavioral data. This is a binary classification problem solved using **Logistic Regression**.

## Dataset Overview
The dataset contains 1,000 entries with features such as:
* **Area Income**: Average income of the geographical area.
* **Age**: Customer age.
* **Daily Internet Usage**: Average minutes spent on the internet per day.
* **Clicked on Ad**: Target variable (0 = No, 1 = Yes).

## Key Insights from EDA
* **Target Audience**: Users aged 30-40 with an income of $60k-$70k are the most active.
* **Behavioral Trends**: There is a significant negative correlation between high internet usage and ad interaction.

## ⚙️ Model Performance
I implemented a Logistic Regression model with the following results:
* **Accuracy**: 96%
* **Precision**: 0.96
* **Recall**: 0.96

### Confusion Matrix Analysis
| | Predicted: No | Predicted: Yes |
| :--- | :---: | :---: |
| **Actual: No** | **201** (TN) | **5** (FP) |
| **Actual: Yes** | **10** (FN) | **184** (TP) |

> **Business Impact**: By minimizing False Positives to only 5 cases, the model effectively reduces wasted advertising budget on uninterested users.