# 🍷 Wine Quality Prediction Project

## Overview
This project uses machine learning to predict the quality of red wine based on its chemical properties. I built and compared three different classification models (Random Forest, SGD, and SVC) to determine the most effective one.

## Dataset
The dataset used is the Red Wine Quality dataset from the UCI Machine Learning Repository. It contains 1,599 samples with 11 chemical features and a quality score from 0 to 10.

## Process
1.  *Exploratory Data Analysis (EDA):* Visualized the data to find key relationships, using a correlation heatmap to identify influential features like alcohol content.
2.  *Data Preprocessing:* Converted the quality score into a binary classification problem ('good' vs. 'bad') and scaled the features using StandardScaler.
3.  *Model Training:* Trained three models: Random Forest, SGD Classifier, and Support Vector Classifier (SVC).
4.  *Evaluation:* Assessed each model using accuracy and a classification report.

## Results
The Random Forest Classifier performed the best, achieving an accuracy of *93.75%* on the test data.

## How to Run
1.  Clone this repository.
2.  Install the required libraries: pip install -r requirements.txt
3.  Open and run the wine_quality_prediction.ipynb notebook in Jupyter.