# 🏥 Health Insurance Premium Prediction

## 📌 Project Overview

Developed a **Health Insurance Premium Prediction** model to estimate insurance charges based on customer characteristics such as age, BMI, number of children, sex, smoking status, and region.

Performed data exploration, preprocessing, categorical encoding, and feature transformation to prepare the dataset for machine learning.

The dataset was divided into **70% training data and 30% testing data**.

## 🎯 Project Objectives

- Analyze health insurance customer data.
- Understand the factors influencing insurance charges.
- Build and compare three Linear Regression models.
- Evaluate model performance.
- Analyze statistical relationships using Statsmodels.
- Predict insurance charges based on customer characteristics.

## 🔄 Project Workflow

          ╭──────────────────────────╮
          │   1. Dataset Loading     │
          ╰────────────┬─────────────╯
                       ↓
          ╭──────────────────────────╮
          │    2. Data Overview      │
          ╰────────────┬─────────────╯
                       ↓
          ╭──────────────────────────╮
          │  3. Exploratory Data     │
          │       Analysis (EDA)     │
          ╰────────────┬─────────────╯
                       ↓
          ╭──────────────────────────╮
          │  4. Data Preprocessing   │
          ╰────────────┬─────────────╯
                       ↓
          ╭──────────────────────────╮
          │   5. Feature Selection   │
          ╰────────────┬─────────────╯
                       ↓
          ╭──────────────────────────╮
          │  6. Train-Test Split     │
          │         (70:30)          │
          ╰────────────┬─────────────╯
                       ↓
          ╭──────────────────────────╮
          │ 7. Linear Regression     │
          │        Models            │
          ╰────────────┬─────────────╯
                       │
             ┌─────────┼─────────┐
             ↓         ↓         ↓
       ╭──────────╮ ╭──────────╮ ╭──────────╮
       │ Model 1  │ │ Model 2  │ │ Model 3  │
       │   Age    │ │Age + BMI │ │   All    │
       │          │ │          │ │ Features │
       ╰────┬─────╯ ╰────┬─────╯ ╰────┬─────╯
            └────────────┼────────────┘
                         ↓
          ╭──────────────────────────╮
          │   8. Model Evaluation    │
          ╰────────────┬─────────────╯
                       ↓
          ╭──────────────────────────╮
          │ 9. Prediction &          │
          │       Conclusion         │
          ╰──────────────────────────╯

## 📊 Dataset Overview

The model uses the following customer characteristics:

| Feature | Description |
|---|---|
| Age | Customer age |
| BMI | Body Mass Index |
| Children | Number of children |
| Sex | Customer sex |
| Smoker | Smoking status |
| Region | Customer region |
| Charges | Health insurance charges (target variable) |

## ⚙️ Data Preprocessing

- Data exploration and inspection
- Categorical encoding
- Feature transformation
- Preparation of input features and target variable
- Train-test split (70:30)

## 🤖 Model Development

Three Linear Regression models were developed and compared using progressively larger feature sets.

### Model 1 – Age

- Input feature: Age
- R² Score: **0.097**

### Model 2 – Age + BMI

- Input features: Age and BMI
- Objective: Examine the predictive contribution of BMI along with age.

### Model 3 – All Features

- Input features:
  - Age
  - BMI
  - Number of children
  - Sex
  - Smoking status
  - Region
- Objective: Evaluate insurance charge prediction using all selected customer characteristics.

## 📈 Model Evaluation

The three models were compared to understand the predictive contribution of different customer characteristics.

**Evaluation and analysis:**
- R² Score
- Statistical relationship analysis
- Feature significance using Statsmodels

| Model | Features | R² Score |
|---|---|---|
| Model 1 | Age | 0.097 |
| Model 2 | Age + BMI | Not provided |
| Model 3 | All Features | Not provided |

## 🔍 Statistical Analysis

Used **Statsmodels** to analyze statistical relationships and the significance of customer characteristics in relation to insurance charges.

## 💡 Key Findings

- Age alone has limited predictive power.
- Additional customer characteristics provide more information for prediction.
- Demographic and lifestyle features are important to examine when estimating insurance charges.
- Comparing different feature combinations helps understand model performance.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Statsmodels
- Matplotlib
- Seaborn




