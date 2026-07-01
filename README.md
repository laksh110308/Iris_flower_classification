# Iris Flower Classification

## Overview
A machine learning project classifying iris flowers into 3 species (Setosa, 
Versicolor, Virginica) based on sepal/petal measurements, built as part of the 
OASIS Infobyte Data Science Internship.

## Dataset
The built-in Iris dataset from scikit-learn (150 samples, 4 features, 3 classes).

## Steps Performed
1. Exploratory Data Analysis (shape, types, nulls, statistics)
2. Data visualization (pairplot, boxplots)
3. Feature discussion
4. Train/test split (80/20)
5. Model training: Logistic Regression, K-Nearest Neighbors
6. Model evaluation: accuracy, confusion matrix, classification report
7. Best model selection

## Visualizations
![Pairplot](screenshots/pairplot.png)
![Boxplot](screenshots/boxplot.png)
![Confusion Matrix - Logistic Regression](screenshots/confusion_matrix_logreg.png)
![Confusion Matrix - KNN](screenshots/confusion_matrix_knn.png)

## Tech Stack
Python, pandas, numpy, matplotlib, seaborn, scikit-learn, Jupyter Notebook

## How to Run
1. Clone this repo
2. Create a virtual environment and install requirements:
   pip install pandas numpy matplotlib seaborn scikit-learn notebook
3. Open `Iris_Flower_Classification.ipynb` in Jupyter or VS Code and run all cells