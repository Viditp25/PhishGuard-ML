# 🛡️ PhishGuard

## Explainable Machine Learning for Phishing Website Detection

PhishGuard is a machine-learning-based cybersecurity solution designed to classify websites as **Legitimate** or **Phishing**.

The project compares multiple supervised machine learning algorithms and selects the best-performing model based on evaluation metrics. It also analyzes feature importance to provide insight into which website characteristics contribute most to the model's predictions.

---

## 🚨 Problem Statement

Phishing websites imitate legitimate websites to deceive users into revealing sensitive information such as:

- Login credentials
- Banking information
- Personal information
- Payment details

Traditional rule-based detection methods can struggle as phishing techniques continuously evolve.

PhishGuard addresses this problem by using **Machine Learning to identify patterns associated with phishing websites** and classify websites based on their characteristics.

---

## 💡 Proposed Solution

PhishGuard follows the following ML pipeline:

```text
Website / URL
      ↓
Feature Extraction
      ↓
Data Preprocessing
      ↓
Machine Learning Models
      ↓
Model Comparison
      ↓
Best Model Selection
      ↓
Phishing / Legitimate
      ↓
Risk Analysis
