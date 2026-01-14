# SMS Spam Classification

Classify SMS messages into **spam** or **ham** using text preprocessing, Bag-of-Words features, and Naive Bayes.

---

## Overview
- Binary text classification problem with **imbalanced data**
- Focus on **precision-oriented evaluation** to minimize false positives
- End-to-end workflow from EDA to modeling and evaluation

---

## Dataset
- **SMS Spam Collection** (UCI Machine Learning Repository)  
- 5,574 English SMS messages (ham / spam)  
- Dataset link: https://archive.ics.uci.edu/dataset/228/sms+spam+collection

---

## Approach
- **EDA**: class distribution, frequent words
- **Text preprocessing**: tokenization, stopword removal, stemming
- **Feature extraction**: Bag-of-Words
- **Modeling**:
  - Multinomial Naive Bayes (from scratch)
  - MultinomialNB (scikit-learn)
- **Evaluation**: accuracy, precision, recall, F1-score, confusion matrix

---

## Results
- Accuracy: ~97.6%
- Precision: **1.00**
- Recall: ~81.9%
- F1-score: ~0.90

Precision was prioritized to avoid misclassifying legitimate messages as spam.
