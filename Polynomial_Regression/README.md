# Polynomial Regression – Advertising Sales Prediction

A machine learning project that applies Polynomial Regression to predict product sales based on advertising expenditure across different marketing channels.

## 📌 Overview

This project explores the relationship between advertising investments and product sales using **Polynomial Regression**.

The model uses advertising expenditure across three channels — TV, Radio, and Newspaper — to predict sales. By introducing polynomial features, the model can capture nonlinear relationships and interactions between the input variables.

The project follows a complete machine learning workflow, including exploratory data analysis, feature engineering, data preprocessing, model training, and performance evaluation.

## 🎯 Project Objectives

- Analyze the relationship between advertising expenditure and sales.
- Explore the distribution and correlation of dataset features.
- Generate polynomial features to capture nonlinear patterns.
- Apply feature scaling to improve model consistency.
- Train and evaluate a Polynomial Regression model.
- Measure predictive performance using standard regression metrics.

## 📊 Dataset Overview

The project uses the **Advertising Dataset**, containing information about advertising expenditure and corresponding product sales.

| Feature | Description |
|---|---|
| TV | Advertising expenditure on TV |
| Radio | Advertising expenditure on Radio |
| Newspaper | Advertising expenditure on Newspaper |
| Sales | Product sales (Target Variable) |

**Dataset Information:**

- Total Records: 200
- Total Columns: 4
- Input Features: 3
- Target Variable: `sales`
- Missing Values: None
- Duplicate Records: None

## 🔍 Exploratory Data Analysis (EDA)

Several exploratory data analysis techniques were applied to better understand the dataset and identify relationships between advertising channels and sales.

The analysis includes:

- Dataset structure and statistical summaries.
- Missing value and duplicate record inspection.
- Scatter plots for advertising expenditure versus sales.
- Sales distribution analysis using histograms and KDE.
- Feature distribution visualization.
- Correlation heatmap to examine relationships between variables.

## ⚙️ Data Preprocessing & Feature Engineering

The following preprocessing steps were performed before model training:

1. **Feature and Target Separation:** The `sales` column was selected as the target variable, while the remaining columns were used as input features.
2. **Polynomial Feature Generation:** `PolynomialFeatures` was applied with a degree of 2 to generate additional features, including squared terms and interaction terms.
3. **Train-Test Split:** The dataset was divided into training and testing sets using an 80/20 split.
4. **Feature Scaling:** `StandardScaler` was used to standardize the features. The scaler was fitted on the training data and then applied to the test data.

The polynomial transformation expanded the original three input features into nine features.

## 🤖 Model Development

A **Polynomial Regression** model was implemented using Scikit-learn.

The model was developed through the following steps:

- Generate second-degree polynomial features.
- Split the transformed dataset into training and testing sets.
- Standardize the input features.
- Initialize a Linear Regression estimator.
- Train the model using the training dataset.
- Generate predictions on unseen test data.

**Model Configuration:**

| Parameter | Value |
|---|---|
| Model | Polynomial Regression |
| Base Estimator | Linear Regression |
| Polynomial Degree | 2 |
| Include Bias | False |
| Test Size | 20% |
| Random State | 101 |
| Scaling Method | StandardScaler |

## 📈 Model Evaluation

The trained model was evaluated using four standard regression metrics.

### Performance Results

| Evaluation Metric | Score |
|---|---:|
| Mean Absolute Error (MAE) | 0.4431 |
| Mean Squared Error (MSE) | 0.3375 |
| Root Mean Squared Error (RMSE) | 0.5809 |
| R² Score | **0.9886** |

The model achieved an R² score of approximately **98.86%** on the test dataset, indicating a strong fit between predicted and actual sales values.

### Visualization

The following visualizations were created to assess model performance:

- **Actual vs. Predicted Sales:** Compares actual sales values with model predictions using a reference line for perfect predictions.
- **Residual Distribution:** Examines the distribution of prediction errors to understand the model's behavior.

## 🛠️ Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Manipulation |
| NumPy | Numerical Computing |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Feature Engineering, Scaling, Model Training & Evaluation |
| Jupyter Notebook | Development Environment |

## 💡 Key Takeaways

- Polynomial feature engineering can help capture nonlinear relationships in regression problems.
- Second-degree polynomial features allow the model to consider both squared terms and interactions between advertising channels.
- Standardization provides a consistent scale for the transformed features.
- The model achieved strong predictive performance, with an R² score of 0.9886.
- Actual-versus-predicted and residual plots provide additional insight into prediction quality.

## 🏁 Conclusion

This project demonstrates how Polynomial Regression can be applied to an advertising sales prediction problem.

By combining exploratory data analysis, polynomial feature engineering, feature scaling, and Linear Regression, the model achieved strong results on the test dataset.

The project highlights the importance of feature engineering in improving regression models and understanding relationships between input variables and target values.
