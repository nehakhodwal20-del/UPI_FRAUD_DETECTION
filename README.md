# UPI Fraud Detection Using Machine Learning

## 1. Project Overview

UPI (Unified Payments Interface) is one of the most widely used digital payment systems. With the increasing use of online transactions, fraudulent activities have also become a major concern.

The objective of this project is to develop a Machine Learning model that can identify fraudulent and genuine UPI transactions.

In this project, different Machine Learning classification algorithms are implemented and compared to find the best-performing model for fraud detection.

The project focuses on identifying fraudulent transactions while minimizing false predictions.

## 2. Problem Statement

The main problem is to identify whether a UPI transaction is fraudulent or genuine based on the available transaction data.
This is a Binary Classification Problem because the model predicts two classes:

- 0 – Non-Fraud Transaction
- 1 – Fraud Transaction

The main goal is to detect fraudulent transactions accurately and reduce financial risks.

---

## 3. Dataset Information

- Dataset Name: fraud_detection_data_100000.csv
- Total Records: 100,000
- Problem Type: Binary Classification
- Target Variable: is_fraud (confirm the actual column name in the notebook)
- Input Features: Transaction-related features available in the dataset.

The dataset is used to train and evaluate different Machine Learning models.

## 4. Project Workflow

The following steps were performed in this project:

1. Data Collection
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Missing Value Analysis
6. Duplicate Value Checking
7. Statistical Analysis
8. Data Visualization
9. Categorical Feature Encoding
10. Train-Test Split
11. Model Training
12. Threshold Selection
13. Model Evaluation
14. Model Comparison
15. Final Model Selection

## 5. Exploratory Data Analysis (EDA)
Exploratory Data Analysis was performed to understand the dataset and identify important patterns.
The following analysis techniques were used:

- Dataset shape and information
- Checking data types
- Checking missing values
- Checking duplicate records
- Statistical summary
- Univariate Analysis
- Bivariate Analysis
- Multivariate Analysis
- Outlier Detection
- Correlation Analysis

EDA helped in understanding the distribution of transaction data and identifying patterns related to fraudulent transactions.

## 6. Data Preprocessing
Data preprocessing was performed before training the Machine Learning models.

Techniques Used:

1. Missing Value Analysis
Checked the dataset for missing values.

2. Duplicate Value Checking
Identified duplicate records in the dataset.

3. One Hot Encoding
Used OneHotEncoder to convert categorical features into numerical format.

4. Train-Test Split
Divided the dataset into training and testing sets.

- Training Data: 80%
- Testing Data: 20%

The training data was used to train the model, while testing data was used to evaluate its performance.

---

## 7. Machine Learning Algorithms

Three classification algorithms were evaluated:

1. Logistic Regression
Logistic Regression is a supervised Machine Learning algorithm used for classification problems.
It predicts the probability of a transaction belonging to a particular class.

2. Decision Tree Classifier
Decision Tree is a supervised learning algorithm that makes predictions using a tree-like structure of decision rules.
It can identify patterns by splitting the dataset into smaller groups.

3. Random Forest Classifier
Random Forest is an ensemble learning algorithm that combines multiple decision trees to improve prediction performance.
It is used for classification and can handle complex patterns in transaction data.

## 8. Threshold Selection
Threshold selection is used to convert predicted probabilities into class labels.

The default classification threshold is 0.5.

In this project, a threshold of 0.3 was selected for the final Random Forest model.

- Probability greater than or equal to 0.3 = Fraud (1)
- Probability less than 0.3 = Non-Fraud (0)

Threshold selection helps balance Precision and Recall.

## 9. Model Evaluation
The models were evaluated using the following performance metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

Final Model: Random Forest Classifier

The final Random Forest model was evaluated with:

- Maximum Depth: 16
- Threshold: 0.3

Final Performance Results

Evaluation Metric| Score
Training F1-Score| 0.8899
Testing F1-Score| 0.8855
Accuracy| 95%
Fraud Precision| 0.79
Fraud Recall| 1.00
Fraud F1-Score| 0.89

Confusion Matrix

[[15049  1017]
 [    0  3934]]

Confusion Matrix Interpretation

- True Negative (TN): 15049
- False Positive (FP): 1017
- False Negative (FN): 0
- True Positive (TP): 3934

The model correctly identified 3934 fraudulent transactions and did not miss any actual fraudulent transactions in the test dataset.

However, 1017 genuine transactions were incorrectly classified as fraudulent.

## 10. Key Findings

The following observations were made:

1. Random Forest achieved a testing F1-score of approximately 0.89.
2. The selected threshold of 0.3 achieved 100% fraud Recall.
3. No actual fraudulent transactions were missed in the test set.
4. Some genuine transactions were incorrectly classified as fraudulent.
5. Threshold selection plays an important role in fraud detection.
6. Precision and Recall are important metrics for evaluating fraud detection models.

## 11. Conclusion

In this project, different Machine Learning classification algorithms were implemented to detect fraudulent UPI transactions.

After comparing the model performance, Random Forest was selected as the final model.

The model achieved:

- 95% overall accuracy.
- 100% Recall for fraudulent transactions.
- 0.89 F1-score for the fraud class.

The results show that Random Forest performed well in identifying fraudulent transactions on the test dataset.

However, further improvement is required to reduce false positive predictions and improve overall model reliability.

---
