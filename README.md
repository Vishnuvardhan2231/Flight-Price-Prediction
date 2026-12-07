# Flight Price Prediction

## Project Overview

This project uses machine learning to predict flight ticket prices from
historical flight booking data. It explores how airline, journey date,
source, destination, flight duration, number of stops, and other flight
details relate to ticket prices.

The project includes data cleaning, exploratory data analysis (EDA),
feature engineering, preprocessing, model comparison, cross-validation,
and hyperparameter tuning.

## Problem Statement

Flight ticket prices can change and may be difficult for travelers to
estimate. The goal is to build a predictive model that estimates a
flight's ticket price from available journey and flight details.

## Dataset

-   **File:** `Flight_Fare.xlsx`
-   **Initial shape:** 10,683 rows × 11 columns
-   **Final cleaned data:** 10,462 rows × 11 columns
-   **Target variable:** `Price`

The dataset includes airline, journey date, source, destination, route,
departure and arrival times, duration, total stops, additional
information, and ticket price.

## Tools and Technologies

-   Python
-   Jupyter Notebook
-   Pandas and NumPy
-   Matplotlib and Seaborn
-   Scikit-learn

## Project Workflow

1.  **Data understanding:** Inspected dataset structure, data types,
    summary statistics, missing values, and duplicate records.
2.  **Data cleaning:** Removed 220 duplicate rows and one row containing
    missing route and stop information. The cleaned dataset contains
    10,462 rows.
3.  **Exploratory data analysis:** Examined price distributions, airline
    and route patterns, stops, journey month, departure and arrival
    times, duration, and outliers using visualizations.
4.  **Feature engineering:** Extracted journey day and month, duration
    in minutes, numeric number of stops, and departure and arrival hours
    and minutes.
5.  **Preprocessing:** Applied median imputation and standard scaling to
    numerical features, and most-frequent imputation and one-hot
    encoding to categorical features.
6.  **Model comparison:** Compared a Dummy Regressor, Linear Regression,
    Random Forest, and Gradient Boosting.
7.  **Validation and tuning:** Used 5-fold cross-validation and
    RandomizedSearchCV to tune the Random Forest model.
8.  **Evaluation:** Compared MAE, RMSE, and R², and reviewed
    actual-versus-predicted values, residuals, and feature importance.

## Model Results

The following results were recorded on the held-out test split:

  Model                    MAE (₹)   RMSE (₹)        R²
  --------------------- ---------- ---------- ---------
  Dummy Regressor         3,659.04   4,567.91   -0.0007
  Linear Regression       1,773.06   2,656.29    0.6616
  Random Forest             674.47   1,498.75    0.8923
  Gradient Boosting       1,251.60   2,018.58    0.8046
  Tuned Random Forest       711.72   1,488.90    0.8937

The tuned Random Forest achieved the highest R² and lowest RMSE among
the compared models. The original Random Forest had a slightly lower
MAE, so the tuned model was not best on every metric.

### Tuned Random Forest Parameters

-   `n_estimators`: 200
-   `min_samples_split`: 10
-   `min_samples_leaf`: 1
-   `max_features`: 0.8
-   `max_depth`: 20

The best cross-validation RMSE reported during tuning was approximately
₹1,538.45.

## Important Features

The feature-importance analysis identified duration in minutes, number
of stops, journey day, additional-information categories, and airline
categories as influential features.

Feature importance describes how the fitted model used features; it does
not establish that a feature causes a price change.

## How to Run

1.  Download or clone the project repository.

2.  Install Python and Jupyter Notebook.

3.  Place `Flight_Fare.xlsx` in the same folder as the notebook, or
    update the notebook's data-file path.

4.  Install the required libraries:

    ``` bash
    pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
    ```

5.  Start Jupyter Notebook:

    ``` bash
    jupyter notebook
    ```

6.  Open `Flight Price Prediction.ipynb`.

7.  Restart the kernel and run all cells from top to bottom.

## Project Limitations

-   The model uses historical data and may not reflect current airline
    pricing.
-   Live factors such as seat availability, demand, booking lead time,
    and real-time pricing are not included unless represented in the
    supplied data.
-   Some high-priced flights had larger prediction errors.
-   The test set was used for preliminary comparison of multiple models
    before final selection. The final test metrics should be interpreted
    with this limitation in mind.

## Conclusion

This project demonstrates an end-to-end machine-learning workflow for
flight fare prediction. The tuned Random Forest achieved an R² of 0.8937
and an RMSE of approximately ₹1,488.90 on the test split. Flight
duration and number of stops were among the most important features.

------------------------------------------------------------------------

**Project:** Flight Price Prediction\
**Project Code:** PRCP-1025
