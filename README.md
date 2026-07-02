# 👨‍💼 Employee Attrition Prediction using Machine Learning

## 📌 Project Overview

Employee attrition is one of the biggest challenges faced by organizations. This project uses Machine Learning to predict whether an employee is likely to leave the company based on various personal and job-related factors. The goal is to help HR departments identify at-risk employees and make informed retention decisions.

The project covers the complete Data Science workflow, including data preprocessing, exploratory data analysis (EDA), feature engineering, model building, hyperparameter tuning, model evaluation, model deployment preparation, and an interactive prediction interface.

---

## 🎯 Objectives

- Predict employee attrition using historical HR data.
- Identify the key factors influencing employee turnover.
- Compare multiple machine learning algorithms.
- Build an interactive prediction system using Gradio.
- Save the best-performing model for future predictions.

---

## 📂 Dataset

**Dataset:** IBM HR Analytics Employee Attrition & Performance Dataset

The dataset contains employee information such as:

- Age
- Business Travel
- Department
- Education
- Job Role
- Monthly Income
- Job Satisfaction
- Work-Life Balance
- Overtime
- Years at Company
- Performance Rating
- And many more...

**Target Variable**

- Attrition
  - Yes
  - No

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Gradio

---

## 📊 Project Workflow

### 1. Data Loading
- Load the IBM HR Analytics dataset.

### 2. Data Cleaning
- Handle missing values
- Remove duplicates
- Check data types

### 3. Exploratory Data Analysis (EDA)
- Employee Attrition Distribution
- Age Distribution
- Department-wise Attrition
- Monthly Income Analysis
- Overtime Analysis
- Correlation Heatmap
- Feature Relationships

### 4. Data Preprocessing
- Label Encoding
- One-Hot Encoding
- Feature Scaling
- Train-Test Split

### 5. Model Building
The following machine learning algorithms were trained and compared:

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting

### 6. Hyperparameter Tuning
RandomizedSearchCV was used to optimize the best-performing model.

### 7. Model Evaluation
Performance metrics include:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score
- Confusion Matrix
- Classification Report

### 8. Model Saving
The final model was saved using Joblib for future predictions.

### 9. Prediction System
A Gradio interface allows users to enter employee details and predict:

- Employee Likely to Stay
- Employee Likely to Leave

The application also displays prediction probabilities.

---

## 📈 Results

✅ High prediction accuracy using the optimized Random Forest model.

The model successfully identifies employees at risk of leaving, making it useful for HR analytics and employee retention strategies.

---

## 📁 Project Structure

```
Employee-Attrition-Prediction/
│
├── Employee_Attrition.ipynb
├── employee_attrition_model.pkl
├── gradio_app.py
├── WA_Fn-UseC_-HR-Employee-Attrition.csv
├── README.md
└── requirements.txt
```

---

## 🚀 How to Run

### Clone the Repository

```bash
git clone https://github.com/your-username/Employee-Attrition-Prediction.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Notebook

Open

```
Employee_Attrition.ipynb
```

or launch the Gradio application

```bash
python gradio_app.py
```

---

## 📊 Machine Learning Pipeline

```
Dataset
    ↓
Data Cleaning
    ↓
EDA
    ↓
Feature Engineering
    ↓
Preprocessing
    ↓
Model Training
    ↓
Hyperparameter Tuning
    ↓
Model Evaluation
    ↓
Model Saving
    ↓
Gradio Prediction App
```

---

## 💡 Key Features

- End-to-end Machine Learning project
- Comprehensive Exploratory Data Analysis
- Multiple ML model comparison
- Hyperparameter tuning
- Interactive prediction system
- Model serialization using Joblib
- Clean and modular implementation
- Beginner-friendly project structure

---

## 📚 Future Improvements

- Deploy using Streamlit or Flask
- Cloud deployment (Render, Hugging Face Spaces, AWS)
- Explain predictions using SHAP or LIME
- Integrate with HR dashboards
- Add real-time employee analytics

---

## 👤 Author

**Melwin A**

Aspiring Data Scientist | Machine Learning Enthusiast

---

## ⭐ If you found this project helpful, consider giving it a Star!
