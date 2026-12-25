# 🏡 Bahrain Rental Price Prediction

## Project Overview

This project is part of a real-world Machine Learning competition hosted on Kaggle, focusing on Bahrain's real estate market. It aims to develop a predictive model that estimates rental prices based on property characteristics, geographical location, and other relevant features.

## Objective

- Understand the factors that affect rental prices in Bahrain.
- Build and evaluate different machine learning models.
- Reduce prediction errors (MAE) while controlling overfitting/ underfitting.

## Dataset

The project used the training dataset provided by the Kaggle competition, containing 27763 records and 37 columns.

The dataset includes property information such as property type, size, bedrooms, bathrooms, location, furnishing, and amenities. The target variable is `rent`, measured in Bahraini Dinars (BHD).

## Methodology

1. **Data Inspection:** Understand the dataset and identify missing values, unusual values, and outliers.
2. **Data Cleaning:** Handle incorrect values, recover missing information, and remove unnecessary columns.
3. **Exploratory Data Analysis (EDA):** Explore relationships between property features and rental prices.
4. **Feature Selection:** Select relevant features for predicting rent.
5. **Data Preparation:** Define the input features and target variable, split the dataset, and prepare preprocessing pipelines.
6. **Model Development:** Train, evaluate, and compare different machine learning models.
7. **Model Improvement:** Apply hyperparameter tuning, regularization, feature engineering, and ensemble learning.

## Machine Learning Models

- Dummy Regressor (Baseline)
- Linear Regression
- Ridge Regression
- Lasso Regression
- KNN Regression
- Random Forest
- Bagging Regression
- Gradient Boosting
- LightGBM
- Weighted Voting

## Model Evaluation

The dataset was divided into 80% for training and 20% for testing.

Two evaluation metrics were used:

- **MAE:** Measures the average prediction error in BHD.
- **R²:** Measures how well the model explains the variation in rental prices.

MAE was the main evaluation metric, while training and testing scores were compared to identify signs of overfitting.

## Results

The following table presents selected model results after experimentation and optimization.

| Model | Testing MAE (BHD) | Testing R² |
|---|---:|---:|
| Dummy Regressor | 263.00 | -0.086 |
| Bagging Regression | 112.29 | 0.706 |
| Gradient Boosting | 107.54 | 0.648 |
| Random Forest | 104.86 | 0.695 |
| LightGBM | 103.79 | 0.658 |
| **Weighted Voting** | **102.10** | **0.696** |

The final model combines Random Forest and LightGBM using equal weights. It achieved the lowest testing MAE, with approximately 61% improvement compared with the baseline.

## Conclusion

This project showed that improving model performance depends not only on hyperparameter tuning, but also on feature selection, feature engineering, and combining different models.

Weighted Voting provided the best balance between low MAE and reduced overfitting.

## Future Improvements

- Explore external datasets related to population and nearby facilities.
- Further investigate outliers, particularly in expensive properties and whole buildings.
- Select suitable models earlier based on training time, prediction performance, and overfitting rather than experimenting with many models. LightGBM could be prioritized because it trained faster and showed less overfitting in this project.
