# Nyc-taxi
Hybrid recommender with a Deep Q-Network (DQN) planner that builds multi-day tourism itineraries within budget and time limits.
# NYC Taxi Trip Duration Prediction

Machine learning project that predicts how long a New York City taxi trip will take.

## Problem
Trip duration is useful for fare estimates, driver planning and traffic analysis. The goal is to predict trip duration (in seconds) from pickup and drop-off details.

## Dataset
NYC taxi trip records, about 1.45 million trips after cleaning.

## What I did
1. Cleaned the data and explored it with charts.
2. Engineered features: trip distance (haversine), pickup hour and weekday.
3. Trained and compared Linear Regression, Random Forest and XGBoost (default and tuned).
4. Tried feature selection and PCA (40 components keep about 95% of the variance).
5. Evaluated every model with RMSE and R2.

## Results
Best RMSE: about 2,794 seconds (Linear Regression and tuned XGBoost); R2 about 0.04.

## Limitations and next steps
R2 is low because a few extreme trip durations dominate the error. Next step: remove outlier trips and predict log(trip_duration).

## Tools
Python, Pandas, NumPy, scikit-learn, XGBoost, statsmodels, Matplotlib, Seaborn
