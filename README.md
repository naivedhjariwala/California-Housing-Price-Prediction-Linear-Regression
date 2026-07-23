# 🏠 California Housing Price Prediction using Linear Regression

A Machine Learning project that predicts California housing prices using **Linear Regression** and the **California Housing Dataset** from Scikit-learn.

---

## 📌 Project Overview

This project demonstrates the complete workflow of a Machine Learning regression problem.

The project includes:

- Data Loading
- Exploratory Data Analysis (EDA)
- Data Visualization
- Train-Test Split
- Linear Regression Model
- Model Evaluation
- Residual Analysis

---

## 🎯 Objectives

- Understand the California Housing Dataset
- Build a Linear Regression model
- Predict house prices
- Evaluate model performance
- Understand residual analysis

---

## 📂 Dataset

**Source**

```python
from sklearn.datasets import fetch_california_housing
```

The dataset contains information about California housing districts.

### Features

| Feature | Description |
|---------|-------------|
| MedInc | Median Income |
| HouseAge | Median House Age |
| AveRooms | Average Rooms |
| AveBedrms | Average Bedrooms |
| Population | Population |
| AveOccup | Average Occupancy |
| Latitude | Latitude |
| Longitude | Longitude |

### Target

**MedHouseVal** → Median House Value

---

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📊 Machine Learning Workflow

```
Load Dataset
      ↓
EDA
      ↓
Train-Test Split
      ↓
Linear Regression
      ↓
Prediction
      ↓
Model Evaluation
      ↓
Residual Analysis
```

---

## 📈 Model Performance

| Metric | Value |
|---------|--------|
| R² Score | **0.5958** |
| MAE | **0.5272** |
| MSE | **0.5306** |
| RMSE | **0.7284** |

### Interpretation

- The model explains **59.6%** of the variance in house prices.
- MAE indicates an average prediction error of **0.53**.
- RMSE penalizes larger errors and is **0.73**.
- The model provides a good baseline for future regression models.

---

## 📷 Visualization

### Residual Distribution

The residual distribution shows how prediction errors are distributed around zero.

<p align="center">
    <img src="images/residual_distribution.png" width="700">
</p>

---

## 📁 Project Structure

```
California-Housing-Price-Prediction-Linear-Regression/
│
├── notebook/
│   └── California_Housing_Linear_Regression.ipynb
│
├── images/
│   └── residual_distribution.png
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

## 🚀 Future Improvements

- Polynomial Regression
- Decision Tree Regressor
- Random Forest Regressor
- XGBoost
- Hyperparameter Tuning

---

## ▶️ Installation

Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/California-Housing-Price-Prediction-Linear-Regression.git
```

Move into the project directory

```bash
cd California-Housing-Price-Prediction-Linear-Regression
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

---

## 📚 Key Learnings

Through this project I learned:

- Linear Regression
- Train-Test Split
- Model Evaluation
- R² Score
- MAE
- MSE
- RMSE
- Residual Analysis

---

## 👨‍💻 Author

**Naivedh Jariwala**

⭐ If you found this project useful, consider giving it a star.
