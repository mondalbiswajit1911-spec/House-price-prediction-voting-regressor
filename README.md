# House Price Prediction using Ensemble Voting Regressor

## Project Overview
This project builds a supervised machine learning regression system to predict residential property prices based on various structural, temporal, and geographical features.

## Problem Statement
Residential property valuation is a complex task influenced by many factors. This project aims to accurately predict house prices using machine learning.

## Project Objectives
- Implement and compare three regression models: Random Forest, Gradient Boosting , and XGBoost.
- Develop an Ensemble Voting Regressor to combine the predictions of the base models.
- Evaluate and compare the performance of base models vs. the ensemble method.

## Dataset Description
The dataset contains information about house sales, including features such as:
- Price (Target)
- Bedrooms and Bathrooms
- Square Footage (Living, Lot, Above, Basement)
- Floors, Waterfront, View, Condition, Grade
- Year Built and Year Renovated
- Location (Zipcode, Latitude, Longitude)

## Technologies Used
- Python
- NumPy, Pandas
- Matplotlib, Seaborn
- Scikit-learn
- XGBoost

## Machine Learning Algorithms
- **Random Forest Regressor:** An ensemble method that uses multiple decision trees to improve prediction accuracy.
- **Gradient Boosting Regressor:** An iterative technique that builds models sequentially, each correcting the error of the previous one.
- **XGBoost Regressor:** An optimized distributed gradient boosting library designed to be highly efficient, flexible, and portable.
- **Voting Regressor:** An ensemble model that fits several regressors and averages their predictions.

## Project Workflow
1. Data Loading and Exploration (EDA).
2. Data Preprocessing (Handling missing values, outlier removal, feature engineering, and scaling).
3. Individual Model Development.
4. Model Evaluation (MAE, MSE, RMSE, R² Score).
5. Ensemble Voting Regressor implementation and evaluation.
6. Feature Importance analysis.
7. Final Conclusion.

## Ensemble Learning Explanation
Ensemble learning combines the predictions of multiple base estimators to improve generalizability and robustness. By averaging predictions, the ensemble model often produces more stable results than any single base model, as the errors of individual models are partially cancelled out.

## Model Evaluation Metrics
The models are evaluated using:
- **MAE (Mean Absolute Error):** Average absolute difference between predicted and actual values.
- **MSE (Mean Squared Error):** Average of squared differences.
- **RMSE (Root Mean Squared Error):** Square root of MSE, providing error in the same units as the price.
- **R² Score:** Coefficient of determination indicating how well the model explains the variance in the target variable.

## Key Findings
- Geographical and structural features are highly predictive of house prices.
- The Ensemble Voting Regressor provides more robust and stable predictions.

## Installation Instructions
1. Clone this repository.
2. Ensure you have Python installed.
3. Install the required dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn xgboost nbformat
   ```

## Instructions to Run the Notebook
1. Open the `House_Price_Prediction.ipynb` notebook in Jupyter or VS Code.
2. Run all cells sequentially.

## Repository Structure
- `kc_house_data.csv`: Original dataset.
- `House_Price_Prediction.ipynb`: The complete project notebook.
- `README.md`: This documentation.

## Future Improvements
- Hyperparameter tuning using Grid Search.
- Implementation of Stacking Regressors.
- Inclusion of external market trend data.
