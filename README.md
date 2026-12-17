# Decision Tree – Loan Status Prediction

## Project Overview
This project implements a **Decision Tree Classification Algorithm** to predict loan approval status based on applicant information.

The model learns patterns from historical loan application data and classifies applicants into two categories:
- **0 – Loan Rejected**
- **1 – Loan Approved**

The project focuses on understanding Decision Tree classification, data preprocessing, model training, and prediction using Python.

## Objectives
- Understand the working principle of Decision Tree Classification.
- Perform data preprocessing and categorical variable encoding.
- Train a Decision Tree Classifier.
- Predict loan approval status.
- Understand model parameters and classification results.

## Technologies & Libraries Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Dataset
The project uses a loan application dataset containing applicant-related information.

The dataset includes features such as:
- Gender
- Education
- Home Ownership
- Loan Intent
- Previous Loan Information

**Target Variable:** Loan Status

| Value | Meaning |
|---|---|
| 0 | Loan Rejected |
| 1 | Loan Approved |

## Data Preprocessing
The following preprocessing steps were performed:
1. Loaded the dataset using Pandas.
2. Converted categorical variables into numerical representations using dummy encoding.
3. Separated independent and dependent variables.
4. Split the dataset into training and testing sets.

## Model Development

**Algorithm:** Decision Tree Classifier

The model was implemented using Scikit-learn with the following parameters:

| Parameter | Value |
|---|---:|
| Criterion | Gini |
| Max Depth | 11 |
| Min Samples Split | 10 |
| Min Samples Leaf | 1 |
| Test Size | 30% |

## Model Evaluation
The trained model was used to predict loan approval status for unseen test data.

The project also explores classification predictions and model performance.

## Key Learnings
- Understanding Decision Tree classification.
- Working with categorical data.
- Applying dummy encoding.
- Training and testing machine learning models.
- Understanding Gini impurity and tree depth.
- Making predictions using a trained classifier.

## Conclusion
This project provided practical experience in implementing a Decision Tree Classification algorithm for a loan prediction problem. It helped develop an understanding of data preprocessing, model training, and machine learning-based classification.

---

**Project Category:** Machine Learning – Supervised Learning

**Algorithm:** Decision Tree Classification

**Language:** Python
