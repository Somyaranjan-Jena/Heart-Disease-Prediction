# Heart Disease Prediction

This project focuses on predicting the presence of heart disease in patients based on a variety of medical parameters. Using a dataset containing 303 medical records, we explore several machine learning algorithms to determine the most effective model for classification.

## Dataset Overview

The dataset used is `heart.csv`, which includes the following features:

*   **age**: Age of the patient
*   **sex**: Gender (1 = male; 0 = female)
*   **cp**: Chest pain type (4 values)
*   **trestbps**: Resting blood pressure
*   **chol**: Serum cholestoral in mg/dl
*   **fbs**: Fasting blood sugar > 120 mg/dl
*   **restecg**: Resting electrocardiographic results (values 0, 1, 2)
*   **thalach**: Maximum heart rate achieved
*   **exang**: Exercise induced angina
*   **oldpeak**: ST depression induced by exercise relative to rest
*   **slope**: The slope of the peak exercise ST segment
*   **ca**: Number of major vessels (0-3) colored by flourosopy
*   **thal**: 3 = normal; 6 = fixed defect; 7 = reversable defect
*   **target**: Presence of heart disease (1 = disease, 0 = no disease)

## Technologies Used

*   Python 3.x
*   Pandas (Data manipulation)
*   NumPy (Numerical computation)
*   Matplotlib & Seaborn (Data visualization)
*   Scikit-Learn (Machine learning models and evaluation)

## Project Workflow

1.  **Exploratory Data Analysis (EDA)**: Understanding data distributions and correlations using visualization tools like countplots.
2.  **Data Preprocessing**: Handling feature scaling using `StandardScaler` to normalize the data for better performance of algorithms like Logistic Regression and Neural Networks.
3.  **Model Implementation**: Training and evaluating multiple classifiers:
    *   **Logistic Regression**: A baseline linear model for classification.
    *   **Decision Tree**: A non-linear model using tree paths.
    *   **Random Forest**: An ensemble method to improve accuracy and reduce overfitting.
    *   **Neural Network (MLP)**: A multi-layer perceptron for capturing complex patterns.
4.  **Evaluation**: comparing models using Accuracy scores, Classification Reports, ROC Curves, and analyzing Feature Importance.

## Results Summary

Based on the initial analysis:
*   **Logistic Regression** achieved a high baseline accuracy (approx. 85%).
*   **Random Forest** and **Neural Networks** provided competitive results, with Random Forest offering valuable insights into feature importance.
*   The most significant predictors of heart disease identified include **cp (chest pain type)**, **thalach (max heart rate)**, and **ca (number of major vessels)**.

## How to Run

1.  Ensure you have the required libraries installed:
    ```bash
    pip install numpy pandas matplotlib seaborn scikit-learn
    ```
2.  Open the `Heart_Disease_Prediction.ipynb` notebook in Google Colab, Jupyter Notebook, or VS Code.
3.  Ensure `heart.csv` is in the same directory as the notebook.
4.  Run all cells to see the complete analysis and results.
