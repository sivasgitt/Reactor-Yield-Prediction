# 🚀 Reactor Yield Prediction using Machine Learning

Predicting the **overall yield of Product B** in a continuous flow chemical reactor using Machine Learning Regression techniques and feature engineering.

---

## 📌 Project Overview

This project focuses on building a regression model capable of accurately predicting the **overall yield** of Product B based on historical chemical reactor operating conditions.

The workflow includes data analysis, feature engineering, model comparison, and final model deployment to generate predictions on unseen data.

---

## 🎯 Problem Statement

Develop a Machine Learning Regression model to predict the **overall yield of Product B** in a continuous flow chemical reactor using historical plant data.

---

## 🧠 Machine Learning Type

- Supervised Learning
- Regression

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- XGBoost
- Jupyter Notebook
- Joblib

---

## 📂 Project Structure

```
Reactor-Yield-Prediction/
│
├── data/
│   ├── train_dataset.csv
│   └── test_dataset.csv
│
├── models/
│   └── final_model.pkl
│
├── notebooks/
│   ├── 01_Data_Understanding.ipynb
│   ├── 02_Model_Building.ipynb
│   ├── 03_Feature_Engineering.ipynb
│   └── 04_Final_Model.ipynb
│
├── outputs/
│   ├── feature_importance.png
│   └── submission.csv
│
├── .gitignore 
└── README.md
```

---

## 📊 Dataset Features

### Input Features

- Flow Rate (L/min)
- Concentration (mol/L)
- Inlet Temperature (K)
- Reactor Length (m)
- Jacket Temperature (K)

### Target Variable

- Overall Yield

---

## ⚙️ Feature Engineering

The following engineered features were created to improve model performance:

- Temperature Difference
- Residence Time
- Feed Rate
- Temperature × Concentration
- Flow Rate × Temperature
- Temperature / Flow Rate Ratio
- Reaction Intensity

---

## 🤖 Machine Learning Models

The following regression algorithms were trained and compared:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- XGBoost Regressor
- Extra Trees Regressor ✅ (Best Model)

---

## 📈 Final Model Performance

| Metric | Score |
|---------|-------|
| RMSE | **18.2375** |
| MAE | **13.2632** |
| R² Score | **0.8108** |

The **Extra Trees Regressor** achieved the best performance after applying feature engineering.

---

## 📉 Feature Importance

The trained model identified the following as the most influential features:

1. Inlet Temperature
2. Jacket Temperature
3. Residence Time
4. Temperature Difference
5. Reaction Intensity

Feature importance visualization:

![Feature Importance](outputs/feature_importance.png)

---

## 🚀 How to Run

### Clone the Repository

```bash
git clone https://github.com/your-username/Reactor-Yield-Prediction.git
```

### Navigate to the Project

```bash
cd Reactor-Yield-Prediction
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Run the notebooks in the following order:

1. 01_Data_Understanding.ipynb
2. 02_Model_Building.ipynb
3. 03_Feature_Engineering.ipynb
4. 04_Final_Model.ipynb

---

## 📦 Output

The project generates:

- Trained Machine Learning Model (`models/final_model.pkl`)
- Test Predictions (`outputs/submission.csv`)
- Feature Importance Visualization (`outputs/feature_importance.png`)

---

## 🔮 Future Improvements

- Hyperparameter Optimization using GridSearchCV
- Cross-Validation
- SHAP Explainability
- Model Deployment using Flask/FastAPI
- Interactive Prediction Dashboard

---

## 👨‍💻 Author

**Sivasakthi**

Computer Science Student

---

⭐ If you found this project useful, consider giving it a star.