# -Startup-Profit-Analysis
SQL, Python and Machine Learning
# 💰 Startup Profit Analysis Using Multiple Linear Regression

## 📌 Project Overview

This project focuses on analyzing the relationship between startup expenditures and business profitability using SQL, Python, and Power BI.

The primary objective is to understand how Research & Development, Administration, and Marketing expenditures influence startup profits.

A Multiple Linear Regression model was developed to predict profitability based on different expenditure categories and support data-driven business decisions.

## 🎯 Project Objectives

- Analyze startup expenditure patterns.
- Understand the relationship between spending and profit.
- Identify the strongest factors influencing profitability.
- Perform exploratory data analysis using SQL.
- Develop a Multiple Linear Regression model using Python.
- Evaluate model performance.
- Create an interactive Power BI dashboard.
- Generate profit prediction scenarios.

## 🛠️ Tools & Technologies

**Database:**
- MySQL
- SQL

**Programming & Analysis:**
- Python
- Pandas
- NumPy

**Machine Learning:**
- Scikit-learn
- Multiple Linear Regression

**Visualization:**
- Microsoft Power BI

## 📂 Dataset Information

- Total Records: 50 startup observations.
- Total Features: 5.

### Dataset Variables

| Variable | Description |
|---|---|
| R&D Spend | Research and Development expenditure |
| Administration | Administrative expenditure |
| Marketing Spend | Marketing and advertising expenditure |
| State | Startup geographical location |
| Profit | Startup profitability (Target Variable) |

## 🔍 Project Methodology

### 1. Data Exploration Using SQL

- Retrieved startup records.
- Checked dataset structure.
- Checked for missing values.
- Calculated descriptive statistics.
- Analyzed profit distribution by state.
- Compared expenditure patterns.
- Examined correlations between spending and profit.

### 2. Data Analysis Using Python

- Imported and processed the dataset using Pandas.
- Used NumPy for numerical operations.
- Prepared independent and dependent variables.
- Selected R&D, Administration, and Marketing expenditures as model inputs.

### 3. Machine Learning Model

Implemented Multiple Linear Regression using Scikit-learn.

- Training Data: 80%
- Testing Data: 20%
- Algorithm: LinearRegression

### 4. Model Evaluation

Evaluated the model using standard regression metrics.

| Evaluation Metric | Result |
|---|---:|
| R² Score | 0.9001 |
| MAE | 6,979.15 |
| RMSE | 8,995.91 |

## 📈 Regression Model

The fitted regression equation is:

Profit = 54,071.8757

+ 0.8038 × R&D Spend

- 0.0679 × Administration

+ 0.0312 × Marketing Spend

### Model Interpretation

- R&D expenditure has the strongest positive coefficient.
- Administration has a negative coefficient in the fitted model.
- Marketing has a smaller positive coefficient.

These are model-based relationships and should not be interpreted as proof of causation.

## 📊 Dashboard Preview

![Startup Profit Analysis Dashboard](Dashboard/Profit_Dashboard.png)

## 💡 Key Business Insights

- R&D spending demonstrated the strongest positive relationship with profit in the fitted model.
- Administrative expenditure had a negative coefficient.
- Marketing expenditure had a smaller positive coefficient.
- Regression analysis provides a way to estimate potential profits under different spending scenarios.

## 🎯 Business Recommendations

- Prioritize research and development investments based on business objectives.
- Monitor administrative expenditure.
- Evaluate marketing investments using measurable performance indicators.
- Use predictive analysis to compare alternative spending scenarios.
- Validate model predictions against additional data before using them for major financial decisions.

## 📚 Project Deliverables

- Profit analysis dashboard screenshot.
- Project report.
- Project presentation.

## 👩‍💻 Author

**Almas Nisha J.**

B.Sc. Information Technology Graduate | Data Analytics

GitHub: https://github.com/almasnisha

LinkedIn: https://linkedin.com/in/almas-nisha-j-b854a527a

---

⭐ This project demonstrates SQL-based data analysis, Python programming, predictive modeling, and business intelligence using Power BI.
