# Freelance Job Success Prediction 📊🤖

## Overview
This project focuses on **Exploratory Data Analysis (EDA)** and **Machine Learning-based prediction** of freelance job success.  
Using a synthetic freelance jobs dataset, we analyze patterns, clean data, visualize insights, and build a classification model to predict whether a freelance job posting will be successful or not.

The project is implemented entirely in **Python (Jupyter Notebook)**.

---

## Dataset
- **File:** `synthetic_freelance_jobs.csv`
- **Type:** Synthetic dataset
- **Rows:** Multiple freelance job records
- **Target Variable:** `Success` (0 = Not Successful, 1 = Successful)

### Columns Description
| Column Name | Description |
|------------|------------|
| Title | Job title |
| Category | Job category (e.g., Translation, Design, Development) |
| Budget | Project budget |
| Duration | Expected project duration |
| No_of_Applicants | Number of applicants |
| Hired | Number of freelancers hired |
| Freelancer_rating | Average freelancer rating |
| Days_of_Completion | Days taken to complete the project |
| Success | Job success status (Target variable) |

---

## Project Workflow
1. **Data Loading**
2. **Data Cleaning**
   - Handling missing values (mean/median)
   - Renaming columns for professionalism
3. **Exploratory Data Analysis (EDA)**
   - Univariate analysis
   - Bivariate analysis
   - Outlier detection (IQR method)
4. **Data Visualization**
   - Line plots
   - Box plots
   - Violin plots
   - Heatmaps
   - Pie charts
5. **Feature Engineering**
6. **Model Building**
   - Train-test split
   - Feature scaling
   - Classification model
7. **Model Evaluation**
   - Accuracy
   - Error metrics
8. **Prediction Output**
   - Success prediction
   - Success probability (`success_prob`)

---

## Technologies Used
- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Scikit-learn**
- **Jupyter Notebook**



## Machine Learning Model
- **Model Used:** Random Forest Classifier
- **Problem Type:** Binary Classification
- **Target:** `Success`

### Evaluation Metrics
- Accuracy
- Mean Absolute Error
- Mean Squared Error
- Root Mean Squared Error

---

## Results & Insights
- Higher budgets generally attract more applicants
- Freelancer ratings positively influence success
- Projects with reasonable duration and completion time tend to succeed
- Excessively long completion days negatively impact success probability

---

## How to Run the Project
1. Clone the repository
  
