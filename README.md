# Fairness-Aware Predictive Modeling on the UCI Adult Dataset

## Overview

This project investigates the tradeoff between predictive performance and algorithmic fairness in socio-economic classification systems. Using the UCI Adult Income dataset, we develop a high-performance predictive model and evaluate demographic disparities across gender groups. We then apply constrained optimization techniques to mitigate bias and analyze fairness–performance tradeoffs.

The study follows a structured, research-oriented pipeline combining model optimization, fairness auditing, threshold sensitivity analysis, and mitigation using Equalized Odds constraints.

---

## Objectives

- Build a high-performance income classification model.
- Audit group-level disparities across gender.
- Quantify fairness metrics (FPR gap, demographic parity).
- Apply fairness-constrained optimization.
- Analyze predictive–fairness tradeoffs.
- Simulate deployment-level threshold tuning.

---

## Dataset

**UCI Adult Income Dataset**

- ~32,000 training samples
- Binary classification: Income >50K vs ≤50K
- Socio-economic and demographic features
- Sensitive attribute analyzed: Gender

---

## Methodology

### 1. Data Preprocessing
- Handling missing values
- One-hot encoding of categorical features
- Feature scaling where required
- Stratified train-test split (80/20)

### 2. Baseline Predictive Modeling

Model:
- RandomForestClassifier

Optimization:
- GridSearchCV
- Stratified 5-Fold Cross-Validation
- Primary metric: ROC-AUC

Best Cross-Validated ROC-AUC:
**0.9158**

Hold-out Test Performance:
- ROC-AUC ≈ 0.91
- Accuracy ≈ 0.90

This demonstrates strong non-linear modeling capacity.

---

## Fairness Auditing

Group-level evaluation revealed measurable disparity:

- Gender False Positive Rate (FPR) gap ≈ 0.101
- Unequal predicted approval rates

Key Insight:
High predictive performance does not imply equitable error distribution.

Metrics evaluated:
- Accuracy
- ROC-AUC
- False Positive Rate (FPR)
- True Positive Rate (TPR)
- Demographic Parity (Disparate Impact)

---

## Threshold Sensitivity Analysis

ROC curve behavior and threshold-dependent metrics were analyzed to simulate deployment-level policy decisions.

Key Finding:
Decision thresholds materially influence both performance and fairness outcomes.

Fairness is not purely a model property — it is also a decision-policy property.

---

## Fairness Mitigation

Equalized Odds constraints were applied using Fairlearn's ExponentiatedGradient reduction.

Two constrained models were evaluated:

### 1. Random Forest + Equalized Odds
- ROC-AUC ≈ 0.77
- Reduced FPR disparity
- Moderate performance tradeoff

### 2. Logistic Regression + Equalized Odds
- ROC-AUC: 0.7321
- Stronger performance degradation due to linear hypothesis space
- Demonstrates convex-constrained optimization behavior

---

## Key Findings

1. Model capacity significantly impacts fairness–performance tradeoffs.
2. Removing sensitive attributes does not eliminate proxy bias.
3. Constrained optimization reduces disparity but introduces predictive cost.
4. Linear models experience sharper degradation under fairness constraints.
5. There is no universally optimal fairness–accuracy configuration.

---

## Core Technical Concepts Demonstrated

- Stratified K-Fold Cross-Validation
- Hyperparameter Optimization (GridSearchCV)
- ROC-AUC Evaluation
- Confusion Matrix-Based Fairness Metrics
- Equalized Odds Constraint
- Exponentiated Gradient Reduction
- Threshold Sensitivity Analysis
- Disparate Impact Measurement

---

## Broader Implications

In high-stakes socio-economic systems (credit, hiring, lending):

- Accuracy alone is insufficient.
- Bias auditing must accompany model evaluation.
- Fairness mitigation requires explicit algorithmic design.
- Performance–equity tradeoffs must be transparently evaluated.

---

## Tools & Libraries

- Python
- Pandas / NumPy
- Scikit-learn
- Fairlearn
- Matplotlib / Seaborn

---

## Project Structure

- Data preprocessing
- Baseline modeling
- Cross-validation & tuning
- Fairness auditing
- Threshold analysis
- Fairness mitigation
- Tradeoff evaluation
-  Conclusions

---

## Conclusion

This study demonstrates that fairness is inherently a multi-objective optimization problem.

Maximizing predictive accuracy and preserving demographic equity require deliberate modeling choices, constrained optimization strategies, and deployment-aware threshold policies.

The end-to-end pipeline reflects practical Responsible AI implementation combining statistical rigor with ethical evaluation.