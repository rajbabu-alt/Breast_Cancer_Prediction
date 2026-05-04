# Breast_Cancer_Prediction
Breast Cancer Classification using K-Nearest Neighbors
This project demonstrates a complete machine learning pipeline for classifying breast cancer tumors as malignant or benign. The primary objective was to implement a robust workflow using scikit-learn, focusing on data preprocessing, model selection, and hyperparameter optimization.

🚀 Project Overview
This notebook walks through an end-to-end classification task:

Dataset: Scikit-Learn's built-in Breast Cancer dataset.

Approach: Utilizing Pipeline to streamline preprocessing and modeling.

Optimization: Using GridSearchCV to systematically find the best parameters for the K-Nearest Neighbors (KNN) algorithm.

🛠 Tech Stack
Language: Python

Libraries: * pandas & numpy for data manipulation.

scikit-learn for machine learning models, preprocessing, and evaluation.

📊 Methodology
The workflow follows industry-standard practices:

Data Loading: Loading the dataset and converting it into a Pandas DataFrame.

Preprocessing: Implementing StandardScaler to normalize the data, ensuring the KNN algorithm is not biased by features with larger scales.

Pipeline Creation: Encapsulating the scaler and the classifier into a Pipeline to prevent data leakage.

Hyperparameter Tuning: Performing a 5-fold cross-validation using GridSearchCV to test various combinations of:

n_neighbors: [3, 5, 7, 9, 11]

weights: ['uniform', 'distance']

metric: ['euclidean', 'manhattan']

Evaluation: Comparing the baseline model performance against the tuned model.

📈 ResultsBy utilizing hyperparameter tuning, the model performance was optimized to achieve high accuracy on the test set.MetricAccuracyBaseline Model (Default KNN)94.737%Optimized Model (Tuned KNN)96.491%

Best Performing Parameters:

Metric: Manhattan

Neighbors: 5

Weights: Uniform
