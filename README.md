# Task 5: Decision Trees and Random Forests

## Objective

The objective of this task is to learn and implement tree-based machine learning algorithms for classification problems using Scikit-Learn.

## Dataset

Heart Disease Dataset

The dataset contains various medical attributes used to predict whether a person has heart disease.

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn

## Steps Performed

### 1. Data Loading
- Loaded the Heart Disease dataset using Pandas.
- Checked dataset structure and basic information.

### 2. Data Preparation
- Separated features and target variable.
- Split the dataset into training and testing sets.

### 3. Decision Tree Classifier
- Trained a Decision Tree model.
- Controlled tree depth to reduce overfitting.
- Evaluated model performance using accuracy score.
- Visualized the decision tree.

### 4. Random Forest Classifier
- Trained a Random Forest model using multiple decision trees.
- Evaluated performance on the test dataset.
- Compared accuracy with the Decision Tree model.

### 5. Feature Importance Analysis
- Calculated feature importance scores.
- Visualized the most important features affecting predictions.

### 6. Cross Validation
- Applied 5-fold cross-validation.
- Computed average model accuracy for better reliability.

## Results

| Model | Accuracy |
|---------|----------|
| Decision Tree | Generated after execution |
| Random Forest | Generated after execution |

Random Forest generally provides better accuracy and reduces overfitting compared to a single Decision Tree.

## Key Concepts Learned

- Decision Trees
- Entropy
- Information Gain
- Overfitting
- Ensemble Learning
- Random Forests
- Feature Importance
- Cross Validation

## Interview Questions

### How does a Decision Tree work?
A Decision Tree splits data into branches based on feature values and makes predictions using leaf nodes.

### What is Entropy?
Entropy measures the impurity or randomness in a dataset.

### What is Information Gain?
Information Gain measures how much entropy decreases after splitting the data.

### How is Random Forest better than a single tree?
Random Forest combines multiple trees and uses voting, resulting in higher accuracy and reduced overfitting.

### What is Overfitting?
Overfitting occurs when a model learns noise from training data and performs poorly on unseen data.

### How can overfitting be prevented?
- Limiting tree depth
- Pruning
- Using Random Forests
- Cross Validation

### What is Bagging?
Bagging (Bootstrap Aggregating) creates multiple datasets from random samples and trains multiple models to improve performance.

### How do you interpret Feature Importance?
Features with higher importance contribute more to the model's predictions.

### Pros of Random Forest
- High accuracy
- Reduces overfitting
- Handles large datasets well

### Cons of Random Forest
- Slower training time
- Less interpretable than a single Decision Tree

## Author

Vijay Sanikommu

AI & ML Internship - Elevate Labs
