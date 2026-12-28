🚗 Car Purchasing Price Prediction using Multiple Linear Regression

📌 Project Overview

This project focuses on predicting the Car Purchase Amount using Multiple Linear Regression, a supervised machine learning algorithm.

The model analyzes different customer-related features, such as age, gender, annual salary, credit card debt, and net worth, to predict how much a customer might spend on purchasing a car.

The main objective is to understand how multiple independent variables influence a target variable and build a machine learning model that can make predictions using real-world-style customer data.

🎯 Project Objectives

- Understand and analyze customer purchasing data.
- Perform Exploratory Data Analysis (EDA).
- Identify and handle outliers using the IQR method.
- Prepare data for machine learning.
- Implement Multiple Linear Regression using Scikit-learn.
- Evaluate model performance.
- Predict car purchasing amounts for new customer data.

📂 Dataset Information

The dataset contains customer-related information used to predict car purchasing amounts.

Input Features:

- Gender
- Age
- Annual Salary
- Credit Card Debt
- Net Worth

Target Variable:

- Car Purchase Amount

🛠️ Technologies & Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

⚙️ Project Workflow

1. Data Loading

- Imported the dataset using Pandas.
- Selected relevant columns for analysis.
- Explored the dataset structure.

2. Exploratory Data Analysis (EDA)

- Checked dataset dimensions and data types.
- Generated descriptive statistics.
- Checked missing values.
- Used boxplots to identify potential outliers.
- Analyzed feature distributions using visualizations.

3. Data Preprocessing

- Identified outliers using the Interquartile Range (IQR) method.
- Removed outliers from selected numerical columns.
- Removed the Country column because it contained only one category (USA) and did not provide useful variation.

4. Train-Test Split

Divided the dataset into training and testing sets.

- Training data: 80%
- Testing data: 20%
- Random State: 42

5. Model Building

Implemented Multiple Linear Regression using Scikit-learn.

The model learns the relationship between multiple independent variables and the target variable.

Mathematical Representation:

Car Purchase Amount = β₀ + β₁X₁ + β₂X₂ + β₃X₃ + β₄X₄ + β₅X₅

Where:

- β₀ = Intercept
- β₁ ... β₅ = Model coefficients
- X₁ ... X₅ = Input features

6. Model Evaluation

Evaluated the trained model using:

- Mean Squared Error (MSE)
- R² Score (Coefficient of Determination)

These metrics help understand prediction errors and how well the model explains the variation in the target variable.

7. Prediction on New Data

Used the trained model to predict the car purchase amount for a new customer by providing:

- Gender: 1
- Age: 42
- Annual Salary: 60,000
- Credit Card Debt: 45,000
- Net Worth: 235,000

The model generates a predicted Car Purchase Amount based on these inputs.

📊 Visualizations

The project includes:

- Boxplots for outlier detection.
- Distribution plots for numerical features.
- Scatterplots for Annual Salary vs. Car Purchase Amount.
- Scatterplots for Net Worth vs. Car Purchase Amount.
- Actual vs. predicted value analysis.

📁 Project Structure

Car-Purchasing-Price-Prediction/
│
├── Car Purchasing price prediction.ipynb
├── Car_Purchasing_Data.csv
└── README.md

🚀 How to Run This Project

1. Clone this repository:

git clone YOUR_GITHUB_REPOSITORY_URL

2. Navigate to the project directory:

cd Car-Purchasing-Price-Prediction

3. Install the required libraries:

pip install numpy pandas matplotlib seaborn scikit-learn jupyter

4. Open Jupyter Notebook:

jupyter notebook

5. Open "Car Purchasing price prediction.ipynb" and run the cells.

Note: Make sure the dataset "Car_Purchasing_Data.csv" is available in the project directory.

📚 Key Learnings

Through this project, I learned:

- How supervised machine learning works.
- How Multiple Linear Regression predicts continuous values.
- How to perform Exploratory Data Analysis.
- How to identify and handle outliers using IQR.
- How to split data into training and testing sets.
- How to train a machine learning model using Scikit-learn.
- How to evaluate predictions using MSE and R² Score.
- How to make predictions using new customer information.

🔮 Future Improvements

- Experiment with feature scaling and feature engineering.
- Compare Linear Regression with other regression algorithms.
- Perform cross-validation.
- Improve model performance through hyperparameter and feature experimentation.
- Build an interactive web application using Streamlit.

👨‍💻 About Me

I'm a BCA third-year student passionate about Artificial Intelligence and Machine Learning.

Currently, I'm building my knowledge in Python, Data Analysis, Statistics, and Machine Learning by working on practical projects.

This project is another step in my journey toward becoming an AI/ML Engineer.

I believe that every project is an opportunity to learn, experiment, analyze mistakes, and improve.

Let's connect and learn together!

- GitHub: https://github.com/buds55471-star
- LinkedIn: https://www.linkedin.com/in/mir-afjal-138504337
---

⭐ If you find this project interesting, consider giving this repository a star!
