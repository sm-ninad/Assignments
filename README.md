# Breast Cancer Prediction Using Machine Learning

## 📌 Overview

This repository contains my academic assignment on **Disease Prediction using Machine Learning** and **Scikit-learn algorithms**.

The project focuses on predicting breast cancer using machine learning classification techniques and evaluating their performance using several classification metrics.

The repository includes:

1. **Breast Cancer Prediction** using machine learning
2. **Short Notes on Major Scikit-learn Algorithms**

For the breast cancer prediction task, two machine learning classification algorithms are implemented and compared:

* Logistic Regression
* Support Vector Machine (SVM)

---

# 📂 Repository Contents

```text
├── breast-cancer-prediction.ipynb
├── Assignment_ Short notes on scikit-learn algorithms.pdf
├── results/
│   ├── confusion_matrices.png
│   └── roc_auc_curve.png
└── README.md
```

### `breast-cancer-prediction.ipynb`

A Jupyter Notebook that performs breast cancer classification using Logistic Regression and Support Vector Machine.

The notebook includes:

* Dataset loading
* Dataset inspection
* Missing-value checking
* Duplicate-value checking
* Data type checking
* Train-test splitting
* Feature scaling
* Model training
* Prediction
* Performance evaluation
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

The project uses the **Breast Cancer Wisconsin Diagnostic dataset**, which is available as a built-in dataset in Scikit-learn.

The dataset is loaded using:

```python
from sklearn.datasets import load_breast_cancer

data = load_breast_cancer()
```

The dataset contains:

* **569 samples**
* **30 numerical features**
* Binary target classes representing breast cancer diagnosis

The original Scikit-learn dataset uses:

* `0 = Malignant`
* `1 = Benign`

For this project, the target labels are transformed so that:

* `0 = Benign`
* `1 = Malignant`

This makes the malignant class the positive class for evaluating disease detection.

---

# ⚙️ Data Preprocessing

Before training the models, the dataset is inspected and prepared for machine learning.

The preprocessing steps include:

### 1. Missing Value Checking

The dataset is checked for missing values to ensure that incomplete observations do not affect model training.

### 2. Duplicate Checking

Duplicate observations are checked to identify repeated records in the dataset.

### 3. Data Type Checking

The data types of the features are examined to ensure that the input variables are suitable for machine learning.

### 4. Train-Test Split

The dataset is divided into:

* **80% training data**
* **20% testing data**

A fixed `random_state=42` is used to make the experiment reproducible.

Stratified splitting is also used to maintain the class distribution between the training and testing sets.

### 5. Feature Scaling

The features are standardized using **StandardScaler**.

The scaler is fitted only on the training data and then applied to both the training and testing data.

This prevents information from the test set from influencing the preprocessing stage.

---

# 🤖 Machine Learning Models

## 1. Logistic Regression

Logistic Regression is a supervised classification algorithm used to predict the probability of a binary outcome.

In this project, it is used to classify whether a breast tumor is:

* Benign
* Malignant

## 2. Support Vector Machine (SVM)

Support Vector Machine is a supervised machine learning algorithm that finds an optimal decision boundary between different classes.

An **RBF (Radial Basis Function) kernel** is used in this project to handle potentially non-linear relationships between the features.

---

# 📊 Model Evaluation

The performance of both models is evaluated using several classification metrics.

### Accuracy

Measures the proportion of correctly classified samples.

```text
Accuracy = (TP + TN) / (TP + TN + FP + FN)
```

### Precision

Measures how many samples predicted as malignant are actually malignant.

```text
Precision = TP / (TP + FP)
```

### Recall

Measures how many actual malignant cases are correctly identified.

```text
Recall = TP / (TP + FN)
```

For this project, recall is particularly important because the positive class represents malignant cases.

### Specificity

Measures how accurately benign cases are correctly identified.

```text
Specificity = TN / (TN + FP)
```

### F1-Score

The F1-score is the harmonic mean of precision and recall.

```text
F1 = 2 × (Precision × Recall) / (Precision + Recall)
```

### ROC-AUC

ROC-AUC measures the model's ability to distinguish between the two classes across different classification thresholds.

A higher AUC generally indicates better discrimination between benign and malignant cases.

---

# 📈 Visualizations

The project includes the following visualizations:

## Confusion Matrices

Confusion matrices are generated for both Logistic Regression and SVM.

They show:

* True Positive (TP)
* True Negative (TN)
* False Positive (FP)
* False Negative (FN)

The generated figure is saved as:

```text
results/confusion_matrices.png
```

## ROC-AUC Curve

ROC curves for both models are plotted on the same figure to compare their classification performance.

The AUC value for each model is also displayed in the legend.

The generated figure is saved as:

```text
results/roc_auc_curve.png
```

---

# 🔄 Machine Learning Workflow

The complete workflow of the project is:

```text
Load Breast Cancer Dataset
          ↓
Create Feature and Target Data
          ↓
Transform Target Labels
          ↓
Check Missing Values
          ↓
Check Duplicate Rows
          ↓
Check Data Types
          ↓
Train-Test Split (80:20)
          ↓
Feature Scaling
          ↓
Train Logistic Regression
          ↓
Train SVM
          ↓
Generate Predictions
          ↓
Calculate Evaluation Metrics
          ↓
Generate Confusion Matrices
          ↓
Generate ROC Curves
          ↓
Compare Model Performance
```

---

# 🛠️ Technologies and Libraries Used

* **Python**
* **Jupyter Notebook**
* **Pandas**
* **Matplotlib**
* **Seaborn**
* **Scikit-learn**

---

# 📚 Scikit-learn Algorithms Covered

The accompanying assignment contains short notes on important Scikit-learn algorithms and machine learning techniques, including:

* Classification algorithms
* Regression algorithms
* Clustering algorithms
* Dimensionality reduction techniques

The purpose of this section is to provide a brief overview of commonly used algorithms available in the Scikit-learn library.

---

# 📁 Results

The generated results and figures are stored in the `results/` directory.

```text
results/
├── confusion_matrices.png
└── roc_auc_curve.png
```

These figures can be used to visually compare the performance of Logistic Regression and SVM.

---

# 🎯 Objective

The main objectives of this project are to:

* Understand preprocessing of a real-world medical dataset
* Apply machine learning classification algorithms
* Predict breast cancer diagnosis
* Compare Logistic Regression and SVM
* Evaluate classification performance using multiple metrics
* Understand the importance of recall and specificity in medical classification
* Visualize model performance using confusion matrices and ROC-AUC curves

---

# 👤 Author

**S. M. Ninad**

---

# 📄 Assignment Submission

This repository was created for academic assignment submission.

**Assignment:** Disease Prediction using Machine Learning
**Dataset:** Breast Cancer Wisconsin Diagnostic Dataset
**Models:** Logistic Regression and SVM
**Platform:** Jupyter Notebook / Python
**Due Date:** 27 August 2026
