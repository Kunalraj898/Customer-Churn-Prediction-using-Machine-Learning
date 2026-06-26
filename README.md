# Customer Churn Prediction using Machine Learning

## 📌 Overview

Customer churn is a major challenge for telecom companies, as retaining existing customers is often more cost-effective than acquiring new ones. This project focuses on predicting whether a customer is likely to churn based on demographic information, account details, and the services they use.

The project follows a complete Machine Learning workflow, starting from data preprocessing and exploratory data analysis (EDA) to model building, evaluation, and comparison. Different classification models were trained and evaluated to identify the best-performing model for churn prediction.

---

## 🎯 Project Objective

The primary objective of this project is to:

* Analyze customer data to identify patterns related to churn.
* Build Machine Learning models to predict customer churn.
* Compare multiple algorithms based on their performance.
* Select the most suitable model for future predictions.

---

## 📂 Dataset Information

The project uses the **Telco Customer Churn Dataset**, which contains customer information such as:

* Customer demographics
* Account information
* Services subscribed
* Contract details
* Payment methods
* Monthly and total charges
* Customer churn status (Target Variable)

---

## 🛠️ Technologies & Libraries

The following tools and libraries were used during the project:

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* Imbalanced-learn (SMOTE)
* Pickle

---

## ⚙️ Project Workflow

The project was completed in the following steps:

1. Imported the required Python libraries.
2. Loaded and explored the dataset.
3. Cleaned the data and handled missing values.
4. Performed Exploratory Data Analysis (EDA).
5. Encoded categorical features.
6. Split the dataset into training and testing sets.
7. Applied SMOTE to balance the dataset.
8. Trained multiple Machine Learning models.
9. Compared model performance.
10. Selected the best-performing model.
11. Saved the trained model for future use.

---

## 🤖 Machine Learning Models

The following classification algorithms were used:

* Decision Tree Classifier
* Random Forest Classifier
* XGBoost Classifier

Among these models, **Random Forest** achieved the best overall performance and was selected as the final model.

---

## 📊 Model Performance

| Metric                         | Score                   |
| ------------------------------ | ----------------------- |
| Test Accuracy                  | **77.86%**              |
| Precision                      | **58%**                 |
| Recall                         | **59%**                 |
| F1-Score                       | **58%**                 |
| Best Cross Validation Accuracy | **84% (Random Forest)** |

**Note:** Since the dataset contains an imbalanced target variable, the model was evaluated using Precision, Recall, and F1-Score in addition to Accuracy.

---

## 📁 Project Structure

```text
Customer_Churn_Prediction/
│
├── Customer_Churn_Prediction_using_ML.ipynb
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── customer_churn_model.pkl
└── README.md
```

---

## 🚀 Future Improvements

Some possible improvements for this project include:

* Hyperparameter tuning for better performance.
* Feature selection and feature engineering.
* Deployment using Streamlit or Flask.
* Building an interactive dashboard for predictions.
* Testing additional ensemble learning techniques.

---

## 💡 Conclusion

This project demonstrates a complete end-to-end Machine Learning pipeline for customer churn prediction. It includes data preprocessing, visualization, model training, performance comparison, and evaluation. After comparing multiple algorithms, the **Random Forest Classifier** delivered the best overall performance and was selected as the final prediction model.
