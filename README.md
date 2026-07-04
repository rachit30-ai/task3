# Car Price Prediction using Machine Learning

## Project Overview

This project predicts car price categories using machine learning classification algorithms. The dataset was cleaned, preprocessed, and used to train multiple models. The models were evaluated using Accuracy and ROC-AUC. Feature importance analysis, feature selection, cross-validation, and hyperparameter tuning were also performed to improve model performance.

---

## Pipeline

1. Load the cleaned dataset.
2. Perform data preprocessing and feature encoding.
3. Split the data into training and testing sets.
4. Scale features where required.
5. Train multiple machine learning models.
6. Evaluate models using Accuracy and ROC-AUC.
7. Compare Decision Tree (Gini vs Entropy).
8. Analyze feature importance.
9. Remove the least important features and retrain the model.
10. Perform 5-Fold Cross Validation.
11. Tune Random Forest using GridSearchCV.
12. Save the best model as `best_model.pkl`.

---

## Model Comparison

| Model | Test Accuracy | Test ROC-AUC | CV Mean ROC-AUC |
|-------|--------------:|-------------:|----------------:|
| Decision Tree | 81.34% | - | - |
| Random Forest | 86.52% | 0.9326 | 0.9094 |
| Gradient Boosting | 84.68% | 0.9231 | - |
| Tuned Random Forest | **90.32%** | **0.9610** | **0.9499** |

---

## Decision Tree Comparison

### Unconstrained Decision Tree

- Training Accuracy: **99.86%**
- Test Accuracy: **87.33%**

The large difference between training and testing accuracy indicates overfitting.

### Constrained Decision Tree

- Training Accuracy: **81.60%**
- Test Accuracy: **81.34%**

Constraining the tree reduced overfitting and improved generalization.

---

## Gini vs Entropy

Both Gini and Entropy produced the same test accuracy of **81.68%**.

### Gini Formula

Gini = 1 − Σ(pi²)

### Entropy Formula

Entropy = − Σ(pi log₂(pi))

Both are measures of node impurity used while building Decision Trees.

---

## Top 5 Important Features

| Feature | Importance |
|---------|-----------:|
| Year | 0.1847 |
| Km Driven | 0.1118 |
| Fuel Diesel | 0.1061 |
| Fuel Petrol | 0.0878 |
| Transmission Manual | 0.0620 |

These features had the greatest influence on the model's predictions.

---

## Feature Ablation

The five least important features were removed and the Random Forest model was retrained.

- Full Model ROC-AUC: **0.9231**
- Reduced Model ROC-AUC: **0.9261**

The reduced model performed slightly better, indicating that removing unimportant features simplified the model without reducing performance.

---

## Cross Validation

### 5-Fold ROC-AUC Scores

- 0.9119
- 0.9078
- 0.9091
- 0.9156
- 0.9028

Average ROC-AUC: **0.9094**

The scores are consistent across folds, indicating good model stability.

---

## Hyperparameter Tuning

GridSearchCV was used to tune the Random Forest model.

### Best Parameters

- n_estimators = 100
- max_depth = None
- min_samples_split = 2

### Best Cross Validation ROC-AUC

**0.9499**

### Final Test Accuracy

**90.32%**

### Final Test ROC-AUC

**0.9610**

---

## Final Recommendation

The Tuned Random Forest model achieved the best overall performance with a Test Accuracy of **90.32%** and a Test ROC-AUC of **0.9610**. It generalized well on unseen data and outperformed the other models. Therefore, it is recommended as the final production model.

---

## Repository Contents

- car_price_prediction_part2.ipynb
- best_model.pkl
- README.md
