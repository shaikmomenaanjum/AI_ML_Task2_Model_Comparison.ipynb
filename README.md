# AI_ML_Task2_Model_Comparison.ipynb
House price prediction project using Machine Learning techniques, feature scaling, and comparison of multiple regression models.
Comparative Analysis of Regression Models for California Housing Prices
Submitted by: Momena Anjum
Introduction
The purpose of this task was to evaluate different regression techniques for house price prediction using the California Housing dataset. The workflow included data preprocessing, train-test splitting, feature scaling, model training, and performance comparison across three machine learning algorithms.
Data Preparation
The California Housing dataset containing 20,640 records and 8 predictive features was used. The dataset was split into training and testing subsets before model development.
Training size: (16512, 8)
Testing size: (4128, 8)
Before scaling – MedInc mean: 3.87
After scaling – MedInc mean: 0.0
Model Training and Evaluation
Model	RMSE	R² Score
Linear Regression	0.7456	0.5758
Ridge Regression	0.7456	0.5758
Decision Tree	0.7242	0.5997
Lower RMSE values indicate smaller prediction errors, while higher R² scores represent a greater proportion of explained variance. The Decision Tree model achieved the strongest overall performance.
Results and Visualizations
 
 
Analysis
The evaluation metrics suggest that Linear and Ridge Regression performed similarly. Decision Tree Regression achieved better predictive performance by modeling complex patterns within the housing data.
Possible Improvements
Future work may include hyperparameter tuning, feature engineering, ensemble methods such as Random Forest or Gradient Boosting, and cross-validation to further improve model robustness.
Conclusion
The comparison showed that the Decision Tree model provided slightly better predictive capability than Linear and Ridge Regression. This exercise highlighted how different algorithms can produce varying results on the same dataset.
