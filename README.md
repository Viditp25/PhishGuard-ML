# 🛡️ PhishGuard

## Explainable Machine Learning for Phishing Website Detection

PhishGuard is a machine-learning-based cybersecurity solution that classifies websites as **Legitimate** or **Phishing** using website characteristics.

The project compares multiple ML models and selects the best-performing model based on standard classification metrics.

## 🎯 Problem

Phishing websites imitate legitimate websites to steal sensitive information such as credentials, banking details, and personal data.

PhishGuard uses machine learning to identify patterns associated with phishing websites and automatically classify them.

## 💡 Solution

The system follows this pipeline:

Website Features
      ↓
Data Preprocessing
      ↓
Multiple ML Models
      ↓
Model Comparison
      ↓
Random Forest
      ↓
Legitimate / Phishing

## 📊 Dataset

**UCI Phishing Websites Dataset**

- 11,055 instances
- 30 features
- Binary classification
- No missing values
- Numerical features

Dataset:
https://archive.ics.uci.edu/dataset/327/phishing

DOI:
https://doi.org/10.24432/C51W2X

## 🤖 Models Compared

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting

## 📈 Results

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 92.76% | 93.43% | 90.00% | 91.68% | 97.84% |
| Decision Tree | 96.97% | 97.60% | 95.51% | 96.54% | 97.64% |
| **Random Forest** | **97.69%** | **98.04%** | **96.73%** | **97.38%** | **99.64%** |
| Gradient Boosting | 95.02% | 94.94% | 93.78% | 94.35% | 99.13% |

### 🏆 Best Model: Random Forest

- Accuracy: **97.69%**
- Precision: **98.04%**
- Recall: **96.73%**
- F1 Score: **97.38%**
- ROC-AUC: **99.64%**

## 🔍 Explainability

Top features identified by Random Forest:

1. `sslfinal_state`
2. `url_of_anchor`
3. `web_traffic`
4. `having_sub_domain`
5. `links_in_tags`

Feature importance is used to understand which features the trained model relies on most.

## 📁 Project Structure

PhishGuard/
├── README.md
├── requirements.txt
├── LICENSE
├── models/
│   └── phishguard_random_forest.pkl
├── src/
│   ├── train.py
│   └── predict.py
├── results/
│   └── model_results.csv
├── data/
│   └── README.md
└── docs/
    └── project_documentation.md

## ⚙️ Installation

```bash
pip install -r requirements.txt

## 📈 Results

Four machine learning models were compared:

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting

The best-performing model was **Random Forest**.

### Performance

- Accuracy: **97.69%**
- Precision: **98.04%**
- Recall: **96.73%**
- F1 Score: **97.38%**
- ROC-AUC: **99.64%**

The model was evaluated using an 80/20 stratified train-test split on the UCI Phishing Websites dataset.

## 📊 Explainability

Random Forest feature importance was used to identify the most influential features in the model.

Top features included:

- `sslfinal_state`
- `url_of_anchor`
- `web_traffic`
- `having_sub_domain`
- `links_in_tags`
