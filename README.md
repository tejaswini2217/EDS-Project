## Weather Data Analysis and Next-Day Temperature Prediction
Project Overview
This project analyses historical daily weather data for Hyderabad, India, using the NASA POWER dataset (2015--2024). It applies data preprocessing, exploratory data analysis (EDA), statistical analysis, K-Means clustering, and regression models to study weather patterns and predict the next day's average temperature.
Dataset
## Source: NASA POWER --- https://power.larc.nasa.gov/  ##
## Period: 2015--2024
## Location: Hyderabad, India
## Main features: Average, maximum and minimum temperature, relative humidity, wind speed, precipitation, and solar radiation.
Place the downloaded CSV dataset in the location expected by the notebook before running the data-loading cell.
Methods
Data loading, cleaning, and preprocessing
Exploratory data analysis and visualization
Seasonal temperature analysis and statistical tests
Pearson correlation analysis
K-Means clustering to identify weather patterns
Next-day temperature prediction using:
Simple Linear Regression
Multiple Linear Regression
Ridge Regression
Lasso Regression
Model evaluation using MAE, RMSE, and R²
The prediction target is the following day's average temperature (T2M). The models use current-day weather observations and calendar-based features.
Model Results
Model                          MAE (°C)   RMSE (°C)       R²
Ridge Regression                 0.5914      0.7944   0.9582 Multiple Linear Regression       0.5952      0.7982   0.9578 Lasso Regression                 0.5983      0.7999   0.9576 Simple Linear Regression         0.6090      0.8175   0.9557 Persistence Baseline             0.6063      0.8219   0.9553
Ridge Regression performed best among the four regression models on the chronological test set. Its improvement over the persistence baseline was modest.
Requirements
Python 3
pandas
NumPy
Matplotlib
Seaborn
SciPy
scikit-learn
statsmodels
