# Breast Cancer Prediction and Scikit-Learn Algorithms

# 📌 Overview

This repository contains my assignment submission on **Scikit-learn algorithms and machine learning classification**.

The repository includes:

1. **Breast Cancer Prediction** using machine learning
2. **Short Notes on Major Scikit-learn Algorithms**

The breast cancer prediction project uses the built-in **Breast Cancer dataset from Scikit-learn** and compares the performance of two machine learning models:

* Logistic Regression
* Support Vector Machine (SVM)

---

## 📂 Repository Contents

```text
├── breast-cancer-prediction.ipynb
└── Assignment_ Short notes on scikit-learn algorithms.pdf
```

### `breast-cancer-prediction.ipynb`

A Jupyter Notebook that performs breast cancer classification using Logistic Regression and Support Vector Machine.

The notebook includes:

* Dataset loading
* Data exploration
* Missing value checking
* Train-test splitting
* Feature scaling
* Model training
* Prediction
* Model evaluation
* Confusion matrix visualization
* ROC curve visualization
* ROC-AUC comparison

### `Assignment_ Short notes on scikit-learn algorithms.pdf`

This PDF contains short notes on major categories of machine learning algorithms available in Scikit-learn, including:

* Supervised Learning for Classification
* Supervised Learning for Regression
* Unsupervised Learning and Clustering
* Dimensionality Reduction

---

# 🩺 Breast Cancer Prediction

## Dataset

The project uses the **Breast Cancer Wisconsin Diagnostic dataset** available directly from Scikit-learn.

The dataset is loaded using:

```python
from sklearn.datasets import load_breast_cancer

data = load_breast_cancer()
```

The dataset contains:

* **569 samples**
* **30 numerical features**
* Binary target classes representing breast cancer diagnosis

For this project, the target values are transformed so that the positive class represents the cancer class.

---

## ⚙️ Workflow

The project follows the following machine learning workflow:

```text
Load Dataset
      ↓
Explore Dataset
      ↓
Check Missing Values
      ↓
Train-Test Split
      ↓
Feature Scaling
      ↓
Train Machine Learning Models
      ↓
Generate Predictions
      ↓
Evaluate Performance
      ↓
Confusion Matrix
      ↓
ROC Curve and ROC-AUC Comparison
```

---


# 🛠️ Technologies and Libraries Used

* Python
* Jupyter Notebook
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn

---

# 📚 Scikit-Learn Algorithms Covered in the Assignment

The accompanying assignment contains short notes on important Scikit-learn algorithms.

---


# 👤 Author

**S. M. Ninad**

---

# 📄 Assignment Submission

This repository was created for academic assignment submission.

**Due Date:** 27 August 2026
