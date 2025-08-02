# Car Price Prediction using Machine Learning

## Project Overview
This project aims to predict car prices based on various features such as make, color, odometer reading, number of doors, and more. It explores different regression models, including Ridge Regression and Random Forest Regressor, with a focus on hyperparameter tuning to improve performance.

---

## Dataset
The dataset contains information about various car listings, including:

- **Make**: Brand of the car (e.g., Honda, Toyota)
- **Colour**: Color of the car
- **Odometer (KM)**: Distance traveled by the car in kilometers
- **Doors**: Number of doors
- **Price**: Target variable (car price)

Data cleaning involved removing rows with missing `Price` values to ensure data integrity.

---

## Features Engineering & Preprocessing
- Handled missing data by dropping rows where the `Price` was missing.
- Encoded categorical variables using one-hot encoding.
- Scaled numerical features where necessary.
- Used a preprocessing pipeline to automate transformations.

---

## Models Used

### Ridge Regression
- Implemented using Scikit-learn’s `Ridge` regression.
- Applied pipeline to integrate preprocessing and modeling.
- Performed hyperparameter tuning on `alpha`, `solver`, and `max_iter`.
- Achieved an R² score of around 0.254 after tuning.

### Random Forest Regressor
- Used `RandomForestRegressor` from Scikit-learn.
- Hyperparameters tuned: `n_estimators`, `max_depth`, `min_samples_split`, and `max_features`.
- Achieved an improved R² score of around 0.305 after tuning.

---

## Evaluation Metrics
- **R² Score**: Measures the proportion of variance explained by the model.

---
The project uses a **Virtual Environment** to manage dependencies, keeping the environment clean and isolated.
- To set up and activate the virtual environment:
  source venv/bin/activate  # On Windows use: venv\Scripts\activate