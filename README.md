# Customer Churn Prediction Using Machine Learning

## Devixo Solutions – AI/ML Internship Program

**Task 02: Build and Compare Machine Learning Models**

## Project Overview

This project focuses on predicting customer churn using machine learning classification algorithms. The objective is to identify customers who are likely to leave a telecommunications service by analyzing their account information, subscribed services, and billing details.

Four machine learning models were developed and compared to evaluate their prediction performance.

## Dataset

- **Dataset Name:** Telco Customer Churn
- **Source:** [Kaggle – Telco Customer Churn Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Total Records:** 7,043
- **Total Columns:** 21
- **Target Variable:** `Churn`

The dataset contains customer demographics, subscribed services, contract details, payment methods, and billing information.

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

1. **Data Loading and Exploration:** Loaded the dataset and examined its structure, columns, data types, and missing values.
2. **Data Preprocessing:** Handled missing values, checked duplicates, converted data types, and separated input features from the target variable.
3. **Feature Transformation:** Applied median and most-frequent imputation, StandardScaler, and OneHotEncoder.
4. **Train-Test Split:** Divided the dataset into 80% training data and 20% testing data using stratified sampling.
5. **Model Training:** Trained four classification algorithms.
6. **Model Evaluation:** Evaluated models using accuracy, precision, recall, F1-score, and confusion matrices.
7. **Model Comparison:** Compared model performance and training time using tables and visualizations.

## Machine Learning Models

The following algorithms were implemented:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- K-Nearest Neighbors (KNN)

## Model Evaluation Results

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 80.55% | 65.72% | 55.88% | 60.40% |
| Decision Tree | 72.89% | 48.96% | 50.53% | 49.74% |
| Random Forest | 77.79% | 60.34% | 47.59% | 53.21% |
| KNN | 76.37% | 55.27% | 57.49% | 56.36% |

## Best Model

Logistic Regression achieved the best overall performance, with an accuracy of **80.55%** and an F1-score of **60.40%**. It was selected as the best-performing model among the four evaluated algorithms.

KNN achieved the highest recall of **57.49%** and the fastest training time.

## Project Structure

```text
Task_02_AI_ML/
│
├── dataset/
│   └── dataset.csv
│
├── notebook/
│   └── Task_02.ipynb
│
├── images/
│   ├── model_comparison.png
│   ├── training_time.png
│   └── confusion_matrices/
│
├── report/
│   └── Task_02_Project_Report.pdf
│
└── README.md
```

*Note: Adjust folder and file names to match your actual GitHub repository.*

## How to Run the Project

1. Clone this repository:

```bash
git clone <your-repository-link>
```

2. Navigate to the project directory:

```bash
cd Task_02_AI_ML
```

3. Install the required libraries:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open the project notebook and run the cells sequentially.

## Future Improvements

- Perform hyperparameter tuning using GridSearchCV or RandomizedSearchCV.
- Improve model performance through feature engineering.
- Explore additional classification algorithms.
- Further improve churn detection, particularly recall.

## Author

**Iqra Irfan**  
AI/ML Intern – Devixo Solutions

## Acknowledgment

This project was completed as part of the **Devixo Solutions AI/ML Internship Program – Task 02**, focusing on machine learning model development, evaluation, and comparison.
