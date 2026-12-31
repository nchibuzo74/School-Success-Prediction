# Student Pass/Fail Prediction

A side project that predicts whether a student will pass, so that support can be offered early. It is based on a brief from an organisation (name withheld).

> **The data is synthetic.** It was generated in the notebook. All names and emails are fictional.

## Business question
Which students are at risk of failing, based on study hours, test score and class attendance?

## Workflow
1. Generate three source tables (study log, testing platform, registrar).
2. Join them in pandas into one table of 395 students (about 85% pass, 15% fail).
3. Explore the data and test two engineered features.
4. Tune an SVM, then compare it with other models.
5. Score all students and prepare tables for Power BI.

## Results (test set of 99 students, 15 of them failing)

| Model (base features) | Accuracy | ROC-AUC | Fail recall | Fail F1 |
|---|---|---|---|---|
| Tuned SVM | 0.808 | 0.785 | 0.60 | 0.49 |
| XGBoost + SMOTE (used for dashboard scoring) | 0.869 | 0.806 | 0.67 | 0.61 |

![ROC curves for the SVM](output/fig6_roc_curve.png)

## Limitations
- The test set is small, with only 15 failing students.
- The same test set was used to choose the final model, so its scores are likely optimistic.
- Dashboard scores include students used in training.
- Results on synthetic data do not show how the model would perform on real students.

## Files
| Path | Contents |
|---|---|
| `svm_pipeline.ipynb` | Full analysis |
| `data/` | Source and merged tables |
| `output/` | Charts and dashboard tables |
| `requirements.txt` | Python packages |

## Run
```bash
pip install -r requirements.txt
jupyter notebook svm_pipeline.ipynb
```
The model comparison step can take several minutes.
