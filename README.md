Project Overview
This project demonstrates how to build a basic classification model using the Iris dataset. The Iris dataset is a classic dataset in machine learning, containing measurements of iris flowers and their species labels.

The workflow covers the essential steps of supervised learning:

Loading the dataset from a local file path

Exploring the dataset to understand its structure

Splitting the data into training and testing sets

Training a classification model (Logistic Regression)

Evaluating the model using accuracy


What the Code Does
Import libraries: Uses pandas for data handling, scikit-learn for machine learning.

Load dataset: Reads iris.csv from your local folder (C:\Users\DELL\Desktop\DecodeLAB\iris.csv).

Inspect data: Prints the first few rows and dataset info to understand features and target labels.

Prepare features and target: Splits the dataset into X (features: sepal length, sepal width, petal length, petal width) and y (target: species).

Train/test split: Divides the data into training (80%) and testing (20%) sets.

Model training: Fits a Logistic Regression classifier on the training data.

Prediction: Uses the trained model to predict species on the test set.

Evaluation: Calculates and prints the accuracy score to measure performance.

How to Run
cd C:\Users\DELL\Desktop\DecodeLAB
python iris_classification.py


Output will show:

First 5 rows of the dataset

Dataset info

Model accuracy
