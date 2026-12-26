# Model Evaluation Results

## 1. Model Performance

The following classification models were evaluated on the test dataset:

| Metric | Logistic Regression | KNN |
|---|---:|---:|
| Accuracy | 89.71% | 88.78% |
| Precision | 64.17% | 51.03% |
| Recall | 21.07% | 29.20% |
| F1-Score | 31.72% | 37.14% |

## 2. Hyperparameter Tuning

GridSearchCV with 5-fold cross-validation was used to tune the Logistic Regression pipeline.

**Best Parameters:**
- `classifier__C`: 0.01
- `classifier__penalty`: l2

**Best Cross-Validation Accuracy:** 90.12%

## 3. Tuned Logistic Regression Results

| Metric | Score |
|---|---:|
| Accuracy | 90% |
| Precision (Class 1) | 0.67 |
| Recall (Class 1) | 0.20 |
| F1-Score (Class 1) | 0.31 |

## 4. Observations

- Logistic Regression achieved higher accuracy than KNN.
- KNN achieved a higher F1-score and recall for the positive class among the initial models.
- The tuned Logistic Regression model achieved approximately 90% test accuracy.
- The relatively low recall for the positive class indicates that the models missed a portion of actual term deposit subscribers.
- Accuracy alone is not sufficient to assess performance on this imbalanced dataset.

## 5. Conclusion

The experiments demonstrate the importance of preprocessing, pipeline construction, model comparison, and hyperparameter tuning in machine learning classification.

While Logistic Regression achieved stronger overall accuracy, further improvements in identifying positive subscribers may be possible through class-imbalance handling and additional model experimentation.
