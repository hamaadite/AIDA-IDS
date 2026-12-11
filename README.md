# AIDA – Artificial Intelligence Defense Architecture

## About the Project
AIDA is a machine-learning-based Intrusion Detection System (IDS) developed using Python and the NSL-KDD dataset.

It analyses network traffic patterns and classifies traffic as either normal or an attack.

## Machine Learning Algorithms
- Random Forest
- K-Nearest Neighbors (KNN)
- Logistic Regression
- Naive Bayes
- Neural Network

## Selected Model
Neural Network (MLPClassifier).

## Detection Threshold
30% attack probability.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Joblib

## Project Files
- `AIDA_IDS_Project.ipynb` – Main project notebook.
- `AIDA_Neural_Network.pkl` – Trained model.
- `AIDA_Scaler.pkl` – Data scaler.
- `AIDA_Feature_Columns.pkl` – Feature column definitions.
- `AIDA_Threshold.pkl` – Detection threshold.

## Current Scope
AIDA is a prototype evaluated using the NSL-KDD dataset. It currently analyses records in the NSL-KDD feature format and does not capture live network traffic automatically.
