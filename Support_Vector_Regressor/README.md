# Support Vector Regression – Concrete Compressive Strength Prediction

A machine learning regression project that predicts the 28-day compressive strength of concrete using Support Vector Regression (SVR).

## 📌 Overview

This project applies **Support Vector Regression (SVR)** to predict concrete compressive strength based on the composition and properties of concrete mixtures.

The model uses nine input features, including cement, slag, fly ash, water, and aggregate quantities, to estimate the compressive strength of concrete after 28 days.

The project follows a structured machine learning workflow, covering exploratory data analysis, feature preparation, pipeline construction, hyperparameter optimization, and model evaluation.

## 🎯 Project Objectives

- Analyze the relationship between concrete mixture components and compressive strength.
- Explore feature distributions and correlations.
- Investigate the influence of cement and fly ash on concrete strength.
- Prepare input features for regression modeling.
- Implement Support Vector Regression using Scikit-learn.
- Apply feature scaling through a machine learning pipeline.
- Optimize model hyperparameters using GridSearchCV.
- Evaluate predictive performance using regression metrics.

## 📊 Dataset Overview

The project uses the **Cement Slump Dataset**, containing concrete mixture information and corresponding experimental measurements.

| Feature | Description |
|---|---|
| Cement | Cement quantity |
| Slag | Slag quantity |
| Fly_ash | Fly ash quantity |
| Water | Water quantity |
| SP | Superplasticizer quantity |
| Coarse_aggr | Coarse aggregate quantity |
| Fine_aggr | Fine aggregate quantity |
| Slump | Concrete slump measurement |
| Flow | Concrete flow measurement |
| Compressive_strength | 28-day compressive strength (Target Variable) |

**Dataset Information:**

- Total Records: 103
- Total Columns: 10
- Input Features: 9
- Target Variable: `Compressive_strength`
- Missing Values: None
- Duplicate Records: None

## 🔍 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the dataset structure, feature distributions, and relationships between concrete properties and compressive strength.

The analysis includes:

- Dataset dimensions and column inspection.
- Missing value and duplicate record detection.
- Statistical summaries of numerical features.
- Distribution analysis of compressive strength.
- Distribution analysis of cement, slag, and fly ash.
- Correlation heatmap to investigate relationships between numerical features.
- Scatter plots examining the relationship between cement, fly ash, and compressive strength.

## ⚙️ Data Preprocessing

The following preparation steps were performed before model training:

1. **Column Renaming:** Standardized column names to make them easier to reference throughout the project.
2. **Data Quality Inspection:** Checked the dataset for missing values and duplicate records.
3. **Feature and Target Separation:** Selected nine concrete mixture features as input variables and `Compressive_strength` as the target.
4. **Train-Test Split:** Divided the dataset into training and testing sets using an 82/18 split.

No additional data cleaning or record removal was performed.

## 🤖 Model Development

A **Support Vector Regressor (SVR)** was implemented using Scikit-learn.

To organize feature scaling and model training into a consistent workflow, a Pipeline was constructed.

### Pipeline Architecture

The pipeline consists of two main stages:

1. **StandardScaler:** Standardizes input features before model training.
2. **SVR:** Learns the relationship between concrete mixture properties and compressive strength.

### Model Configuration

| Parameter | Value |
|---|---|
| Algorithm | Support Vector Regression |
| Scaling Method | StandardScaler |
| Train-Test Split | 82% / 18% |
| Random State | 101 |
| Cross-Validation | 10-Fold |
| Optimization Method | GridSearchCV |
| Scoring Metric | Negative Mean Squared Error |

## 🔧 Hyperparameter Optimization

GridSearchCV was used to evaluate different SVR configurations and identify the most suitable combination of hyperparameters.

The search explored the following parameters:

| Parameter | Tested Values |
|---|---|
| Kernel | linear, rbf, poly |
| C | 0.001, 0.01, 0.1, 0.5, 1.0, 10.0 |
| Gamma | scale, auto |
| Degree | 2, 3, 4 |
| Epsilon | 0, 0.01, 0.1, 0.5, 1, 2 |

**Best Parameters:**

| Parameter | Selected Value |
|---|---|
| Kernel | `linear` |
| C | `10.0` |
| Gamma | `scale` |
| Degree | `2` |
| Epsilon | `2` |

The best configuration was selected using 10-fold cross-validation with negative mean squared error as the scoring metric.

## 📈 Model Evaluation

The optimized SVR model was evaluated on the test dataset using four standard regression metrics.

### Performance Results

| Evaluation Metric | Score |
|---|---:|
| Mean Absolute Error (MAE) | 1.7143 |
| Mean Squared Error (MSE) | 4.8682 |
| Root Mean Squared Error (RMSE) | 2.2064 |
| R² Score | **0.9284** |

The model achieved an R² score of approximately **92.84%** on the test dataset, demonstrating a strong ability to predict concrete compressive strength.

### Evaluation Visualizations

The following visualizations were generated to examine model performance:

- **Actual vs. Predicted:** Compares actual compressive strength values with model predictions, using a reference line to represent perfect predictions.
- **Residual Distribution:** Examines the distribution of prediction errors to understand the model's prediction behavior.

## 🛠️ Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Manipulation |
| NumPy | Numerical Computing |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | SVR, Pipeline, StandardScaler, GridSearchCV & Model Evaluation |
| Jupyter Notebook | Development Environment |

## 💡 Key Takeaways

- Support Vector Regression can effectively model relationships between concrete mixture properties and compressive strength.
- Feature scaling is an important part of preparing numerical features for SVR.
- Pipeline provides a structured approach to combining preprocessing and model training.
- GridSearchCV helps identify suitable hyperparameters through cross-validation.
- The optimized model achieved an R² score of 0.9284 on the test dataset.
- Actual-versus-predicted and residual distribution plots provide additional insight into prediction performance.

## 🏁 Conclusion

This project demonstrates the application of Support Vector Regression to a concrete compressive strength prediction problem.

By combining exploratory data analysis, feature scaling, pipeline construction, and hyperparameter optimization, the model achieved an R² score of approximately 92.84%.

The project highlights how machine learning regression techniques can be used to estimate concrete properties from mixture composition and experimental measurements.
