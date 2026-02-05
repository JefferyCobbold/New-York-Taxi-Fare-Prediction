### Business Objective

The objectives of this project were to:

 Predict taxi fare amounts using trip-level features.

 Identify key variables that contribute to higher taxi fares.

 Provide insights that can support pricing strategy, demand forecasting, and operational planning.

 ### Dataset Description

The dataset consists of historical taxi trip records and includes features such as:

VendorID

passenger_count

mean_distance

mean_duration

rush_hour

RatecodeID

Pickup and drop-off timestamps

Derived features such as average trip distance, average duration, and rush-hour indicators were used to improve predictive performance.

### Tools and Technologies

Python

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

Jupyter Notebook

### Methodology

Data Preparation

Cleaned and preprocessed taxi trip data.

Engineered features such as mean trip distance, mean duration, and rush-hour indicators.

Exploratory Data Analysis

Examined relationships between fare amount and trip characteristics.

Identified distance- and duration-related variables as strong predictors.

Model Development

Implemented a Multiple Linear Regression model using LinearRegression.

Split data into training and testing sets.

Model Evaluation

Evaluated model performance using:

R² score

Mean Squared Error (MSE)

Root Mean Squared Error (RMSE)

Mean Absolute Error (MAE)

Analyzed model coefficients to interpret feature impact on fare values.

Key Insights

Mean trip distance and mean trip duration were the strongest drivers of higher fare amounts.

Trips occurring during rush hours tended to produce higher fares.

Passenger count and vendor-related variables had comparatively smaller influence on fare prediction.

<img width="535" height="550" alt="image" src="https://github.com/user-attachments/assets/a3ef42a2-6e28-407c-b750-06e429a283d9" />



Business Recommendations

Focus pricing optimization strategies around distance and duration.

Anticipate higher revenue during peak (rush-hour) periods.

Use predictive modeling to forecast high-value trips and improve fleet allocation.

Repository Contents

Automatidata_Multiple_Linear_Regression.ipynb – Complete analysis, model training, and evaluation

README.md – Project summary and business insights

Conclusion

This project demonstrates how regression modeling can be used to uncover pricing drivers and support data-driven decision-making in transportation services. The approach highlights the practical value of statistical modeling in real-world business contexts.
