# Consumer Ad-Click Predictions
## Project Overview
This project focuses on building a binary classification model to predict whether a user will click on a digital advertisement based on their demographic profile and online behavior.

### Key Objectives
* Perform Exploratory Data Analysis (EDA) to identify core target demographics.
* Develop a Logistic Regression model for high-precision user targeting.
* Evaluate model performance using a Confusion Matrix and Classification Report.

### Technical Stack
* **Language**: Python
* **Libraries**: Pandas, NumPy
* **Visualization**: Matplotlib, Seaborn
* **Machine Learning**: Scikit-learn

## Insights from EDA
* **Target Demographic**: Users aged 30-40 with an average area income of $60k-$70k show the highest engagement.
* **Feature Correlation**: A strong negative correlation was found between 'Daily Internet Usage' and ad clicks, suggesting less active web users are more likely to interact with ads.

## Model Performance
The Logistic Regression model achieved an **accuracy of 96%**.
* **Precision**: 0.96
* **Recall**: 0.96
* **F1-Score**: 0.96

### Confusion Matrix Insights
* **True Positives**: 184 (Users correctly predicted to click)
* **False Positives**: 5 (Minimized waste of marketing budget)
