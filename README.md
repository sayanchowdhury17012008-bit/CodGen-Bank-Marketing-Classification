# Bank Marketing Campaign – Term Deposit Subscription Prediction

## Project Overview
This project focuses on predicting whether a customer will subscribe to a term deposit based on demographic, financial, and marketing campaign-related information from a Portuguese banking institution.

It is a binary classification problem developed as part of the **CodGen Machine Learning Internship – Week 4 Final Project**.

## Objectives
- Analyze the Bank Marketing dataset.
- Perform data preprocessing and exploratory data analysis.
- Build machine learning classification pipelines.
- Compare Logistic Regression and K-Nearest Neighbors (KNN).
- Apply hyperparameter tuning using GridSearchCV.
- Evaluate model performance using classification metrics.

## Dataset
The project uses the Portuguese Bank Marketing dataset.

- **Source:** [UCI Machine Learning Repository – Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing)
- **Records:** 41,188
- **Features:** 20 (including the target variable)
- **Target Variable:** `y`
- **Problem Type:** Binary Classification

The target variable indicates whether a customer subscribed to a term deposit (`yes` or `no`).

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Joblib
- Google Colab

## Project Workflow
1. Data loading and exploration
2. Data cleaning and preprocessing
3. Categorical feature encoding using OneHotEncoder
4. Numerical feature scaling using StandardScaler
5. Pipeline construction using ColumnTransformer and Scikit-learn Pipeline
6. Model training and comparison
7. Hyperparameter tuning using GridSearchCV
8. Model evaluation and saving

## Machine Learning Models
- Logistic Regression
- K-Nearest Neighbors (KNN)

## Repository Structure

```text
CodGen-Bank-Marketing-Classification/
│
├── data/
│   └── bank-direct-marketing-campaigns.csv
│
├── notebooks/
│   └── Bank_Marketing_Classification.ipynb
│
├── models/
│   └── bank_marketing_model.pkl
│
├── results/
│   └── model_evaluation_results.md
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation

Clone the repository:

```bash
git clone <YOUR_REPOSITORY_URL>
cd CodGen-Bank-Marketing-Classification
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

## Running the Project
Open the notebook inside the `notebooks/` directory using Jupyter Notebook or Google Colab.

Ensure the dataset is available in the `data/` directory and update the notebook's dataset path if necessary.

## Results
The models were evaluated using accuracy, precision, recall, and F1-score. Hyperparameter tuning was performed using 5-fold cross-validation.

Detailed evaluation metrics are available in [`results/model_evaluation_results.md`](results/model_evaluation_results.md).

## Internship
**CodGen Machine Learning Internship – Week 4 Final Project**

## Dataset Attribution
Moro, S., Rita, P., & Cortez, P. (2014). Bank Marketing. UCI Machine Learning Repository.

Dataset license: CC BY 4.0.
