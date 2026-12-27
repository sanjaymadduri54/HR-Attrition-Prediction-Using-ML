# HR Attrition Prediction Using Machine Learning

## Project Overview
This project explores employee attrition using data analysis and machine learning techniques. The objective is to understand patterns associated with employee attrition and develop classification models that can identify employees belonging to the higher-risk attrition class.

## Business Objectives
- Understand employee attrition patterns through Exploratory Data Analysis (EDA).
- Identify factors associated with employee attrition.
- Build and compare machine learning classification models.
- Evaluate model performance using appropriate classification metrics.
- Provide data-driven recommendations for HR teams.

## Dataset
- **Source:** IBM HR Analytics Employee Attrition & Performance dataset (Kaggle).
- **Records:** 1,470 employees.
- **Features:** 35 columns.
- **Target variable:** Attrition (Yes/No).

The dataset is a synthetic educational dataset and does not represent actual employee records.

## Tools and Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook
- GitHub

## Project Workflow
1. Data understanding and quality assessment.
2. Exploratory Data Analysis (EDA).
3. Data preprocessing and feature selection.
4. Logistic Regression model development.
5. Decision Tree model development and hyperparameter tuning.
6. Model evaluation and comparison.
7. Classification threshold analysis.
8. Feature importance analysis.
9. HR recommendations and limitations.

## Model Performance

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.7653 | 0.3659 | 0.6383 | 0.4651 | 0.7801 |
| Original Decision Tree | 0.7653 | 0.2250 | 0.1915 | 0.2069 | 0.5330 |
| Tuned Decision Tree | 0.7517 | 0.3452 | 0.6170 | 0.4427 | 0.6973 |

Logistic Regression achieved the highest F1-score and ROC-AUC among the evaluated models.

## Key Findings
- Employee attrition was higher among employees working overtime.
- Higher attrition rates were observed in some early-career and shorter-tenure groups.
- Attrition patterns varied across job roles and business travel categories.
- Total working years and overtime were among the most important features in the tuned Decision Tree model.

These findings represent associations in the dataset and do not establish causation.

## Repository Structure
- `Dataset/` – Dataset used for the analysis.
- `Notebooks/` – Jupyter Notebook containing the analysis and model development.
- `Reports/` – Final project report.
- `Visualizations/` – Charts and model evaluation visualizations.

## Limitations
- The dataset is synthetic and may not reflect real-world workforce conditions.
- Model performance is based on a single stratified train-test split.
- The dataset does not define a future prediction period or employee departure date.
- Model predictions should not be used as the sole basis for employee-related decisions.

## Conclusion
This project demonstrates an end-to-end machine learning workflow for studying employee attrition, from data understanding and visualization to model development and evaluation. It also highlights the importance of responsible interpretation of machine learning results in HR analytics.

## References
- [IBM HR Analytics Employee Attrition & Performance Dataset – Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Matplotlib Documentation](https://matplotlib.org/stable/)
- [Seaborn Documentation](https://seaborn.pydata.org/)
