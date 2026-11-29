# Model Card
## Fantasy Premier League Player Points Prediction
**CT4101 – Machine Learning Portfolio**



## 1. Model Overview

| Attribute | Description |
|---|---|
| Name | FPL Player Points Prediction |
| Type | Supervised Learning – Linear Regression |
| Version | 1.0 |
| Date | November 2026 |
| Author | Tomas O'Neill |

### 2. Intended Use and Users

The purpose of this project is to investigate whether a players total Fantasy Premier League (FPL) points can be accurately predicted using player statistics from the same season.

It is intended for academic purposes and for anyone interested in analysing FPL player performance.

The model should not be used for betting or for predicting player performance in future seasons without further development and evaluation.

## 3. Data Provenance and Privacy

The dataset was obtained from Kaggle and contains FPL 
player statistics for the 2025–2026 season.

- Dataset link: https://www.kaggle.com/datasets/meraxes10/fantasy-premier-league-dataset-2025-2026 
- Licence: CC0: Public Domain 

The data is publicly available. Player names and other personal identifiers were excluded from the model. No private or sensitive personal information was required.

The original dataset contained 841 player records. Players with zero minutes played were excluded, leaving 537 records for modelling. Seven input features were selected.

## 4. Model Architecture

| Stage | Description |
|---|---|
| Input | Player statistics |
| Numerical preprocessing | Median imputation and StandardScaler |
| Categorical preprocessing | Most frequent value imputation and OneHotEncoder |
| Model | Linear Regression |
| Output | Predicted total FPL points |

![Preprocessing Pipeline](imgs/preprocessing_pipeline.png)

## 5. Model Performance

### 5.1 Final Test Results

| Metric | Result |
|---|---:|
| MAE | 10.60 |
| RMSE | 14.27 |
| R² | 0.92 |

Five-fold cross validation was used during model development and comparison. The final model was evaluated using a separate test dataset of 108 players.

### 5.2 Error-Slice Performance

| Point Bands | Count | Mean Error | MAE | SD |
|---|---:|---:|---:|---:|
| 0–30 | 33 | 2.49 | 6.99 | 4.57 |
| above 30–80 | 40 | 1.72 | 10.20 | 8.62 |
| above 80 | 35 | -4.70 | 14.45 | 12.51 |

The model tends to overpredict points for players with low points and underpredict points for players with high points. SD represents the standard deviation of absolute prediction errors.

![Residual Plot](imgs/linear_regression_residual_plot.png)

       
### 5.3 Model Interpretability

Permutation importance was used to identify which features the model relied on most when predicting FPL points. Each feature was shuffled five times and the average change in MAE was calculated.

Minutes played was by far the most important feature. Shuffling this feature increased the MAE by an average of approximately 43 points. Player selection percentage and starts were the next most important features.

![Permutation Importance](imgs/permutation_importance.png)

The error bars represent the standard deviation, showing how much the change in MAE varied across the five shuffles.

Permutation importance explains the overall importance of features but does not explain individual predictions or causal relationships.

## 7. Responsible AI and Fairness

**Affected Stakeholders**

FPL participants, students and the players whose performance is being analysed.

**Potential Harms and Misuse**

Over-reliance on model predictions could result in poor player selection in fantasy football. The model should not be used for betting or predicting future player performance.

**Fairness**

The model is less accurate when predicting points for higher-scoring players. Further investigation is needed to determine whether prediction accuracy varies across teams and playing positions.

**Human Oversight**

The model was developed for academic purposes. Predictions should support rather than replace human judgement. Users should be aware of the models limitations and can question predictions or report problems to the model developer.


## 8. Limitations

The model uses data from a single FPL season and estimates player points using statistics available at the end of that season. The model is less accurate when predicting points for higher-scoring players. It does not explicitly account for player injuries, transfers between teams or changes in team management, all of which could affect player performance.

- The effect of potentially correlated features, such as minutes played and starts, on model accuracy and feature importance requires further investigation.
- Prediction accuracy across different teams and playing positions has not been evaluated.
- Confidence intervals for the MAE were not calculated, making it harder to determine how reliable the results are.

## 9. Monitoring and Future Improvements

If the model is further developed, its performance should be monitored using MAE, RMSE and R². Changes in FPL scoring rules, player injuries and transfers between teams could affect its accuracy. An increase in prediction errors or changes to FPL scoring rules should trigger a review of the model.

Future work could include:
- Using data from multiple seasons to investigate future player performance.
- Investigating correlated features and additional engineered features.
- Comparing prediction accuracy across teams and playing positions.
- Investigating large individual prediction errors.

If the model is developed to predict future FPL points, all input features must be available at the time the prediction is made.

### 10. Deployment Suitability

The model is suitable for academic use only. Further testing and validation would be required before deploying it as a tool for predicting FPL performance.