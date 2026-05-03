# Iris-flower-classification

📌 Overview

This project focuses on classifying iris flowers into three species — Setosa, Versicolor, and Virginica — based on their physical features. It uses a machine learning algorithm to analyze patterns in the dataset and predict the species of a flower.

📊 Dataset

The dataset used in this project is the famous Iris dataset, which contains:

150 samples of iris flowers
3 classes (species):
Setosa
Versicolor
Virginica
4 features:
Sepal Length
Sepal Width
Petal Length
Petal Width
⚙️ Technologies Used
Python
NumPy
Pandas
Matplotlib (for visualization)
Scikit-learn (optional, if used)
🧠 Algorithm Used

This project implements the K-Nearest Neighbors (KNN) algorithm:

Calculates distance between data points
Finds the nearest neighbors
Classifies based on majority voting
🚀 How It Works
Load the dataset from a CSV file
Split the dataset into training and testing sets
Calculate distance between test data and training data
Find nearest neighbors (K value)
Predict the class of the test data
Evaluate accuracy
