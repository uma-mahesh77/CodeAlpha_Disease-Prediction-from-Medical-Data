# CodeAlpha_Heart-Disease-Prediction-from-Medical-Data

This project focuses on predicting the likelihood of heart disease based on patient data using various classification algorithms. The analysis involves loading, exploring, and preprocessing the `heart.csv` dataset, followed by training and evaluating several classification models.

## Dataset

The project utilizes the `heart.csv` dataset, which contains various medical attributes of patients, including age, sex, chest pain type, resting blood pressure, cholesterol levels, and more, along with a target variable indicating the presence or absence of heart disease.

## Methodology

1.  **Data Loading**: The `heart.csv` dataset is loaded into a pandas DataFrame.
2.  **Exploratory Data Analysis and Preprocessing**:
    *   Initial exploration is performed to understand the data structure and identify missing values.
    *   Categorical features are identified and encoded using one-hot encoding.
    *   The data is split into training and testing sets for model development and evaluation.
3.  **Model Training and Evaluation**:
    *   Several classification models, including SVM, Logistic Regression, Random Forest, and XGBoost, are trained on the training data.
    *   The performance of each model is evaluated on the testing data using metrics such as accuracy, precision, recall, and F1-score.
4.  **Model Selection and Fine-tuning**:
    *   Based on the evaluation results, the XGBoost model is selected as the best-performing model, considering potential overfitting observed in other models like Random Forest.
    *   Hyperparameter tuning is performed on the XGBoost model using GridSearchCV to optimize its performance.
5.  **Prediction**: The tuned XGBoost model is used to make predictions on the test set.

## Results

The tuned XGBoost model achieved excellent performance in predicting heart disease, with high accuracy, precision, recall, and F1-score on the test set. The best hyperparameters for the XGBoost model were identified through the tuning process.

## Conclusion

The project successfully demonstrates the application of various classification algorithms for heart disease prediction. The tuned XGBoost model provides a robust solution for this task. Further analysis could involve exploring feature importance and deploying the model for real-world predictions.