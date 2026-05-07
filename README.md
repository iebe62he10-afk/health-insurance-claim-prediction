# Health Insurance Claim Prediction

Machine Learning project built during IIT Bombay Techfest Zerve AI Datathon using Zerve AI.

## Overview
This project focuses on predicting health insurance claims using anonymous features (Feature_1 to Feature_50) along with ID and Target columns.

One of the major challenges was that all features were unnamed, requiring preprocessing, experimentation, and validation techniques instead of domain-specific feature understanding.

## Workflow
- Data preprocessing
- Missing value handling
- Feature engineering
- Stratified K-Fold validation
- Model training
- Prediction generation

## Key Learnings
- Handling missing values using missing indicators
- Preventing data leakage using Stratified K-Fold
- Working with anonymous features
- Building structured ML workflows

## Tech Stack
- Python
- Pandas
- NumPy
- Scikit-learn
- Zerve AI

## Model Used
- HistGradientBoostingClassifier

## Note
Dataset files are not uploaded due to datathon usage restrictions.

## Workflow Visualization

![Workflow](workflow.png)
