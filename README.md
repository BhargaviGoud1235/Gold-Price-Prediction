# 🥇 Gold Price Prediction using Machine Learning

A Machine Learning project that predicts **Gold ETF (GLD) prices** using historical financial market data. This project demonstrates the complete machine learning workflow, including data preprocessing, exploratory data analysis (EDA), model training, evaluation, and visualization.

---

## 📌 Project Overview

The objective of this project is to build a regression model that predicts the price of Gold (GLD) based on financial indicators such as:

- 📈 SPX (S&P 500 Index)
- 🛢️ USO (United States Oil Fund)
- 🥈 SLV (Silver ETF)
- 💱 EUR/USD Exchange Rate

The project uses the **Random Forest Regressor** algorithm to make predictions.

---

## 📂 Project Structure

```
Gold-Price-Prediction/
│
├── data/
│   └── gld_price_data.csv
│
├── notebooks/
│   └── Gold_Price_Prediction.ipynb
│
├── models/
│   └── random_forest_model.pkl
│
├── images/
│   ├── correlation_heatmap.png
│   ├── feature_importance.png
│   ├── actual_vs_predicted.png
│   └── residual_plot.png
│
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

---

## 📊 Exploratory Data Analysis

The project includes several visualizations to better understand the dataset:

- Correlation Heatmap
- Feature Importance
- Actual vs Predicted Plot
- Residual Plot

---

## 🤖 Machine Learning Model

**Algorithm Used**

- Random Forest Regressor

### Workflow

1. Data Loading
2. Data Cleaning
3. Feature Engineering
4. Exploratory Data Analysis
5. Train-Test Split
6. Model Training
7. Model Evaluation
8. Model Saving

---

## 📈 Model Evaluation

The model is evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 🚀 How to Run

### Clone the repository

```bash
git clone https://github.com/BhargaviGoud1235/Gold-Price-Prediction.git
```

### Navigate to the project folder

```bash
cd Gold-Price-Prediction
```

### Install the required packages

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook inside the `notebooks` folder and run all cells.

---

## 📸 Sample Visualizations

The generated plots are available in the `images/` folder:

- Correlation Heatmap
- Feature Importance
- Actual vs Predicted
- Residual Plot

---

## 📚 Future Improvements

- Hyperparameter tuning
- Compare multiple regression models
- Deploy the model using Streamlit or Flask
- Add real-time price prediction
- Integrate live financial market data

---

## 👩‍💻 Author

**Bhargavi Pandula**

GitHub: https://github.com/BhargaviGoud1235

---

⭐ If you found this project helpful, consider giving it a star!
