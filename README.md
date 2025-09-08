# Credit Card Fraud Detection

This repository contains a Jupyter Notebook implementation for detecting fraudulent credit card transactions using various machine learning and deep learning techniques. The project explores multiple models, handles class imbalance, and evaluates performance with appropriate metrics.

---

## 📌 Project Overview
Credit card fraud detection is a critical problem where fraudulent transactions must be identified from highly imbalanced datasets. This project demonstrates:
- Data preprocessing and scaling
- Handling class imbalance using resampling techniques
- Training multiple models (traditional ML + deep learning)
- Comparing model performance with metrics beyond accuracy (precision, recall, F1-score, etc.)
- Visualization of results

---

## ⚙️ Features
- Exploratory Data Analysis (EDA)
- Class imbalance handling with **Random Under-Sampling**
- Implementation of multiple models:
  - Support Vector Machines (SVM)
  - Logistic Regression
  - CatBoost
  - LightGBM
  - Neural Networks (Keras/TensorFlow)
- Performance evaluation using:
  - Confusion Matrix
  - Precision, Recall, F1-score, F-beta score
  - Precision-Recall curves

---

## 🛠️ Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/credit-card-fraud-detection.git
   cd credit-card-fraud-detection
   ```
Install dependencies:

## 📦 Requirements
The main libraries used include:
   ```bash
tensorflow

keras

scikit-learn

imblearn

lightgbm

catboost

plotly
```
To install them:

```bash
pip install tensorflow keras scikit-learn imbalanced-learn lightgbm catboost plotly
```
🚀 Usage
Open the Jupyter Notebook:
- Open jupyter notebook "Credit Card Fraud Detection.ipynb"
- Run all cells to execute preprocessing, training, and evaluation.
- Modify model parameters or try different resampling strategies to experiment.

