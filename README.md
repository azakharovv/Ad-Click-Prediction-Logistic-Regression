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

### 📊 Multi-Variable Correlation Analysis
![Feature Pairplot](./images/pairplot.jpg)

**Insights:**
* **Class Separation**: The pairplot reveals distinct clusters for users who clicked vs. those who didn't, especially when comparing 'Daily Internet Usage' and 'Daily Time Spent on Site'.
* **Predictive Strength**: Features like 'Daily Internet Usage' show a clear bimodal distribution, making them strong candidates for the Logistic Regression model.

### 📈 Demographic Distribution: Age vs. Area Income
![Age and Income Jointplot](./images/jointplot.png)

**Insights:**
* **Target Demographic**: The highest density of users is concentrated in the **30-40 age bracket** with an annual area income of **$60,000 - $70,000**.
* **Data Integrity**: Both variables follow a near-normal distribution with no significant outliers, ensuring high model stability and reliability.