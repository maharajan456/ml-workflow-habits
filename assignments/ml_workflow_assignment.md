Task 1: 

Label 

repeat_purchase_flag

Justification:

This column directly represents the outcome we want to predict — whether a customer makes a repeat purchase within 30 days.

Leaky Feature

discount_used_on_repeat_order

Justification:

This feature contains information about the future repeat order itself, which would not be available at prediction time, thus causing data leakage.

Task 2: Missing ML Workflow Steps

Your manager jumped straight to a Gradient Boosting model, but two important steps should come first:

Exploratory Data Analysis (EDA)

Helps understand data distribution, patterns, and relationships
Identifies missing values, outliers, and anomalies
Reveals which features are actually useful

Without EDA - you may feed poor-quality or irrelevant data into the model.

Data Preprocessing / Cleaning

Handles missing values and inconsistent data
Scales/normalizes features if needed
Encodes categorical variables
Removes or fixes problematic columns (like leaky features)

Without preprocessing - even a powerful model will give unreliable results.

