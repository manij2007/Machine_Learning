# 📈 Multiple Linear Regression

### Exploring Relationships. Predicting Performance. Understanding Data.

Welcome to **Multiple_Linear_Regression** — a Machine Learning project focused on predicting students' academic performance using Multiple Linear Regression.

This project explores how different factors, including study hours, previous academic scores, sleep duration, extracurricular activities, and practice question papers, relate to students' overall performance.

Using Python and Scikit-learn, the project follows a complete Machine Learning workflow, from data exploration and preprocessing to model training, prediction, and performance evaluation.

The main objective is to build a reliable regression model that can estimate students' Performance Index based on multiple input variables.

---

## 🎯 Project Objectives

The primary objectives of this project are to:

- Explore the relationship between student-related factors and academic performance.
- Perform Exploratory Data Analysis (EDA) to understand the dataset.
- Identify patterns, distributions, and correlations between variables.
- Clean the dataset by handling duplicate records.
- Convert categorical variables into numerical representations.
- Prepare features and target variables for model development.
- Train a Multiple Linear Regression model.
- Evaluate predictive performance using regression metrics.
- Analyze actual versus predicted values and residual distributions.

---

## 📊 Dataset Overview

The project uses the **Student Performance Dataset**, containing information about students' study habits, previous scores, and academic performance.

<text weight="semibold" size="sm">Dataset Summary</text>

| Attribute | Value |
|---|---:|
| Original Records | 10,000 |
| Duplicate Records Removed | 127 |
| Final Records | 9,873 |
| Total Columns | 6 |
| Input Features | 5 |
| Target Variable | 1 |

### Dataset Features

| Feature | Description |
|---|---|
| Hours Studied | Number of hours spent studying |
| Previous Scores | Student's previous academic scores |
| Extracurricular Activities | Participation in extracurricular activities |
| Sleep Hours | Average number of sleeping hours |
| Sample Question Papers Practiced | Number of practice question papers completed |
| Performance Index | Target variable representing student performance |

**Target Variable:** `Performance Index`

---

## 🔍 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the dataset's structure, distributions, and relationships.

The analysis includes:

- Dataset dimensions and column inspection.
- Duplicate record identification and removal.
- Missing value detection.
- Data types and statistical summaries.
- Distribution analysis of numerical variables.
- Categorical feature frequency analysis.
- Correlation analysis between numerical variables.

### Visualizations

- 📊 Performance Index Distribution
- 📈 Numerical Feature Histograms
- 🔥 Feature Correlation Heatmap

These visualizations help identify important patterns and understand the characteristics of the dataset before model development.

---

## ⚙️ Data Preprocessing

Several preprocessing steps were performed to prepare the dataset for Machine Learning.

**1. Data Cleaning**

- Identified and removed 127 duplicate records.
- Checked all columns for missing values.
- Inspected data types and statistical information.

**2. Categorical Encoding**

Applied `LabelEncoder` to convert the categorical `Extracurricular Activities` feature into numerical values.

**3. Feature & Target Separation**

- **Features (X):** Five independent variables.
- **Target (y):** Performance Index.

**4. Train-Test Split**

The dataset was divided into training and testing subsets.

| Parameter | Value |
|---|---|
| Training Set | 80% |
| Testing Set | 20% |
| Random State | 101 |

---

## 🤖 Model Development

### Multiple Linear Regression

Multiple Linear Regression is a supervised Machine Learning algorithm used to predict a continuous target variable based on multiple independent features.

In this project, the model learns the relationship between students' academic and lifestyle-related factors to estimate their Performance Index.

**Model Configuration:**

| Parameter | Value |
|---|---|
| Algorithm | Linear Regression |
| Library | Scikit-learn |
| Intercept | True |
| Training Data | 80% |
| Testing Data | 20% |

The trained model is then used to generate predictions on unseen test data.

---

## 📈 Model Evaluation

The model was evaluated using four standard regression metrics to measure prediction accuracy and overall performance.

<text weight="semibold" size="sm">Evaluation Results</text>

| Metric | Result |
|---|---:|
| MAE | 1.6436 |
| MSE | 4.2661 |
| RMSE | 2.0655 |
| R² Score | 0.9882 |

### Understanding the Metrics

- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted values.
- **MSE (Mean Squared Error):** Calculates the average squared prediction error.
- **RMSE (Root Mean Squared Error):** Represents prediction error in the original target variable's scale.
- **R² Score:** Measures how much of the target variable's variance is explained by the regression model.

<text weight="semibold" size="sm">Performance Visualization</text>

The project also includes:

- **Actual vs. Predicted Plot:** Compares actual Performance Index values with model predictions.
- **Residual Distribution:** Examines the distribution of prediction errors.

---

## 🛠️ Technologies & Libraries

| Technology | Purpose |
|---|---|
| 🐍 Python | Main programming language |
| 🐼 Pandas | Data manipulation and analysis |
| 🧮 NumPy | Numerical computing |
| 📊 Matplotlib | Data visualization |
| 🎨 Seaborn | Statistical visualization |
| 🤖 Scikit-learn | Model development and evaluation |
| 📓 Jupyter Notebook | Interactive development environment |

---

## 📌 Key Takeaways

This project demonstrates how Multiple Linear Regression can be applied to a real-world prediction problem.

Key highlights include:

- Successfully cleaned and prepared 9,873 student records.
- Explored relationships between multiple academic and lifestyle-related variables.
- Implemented a complete regression workflow.
- Achieved an R² Score of approximately 98.82%.
- Obtained an RMSE of approximately 2.07 Performance Index points.
- Evaluated prediction errors through actual-versus-predicted and residual visualizations.

The results indicate that the model explains a large proportion of the variation in the target variable on the test dataset.

---

## 🚀 Conclusion

This project provides practical experience in building and evaluating a Multiple Linear Regression model using Python.

By combining data exploration, preprocessing, model development, and performance evaluation, it demonstrates the complete workflow of a supervised regression problem.

It also highlights how multiple input variables can be used together to estimate continuous outcomes and extract meaningful insights from structured data.

**Explore the Data. Understand the Relationships. Predict with Confidence.**
