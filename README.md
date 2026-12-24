
# 💳 Loan Repayment Prediction

<p align="center">
  <img src="https://img.shields.io/badge/Domain-Machine%20Learning-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Language-Python-yellow?style=for-the-badge&logo=python"/>
  <img src="https://img.shields.io/badge/Project-Classification-success?style=for-the-badge"/>
</p>

## 📌 Project Overview

Loan repayment prediction is a machine learning project designed to predict whether a borrower is likely to repay a loan using financial and demographic features.

The project explores the end-to-end machine learning workflow, from data preprocessing and exploratory data analysis to feature engineering, model training and performance evaluation.

## 🎯 Problem Statement

Financial institutions need reliable ways to assess loan repayment risk.

This project explores how machine learning can use borrower information to support data-driven loan repayment predictions.

## 🎯 Objectives

- Understand the dataset and its features.
- Perform data cleaning and preprocessing.
- Conduct exploratory data analysis (EDA).
- Explore feature engineering.
- Train machine learning models.
- Evaluate model performance.

## 📂 Repository Structure

```text
Loan_Repayment_Prediction/
│
├── Loan_Repayment_Prediction.ipynb
├── loan_repayment_data.csv
└── README.md
```

## ⚙️ Project Workflow

1. Data loading
2. Data inspection and preprocessing
3. Exploratory data analysis
4. Feature engineering
5. Model training
6. Model evaluation

## 🛠️ Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 📈 Model Results

A Decision Tree Classifier was implemented using the entropy criterion.

### Model Configuration

| Parameter | Value |
|---|---|
| Algorithm | Decision Tree Classifier |
| Criterion | Entropy |
| Maximum Depth | 3 |
| Minimum Samples per Leaf | 5 |
| Train-Test Split | 70:30 |
| Random State | 100 |

### Performance

| Metric | Score |
|---|---:|
| Accuracy | 54.0% |

The model achieved an accuracy of 54.0% on the test dataset.

Further evaluation using precision, recall, F1-score and a confusion matrix would help provide a more complete understanding of model performance.


## 📊 Model Comparison

![Model Comparison](model_comparison.svg)

## Model Evaluation & Explainability

To understand model behaviour beyond accuracy, additional experiments were conducted using cross-validation, SHAP explainability, feature importance, mutual information and statistical analysis.

### Model Comparison

Models were evaluated using 5-fold stratified cross-validation with balanced accuracy.

| Model | Mean Balanced Accuracy | Standard Deviation |
|---|---:|---:|
| Decision Tree | 48.86% | 2.10% |
| Logistic Regression | 53.43% | 4.64% |
| Random Forest | 53.14% | 2.81% |

Logistic Regression achieved the highest mean balanced accuracy in this experiment, although the differences between models were small.

![Model Comparison](assests/model_comparison_cv.png)

### Feature Explainability

SHAP analysis was performed on the Decision Tree model to investigate feature contributions towards rejection predictions.

![SHAP Feature Importance](assests/shap_feature_importance.png)

![SHAP Beeswarm](assests/shap_beeswarm.png)

The analysis identified `last_payment` as the most influential feature in the fitted Decision Tree, followed by `house_number`.

### Feature Analysis

Multiple methods were used to investigate feature relevance.

![Feature Analysis Dashboard](assests/feature_analysis_dashboard.png)

Key observations:
- `last_payment` had the highest Decision Tree importance and mean absolute SHAP value.
- `initial_payment` had the highest estimated mutual information.
- `house_number` showed high model importance but questionable real-world relevance due to its high uniqueness.
- `credit_score` was not used by the fitted Decision Tree.

### Logistic Regression Evaluation

The Logistic Regression model was also evaluated on the held-out test set.

![Confusion Matrix](assests/logistic_regression_confusion_matrix.png)

- Test accuracy: 49.00%
- Test balanced accuracy: 49.09%
- Correct predictions: 147 out of 300.

### Limitations and Future Improvements

- Current predictive performance is close to chance.
- Feature relationships and model generalisation require further investigation.
- The high uniqueness of `house_number` raises concerns about its usefulness as a predictive feature.
- Future work includes additional feature engineering, improved data quality assessment, feature selection and validation on an independent dataset.

### Best Model: Tuned Random Forest

**Best hyperparameters:**

- Number of estimators: 100
- Maximum depth: 8
- Minimum samples per leaf: 10
- Minimum samples split: 2
- Class weight: None

### Cross-Validation

5-fold cross-validation balanced accuracy: **53.14%**

### Final Test Performance

- Accuracy: **54.67%**
- Balanced Accuracy: **54.62%**
- Approved recall: **53%**
- Rejected recall: **56%**

The tuned Random Forest showed a modest improvement over the initial models, with more balanced performance across both classes.


### Tuned Random Forest — Confusion Matrix

![Tuned Random Forest Confusion Matrix](tuned_random_forest_confusion_matrix.png)

The tuned model correctly classified 164 out of 300 test samples.


## 🚀 Getting Started

Clone the repository:

```bash
git clone https://github.com/soham-fast/Loan_Repayment_Prediction.git
```

Navigate to the project:

```bash
cd Loan_Repayment_Prediction
```

Install the commonly used libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `Loan_Repayment_Prediction.ipynb` to explore the analysis and implementation.

## 🔮 Future Improvements

- Compare additional classification algorithms.
- Perform systematic hyperparameter tuning.
- Improve model interpretability.
- Explore methods for handling class imbalance.
- Evaluate generalisation on unseen data.

## 👨‍💻 Author

**Soham Kadam**

[GitHub Profile](https://github.com/soham-fast)

---

⭐ If you find this project interesting, consider giving the repository a star!
