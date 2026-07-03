# 📈 Sales Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-black)
![License](https://img.shields.io/badge/License-MIT-green)

---

# 📌 About the Project

This project was developed as part of the **CodeAlpha Data Science Internship**.

The objective of this project is to predict product sales based on advertising expenditure across different media platforms.

The machine learning model estimates future sales using advertising budgets spent on:

- 📺 TV
- 📻 Radio
- 📰 Newspaper

This project demonstrates how machine learning can help businesses optimize marketing strategies and improve decision-making.

---

# 📊 Dataset Information

Dataset contains **200 advertising records** with **4 features**.

Target Variable:

- Sales

Features:

- TV
- Radio
- Newspaper

---

# 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Joblib
- Jupyter Notebook

---

# 📈 Exploratory Data Analysis

The following visualizations were created:

- Correlation Heatmap
- TV Advertising vs Sales
- Radio Advertising vs Sales
- Newspaper Advertising vs Sales
- Actual vs Predicted Sales

---

# 🤖 Machine Learning Model

Model Used:

- Linear Regression

Workflow:

1. Data Cleaning
2. Exploratory Data Analysis
3. Correlation Analysis
4. Train-Test Split
5. Model Training
6. Prediction
7. Performance Evaluation
8. Model Saving

---

# 📊 Model Performance

| Metric | Value |
|---------|--------|
| R² Score | **89.94%** |
| MAE | **1.4608** |
| RMSE | **1.7816** |
| MSE | **3.1741** |

The model achieved strong prediction performance and demonstrated the relationship between advertising expenditure and product sales.

---

# 📷 Project Images

## Correlation Heatmap

![](Images/heatmap.png)

---

## TV Advertising vs Sales

![](Images/tv_vs_sales.png)

---

## Radio Advertising vs Sales

![](Images/radio_vs_sales.png)

---

## Newspaper Advertising vs Sales

![](Images/newspaper_vs_sales.png)

---

## Actual vs Predicted Sales

![](Images/actual_vs_predicted.png)

---

# 📂 Project Structure

```
CodeAlpha-Sales-Prediction
│
├── Images
│   ├── heatmap.png
│   ├── tv_vs_sales.png
│   ├── radio_vs_sales.png
│   ├── newspaper_vs_sales.png
│   └── actual_vs_predicted.png
│
├── Sales_Prediction.ipynb
├── Advertising.csv
├── sales_prediction_model.pkl
├── predict.py
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

---

# ▶️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/CodeAlpha-Sales-Prediction.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run prediction

```bash
python predict.py
```

---

# 🚀 Future Improvements

- Polynomial Regression
- Random Forest Regression Comparison
- Cross Validation
- Hyperparameter Tuning
- Streamlit Web Application
- Flask API Deployment

---

# 👩‍💻 Author

**Sri Lekhana**

Final Year B.Tech (Computer Science & Engineering - Data Science)

CodeAlpha Data Science Internship Project

---

⭐ If you found this project useful, consider giving it a star.