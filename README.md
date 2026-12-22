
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
