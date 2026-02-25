<div align="center">
  <h1>🚀 Mastering Missing Data in ML</h1>
  <p><i>A complete benchmark of imputation strategies for Machine Learning</i></p>

  ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
  ![Pandas](https://img.shields.io/badge/Pandas-2C2D72?style=for-the-badge&logo=pandas&logoColor=white)
  ![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
  ![Jupyter](https://img.shields.io/badge/Jupyter-F37626.svg?style=for-the-badge&logo=Jupyter&logoColor=white)
</div>

<br>

## 📌 Project Overview
In real-world data science, datasets are rarely perfect. Missing values are a common challenge that can cause machine learning algorithms to crash or make heavily biased predictions. 

This project explores and benchmarks **three core strategies** for handling missing data using the **Melbourne Housing Dataset** and a `RandomForestRegressor`. My goal was to find the absolute best way to preserve data integrity while maximizing model accuracy.

---

## 🧠 The 3 Strategies Explored

1. 🗑️ **Approach 1: Drop Columns with Missing Values** *The simplest, but most destructive method. It leads to a massive loss of potentially useful information.*
2. 🩹 **Approach 2: Simple Imputation** *A standard approach replacing missing values with the mean of the column. Better, but ignores **why** the data was missing.*
3. 🎯 **Approach 3: Imputation with an Indicator (Advanced)** *The optimal approach. We impute the missing values but add a boolean column (`True/False`) to alert the model that the value was originally missing. This allows the AI to capture hidden patterns!*

---

## 📊 Results & Visualization
*Here is a visual comparison of the Mean Absolute Error (MAE) for each approach. As expected, providing the model with an indicator column (Approach 3) yields the most accurate predictions (the lowest error)!*

> 💡 **Visualization:**
<br>

![Graphique MAE](comparison%20of%20MAE%20by%20missing%20Value%20strategy.png)
---

## 🛠️ How to Run This Locally
1. Clone this repository: 
   ```bash
   git clone [https://github.com/achrafaky/Mastering-Missing-Data-ML.git](https://github.com/achrafaky/Mastering-Missing-Data-ML.git)git pull origin main
