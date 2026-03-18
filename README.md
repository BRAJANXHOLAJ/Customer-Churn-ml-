# Customer Churn Prediction

## Project Overview

This project builds a machine learning model that predicts whether a customer will churn (leave a telecom service). The goal is to identify customers at risk of leaving so that companies can take proactive retention actions.

The project demonstrates a full machine learning pipeline, including data preprocessing, model training, evaluation, model comparison, and prediction.


## Dataset

The dataset used in this project is the **Telco Customer Churn dataset**.

Key characteristics:

* 7,000 customers
* 21 original features
* Target variable: `Churn` (Yes / No)

Example features:

* `tenure` – months with the company
* `MonthlyCharges` – monthly subscription cost
* `TotalCharges` – total amount paid
* `Contract` – contract type
* `InternetService` – internet plan type



## Project Structure

customer-churn-ml/

data/
    churn.csv

models/
    best_model.pkl
    logistic_model.pkl
    scaler.pkl
    feature_names.pkl

notebooks/
    eda.ipynb

src/
    data_preprocessing.py
    train_model.py
    train_multiple_models.py
    evaluate_model.py
    feature_importance.py
    predict.py

README.md
requirements.txt


## Machine Learning Pipeline

1. Data loading
2. Data preprocessing
3. Feature encoding
4. Train/test split
5. Feature scaling
6. Model training
7. Model evaluation
8. Model comparison
9. Feature importance analysis
10. Prediction for new customers



## Models Used

* Logistic Regression
* Random Forest
* Gradient Boosting

The models were compared using:

* Accuracy
* Precision
* Recall
* Confusion Matrix



## Model Performance

Example evaluation results for Logistic Regression:

Accuracy: ~78%
Precision: ~62%
Recall: ~51%

These results indicate the model can reasonably identify customers likely to churn, though further improvements could increase recall.



## Feature Importance

Using Random Forest, the most influential features for predicting churn include:

* Tenure
* Monthly Charges
* Total Charges
* Contract Type
* Internet Service Type

These insights can help businesses design targeted retention strategies.



## How to Run the Project

### Install dependencies


pip install -r requirements.txt


### Train the model


python src/train_model.py


### Evaluate the model


python src/evaluate_model.py


### Predict churn for a new customer


python src/predict.py




## Technologies Used

* Python
* pandas
* numpy
* scikit-learn
* matplotlib
* seaborn
* joblib



## Key Skills Demonstrated

* Data preprocessing
* Feature engineering
* Model training and evaluation
* Model comparison
* Feature importance analysis
* Machine learning pipeline design


## Author
Brajan Xholaj 
Computer Engineering student building machine learning projects to develop practical ML skills and a professional portfolio.
