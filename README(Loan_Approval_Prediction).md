# 🏦 Loan Approval Prediction using Machine Learning

## 🎯 Objective

Predict whether a loan application will be approved or rejected based on historical applicant data using various machine learning models. The project aims to help financial institutions make data-driven decisions and minimize credit risk.

---

## 🔧 Technologies Used

- Python (Pandas, NumPy, Matplotlib, Seaborn)
- Scikit-learn (ML models, metrics, resampling)
- Jupyter Notebook

---

## 📊 Project Workflow

### 1. Data Cleaning & Preprocessing
- Handled missing values in `LoanAmount`, `Loan_Amount_Term`, and `Credit_History` using median and mean imputation.
- Dropped irrelevant column `Loan_ID`.
- Encoded categorical columns using `LabelEncoder`.
- Used 75%-25% **train-test split** for better generalization.

---

### 2. Exploratory Data Analysis (EDA)
- Visualized loan approval distribution by `Gender`, `Education`, and `Credit_History` using countplots.
- Used a correlation heatmap to find relationships between numerical variables.
- Discovered that `Credit_History` and `ApplicantIncome` significantly influence loan approval.

---

### 3. Model Building (Before Resampling)

| Model                  | Accuracy (%) |
|------------------------|--------------|
| Logistic Regression    | 77.00        |
| Decision Tree          | 73.00        |
| Random Forest          | 77.27        |
| K-Nearest Neighbors    | 71.43        |

- Models were evaluated using **accuracy score** and **classification reports**.
- Logistic Regression and Random Forest performed best initially.

---

### 4. Resampling for Imbalance (SMOTE/Resample Used)

To address imbalance in the dataset (loan approved vs. rejected), resampling was applied. Post-resampling, models improved significantly.

| Model                  | Accuracy (%) After Resampling |
|------------------------|-------------------------------|
| Logistic Regression    | 69.00                          |
| Decision Tree          | 80.09                          |
| Random Forest          | **88.15**                      |
| K-Nearest Neighbors    | 72.51                          |

- Random Forest showed the **highest boost** in performance.
- F1-scores and precision also improved, especially for the minority class.

---

### 5. Business Impact

By automating the loan approval process using machine learning, banks can:
- Improve accuracy and consistency in decisions
- Minimize manual error and processing time
- Reduce default risks with better customer profiling

---

## 📁 Dataset

Kaggle: [Loan Prediction Dataset](https://www.kaggle.com/datasets/altruistdelhite04/loan-prediction-problem-dataset)

---

## 🧠 Key Learnings

- Preprocessing and feature encoding are crucial before modeling
- Resampling imbalanced datasets significantly improves model generalization
- Ensemble methods like Random Forest outperform simpler models in real-world scenarios

---

## 👨‍💻 Author

**Suhani Thakur**  
B.Tech - Metallurgical & Materials Engineering  
Aspiring Data Analyst | Business Analytics | Machine Learning Enthusiast  
