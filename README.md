# House Price Prediction (Regression)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ssamiran640-png/house-price-prediction/blob/main/house_price_prediction.ipynb)

Build predictive regression models to estimate real-estate prices based on **location**, **square footage**, and **amenities**.

---

## Dataset

The notebook loads the dataset directly from a public raw CSV URL (no manual downloads or API keys required):

- **Direct CSV Link:** https://raw.githubusercontent.com/shahndaa/Housing-prices/main/Housing.csv

### Feature Mapping

| Category | Column(s) | Description |
| :--- | :--- | :--- |
| **Target** | `price` | Sale price of the house |
| **Square Footage** | `area` | Total house area in square feet |
| **Location** | `mainroad`, `prefarea` | Access to main road (`yes`/`no`), located in a preferred residential area (`yes`/`no`) |
| **Amenities & Structure** | `bedrooms`, `bathrooms`, `stories`, `guestroom`, `basement`, `hotwaterheating`, `airconditioning`, `parking`, `furnishingstatus` | Room counts, floors, guest room, basement, hot water heating, AC, parking spots, and furnishing level (`furnished`, `semi-furnished`, `unfurnished`) |

---

## Project Files

- `house_price_prediction.ipynb` — Complete Google Colab-ready Jupyter notebook covering data loading, EDA, visualizations, leakage-free preprocessing, model comparison, diagnostics, and sample inference.
- `README.md` — Project overview, dataset details, and instructions to run in Google Colab or locally.

---

## How to Open & Run in Google Colab

1. Click the **Open in Colab** badge at the top of this README, or open:
   `https://colab.research.google.com/github/ssamiran640-png/house-price-prediction/blob/main/house_price_prediction.ipynb`
2. Click **Runtime -> Run all** (all required packages—`numpy`, `pandas`, `matplotlib`, `seaborn`, and `scikit-learn`—are pre-installed in Google Colab, and the CSV loads automatically from the dataset link).

---

## How to Run Locally (Optional)

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook house_price_prediction.ipynb
```

---

## Workflow & Models

1. **Data Quality Checks:** Inspects schema, missing values, duplicates, and domain validity (`price > 0`, `area > 0`).
2. **Exploratory Data Analysis:** Visualizes price distribution, square footage vs. price scatter plots, and price breakdowns across location (`prefarea`, `mainroad`) and amenities (`airconditioning`, `furnishingstatus`).
3. **Strict Train / Validation / Test Split (70% / 15% / 15%):** Split performed prior to fitting scalers or encoders to avoid data leakage.
4. **Preprocessing (`ColumnTransformer`):**
   - `StandardScaler` for numeric features (`area`, `bedrooms`, `bathrooms`, `stories`, `parking`).
   - `OrdinalEncoder` for binary `yes`/`no` location and amenity flags, and ordered `furnishingstatus`.
5. **Models Compared:**
   - Linear Regression (baseline)
   - Ridge Regression (`alpha=10.0`)
   - Random Forest Regressor
   - Gradient Boosting Regressor
6. **Evaluation & Diagnostics:** Compares **MAE**, **RMSE**, and **$R^2$** on Training and Validation splits, plots Actual vs. Predicted prices, Validation Residuals, and Feature Importances, and evaluates the winning pipeline once on the held-out Test set.
