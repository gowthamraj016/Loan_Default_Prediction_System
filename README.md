# Loan Prediction System using Machine Learning

## Project Overview

The **Loan Prediction System** is a machine learning-based classification project that predicts whether a loan application is likely to be approved or rejected based on applicant information and financial details.

The project uses historical loan application data to identify patterns and evaluate different classification algorithms. It covers the complete machine learning workflow, including data preprocessing, exploratory data analysis (EDA), model training, evaluation, and comparison.

## Objectives

- Analyze historical loan applicant data.
- Clean and preprocess missing and categorical values.
- Perform Exploratory Data Analysis (EDA) to identify important patterns.
- Build classification models for loan approval prediction.
- Compare multiple machine learning algorithms.
- Select the best-performing model using evaluation metrics.

## Dataset Description

The project uses the Loan Prediction Dataset containing **614 records and 13 columns**.

### Features

| Feature | Description |
|---|---|
| Loan_ID | Unique loan identifier |
| Gender | Applicant gender |
| Married | Marital status |
| Dependents | Number of dependents |
| Education | Education qualification |
| Self_Employed | Employment status |
| ApplicantIncome | Applicant's income |
| CoapplicantIncome | Co-applicant's income |
| LoanAmount | Requested loan amount |
| Loan_Amount_Term | Loan repayment period |
| Credit_History | Credit history status |
| Property_Area | Property location |
| Loan_Status | Target variable (Y/N) |

**Target Variable:**
- `Y` – Loan Approved
- `N` – Loan Rejected

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

### 1. Data Preprocessing
- Removed the unnecessary Loan_ID column.
- Identified and handled missing values.
- Used median imputation for numerical features.
- Used most-frequent imputation for categorical features.
- Applied One-Hot Encoding to categorical variables.
- Applied Standard Scaling to numerical features.
- Divided the dataset into 80% training and 20% testing data.

### 2. Exploratory Data Analysis (EDA)

Performed data visualization and statistical analysis using:

- Loan status distribution.
- Applicant income distribution.
- Loan amount distribution.
- Loan status based on education.
- Loan status based on property area.
- Correlation heatmap.

### 3. Machine Learning Models

Three classification algorithms were implemented:

1. **Logistic Regression** – A classification algorithm used to estimate the probability of loan approval.
2. **Decision Tree Classifier** – Uses decision rules to classify loan applications.
3. **Random Forest Classifier** – Combines multiple decision trees to improve prediction performance.

### 4. Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## Model Performance

The following results were obtained on the test dataset:

| Model | Accuracy |
|---|---:|
| Logistic Regression | 86.18% |
| Random Forest | 82.11% |
| Decision Tree | 75.61% |

### Best Performing Model

**Logistic Regression**

- Accuracy: 86.18%
- Precision: 0.8400
- Recall: 0.9882
- F1-Score: 0.9081

Logistic Regression achieved the highest F1-score among the three evaluated models and was selected as the final model.

## Key Findings from EDA

- Approximately 68.73% of applications were approved, while 31.27% were rejected.
- Applicant income showed a right-skewed distribution.
- Loan amounts also showed a right-skewed distribution.
- The dataset contained missing values across seven features.
- Credit history had the highest number of missing values.
- No duplicate records were identified.

## Sample Prediction

The trained model was tested using a new applicant's information.

Example applicant:
- Gender: Male
- Married: Yes
- Education: Graduate
- Applicant Income: 5000
- Co-applicant Income: 2000
- Loan Amount: 150
- Credit History: 1.0
- Property Area: Urban

**Sample Output:** Loan Approved

## Repository Structure

```text
Loan-Prediction-System/
│
├── Loan_Default_Prediction_System.ipynb
├── README.md
└── loan_data_set.csv
```

*Note: Include the dataset file in the repository only if its license and redistribution terms permit it.*

## Future Enhancements

- Hyperparameter tuning for improved performance.
- Feature selection and engineering.
- Evaluation using cross-validation.
- Development of an interactive web application using Flask or Streamlit.
- Deployment of the trained model for demonstration purposes.
- Testing with larger datasets containing actual repayment and default outcomes.

## Conclusion

This project demonstrates the application of machine learning classification techniques to historical loan application data. By comparing Logistic Regression, Decision Tree, and Random Forest, Logistic Regression achieved the best performance with 86.18% accuracy.

The project provides practical experience in data preprocessing, exploratory analysis, classification algorithms, and model evaluation.

**Important:** This dataset predicts loan approval or rejection, not actual loan repayment default. A separate dataset with repayment outcomes is required for genuine loan default prediction.

---

**Project Type:** Machine Learning | Classification

**Status:** Completed

**Developed using:** Python and Scikit-learn
