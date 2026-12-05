# Logistic Regression – Hearing Test Classification

A machine learning classification project that predicts hearing test outcomes using Logistic Regression based on age and physical score.

## 📌 Overview

This project applies **Logistic Regression** to classify hearing test results using two input features: age and physical score.

The objective is to identify patterns in the dataset and build a classification model capable of predicting whether an individual passes or fails the hearing test.

The project follows a structured machine learning workflow, including exploratory data analysis, data cleaning, feature preparation, pipeline construction, hyperparameter optimization, and model evaluation.

## 🎯 Project Objectives

- Explore the relationship between age, physical score, and hearing test outcomes.
- Analyze feature distributions and class balance.
- Identify and handle duplicate records and selected observations.
- Prepare input features for classification.
- Build a Logistic Regression model using a Scikit-learn pipeline.
- Optimize model configuration through GridSearchCV.
- Evaluate classification performance using multiple metrics and visualizations.

## 📊 Dataset Overview

The project uses the **Hearing Test Dataset**, which contains information about individuals and their corresponding hearing test results.

| Feature | Description |
|---|---|
| age | Age of the individual |
| physical_score | Physical score associated with the hearing test |
| test_result | Hearing test outcome (Target Variable) |

**Dataset Information:**

- Initial Records: 5,000
- Total Columns: 3
- Input Features: 2
- Target Variable: `test_result`
- Duplicate Records: 1,470
- Missing Values: None

## 🔍 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the dataset structure, feature distributions, and relationships between variables.

The analysis includes:

- Dataset dimensions and column inspection.
- Duplicate and missing value detection.
- Statistical summaries of numerical features.
- Class distribution analysis of the target variable.
- Histograms for numerical feature distributions.
- Box plots to investigate relationships between age, physical score, and test results.
- Three-dimensional scatter plot to visualize feature relationships.
- Correlation heatmap to examine relationships between numerical variables.

## ⚙️ Data Preprocessing

Several preprocessing operations were performed to prepare the dataset for model training.

1. **Duplicate Removal:** Removed 1,470 duplicate records from the original dataset.
2. **Missing Value Inspection:** Verified that the dataset contained no missing values.
3. **Data Type Conversion:** Converted the `age` feature to an integer data type.
4. **Observation Filtering:** Removed records with a physical score of zero and applied additional class-specific filtering conditions based on age and physical score.
5. **Feature and Target Separation:** Selected `age` and `physical_score` as input features and `test_result` as the target variable.
6. **Train-Test Split:** Divided the dataset into training and testing sets using an 85/15 split.

## 🤖 Model Development

A **Logistic Regression** classifier was implemented using Scikit-learn.

To organize preprocessing and model training into a consistent workflow, a Pipeline was constructed.

### Pipeline Architecture

The pipeline consists of two main stages:

1. **StandardScaler:** Standardizes input features before model training.
2. **LogisticRegression:** Performs binary classification based on the prepared features.

### Model Configuration

| Parameter | Value |
|---|---|
| Algorithm | Logistic Regression |
| Scaling Method | StandardScaler |
| Regularization | L2 |
| Maximum Iterations | 300,000 |
| Random State | 101 |
| Test Size | 15% |
| Cross-Validation | 10-Fold |

## 🔧 Hyperparameter Optimization

GridSearchCV was used to evaluate different solver configurations and identify the most suitable option for the Logistic Regression model.

**Search Configuration:**

| Parameter | Value |
|---|---|
| Optimization Method | GridSearchCV |
| Cross-Validation | 10-Fold |
| Scoring Metric | Accuracy |
| Solver Options | lbfgs, liblinear, saga |

**Best Parameters:**

| Parameter | Selected Value |
|---|---|
| Solver | `lbfgs` |

The selected configuration was used to generate predictions on the test dataset.

## 📈 Model Evaluation

The trained model was evaluated using several classification metrics to assess its predictive performance.

### Classification Report

| Metric | Class 0 | Class 1 |
|---|---:|---:|
| Precision | 0.93 | 0.91 |
| Recall | 0.90 | 0.93 |
| F1-Score | 0.91 | 0.92 |
| Support | 257 | 267 |

**Overall Accuracy: 92%**

### Evaluation Visualizations

The following visualizations were generated to provide a deeper understanding of model performance:

- **Confusion Matrix:** Evaluates correct and incorrect classifications for both classes.
- **Precision-Recall Curve:** Illustrates the relationship between precision and recall across different classification thresholds.
- **ROC Curve:** Visualizes the model's ability to distinguish between the two target classes.

## 🛠️ Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Manipulation |
| NumPy | Numerical Computing |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Preprocessing, Pipeline, Model Training, Optimization & Evaluation |
| Jupyter Notebook | Development Environment |

## 💡 Key Takeaways

- Logistic Regression provides an effective approach for binary classification problems.
- Age and physical score are used as the primary predictors of hearing test outcomes.
- StandardScaler helps standardize the input features before classification.
- Pipeline provides a structured approach to combining preprocessing and model training.
- GridSearchCV helps identify a suitable solver through cross-validation.
- The final model achieved 92% accuracy on the test dataset.

## 🏁 Conclusion

This project demonstrates the application of Logistic Regression to a binary classification problem involving hearing test outcomes.

By combining exploratory data analysis, data preprocessing, feature scaling, pipeline construction, and hyperparameter optimization, the model achieved an overall accuracy of 92%.

The project highlights the importance of preprocessing, model configuration, and evaluation techniques in developing reliable machine learning classification models.
