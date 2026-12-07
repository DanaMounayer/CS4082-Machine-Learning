# CS4082 · Machine Learning

Coursework for **CS4082 Machine Learning** at **Effat University**, Computer Science Department (instructor Dr. Naila Marir).

The labs cover the full classical machine learning workflow: the ML project lifecycle, data preprocessing and feature engineering, classification and regression with scikit-learn, regularization, and a data-centric versus model-centric comparison on text sentiment. The course project applies these methods to the early prediction of preeclampsia from multi-source maternal health data.

**Author:** Dana Al Mounayer

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Data-150458?logo=pandas&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-Boosting-189FDD)

## Repository structure

```
.
├── labs/          # Lab notebooks, one folder per lab
└── project/       # Course project: Early Prediction of Preeclampsia
```

## Labs

| # | Lab | Topics | Tools |
|---|-----|--------|-------|
| 1 | [Foundations: ML Lifecycle and Data Preprocessing](labs/Lab1/ML_Lab1.ipynb) | The seven stages of an ML project, Colab and VS Code setup, NumPy and pandas revision, preprocessing basics | NumPy, pandas, Matplotlib, Seaborn |
| 2 | [First Classifiers with scikit-learn](labs/Lab2/Lab2_ML_Sklearn.ipynb) | Iris data exploration, stratified train/test split, Decision Tree vs. KNN, confusion matrices | scikit-learn, pandas, Matplotlib |
| 3 | [Data Preprocessing and Feature Engineering](labs/Lab3/ML_Lab3.ipynb) | Missing-value imputation, label and one-hot encoding, scaling and its effect on KNN, pipelines, correlation-based feature selection | scikit-learn, pandas |
| 5 | [Regression Models](labs/Lab5/ML_Lab5.ipynb) | California Housing, simple, multiple and polynomial regression, Ridge, Lasso and ElasticNet, alpha tuning, applied to a Saudi housing dataset | scikit-learn, pandas, Matplotlib |
| 6 | [Sentiment Analysis: Data-Centric vs. Model-Centric](labs/Lab6/ML_Lab6.ipynb) | Bag-of-words and TF-IDF review classifier, comparing many models, then cleaning noisy labels to beat them | scikit-learn |

## Project: Early Prediction of Preeclampsia

**Multi-source maternal health data, tested under adversarial conditions.** Team project with Sedra Al Jundi and Jwdee Al Imam.

Preeclampsia is a hypertensive disorder of pregnancy and a leading cause of maternal mortality. The project trains and compares 8 classifiers (Logistic Regression, Decision Tree, Random Forest, SVM, KNN, Naive Bayes, Gradient Boosting, XGBoost) on three independent clinical datasets, each with a deliberately introduced problem: class imbalance handled with SMOTE, 5% label noise, and feature drift on systolic blood pressure.

**Best result:** Random Forest, **84.7% test accuracy, AUC 0.951** on the Maternal Health Risk dataset.

| File | Description |
|------|-------------|
| [Project README](project/README.md) | Datasets, installation, phase-by-phase usage and full results |
| [Final report](project/Machine_Learning_Report.pdf) | Complete write-up of the method and findings |
| [Phase 2: EDA and preprocessing](project/notebooks/ML_Project_Phase2.ipynb) | Data exploration, cleaning, adversarial condition setup |
| [Phase 3: Baseline models](project/notebooks/ML_Project_Phase3.ipynb) | 8 classifiers, cross-validation, ROC curves |
| [Phase 4: Model-centric improvement](project/notebooks/ML_Project_Phase4.ipynb) | Hyperparameter tuning, feature selection, ensembles |
| [Phase 5: Evaluation and interpretability](project/notebooks/ML_Project_Phase5.ipynb) | Final test evaluation, feature importance, limitations |
| [Datasets](project/datasets/) | The three clinical datasets used |

## Running the notebooks

1. Open a notebook in [Google Colab](https://colab.research.google.com/) (File › Open notebook › GitHub) or clone the repo and run `jupyter lab`.
2. The labs need only scikit-learn, pandas, NumPy and Matplotlib, which Colab already has.
3. For the project, install the pinned versions with `pip install -r project/requirements.txt`.
