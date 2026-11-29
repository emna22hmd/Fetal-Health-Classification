# Fetal-Health-Classification
Machine Learning-based fetal health classification using CTG data, with model evaluation, SMOTE, and LIME explainability.
Overview

This project aims to classify fetal health conditions based on Cardiotocography (CTG) examination data using machine learning techniques.

Cardiotocography is a non-invasive monitoring method used during pregnancy to record fetal heart rate and uterine contractions. Analyzing these measurements can help identify patterns associated with different fetal health conditions.

The objective is to develop and evaluate classification models capable of predicting three fetal health categories: Normal, Suspect, and Pathological.

Dataset

The dataset contains:

2,126 CTG records

21 input features extracted from cardiotocography examinations.

3 target classes representing fetal health conditions.

The features include:

Fetal heart rate baseline.

Accelerations and decelerations.

Fetal movements.

Uterine contractions.

Short-term and long-term variability.

Fetal heart rate histogram measurements.

Target variable:

1: Normal

2: Suspect

3: Pathological

Project Workflow

1. Exploratory Data Analysis (EDA)

Dataset inspection and statistical analysis.

Class distribution visualization.

Correlation matrix analysis.

Feature distribution analysis.

Outlier detection using boxplots and swarmplots.

Identification of features associated with fetal health classifications.

2. Data Preprocessing

Feature selection and target separation.

Feature standardization using StandardScaler.

Class imbalance analysis.

Application of SMOTE (Synthetic Minority Over-sampling Technique) to balance the target classes.

3. Machine Learning Models

Several classification algorithms were implemented and compared:

Logistic Regression

Decision Tree

Random Forest

Support Vector Classifier (SVC)

6. Explainable AI

LIME (Local Interpretable Model-Agnostic Explanations) was used to interpret individual model predictions.

This provides insights into how input features contribute to a classification decision, making model predictions more interpretable.

Technologies & Libraries

Programming Language: Python

Data Analysis: Pandas, NumPy

Data Visualization: Matplotlib, Seaborn

Machine Learning: Scikit-learn

Class Balancing: Imbalanced-learn (SMOTE)

Explainable AI: LIME

Development Environment: Jupyter Notebook / Google Colab
K-Nearest Neighbors (KNN)

AdaBoost
