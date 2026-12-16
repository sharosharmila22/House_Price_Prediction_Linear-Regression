# 🏠 House Price Prediction Using Machine Learning

## 📌 Project Overview

The **House Price Prediction** project is a Machine Learning-based regression project designed to predict house prices using various property-related features.

The project focuses on understanding the dataset, performing data preprocessing, conducting Exploratory Data Analysis (EDA), identifying important features, training machine learning models, and evaluating their prediction performance.

This project demonstrates practical knowledge of Python, data analysis, data preprocessing, feature scaling, regression algorithms, and hyperparameter tuning.

## 🎯 Objectives

- Understand and analyze the house price dataset.
- Identify the target variable and independent features.
- Handle missing values and duplicate records.
- Detect and analyze outliers.
- Perform Exploratory Data Analysis (EDA).
- Understand relationships between property features and house prices.
- Apply machine learning regression algorithms.
- Perform feature scaling where required.
- Optimize model parameters using GridSearchCV.
- Evaluate model performance using appropriate regression metrics.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Numerical computations |
| Pandas | Data manipulation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning |
| Jupyter Notebook | Interactive development |
| VS Code | Code editor |

## 📂 Project Structure

```text
House_Price_Prediction/
│
├── house_price_prediction_dataset.csv
│
├── House_Price_Prediction.ipynb
│
├── README.md
│
└── requirements.txt
```

*Note: Update the dataset filename in this structure if your actual filename contains a space.*

## 📊 Dataset Description

The project uses a house price prediction dataset containing property-related information.

The dataset is used to understand how different property characteristics influence house prices.

The target variable is:

- **House Price:** The continuous numerical value that the model aims to predict.

The remaining relevant dataset columns are used as independent features for prediction.

## ⚙️ Project Implementation

### Part 1 – Dataset Understanding
- Imported the dataset using Pandas.
- Displayed the first five records.
- Checked dataset shape and dimensions.
- Examined column names and data types.
- Identified the target variable.

### Part 2 – Data Preprocessing
- Checked for missing values.
- Identified duplicate records.
- Examined unusual values and outliers.
- Performed necessary data cleaning.
- Prepared the dataset for machine learning.

### Part 3 – Exploratory Data Analysis (EDA)
- Analyzed the distribution of house prices.
- Examined relationships between numerical features.
- Identified important patterns in the dataset.
- Used visualizations to understand feature relationships.

### Part 4 – Feature Engineering and Scaling
- Separated independent variables (X) and the target variable (y).
- Prepared training and testing datasets.
- Applied feature scaling using StandardScaler where required.

### Part 5 – Machine Learning Model
- Explored machine learning regression techniques.
- Implemented a Support Vector Regression (SVR) approach for continuous house price prediction.
- Used a pipeline to combine feature scaling and the regression model.

### Part 6 – Hyperparameter Tuning
- Implemented GridSearchCV.
- Explored different values of model hyperparameters.
- Used cross-validation to identify suitable parameter combinations.
- Selected the best-performing model configuration.

### Part 7 – Model Evaluation
- Generated predictions using the trained model.
- Evaluated prediction performance using regression metrics.
- Compared actual and predicted house prices.

## 🤖 Machine Learning Algorithm

### Support Vector Regression (SVR)

Support Vector Regression is a supervised machine learning algorithm used for predicting continuous numerical values.

In this project, SVR with an RBF (Radial Basis Function) kernel is used to model potentially nonlinear relationships between property features and house prices.

### Feature Scaling

StandardScaler is used to standardize numerical features before applying SVR.

### Hyperparameter Optimization

GridSearchCV is used to find suitable hyperparameters.

Parameters explored:

- C: Regularization parameter.
- Gamma: Controls the influence of individual training samples.
- Kernel: RBF (Radial Basis Function).

## 📈 Model Evaluation

The regression model can be evaluated using the following metrics:

| Metric | Purpose |
|---|---|
| MAE | Measures average absolute prediction error |
| MSE | Measures average squared prediction error |
| RMSE | Measures the square root of average squared error |
| R² Score | Measures how well the model explains variations in house prices |

*Add your actual evaluation scores after running the final regression model.*

## 📁 Project Outputs

- `House_Price_Prediction.ipynb` – Complete project implementation.
- `house_price_prediction_dataset.csv` – Original dataset.
- `requirements.txt` – Required Python libraries.

## 🚀 How to Run the Project

**Step 1: Clone the repository**

```bash
git clone <your-github-repository-url>
```

**Step 2: Navigate to the project folder**

```bash
cd House_Price_Prediction
```

**Step 3: Install the required libraries**

```bash
pip install -r requirements.txt
```

**Step 4: Open Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5: Open the notebook**

Open `House_Price_Prediction.ipynb` and execute the cells sequentially.

Alternatively, open the notebook directly in VS Code.

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Python programming for data science.
- Data loading and preprocessing.
- Exploratory Data Analysis (EDA).
- Data visualization.
- Feature selection and feature scaling.
- Supervised machine learning.
- Support Vector Regression.
- Machine learning pipelines.
- Hyperparameter tuning using GridSearchCV.
- Model evaluation and prediction.

## 🔮 Future Improvements

- Experiment with Random Forest Regression.
- Explore Decision Tree Regression.
- Compare multiple regression algorithms.
- Improve prediction accuracy through feature engineering.
- Develop an interactive house price prediction application using Streamlit.

## 👩‍💻 Author

**Sharmila B.**

B.Tech – Artificial Intelligence and Data Science

---

⭐ If you find this project useful, feel free to explore the repository and provide feedback.

**Project Type:** Machine Learning | Regression | Python | Data Science
