# Comparative Performance Analysis of Machine Learning Algorithms Using the Bank Marketing Dataset

## Project Overview

This project presents a comparative performance analysis of four machine learning algorithms using the **Bank Marketing Dataset** from the UCI Machine Learning Repository.

The main objective is to predict whether a bank customer will subscribe to a term deposit based on customer information and previous marketing campaign data.

The project explores how different classification algorithms perform on an imbalanced dataset and compares their predictive performance using multiple evaluation metrics.

## Dataset

- **Dataset:** Bank Marketing Dataset
- **Source:** UCI Machine Learning Repository
- **Records:** 45,211
- **Features:** 16 input features
- **Target Variable:** `y`
- **Classification Type:** Binary Classification

Target classes:
- `no` – Customer did not subscribe to a term deposit.
- `yes` – Customer subscribed to a term deposit.

Dataset source: https://archive.ics.uci.edu/dataset/222/bank+marketing

## Machine Learning Algorithms

Four classification algorithms are implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Gaussian Naive Bayes
4. Support Vector Machine (SVM)

## Project Workflow

1. Data Loading and Understanding
2. Exploratory Data Analysis (EDA)
3. Missing Value and Duplicate Checking
4. Outlier Inspection
5. Data Preprocessing
6. Train-Test Split (80:20)
7. Model Training
8. Model Performance Evaluation
9. Confusion Matrix Analysis
10. ROC Curve Analysis
11. Precision-Recall Curve Analysis
12. Hyperparameter Tuning
13. Before and After Tuning Comparison
14. Final Performance Analysis

## Data Preprocessing

The following preprocessing techniques are applied:

- Categorical feature encoding using One-Hot Encoding.
- Feature scaling using StandardScaler where appropriate.
- ColumnTransformer and Pipeline for preprocessing.
- Stratified train-test splitting to preserve class distribution.
- The `duration` feature is excluded from model training to avoid target leakage because it is only known after a call ends.

The original class distribution is maintained throughout the main experiment. No oversampling or undersampling technique is used.

## Evaluation Metrics

The models are evaluated using eight performance metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- PR-AUC (Average Precision)
- Specificity
- Balanced Accuracy

Confusion matrices are also used to examine True Positive, True Negative, False Positive, and False Negative predictions.

## Hyperparameter Tuning

RandomizedSearchCV is used to optimize the hyperparameters of the four classifiers.

StratifiedKFold cross-validation is applied with three folds, and F1-score is used as the tuning metric.

The test set is kept separate from the tuning process to provide an unbiased final evaluation.

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## Repository Structure

```text
bank-marketing-ml-classification-comparison/
│
├── Bank_Marketing_Classification_Comparison.ipynb
├── README.md
├── bank-full.csv
└── tuned_model_results.csv
```

*Note: The dataset and generated result files should be included only if you choose to upload them.*

## How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/YOUR-USERNAME/bank-marketing-ml-classification-comparison.git
```

2. Navigate to the project folder:

```bash
cd bank-marketing-ml-classification-comparison
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

4. Open the Jupyter Notebook or upload it to Google Colab.

5. Make sure `bank-full.csv` is available in the working directory.

6. Run the notebook cells sequentially.

## Research Objective

The purpose of this project is to investigate how different machine learning algorithms perform in predicting term deposit subscriptions and to understand how hyperparameter tuning affects classification performance on an imbalanced dataset.

## Author

**Farzana Akter Omi**

Computer Science and Engineering Student

GitHub: https://github.com/Farza-web

## References

Moro, S., Cortez, P., & Rita, P. (2014). A Data-Driven Approach to Predict the Success of Bank Telemarketing. *Decision Support Systems, 62*, 22–31.

Dataset DOI: https://doi.org/10.24432/C5K306

---

If you find this project useful, feel free to star the repository!
