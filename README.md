# 🚗 Used Car Price Prediction using Gradient Boosting Regressor

A machine learning project focused on estimating fair selling prices for used cars in India using **Gradient Boosting Regression**.

The project analyzes **15,244 CarDekho car listings** and compares Gradient Boosting against Random Forest and Linear Regression. It explores data preprocessing, feature engineering, model optimization, and prediction accuracy to develop a reliable used-car price estimation model.

---

## 📊 Model Performance

The models were evaluated on **3,049 unseen car listings**.

| Model | R² Score | MAE (₹) | RMSE (₹) | MAPE |
|---|---:|---:|---:|---:|
| Linear Regression | 0.744 | 129,916 | 394,215 | 15.7% |
| Random Forest (Default) | 0.933 | 94,002 | **202,411** | 12.6% |
| Gradient Boosting (Default) | 0.912 | 105,463 | 231,197 | 13.5% |
| **Gradient Boosting (Tuned)** | **0.927** | **92,976** | 210,544 | **12.2%** |

### Key Findings

- Hyperparameter tuning reduced the Gradient Boosting model's average prediction error by approximately **12%**.
- Tuned Gradient Boosting achieved an R² score of **0.927**.
- Gradient Boosting performs slightly better for ordinary cars, while Random Forest performs better on some very expensive vehicles.
- **Major price determinants:** Engine power, car model, and vehicle age.
- The tuned Gradient Boosting model achieved a lower MAE and MAPE than the default Random Forest model.

---

## 📈 Visualizations

The project includes visualizations to examine the boosting process, compare predicted and actual prices, and understand the contribution of individual features.

### 1. Gradient Boosting Learning Curve

![Boosting Curve](images/boosting_curve.png)

### 2. Actual vs Predicted Prices

![Actual vs Predicted](images/actual_vs_predicted.png)

### 3. Feature Importance

![Feature Importance](images/feature_importance.png)

---

## ⚙️ Project Workflow

The project follows a systematic machine learning pipeline.

### 1. Data Cleaning and Preprocessing
- Removed 167 duplicate car listings.
- Corrected impossible seat-count values.
- Parsed vehicle specifications and converted measurement units into usable numerical features.

### 2. Exploratory Data Analysis (EDA)
- Investigated the relationship between selling prices and vehicle characteristics.
- Analyzed brand categories, engine sizes, and transmission types.
- Identified important patterns affecting used-car prices.

### 3. Train-Test Split
- Divided the dataset using an 80:20 ratio.
- Reserved unseen records for evaluating model generalization.

### 4. Feature Engineering
- Applied target encoding to car brands and models.
- Created vehicle usage and engine-power-related ratios.
- Applied a logarithmic transformation to the target variable.

### 5. Model Training

Developed and compared three regression approaches:
- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor

### 6. Hyperparameter Tuning
- Applied randomized search across six hyperparameters.
- Examined the learning curve to assess model behaviour.
- Selected an improved Gradient Boosting configuration.

### 7. Model Evaluation

Compared the models using:
- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)
- Prediction errors across different price ranges

### 8. Price Prediction

Implemented a custom prediction function:

`predict_price()`

The function accepts raw vehicle specifications, including engine-capacity values such as `"1197 CC"`, and estimates the corresponding selling price.

---

## 🗂️ Project Structure

```text
Used-Car-Price-Prediction-using-Gradient-Boosting-Regressor/
│
├── data/
│   └── <dataset-file>
│
├── notebooks/
│   └── used_car_price_gradient_boosting.ipynb
│
├── images/
│   ├── boosting_curve.png
│   ├── actual_vs_predicted.png
│   └── feature_importance.png
│
├── requirements.txt
│
└── README.md
