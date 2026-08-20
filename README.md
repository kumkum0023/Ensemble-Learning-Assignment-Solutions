# Ensemble-Learning-Assignment-Solutions.
## Project Overview

This repository contains my **PW Skills Ensemble Learning Assignment** from the Data Science with GenAI / Python Machine Learning module.

The assignment focuses on understanding and implementing important **Ensemble Learning techniques** such as:

* Bagging
* Random Forest
* Boosting concepts
* Stacking
* Bootstrap Sampling
* Out-of-Bag (OOB) Score
* Feature Importance
* Hyperparameter Tuning
* Cross-Validation
* Model Evaluation

The notebook includes both **theoretical concepts and practical machine learning implementations** using Python and Scikit-learn.

---

## Objectives

The main objectives of this assignment are:

* Understand the concept of Ensemble Learning.
* Understand Bagging and Boosting.
* Implement Bagging Classifier and Bagging Regressor.
* Understand Random Forest Classifier and Regressor.
* Understand Bootstrap Sampling.
* Calculate Out-of-Bag (OOB) Score.
* Analyze feature importance.
* Compare ensemble models with individual models.
* Perform hyperparameter tuning using GridSearchCV.
* Implement Stacking Classifier.
* Perform cross-validation.
* Analyze model performance using different evaluation metrics.
* Visualize confusion matrices and Precision-Recall curves.
* Understand the effect of different hyperparameters on model performance.

---

## Assignment Structure

### Part A — Theoretical Questions

The notebook contains **20 theoretical questions** covering:

1. Bagging for regression problems
2. Multiple model training vs single model training
3. Feature randomness in Random Forest
4. Out-of-Bag (OOB) Score
5. Feature importance in Random Forest
6. Working principle of Bagging Classifier
7. Evaluation of Bagging Classifier
8. Working of Bagging Regressor
9. Advantages of Ensemble Techniques
10. Challenges of Ensemble Methods
11. Key idea behind Ensemble Techniques
12. Random Forest Classifier
13. Types of Ensemble Techniques
14. Ensemble Learning in Machine Learning
15. When to avoid Ensemble Methods
16. How Bagging reduces overfitting
17. Random Forest vs Decision Tree
18. Role of Bootstrap Sampling
19. Real-world applications of Ensemble Techniques
20. Bagging vs Boosting

---

## Part B — Practical Implementation

The notebook contains **25 practical machine learning questions** covering different ensemble learning techniques.

### Bagging

* Bagging Classifier using Decision Trees
* Bagging Regressor using Decision Trees
* Bagging with SVM as base estimator
* Bagging with Logistic Regression
* Comparison of Bagging with Decision Tree
* Bagging with different numbers of estimators
* Bagging with different bootstrap sample levels
* Cross-validation of Bagging models

### Random Forest

* Random Forest Classification
* Random Forest Regression
* Feature Importance Analysis
* OOB Score
* Different numbers of trees
* Hyperparameter tuning
* Effect of `max_depth`
* Misclassified sample analysis
* Top 5 important features
* Confusion Matrix
* ROC-AUC evaluation
* Precision-Recall Curve

### Stacking

The assignment also implements **Stacking Classifiers** using multiple base models such as:

* Decision Tree
* Support Vector Machine
* Logistic Regression
* Random Forest

The performance of stacking models is compared with individual machine learning models.

---

## Technologies Used

### Programming Language

* Python 3

### Libraries

```text
NumPy
Pandas
Matplotlib
Seaborn
Scikit-learn
```

### Machine Learning Algorithms

```text
Decision Tree Classifier
Decision Tree Regressor
Bagging Classifier
Bagging Regressor
Random Forest Classifier
Random Forest Regressor
Support Vector Machine
Logistic Regression
K-Nearest Neighbors
Stacking Classifier
```

---

## Machine Learning Concepts Covered

### 1. Bagging

Bagging, or **Bootstrap Aggregating**, trains multiple models on different bootstrap samples and combines their predictions.

For classification, predictions are generally combined using voting.

For regression, predictions are generally combined using averaging.

---

### 2. Random Forest

Random Forest is an ensemble learning technique that combines multiple Decision Trees.

It introduces randomness through:

* Bootstrap sampling
* Random feature selection

This generally helps reduce overfitting and improve generalization compared with a single Decision Tree.

---

### 3. Bootstrap Sampling

Bootstrap sampling creates multiple datasets by randomly sampling observations **with replacement** from the original dataset.

This allows different base models to learn from slightly different training datasets.

---

### 4. Out-of-Bag Score

When bootstrap sampling is used, some observations are not selected for a particular tree.

These observations are called **Out-of-Bag samples** and can be used to estimate model performance without requiring a separate validation set.

---

### 5. Feature Importance

Random Forest provides feature importance scores that can be used to understand which features contribute most to model predictions.

The assignment analyzes feature importance and identifies the most important features.

---

### 6. Stacking

Stacking combines multiple different machine learning models and uses another model, called a **meta-model**, to combine their predictions.

The assignment uses models such as:

```text
Decision Tree
SVM
Logistic Regression
Random Forest
```

---

## Model Evaluation

Different metrics are used throughout the practical exercises.

### Classification Metrics

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC
* Confusion Matrix
* Precision-Recall Curve

### Regression Metrics

* Mean Squared Error (MSE)

---

## Hyperparameter Tuning

The assignment includes hyperparameter optimization using:

### GridSearchCV

GridSearchCV is used to search through different combinations of hyperparameters and identify a better-performing model configuration.

Parameters explored include:

* Number of estimators
* Maximum depth
* Bootstrap settings
* Other Random Forest parameters

---

##  Machine Learning Workflow

```text
Dataset
   ↓
Data Preprocessing
   ↓
Train-Test Split
   ↓
Base Model
   ↓
Ensemble Model
   ↓
Model Training
   ↓
Prediction
   ↓
Model Evaluation
   ↓
Hyperparameter Tuning
   ↓
Performance Comparison
   ↓
Visualization
```

---

## Repository Structure

```text
Ensemble-Learning-Assignment/
│
├── Ensemble_Learning_Assignment_Solution.ipynb
│
├── README.md
│
└── requirements.txt
```

---

## How to Run This Project

### Step 1 — Clone the Repository

```bash
git clone https://github.com/your-username/Ensemble-Learning-Assignment.git
```

### Step 2 — Navigate to the Repository

```bash
cd Ensemble-Learning-Assignment
```

### Step 3 — Install Required Libraries

```bash
pip install -r requirements.txt
```

Or install the libraries manually:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

### Step 4 — Start Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
Ensemble_Learning_Assignment_Solution.ipynb
```

Run the notebook cells sequentially.

---

## requirements.txt

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter
```

---

## Practical Questions Covered

| Question | Topic                                        |
| -------- | -------------------------------------------- |
| Q21      | Bagging Classifier                           |
| Q22      | Bagging Regressor                            |
| Q23      | Random Forest Feature Importance             |
| Q24      | Random Forest vs Decision Tree               |
| Q25      | OOB Score                                    |
| Q26      | Bagging with SVM                             |
| Q27      | Number of Trees Comparison                   |
| Q28      | Bagging with Logistic Regression             |
| Q29      | Random Forest Feature Importance             |
| Q30      | Bagging vs Random Forest                     |
| Q31      | GridSearchCV                                 |
| Q32      | Bagging Estimator Comparison                 |
| Q33      | Misclassified Samples                        |
| Q34      | Bagging vs Decision Tree                     |
| Q35      | Confusion Matrix                             |
| Q36      | Stacking Classifier                          |
| Q37      | Top 5 Important Features                     |
| Q38      | Precision, Recall & F1-Score                 |
| Q39      | Effect of max_depth                          |
| Q40      | Different Bagging Base Estimators            |
| Q41      | ROC-AUC                                      |
| Q42      | Cross-Validation                             |
| Q43      | Precision-Recall Curve                       |
| Q44      | Random Forest + Logistic Regression Stacking |
| Q45      | Bootstrap Sample Comparison                  |

---

## Key Learning Outcomes

Through this assignment, I gained practical knowledge of:

* Ensemble Learning
* Bagging
* Random Forest
* Bootstrap Sampling
* Out-of-Bag Evaluation
* Feature Importance
* Stacking
* Decision Trees
* Hyperparameter Tuning
* GridSearchCV
* Cross-Validation
* Classification Metrics
* Regression Metrics
* Model Comparison
* Model Visualization

---

## Conclusion

This assignment provided hands-on experience with **Ensemble Learning techniques** and demonstrated how combining multiple machine learning models can improve predictive performance and robustness.

The practical implementation helped strengthen my understanding of:

* Bagging
* Random Forest
* Stacking
* Bootstrap Sampling
* OOB Score
* Feature Importance
* Hyperparameter Tuning
* Cross-Validation
* Model Evaluation

Overall, the project improved my practical understanding of building, evaluating, comparing, and tuning ensemble machine learning models using **Python and Scikit-learn**.

---
### Technical Skills Demonstrated

`Python` `NumPy` `Pandas` `Matplotlib` `Seaborn` `Scikit-learn` `Machine Learning` `Ensemble Learning` `Random Forest` `Bagging` `Stacking`

---

## Acknowledgement

This assignment was completed as part of the **PW Skills Data Science with GenAI / Machine Learning coursework**.

If you find this repository useful, feel free to ⭐ the repository.
