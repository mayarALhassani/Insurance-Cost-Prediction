# Insurance Cost Prediction

The final project of the **Satr Machine Learning Course**.

This project predicts medical insurance charges based on personal and demographic features.

## Dataset

The dataset was obtained from Kaggle:

- Dataset: Medical Cost Personal Dataset
- Source: Kaggle

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Load and explore the dataset.
2. Perform basic Exploratory Data Analysis (EDA).
3. Analyze numerical and categorical features.
4. Split the data into training and testing sets.
5. Encode categorical features using `OneHotEncoder` and `OrdinalEncoder`.
6. Scale numerical features using `MinMaxScaler` and `StandardScaler`.
7. Build machine learning pipelines.
8. Use `GridSearchCV` to tune preprocessing and model parameters.
9. Compare different regression models.
10. Evaluate the models using:
   - MSE
   - MAE
   - RMSE
   - R² Score
11. Select the best-performing model.

## Models

The following models were tested:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

## Results

The models were compared using RMSE, with the model achieving the lowest RMSE selected as the final model.

## How to Run

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn kagglehub
