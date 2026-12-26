# Sonar Signal Classification Using K-Nearest Neighbors (KNN)

## Overview

This project focuses on classifying underwater objects as **rocks or mines** based on sonar signal measurements.

The goal is to build a machine learning classification model using the K-Nearest Neighbors (KNN) algorithm and evaluate its performance.

## Dataset

The dataset contains sonar response measurements for 60 different frequencies.

- `R` — Rock
- `M` — Mine
- 60 numerical features representing sonar signal measurements.

**Source:** [UCI Machine Learning Repository — Sonar Dataset](https://archive.ics.uci.edu/ml/datasets/Connectionist+Bench+(Sonar,+Mines+vs.+Rocks))

## Project Workflow

1. **Exploratory Data Analysis (EDA)**
   - Dataset inspection.
   - Correlation analysis.
   - Feature relationships with the target variable.

2. **Data Preprocessing**
   - Feature and target separation.
   - Train-test split (90% training, 10% testing).
   - Feature standardization using `StandardScaler`.

3. **Model Development**
   - K-Nearest Neighbors classifier.
   - Scikit-learn Pipeline combining scaling and classification.
   - Hyperparameter tuning with `GridSearchCV`.
   - Search for the optimal number of neighbors (`k`) from 1 to 29.
   - 5-fold cross-validation.

4. **Model Evaluation**
   - Accuracy.
   - Confusion Matrix.
   - Classification Report.

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```text
.
├── DATA/
│   └── sonar.all-data.csv
├── notebooks/
│   └── 02-KNN-Exercise-Solutions.ipynb
└── README.md
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/knn-sonar-classification.git
```

2. Install dependencies:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

3. Make sure the dataset is located in the `DATA/` directory.

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open the notebook and run the cells.

## Objective

Practice building machine learning pipelines, applying feature scaling, performing hyperparameter optimization with GridSearchCV, and evaluating classification models.