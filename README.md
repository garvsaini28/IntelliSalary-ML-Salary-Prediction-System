# IntelliSalary - ML Salary Prediction System

An end-to-end Machine Learning Regression project that predicts salary trends using the Glassdoor Jobs Dataset through Exploratory Data Analysis (EDA), Feature Engineering, Hypothesis Testing, and Multiple ML Models.

---

# Project Overview

This project analyzes salary data from Glassdoor job postings and builds machine learning models to predict average salaries based on several important features such as:

- Company Rating
- Company Size
- Industry
- Sector
- Location
- Founded Year
- Job Title

The project follows a complete ML pipeline from raw data preprocessing to final model evaluation and deployment readiness.

---

# Project Type

- Exploratory Data Analysis (EDA)
- Machine Learning Regression

---

# Problem Statement

Salary prediction is an important problem for both companies and job seekers.  
Organizations need to offer competitive salaries, while candidates want to understand market trends and expected compensation.

This project aims to:
- Analyze salary-related patterns from job posting data
- Identify factors affecting salaries
- Build accurate regression models for salary prediction
- Compare multiple ML algorithms and select the best-performing model

---

# Dataset

Dataset Used:
- `glassdoor_jobs.csv`

Source:
- Glassdoor Job Listings Dataset

---

# Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- NLTK
- Joblib

---

# Project Workflow

## 1. Data Cleaning & Wrangling
- Removed unnecessary columns
- Cleaned salary values
- Converted salary ranges into numerical format
- Handled missing values

## 2. Exploratory Data Analysis (EDA)
Performed:
- Salary Distribution Analysis
- Company Rating Analysis
- Industry Analysis
- Company Size Analysis
- Correlation Heatmap
- Pair Plot Analysis
- Location-Based Salary Analysis

## 3. Hypothesis Testing
Performed statistical testing on:
- Company rating impact on salary
- Industry impact on salary
- Company size impact on salary

## 4. Feature Engineering
- Missing Value Imputation
- Outlier Handling
- Feature Encoding
- Feature Scaling
- Text Preprocessing
- Feature Selection

## 5. Machine Learning Models
Implemented:
- Linear Regression
- Random Forest Regressor
- Decision Tree Regressor

## 6. Hyperparameter Tuning
Used:
- GridSearchCV
- Cross Validation

## 7. Evaluation Metrics
Models evaluated using:
- MAE
- MSE
- RMSE
- R² Score

---

# Best Performing Model

✅ Random Forest Regressor achieved the best performance with:
- Higher R² Score
- Lower prediction errors
- Better generalization capability

---

# Business Impact

This project can help:
- HR teams estimate competitive salaries
- Recruiters understand market trends
- Job seekers analyze salary expectations
- Companies optimize compensation strategies

---

# Future Scope

- Deploy using Streamlit or Flask
- Add real-time salary prediction UI
- Integrate live job APIs
- Improve NLP-based text analysis
- Add Deep Learning models

---

# Project Structure

```bash
IntelliSalary-ML-Salary-Prediction-System/
│
├── Glassdoor_project.ipynb
├── glassdoor_jobs.csv
├── requirements.txt
├── best_salary_prediction_model.pkl
├── README.md
