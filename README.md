# 🩺 Cirrhosis Prediction using Machine Learning & Explainable AI

## 📌 Project Overview

This project was developed as **Assignment 1** during a 3-day workshop covering:

- Machine Learning (ML)
- Explainable Artificial Intelligence (XAI)
- Deep Learning and Neural Networks
- Agentic AI and AI Agents

The project focuses on applying Machine Learning algorithms to the Cirrhosis dataset and exploring Explainable AI techniques to understand model predictions and interpret feature contributions.

## 🎯 Objectives

- Perform data preprocessing and exploratory data analysis.
- Handle missing values and class imbalance.
- Build and compare multiple Machine Learning classification models.
- Evaluate model performance using appropriate classification metrics.
- Apply Explainable AI techniques to interpret model predictions.
- Explore feature effects and generate counterfactual explanations.

## 🧠 Machine Learning Models

The following classification algorithms are implemented:

1. Logistic Regression
2. Random Forest
3. XGBoost
4. K-Nearest Neighbors (KNN)
5. Support Vector Machine (SVM)
6. Decision Tree
7. Gradient Boosting

## 🔍 Explainable AI Techniques

The project incorporates the following interpretability methods:

- **SHAP:** Global and local feature contribution analysis.
- **LIME:** Local explanations for individual predictions.
- **PDP (Partial Dependence Plot):** Examines the relationship between selected features and model predictions.
- **ICE (Individual Conditional Expectation):** Explores individual-level feature effects.
- **Residual Analysis:** Examines prediction errors.
- **Feyn:** Explores symbolic modelling.
- **DiCE:** Generates counterfactual explanations.

## ⚙️ Data Preprocessing

The workflow includes:

- Missing-value imputation.
- Stratified train-test splitting.
- SMOTENC for handling class imbalance.
- One-hot encoding of categorical variables.
- Standardisation of numerical features.

The dataset's `Status` column is converted into a binary classification target:

| Status | Target |
|---|---|
| D (Death) | 1 |
| C (Censored) | 0 |
| CL (Censored) | 0 |

The `ID` and `N_Days` columns are excluded from the predictor variables.

## 📊 Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix
- Classification Report

## 🛠️ Technologies & Libraries

- Python
- Google Colab
- NumPy
- Pandas
- Scikit-learn
- Imbalanced-learn
- XGBoost
- SHAP
- LIME
- DiCE-ML
- Feyn
- Matplotlib
- Seaborn

## 🚀 How to Run

1. Open the notebook `Cirrhosis_Explainable_ML_Colab.ipynb` in Google Colab.
2. Run the installation and import cells.
3. Upload the Cirrhosis Excel dataset when prompted.
4. Execute the notebook cells.
5. Explore the model evaluation results, visualisations and explainability outputs.

## 📁 Repository Contents

```text
Cirrhosis_ML/
│
├── Cirrhosis_Explainable_ML_Colab.ipynb
└── README.md
```

The dataset can be uploaded separately when running the notebook.

## ⚠️ Important Note

This assignment formulates the dataset as a binary classification problem, distinguishing death records from censored observations. It is not a formal survival-analysis model, and its predictions should not be interpreted as individual survival probabilities.

## 👩‍💻 Acknowledgement

Developed as **Assignment 1** as part of a 3-day workshop on Machine Learning, Explainable AI, Deep Learning, Neural Networks, Agentic AI and AI Agents.

This project represents a practical exploration of Machine Learning model development, evaluation and interpretability.
