# Student Performance & Academic Risk Analysis

## Project Overview

This project analyzes student academic performance using the UCI Student Performance Dataset. It explores factors associated with students' final grades, identifies students who may be at academic risk, and develops machine learning regression models to predict final academic grades.

## Objectives

- Analyze student academic performance.
- Explore relationships between study time, absences, previous grades, and final grades.
- Identify students who may be at academic risk.
- Build and compare machine learning regression models.
- Evaluate model performance using standard regression metrics.

## Dataset

**Source:** [UCI Student Performance Dataset](https://archive.ics.uci.edu/dataset/320/student+performance)

The project combines two datasets:
- Mathematics (`student-mat.csv`)
- Portuguese (`student-por.csv`)

**Total records:** 1,044 students.

The target variable is `G3`, representing the final grade.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Data loading and integration
2. Data inspection and validation
3. Missing-value and duplicate analysis
4. Data cleaning and feature engineering
5. Exploratory Data Analysis (EDA)
6. Academic risk analysis
7. Feature selection and preprocessing
8. Train-test splitting
9. Machine learning model development
10. Model evaluation and comparison
11. Feature importance and residual analysis

## Machine Learning Models

Three regression models were developed:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

## Model Performance

| Model | MAE | MSE | RMSE | R² |
|---|---:|---:|---:|---:|
| Linear Regression | 1.02 | 3.10 | 1.76 | 0.80 |
| Decision Tree | 1.25 | 5.12 | 2.26 | 0.67 |
| Random Forest | 0.94 | 2.68 | 1.64 | 0.83 |

Random Forest achieved the best performance among the three evaluated models, with the lowest RMSE and MAE and the highest R² score.

## Key Findings

- Previous academic grades are strongly associated with final grades.
- Absences and study-time category are among the factors explored in the analysis.
- Random Forest performed better than the other evaluated models.
- Residual analysis highlighted prediction errors, particularly for some students with very low final grades.

## Important Modeling Note

The models use previous-period grades (`G1` and `G2`) as predictors. Therefore, the predictions assume that these grades are already available when the prediction is made.

Feature importance represents model reliance on features and should not be interpreted as proof of causation.

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Download the UCI Student Performance Dataset.
4. Place the dataset ZIP file where the notebook expects it, or update the dataset path.
5. Open `student_performance_analysis.ipynb` in Jupyter Notebook or Google Colab.
6. Run all cells.

## Future Improvements

- Experiment with additional regression algorithms.
- Perform hyperparameter tuning.
- Evaluate models using cross-validation.
- Explore an early-prediction model that does not use `G2`.
- Investigate prediction errors for students with very low final grades.

## Conclusion

This project demonstrates an end-to-end data analysis and machine learning workflow, from data preparation and exploratory analysis to predictive modeling and evaluation. It provides insights into student academic performance and demonstrates how machine learning can support educational data analysis.

---

**Project Type:** Exploratory Data Analysis, Academic Risk Analysis & Machine Learning Regression
