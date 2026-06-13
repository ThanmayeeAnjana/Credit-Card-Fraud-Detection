# Credit Card Fraud Detection Using Machine Learning

## Overview
This project focuses on detecting fraudulent credit card transactions using Machine Learning techniques. The objective is to classify transactions as fraudulent or legitimate based on transaction-related features.

## Dataset
The dataset contains transaction records along with customer and transaction details. The target variable is:

- `is_fraud`
  - 0 → Legitimate Transaction
  - 1 → Fraudulent Transaction

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Data Preprocessing
The following preprocessing steps were performed:

- Loaded training and testing datasets
- Converted date columns into datetime format
- Removed irrelevant columns
- Handled missing values
- Applied Label Encoding to categorical features

## Exploratory Data Analysis
Performed data analysis to:

- Understand transaction patterns
- Analyze fraud vs non-fraud distribution
- Visualize important dataset characteristics

## Machine Learning Model
The project uses a Support Vector Machine (SVM) classifier to identify fraudulent transactions.

### Steps:
1. Feature Selection
2. Data Preprocessing
3. Model Training
4. Model Prediction
5. Performance Evaluation

## Results
The trained model was evaluated on unseen test data and achieved effective fraud detection performance.

## Project Structure

```
Credit-Card-Fraud-Detection/
│
├── credit-card-fraud-detection.ipynb
├── README.md
└── dataset/
```

## Future Improvements
- Hyperparameter tuning
- Feature engineering
- Comparison with Random Forest and XGBoost
- Handling class imbalance using SMOTE

## Author
Kasi Thanmayee Anjana
