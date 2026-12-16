# Machine Learning Lab – 2026

**Roll Number:** 26201306

## Project Overview

This repository contains three Machine Learning experiments implemented using Python and Jupyter Notebook.

## Experiments

### 1. DS06 – Heart Disease Prediction (Easy)

**Objective:**  
To predict heart disease using Logistic Regression.

**Dataset:** Heart Disease Dataset

**Dataset Link:**  
https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset

**Features Used:**
- Age
- Maximum Heart Rate (thalach)
- ST Depression (oldpeak)

**Algorithm:** Logistic Regression

**Evaluation Metrics:**
- Confusion Matrix
- Accuracy
- Precision
- Recall
- F1-score

### 2. DS09 – Red Wine Quality Classification (Moderate)

**Objective:**  
To classify wine quality as good (quality ≥ 7) or not good using K-Nearest Neighbors.

**Dataset:** Red Wine Quality Dataset

**Dataset Link:**  
https://www.kaggle.com/datasets/uciml/red-wine-quality-cortez-et-al-2009

**Features Used:**
- All standardized input features
- Free Sulfur Dioxide / Total Sulfur Dioxide ratio

**Algorithm:** K-Nearest Neighbors (KNN)

**K Values Tested:** 3, 5, 9

**Evaluation Metric:** Macro-F1 Score

### 3. DS01 – Medical Cost Personal (Hard)

**Objective:**  
To implement Logistic Regression using Gradient Descent and compare different learning rates with Scikit-learn Logistic Regression.

**Dataset:** Medical Cost Personal Dataset (Insurance)

**Dataset Link:**  
https://www.kaggle.com/datasets/mirichoi0218/insurance

**Features:**
- Age
- Sex
- BMI
- Children
- Smoker
- Region

**Target:**  
Binary target created using charges above the training median.

**Algorithm:** Logistic Regression using Gradient Descent

**Learning Rates Tested:** 0.001, 0.01, 0.1

**Evaluation Metrics:**
- Accuracy
- Precision
- Recall
- F1-score
- Binary Cross-Entropy Loss

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
26201306/
│
├── easy.ipynb
├── moderate.ipynb
├── hard.ipynb
├── README.md
├── requirements.txt
│
├── heart.csv
├── winequality-red.csv
└── insurance.csv
```

## Installation

Install the required libraries using:

```bash
pip install -r requirements.txt
```

## How to Run

1. Open the project folder in VS Code.
2. Open Jupyter Notebook.
3. Run `easy.ipynb` for Heart Disease Prediction.
4. Run `moderate.ipynb` for Red Wine Quality Classification.
5. Run `hard.ipynb` for Medical Cost Prediction.

Run all notebook cells from top to bottom.

## Conclusion

All three experiments demonstrate different Machine Learning techniques, including Logistic Regression, KNN, and Gradient Descent. The models are evaluated using suitable performance metrics and visualizations.

**Submitted as part of the Machine Learning Lab Examination – 2026.**
