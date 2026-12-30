# Used Car Price Prediction using Gradient Boosting Regressor

Estimating a fair selling price for used cars in India with gradient boosting, benchmarked against a random forest on 15,244 CarDekho listings.

## Results (3,049 unseen cars)

| Model | R² | MAE (₹) | RMSE (₹) | MAPE |
|---|---|---|---|---|
| Linear regression | 0.744 | 129,916 | 394,215 | 15.7% |
| Random forest (default) | 0.933 | 94,002 | **202,411** | 12.6% |
| Gradient boosting (default) | 0.912 | 105,463 | 231,197 | 13.5% |
| **Gradient boosting (tuned)** | 0.927 | **92,976** | 210,544 | **12.2%** |

- Tuning cut the boosting model's average error by 12%
- Boosting is slightly better for ordinary cars, and the random forest is better on a few very expensive ones
- **Main price drivers:** engine power, car model and vehicle age

![Boosting curve](images/boosting_curve.png)
![Actual vs predicted](images/actual_vs_predicted.png)
![Feature importance](images/feature_importance.png)

## Workflow

1. **Cleaning** – 167 duplicate listings removed, impossible seat counts fixed, units parsed
2. **EDA** – price drivers, brand tiers, engine size and transmission
3. **Train/test split** – 80/20
4. **Feature engineering** – target encoding for brand and model, usage and power ratios, log target
5. **Training** – gradient boosting, random forest and linear regression
6. **Tuning** – randomised search over six parameters, plus a check of the learning curve
7. **Evaluation** – R², MAE, RMSE, MAPE and error by price band
8. **Inference** – `predict_price()` accepts raw values such as `"1197 CC"`

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/used_car_price_gradient_boosting.ipynb
```

**Tech stack:** Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn
