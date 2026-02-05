# Taxi Fare Prediction using Multiple Linear Regression

## Business Objective
- Predict taxi fares using trip-level features.  
- Identify key factors driving higher fares.  
- Provide insights for pricing strategy, demand forecasting, and fleet optimization.  

## Dataset
Includes historical taxi trips with features such as:  
- `VendorID`, `passenger_count`, `RatecodeID`  
- `mean_distance`, `mean_duration`, `rush_hour`  
- Pickup & drop-off timestamps  

Derived features (average distance, duration, rush-hour indicators) were used to enhance predictive power.  

## Tools & Technologies
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook  

## Methodology
1. **Data Preparation** – Cleaned data and engineered features.  
2. **Exploratory Data Analysis** – Identified distance and duration as key fare drivers.  
3. **Model Development** – Multiple Linear Regression (`LinearRegression`) on training/testing split.  
4. **Evaluation Metrics** – R², MAE, MSE, RMSE; interpreted feature impacts.  

## Key Insights
- Trip distance and duration are the strongest predictors of fare.  
- Rush-hour trips generally yield higher fares.  
- Passenger count and vendor have minimal impact.  

## Results & Model Performance
The scatter plot below shows actual vs predicted fares on the test dataset. Points closely aligned with the red diagonal line indicate accurate predictions.  
  

<img width="535" height="550" alt="image" src="https://github.com/user-attachments/assets/b114ace7-5c40-486a-aea1-e49c1819b1a7" />


**Model Metrics:**  
- R²: 0.868 → 87% of fare variation explained by the model  
- MAE: 2.13 → Average prediction error of \$2.13  
- MSE: 14.33 → Mean squared deviation from actual fares  
- RMSE: 3.79 → Typical prediction deviation under \$4  

These results demonstrate that the model reliably captures key fare drivers and produces accurate predictions.  

## Recommendations
- Optimize pricing around trip distance and duration.  
- Focus fleet and resources during rush hours for higher revenue.  
- Use predictive modeling to forecast high-value trips and improve operational planning.  

## Future Work
- Explore non-linear and ensemble models for improved accuracy.  
- Incorporate additional features such as traffic, weather, and passenger count.  
- Include temporal and geospatial patterns for dynamic fare prediction.  
- Consider deep learning for larger datasets or more complex relationships.  

## Next Steps
- Enhance dataset with additional relevant features.  
- Test advanced models and validate performance on new data.  
- Integrate model into business operations for pricing and fleet optimization.  

## Repository Contents
- `Automatidata_Multiple_Linear_Regression.ipynb` – Full analysis, model training, evaluation.  
- `README.md` – Project summary and business insights.  

## Conclusion
Multiple Linear Regression effectively identifies fare drivers and supports data-driven decision-making, demonstrating the value of statistical modeling in real-world transportation services.
