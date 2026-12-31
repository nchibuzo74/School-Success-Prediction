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

## 📊 Power BI Dashboard
A comprehensive dashboard was developed to visualize:
- Primary Summary
- Secondary Summary
- Raw Data

The Power BI Dashboard is offline and the file is available on request. Kindly contact me if you need a copy. My contact details are below

### Primary Summary

![Primary Summary](https://img.shields.io/badge/Primary_Summary-FF6B00?style=for-the-badge&logo=google-analytics&logoColor=white)

![alt text](image1.png)
![alt text](image2.png)
![alt text](image3.png)
![alt text](image8.png)
![alt text](image9.png)
![alt text](image10.png)
![alt text](image11.png)
![alt text](image12.png)
![alt text](image13.png)


### Secondary Summary

![Secondary Summary](https://img.shields.io/badge/Secondary_Summary-FF6B00?style=for-the-badge&logo=google-analytics&logoColor=white)

![alt text](image4.png)
![alt text](image5.png)
![alt text](image6.png)
![alt text](image14.png)
![alt text](image15.png)
![alt text](image16.png)


### Raw Data

![Raw Data](https://img.shields.io/badge/Raw_Data-FF6B00?style=for-the-badge&logo=google-analytics&logoColor=white)

![alt text](image7.png)

## ✉️ Contact
For questions or collaboration:

GitHub: nchibuzo74

Email: nwankwochibuzosamuel24@gmail.com

LinkedIn: https://www.linkedin.com/in/chibuzo-nwankwo-baa756133
