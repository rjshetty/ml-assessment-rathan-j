# B1. Problem Formulation
### (a) Machine Learning Problem

This problem can be formulated as a supervised learning regression problem.

- Target variable: items_sold (number of items sold per store per month)
- Input features:
  - Store features: store_size, location_type, footfall, competition_density
  - Promotion features: promotion_type
  - Time features: month, season, festival, weekend
  - Customer behaviour features (if available)

This is a regression problem because the target variable (items_sold) is a continuous numerical value.

The goal of the model is to predict how many items will be sold under different promotion strategies, so the business can choose the best one.

### (b) Why items_sold is better than revenue

Using items_sold is more reliable than total revenue because:

- Revenue can be affected by price changes and discounts
- A promotion like “Flat Discount” may increase volume but reduce revenue per item
- So revenue may not reflect the true effectiveness of a promotion

Items sold directly measures customer response and demand, which is what the company wants to maximise.

This shows an important ML principle:

The target variable should directly align with the business objective, not just a convenient metric.


### (c) Better Modelling Strategy

Instead of one global model, I would use a segmented or grouped modelling approach.

For example:

- Build separate models for urban, semi-urban, and rural stores
- Or include store-specific features or store ID embeddings

This is because:

- Different stores respond differently to promotions
- A single model may average out patterns and reduce accuracy

This approach improves model personalization and performance.



# B2. Data and EDA Strategy

### (a) Data Joining and Dataset Structure

The data comes from four tables:

- Transactions
- Store attributes
- Promotion details
- Calendar

I would join them using:

- store_id → to merge store attributes
- transaction_date → to merge calendar data
- promotion_id or promotion_type → to merge promotion details

Before modelling, I would aggregate:

- Total items_sold per store per month
- Average or total footfall
- Promotion applied that month
- Competition density (constant per store)

This ensures the data is consistent and meaningful for modelling.

### (b) EDA Strategy

Before building the model, I would perform these analyses:

1. Target Distribution (items_sold)
    - Check if data is skewed
    - Helps decide if transformation is needed
2. Promotion vs Sales Plot
    - Compare average items sold for each promotion type
    - Helps identify which promotions perform better
3. Correlation Heatmap
    - Identify relationships between features and target
    - Helps in feature selection
4. Time Series Plot (monthly sales trend)
    - Identify seasonality (festivals, end-of-year spikes)
    - Helps in feature engineering (month, season)

### (c) Imbalance in Promotions

Since 80% of transactions have no promotion:

- The model may become biased toward “no promotion”
- It may fail to learn the true impact of different promotions

To fix this:

- Use balanced sampling or weighting
- Ensure enough representation of all promotion types
Possibly use stratified analysis

This improves model fairness and accuracy.


# B3. Model Evaluation and Deployment

### (a) Train-Test Split and Metrics

Since the data is time-based (monthly over 3 years), I would use a time-based split:

- Train on first ~80% (earlier months)
- Test on last ~20% (recent months)

Evaluation Metrics:

- RMSE (Root Mean Squared Error):
  - Penalises large errors more
  - Important when big mistakes are costly
- MAE (Mean Absolute Error):
   - Easy to interpret
   - Shows average prediction error

### (b) Explaining Model Decisions (Feature Importance)

To understand why the model gives different recommendations:

- I would check feature importance from the model
- Also analyse:
    - Month (seasonality)
    - Festival effects
    - Previous sales trends

For example:

- December may have festival season → loyalty points work better
- March may have low demand → discounts work better

I would explain to the marketing team as,

The model considers seasonal patterns and customer behaviour, so it recommends different promotions depending on the time of year.


### (c) Deployment Process

1. Model Saving
    - Save the trained model using joblib or pickle
2. Monthly Data Preparation
    - Collect new data (store + calendar + promotion options)
    - Apply same preprocessing pipeline (scaling, encoding)
3. Prediction
    - Input data into model
    - Generate promotion recommendations for each store
4. Automation
    - Run this process at the start of every month

Monitoring

To ensure model performance:

- Track prediction error over time
- Detect performance degradation (model drift)
- Compare predicted vs actual sales

If performance drops:

- Retrain model with new data