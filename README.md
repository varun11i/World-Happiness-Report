## Author

**Varun Mehrotra**

World Happiness Report Regression Project
---

# World Happiness Report Prediction

This project uses machine learning regression models to predict happiness scores from the World Happiness Report dataset. The dataset is based on pooled results from Gallup World Poll surveys from 2015 to 2017 and includes economic, social, health, governance, and emotional well-being indicators.

The goal of the project is to analyze the key factors associated with happiness and build predictive models that can estimate a country's happiness score using available features.

---

## Project Overview

The World Happiness Report measures happiness and well-being across countries using several explanatory variables. This project focuses on data preprocessing, exploratory data analysis, model training, model comparison, and final prediction generation.

The project includes:

- Exploratory data analysis
- Missing value handling
- Skewness and outlier analysis
- Correlation analysis
- Feature preprocessing
- Regression model training
- Model evaluation using MSE and R-squared
- Optimized CatBoost prediction generation
- Final submission file creation

---

## Dataset

The project uses the following files:

```text
train.csv
test.csv
sample_submission.csv
submission_catboost_optimized.csv
```

### Data Description

The dataset contains country-level happiness-related variables, including indicators such as:

- Log GDP per capita
- Social support
- Healthy life expectancy
- Freedom to make life choices
- Generosity
- Perceptions of corruption
- Positive affect
- Negative affect

The target variable is the happiness score or life ladder value.

---

## Exploratory Data Analysis

The project includes several visualizations and preprocessing checks.

### Correlation Matrix

The correlation matrix shows the relationship between happiness and the main explanatory variables.

Key observations:

- Happiness has a strong positive correlation with log GDP per capita.
- Social support is also strongly associated with happiness.
- Healthy life expectancy has a positive relationship with happiness.
- Perceptions of corruption show a negative relationship with happiness.

### Variable Distributions

The project analyzes the distributions of key variables to understand skewness and spread.

Key observations:

- Log GDP per capita, social support, life expectancy, and freedom of choice tend to skew toward higher values.
- Generosity varies widely across countries.
- Corruption-related variables show skewness, reflecting governance differences.
- Positive affect is closer to normally distributed.
- Negative affect is more skewed, suggesting lower levels of negative emotion in many observations.

### Missing Value Handling

Missing values were handled based on skewness:

- For columns with low skewness, missing values were filled using the mean.
- For highly skewed columns, missing values were filled using the median.

This approach helps preserve the original distribution of the data.

### Outlier and Skewness Analysis

The project includes outlier detection and skewness analysis to better understand how extreme values may affect model training.

---

## Models Used

The following regression models were used and compared:

- Random Forest Regressor
- LightGBM Regressor
- Bayesian Ridge Regression
- CatBoost Regressor
- Optimized CatBoost Regressor

The models were compared using:

- Mean Squared Error
- R-squared score

---

## Best Model

The optimized CatBoost model achieved the best performance among the tested models.

From the project report:

```text
Training MSE for Optimized CatBoost: 0.0009575525204431175
Training R-squared for Optimized CatBoost: 0.9990347640954423
```

The optimized CatBoost model achieved the lowest Mean Squared Error and the highest R-squared score, making it the strongest model for this task.

---

## CatBoost Model Representation

The optimized CatBoost model can be represented as an additive ensemble of decision trees:

```text
ŷᵢ = Σ η · wₜ · hₜ(xᵢ) + b
```

where:

```text
T = 2000
η = 0.05
hₜ(xᵢ) = prediction of the t-th decision tree for sample xᵢ
wₜ = weight of the t-th tree
b = bias term or base model prediction
```

This structure allows CatBoost to learn complex nonlinear relationships in the happiness dataset.

---

## Visualizations

The project includes the following plots in the `plots/` folder:

```text
corr_matrix.png
dist-of-key-vars.png
dist-of-key-vars-2.png
outlier-detection.png
skewness.png
mse-plot.png
r2-plots.png
```

These plots cover:

- Correlation matrix of key happiness features
- Distribution of important variables
- Outlier detection
- Skewness analysis
- Model comparison using MSE
- Model comparison using R-squared

---

## Project Structure

```text
World-Happiness-Report/
│
├── README.md
├── Varun Mehrotra_Reg-Project-Code.ipynb
├── Varun_Mehrotra_Project_Report.pdf
│
├── train.csv
├── test.csv
├── sample_submission.csv
├── submission_catboost_optimized.csv
│
└── plots/
    ├── corr_matrix.png
    ├── dist-of-key-vars.png
    ├── dist-of-key-vars-2.png
    ├── outlier-detection.png
    ├── skewness.png
    ├── mse-plot.png
    └── r2-plots.png
```

---

## Requirements

The project uses Python and the following libraries:

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
lightgbm
catboost
jupyter
```

Install dependencies using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn lightgbm catboost jupyter
```

---

## How to Run

1. Clone the repository.

```bash
git clone https://github.com/varun11i/World-Happiness-Report.git
cd World-Happiness-Report
```

2. Install the required packages.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn lightgbm catboost jupyter
```

3. Open Jupyter Notebook.

```bash
jupyter notebook
```

4. Run the notebook.

```text
Varun Mehrotra_Reg-Project-Code.ipynb
```

The notebook performs preprocessing, visualization, model training, model comparison, and final prediction generation.

---

## Output

The final optimized CatBoost predictions are saved in:

```text
submission_catboost_optimized.csv
```

---

## Future Improvements

Possible future improvements include:

- Additional feature engineering
- Creating interaction features between economic and social indicators
- Hyperparameter tuning using Grid Search, Random Search, or Bayesian optimization
- Ensemble learning through stacking or blending
- Advanced imputation using k-NN or Iterative Imputer
- Cross-validation for more robust evaluation
- Testing additional models such as XGBoost or neural networks

---

## Notes

- The `.conda/` folder is not required and should not be uploaded to GitHub.
- The `catboost_info/` folder is generated automatically during CatBoost training and should not be uploaded.
- The notebook and CSV files are enough to reproduce the main project workflow.

---
