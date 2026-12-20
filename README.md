# Credit Card Fraud Detection

## Project Overview
An end-to-end Machine Learning project focused on detecting fraudulent credit card transactions using classification algorithms. The project addresses class imbalance and evaluates models using metrics suited to fraud detection.

## Objectives
- Analyze fraudulent and legitimate transaction patterns.
- Perform exploratory data analysis and statistical analysis.
- Prepare and scale data for machine learning.
- Train and compare multiple classification models.
- Evaluate the selected model using appropriate performance metrics.
- Interpret model predictions and derive business insights.

## Technologies Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- XGBoost
- SHAP
- Jupyter Notebook

## Machine Learning Models
- Logistic Regression
- Weighted Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

## Final Model
**Random Forest Classifier**

### Test Performance

| Metric | Score |
|---|---:|
| Precision | 86.17% |
| Recall | 82.65% |
| F1-Score | 84.38% |

Confusion Matrix:

```text
[[56851    13]
 [   17    81]]
```

The model correctly detected 81 of 98 fraudulent transactions in the test dataset.

## Project Workflow
1. Data Understanding
2. Exploratory Data Analysis
3. Statistical Analysis
4. Data Preprocessing
5. Baseline Model Development
6. Advanced Model Development
7. Model Evaluation
8. SHAP Analysis
9. Final Model Evaluation and Business Insights

## Project Structure
- `notebooks/` – Jupyter notebooks
- `raw_data/` – Original dataset
- `artifacts/models/` – Trained models and scaler
- `reports/` – Model evaluation reports
- `outputs/` – Analysis outputs and visualizations

## Conclusion
This project demonstrates an end-to-end machine learning workflow for credit card fraud detection, including data analysis, model development, evaluation, and interpretation.

*Note: Results are based on a held-out test dataset and do not guarantee real-world fraud prevention performance.*
