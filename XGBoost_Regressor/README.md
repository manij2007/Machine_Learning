# 🚗 XGBoost Regression

### Analyzing Vehicle Data. Optimizing Models. Predicting Car Prices.

Welcome to **XGBoost_Regressor** — a Machine Learning project focused on predicting used car selling prices using the XGBoost Regression algorithm.

This project explores how different vehicle characteristics, including car age, present market price, kilometers driven, fuel type, seller type, transmission, and previous ownership, influence the final selling price.

Using Python and Scikit-learn, combined with the XGBoost framework, the project implements a complete regression workflow, including data exploration, preprocessing, feature engineering, model training, hyperparameter optimization, and performance evaluation.

The main objective is to develop an accurate predictive model capable of estimating used car prices based on their specifications and characteristics.

---

## 🎯 Project Objectives

The primary objectives of this project are to:

- Explore the relationship between vehicle characteristics and selling prices.
- Perform Exploratory Data Analysis (EDA) to understand the dataset.
- Identify patterns, distributions, and correlations between features.
- Clean the dataset by removing duplicate records.
- Engineer a new feature representing vehicle age.
- Encode categorical variables into numerical representations.
- Prepare training and testing datasets.
- Implement an XGBoost Regression model.
- Optimize model hyperparameters using RandomizedSearchCV.
- Evaluate predictive performance using regression metrics.
- Analyze actual versus predicted prices and residual distributions.

---

## 📊 Dataset Overview

The project uses the **Car Dataset**, which contains information about used vehicles, their specifications, and their selling prices.

### Dataset Summary

| Attribute | Value |
|---|---:|
| Original Records | 301 |
| Duplicate Records Removed | 2 |
| Records After Cleaning | 299 |
| Columns | 9 |
| Input Features | 7 |
| Target Variable | 1 |

*Note: The final modeling dataset contains fewer records after removing duplicate entries and high selling-price observations.*

### Dataset Features

| Feature | Description |
|---|---|
| Car_Name | Name or model of the vehicle |
| Year | Manufacturing year |
| Age | Vehicle age derived from manufacturing year |
| Selling_Price | Actual selling price of the vehicle |
| Present_Price | Current market price of the vehicle |
| Kms_Driven | Total kilometers driven |
| Fuel_Type | Vehicle fuel category |
| Seller_Type | Type of seller |
| Transmission | Transmission type |
| Owner | Number of previous owners |

**Target Variable:** `Selling_Price`

---

## 🔍 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the dataset's structure, distributions, and relationships between vehicle characteristics.

The analysis includes:

- Dataset dimensions and column inspection.
- Duplicate record identification and removal.
- Missing value detection.
- Data types and statistical summaries.
- Numerical and categorical feature analysis.
- Selling price distribution analysis.
- Identification and removal of high-price observations.
- Feature correlation analysis.

### Visualizations

- 📊 Selling Price Distribution
- 📈 Numerical Feature Histograms
- 🔥 Feature Correlation Heatmap

These visualizations help identify important patterns, understand feature relationships, and gain insights into the factors associated with used car prices.

---

## ⚙️ Data Preprocessing & Feature Engineering

Several preprocessing and feature engineering steps were implemented to prepare the dataset for model development.

**1. Data Cleaning**

- Identified and removed 2 duplicate records.
- Checked the dataset for missing values.
- Removed the `Car_Name` column.
- Excluded observations with Selling_Price greater than 30.

**2. Feature Engineering**

Created a new feature called `Age` using the following formula:

`Age = 2025 - Year`

This feature represents the vehicle's age instead of relying directly on its manufacturing year.

**3. Categorical Encoding**

- Applied `LabelEncoder` to `Seller_Type`.
- Applied `LabelEncoder` to `Transmission`.
- Used `Pandas get_dummies()` to encode the remaining categorical features.

**4. Feature & Target Separation**

- **Features (X):** Vehicle characteristics.
- **Target (y):** Selling Price.

**5. Train-Test Split**

The dataset was divided into training and testing subsets.

| Parameter | Value |
|---|---|
| Training Set | 80% |
| Testing Set | 20% |
| Random State | 101 |

---

## 🤖 Model Development

### XGBoost Regression

XGBoost (Extreme Gradient Boosting) is an optimized gradient boosting algorithm based on decision trees.

It builds an ensemble of sequential trees, where each new tree attempts to improve the predictions of the existing model.

In this project, XGBoost Regression is used to capture complex relationships between vehicle characteristics and their selling prices.

**Model Configuration:**

| Parameter | Value |
|---|---|
| Algorithm | XGBoost Regressor |
| Objective | reg:squarederror |
| Framework | XGBoost |
| Optimization | RandomizedSearchCV |
| Cross-Validation | 5-Fold |
| Search Iterations | 10 |
| Random State | 101 |

---

## 🔧 Hyperparameter Optimization

To improve model performance, `RandomizedSearchCV` was used to explore different hyperparameter combinations.

### Search Space

| Hyperparameter | Search Range |
|---|---|
| n_estimators | 100 – 149 |
| gamma | 0.00 – 0.05 |
| learning_rate | 0.03 – 0.33 |
| max_depth | 2 – 5 |
| subsample | 0.40 – 1.00 |

### Best Parameters

The following hyperparameters were selected during the optimization process:

| Hyperparameter | Best Value |
|---|---:|
| n_estimators | 118 |
| gamma | 0.0366 |
| learning_rate | 0.2779 |
| max_depth | 3 |
| subsample | 0.6143 |

The optimization process uses negative Mean Squared Error as its scoring metric to identify promising parameter configurations.

---

## 📈 Model Evaluation

The optimized XGBoost model was evaluated using four standard regression metrics.

### Evaluation Results

| Metric | Result |
|---|---:|
| MAE | 0.4231 |
| MSE | 0.4935 |
| RMSE | 0.7025 |
| R² Score | 0.9581 |

### Understanding the Metrics

- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted selling prices.
- **MSE (Mean Squared Error):** Measures the average squared prediction error.
- **RMSE (Root Mean Squared Error):** Represents the typical prediction error magnitude in the target variable's scale.
- **R² Score:** Measures how much of the variation in selling prices is explained by the model.

### Performance Visualization

The project includes two important evaluation visualizations:

**1. Actual vs. Predicted Prices**

A scatter plot comparing actual selling prices against predicted values, with a reference line representing perfect predictions.

**2. Residual Distribution**

A histogram with a KDE curve to examine the distribution of prediction errors and understand the model's residual behavior.

---

## 🛠️ Technologies & Libraries

| Technology | Purpose |
|---|---|
| 🐍 Python | Main programming language |
| 🐼 Pandas | Data manipulation and analysis |
| 🧮 NumPy | Numerical computing |
| 📊 Matplotlib | Data visualization |
| 🎨 Seaborn | Statistical data visualization |
| 🤖 Scikit-learn | Data preprocessing, model selection, and evaluation |
| 🚀 XGBoost | Gradient boosting regression |
| 📐 SciPy | Hyperparameter search distributions |
| 📓 Jupyter Notebook | Interactive development environment |

---

## 📌 Key Takeaways

This project demonstrates the application of gradient boosting techniques to a real-world vehicle price prediction problem.

Key highlights include:

- Successfully cleaned and prepared the vehicle dataset.
- Created a new vehicle age feature through feature engineering.
- Explored relationships between vehicle specifications and selling prices.
- Implemented an XGBoost Regression model.
- Applied 5-fold cross-validation through RandomizedSearchCV.
- Optimized five important model hyperparameters.
- Achieved an R² Score of approximately 95.81%.
- Obtained an RMSE of approximately 0.70.
- Evaluated prediction performance through actual-versus-predicted and residual visualizations.

The results indicate that the optimized model explains approximately 95.81% of the variation in selling prices on the test dataset.

---

## 🚀 Conclusion

This project provides practical experience in applying XGBoost Regression to a structured real-world prediction problem.

By combining exploratory data analysis, feature engineering, categorical encoding, hyperparameter optimization, and model evaluation, it demonstrates an end-to-end Machine Learning workflow.

It also highlights the effectiveness of gradient boosting algorithms in modeling complex relationships within structured datasets.

**Analyze the Market. Optimize the Model. Predict with Precision.**
