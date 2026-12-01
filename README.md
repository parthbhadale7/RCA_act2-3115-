# RCA_act2-3115-

# CIE 2 – Activity 2: Classification & Logistic Regression

## Student Details
- **Name:** Parth Ashok Bhadale
- **Roll Number:** AD3115
- **Subject:** Regression and Classification Algorithms
- **Unit:** Unit II – Classification & Logistic Regression
- **Marks:** 5
- **Algorithm:** Logistic Regression

## 1. Project Overview
This project implements a Logistic Regression model for binary classification using the Breast Cancer Wisconsin Dataset.

The objective is to predict whether a tumour is Benign or Malignant based on 30 numerical input features.

## 2. Dataset Information
- **Dataset Name:** Breast Cancer Wisconsin Dataset
- **Total Records:** 569
- **Input Features:** 30
- **Target Variable:** Diagnosis
- **Class 0:** Benign
- **Class 1:** Malignant

### Dataset Source
https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_breast_cancer.html

## 3. Technologies Used
- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## 4. Implementation Steps
1. Import required Python libraries.
2. Load the Breast Cancer Wisconsin dataset.
3. Inspect the dataset and perform statistical analysis.
4. Check missing values and duplicate records.
5. Visualize the class distribution.
6. Prepare input features and target variables.
7. Split the dataset into training and testing sets (80:20).
8. Apply feature scaling using StandardScaler.
9. Understand the Sigmoid function.
10. Train the Logistic Regression model.
11. Display model coefficients and intercept.
12. Generate predicted probabilities and class labels.
13. Calculate and visualize the confusion matrix.
14. Evaluate classification performance.
15. Compare the model with a majority-class baseline.
16. Compare decision thresholds (0.3, 0.5 and 0.7).
17. Plot the ROC curve and calculate ROC-AUC.
18. Visualize predicted probabilities.
19. Compare training and testing accuracy.
20. Predict the class of a new example.

## 5. Evaluation Metrics
The model is evaluated using the following metrics:

- Accuracy
- Precision
- Recall (Sensitivity)
- Specificity
- F1-Score
- ROC-AUC

## 6. Threshold Analysis
Three decision thresholds are compared:
- 0.3
- 0.5
- 0.7

This comparison helps understand the trade-off between precision and recall.

## 7. Model Evaluation
The confusion matrix identifies:
- True Positive (TP)
- True Negative (TN)
- False Positive (FP)
- False Negative (FN)

The model is also compared with a majority-class baseline to understand its performance.

## 8. Threshold Recommendation
The positive class represents malignant tumours.

False negatives are considered more costly because they may lead to missed cases. A lower decision threshold can be considered to improve recall, subject to acceptable precision and clinical validation.

## 9. Conclusion
Logistic Regression was successfully implemented using the Breast Cancer Wisconsin Dataset.

The model was evaluated using multiple classification metrics, visualizations and threshold comparisons.

This project demonstrates the use of Logistic Regression for binary classification and probability-based predictions.

**Note:** Predictions are estimates and should not be treated as a guaranteed medical diagnosis.

## 10. GitHub Repository
https://github.com/complexiota
