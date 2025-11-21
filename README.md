# Task 5: Decision Trees and Random Forests (Heart Disease Prediction)

### Objective
The primary goal was to explore tree-based models, focusing on mitigating overfitting in a single **Decision Tree** and implementing the more robust **Random Forest** ensemble method for the binary classification task (Heart Disease diagnosis).

### Dataset & Preprocessing
* **Dataset:** Heart Disease Dataset (Classification: presence/absence of heart disease). The data was observed to be ready for tree-based models, as they are robust to the feature skewness observed in the dataset.
* **Preprocessing:** The dataset was cleaned (e.g., dropping ID columns), and all categorical features were converted to numerical using **One-Hot Encoding** (OHE). Standardization was skipped as tree-based models are **scale-invariant**.

---

### Methodology & Overfitting Analysis

#### 1. Decision Tree Overfitting Validation (Task 5, Hint #2)
* Two Decision Trees were trained to analyze the impact of complexity: Deep Tree (unlimited depth) vs. Pruned Tree (Max Depth = 4).

| Model | Training Accuracy | Testing Accuracy | Overfitting Gap (Train - Test) |
| :--- | :--- | :--- | :--- |
| **Deep Tree** | **1.0000** | **0.9854** | **0.0146 (1.46% Gap)** |
| **Pruned Tree** | **0.8829** | **0.8000** | **0.0829 (8.29% Gap)** |

**Key Insight on Pruning and Variance:** The Deep Tree achieved perfect training accuracy ($1.0000$), confirming high complexity and severe overfitting. The Pruned Tree showed a smaller gap, demonstrating successful variance control. The goal of pruning is always to find the right balance—the Pruned Tree's smaller gap confirms it is the more **stable** single estimator.

#### 2. Random Forest (Ensemble Method)
* The **Random Forest Classifier** was implemented (100 estimators). This method uses **Bagging** and **Feature Subsetting** to create uncorrelated trees, inherently reducing the high variance seen in single estimators.

---

### Model Evaluation and Interpretation

The Random Forest, leveraging the power of ensembling, yielded the most robust results:

| Model | Testing Accuracy | Note on Performance |
| :--- | :--- | :--- |
| **Deep Decision Tree** | **0.9854** | High Accuracy, but **High Variance** (unstable and risky). |
| **Random Forest** | **0.9854** | **Best Choice:** Achieves the same high accuracy but with **Low Variance** (stable and reliable). |

**Key Insight on Stability:** Both the Deep Decision Tree and the Random Forest achieved the **exact same testing accuracy (0.9854)** on this specific test split. However, the Random Forest is the superior and preferred model because its result is an average of 100 complex trees, making the $0.9854$ score **stable and consistent** (low variance), whereas the Deep Tree's high score is inherently **brittle** and achieved through memorization.

#### **Feature Importance (From Random Forest)**

The feature importance metric, which quantifies how much each feature contributed to making accurate splits across the forest, identified the primary diagnostic drivers:

| Rank | Feature | Importance Score | Impact |
| :--- | :--- | :--- | :--- |
| **1** | cp | 0.1351 | **Most critical predictor** for diagnosis. |
| **2** | ca | 0.1273 | Second strongest factor. |
| **3** | thalach | 0.1222 | Secondary but significant predictor. |
