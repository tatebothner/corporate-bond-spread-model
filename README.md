# Predicting Corporate Bond Credit Spreads

A machine-learning model that prices US corporate bonds. It predicts a bond's **credit spread** (its yield over the US Treasury yield, in basis points) from the bond, its issuer and the market, and compares the result with **matrix pricing**, the rule bond desks use for bonds that have not traded.

The data covers **175,214 bond-months**: about 14,000 fixed-coupon bonds from 881 listed US companies, at month-end from January 2024 to March 2026.

The final model, an XGBoost model that prices each bond relative to the current market level, **roughly halves the typical pricing error of matrix pricing** on months it never saw (12 bp against 23 bp for investment-grade bonds).

![Predicted vs actual spreads on the test months](figures/test_predicted_vs_actual.png)

## Approach

**Time-based split.** A bond's spread this month is almost the same as last month's, so a random split would leak. The data is split by date, with a one-month gap between parts:

| Part | Months | Used for |
|---|---|---|
| Train | Jan 2024 – May 2025 (17) | Fitting; tuning with expanding-window cross-validation by month |
| Valid | Jul – Oct 2025 (4) | Comparing models |
| Test | Dec 2025 – Mar 2026 (4) | Scored once, at the end |

**Features (13):** maturity, coupon and credit grade (IG / HY); trading volume and trading days; the issuer's sector, market cap, leverage, stock volatility and stock return; and the market's 10-year Treasury yield, high-yield index spread and VIX. Leakage columns (yield, price, next month's spread) were removed. See [`DATA_DICTIONARY.md`](DATA_DICTIONARY.md).

**Models**, in [`credit_spread_model.ipynb`](credit_spread_model.ipynb):

1. Exploratory analysis: target skew, IG vs HY, feature relationships, missingness
2. Baseline: **matrix pricing**, the median spread of bonds with the same grade, maturity bucket and sector
3. Regression tree
4. Random forest
5. XGBoost, on the raw spread and on log(spread + 100)
6. K-nearest neighbours
7. Neural network (MLP)
8. Improving XGBoost: a target **relative to the month's market level**, which removes a level bias that every other model had, then extra tuning, permutation importance by grade, and SHAP
9. Final score on the test months, with the model refitted on train + valid

## Results

Scores on the valid months (RMSE and MAE in basis points):

| Model | RMSE | RMSE IG | RMSE HY | MAE | R² IG | R² HY |
|---|---|---|---|---|---|---|
| Matrix pricing (baseline) | 51.2 | 31.3 | 151.1 | 27.6 | 0.22 | 0.08 |
| Regression tree | 47.4 | 27.8 | 142.9 | 24.2 | 0.39 | 0.18 |
| Random forest | 33.4 | 21.7 | 95.1 | 19.7 | 0.63 | 0.64 |
| XGBoost (bp target) | 33.3 | 20.6 | 97.6 | 18.3 | 0.66 | 0.62 |
| XGBoost (log target) | 30.9 | 20.2 | 87.4 | 17.4 | 0.67 | 0.69 |
| KNN (k = 3) | 36.6 | 24.4 | 102.3 | 20.5 | 0.53 | 0.58 |
| MLP | 36.4 | 24.2 | 102.0 | 22.0 | 0.53 | 0.58 |
| **XGBoost (relative to market)** | **28.5** | **16.9** | **85.4** | **14.1** | **0.77** | **0.71** |

On the **test months**, the final model against matrix pricing:

| | RMSE | MAE | MAE IG | MAE HY | R² IG | R² HY |
|---|---|---|---|---|---|---|
| Matrix pricing | 67.1 | 28.4 | 23.1 | 94.9 | 0.20 | 0.08 |
| **Final XGBoost** | **41.5** | **15.1** | **12.1** | **53.2** | **0.72** | **0.63** |

**Findings**
- The typical miss barely changes from valid to test (MAE 14.1 → 15.1 bp), so the model was not overfitted to the valid months. RMSE rises because the test months hold more distressed high-yield bonds, and matrix pricing gets worse by about as much.
- Within investment grade, maturity and company size drive the spread. In high yield, after the grade itself, company size, leverage and stock volatility matter most: how close the company is to default.
- The weak spot is distressed HY bonds: bonds trading at 1,000+ bp are often priced at about half that. The features carry no news, recovery prospects or restructuring talks.
- A check shows the model partly recognises bonds it has seen before: its typical miss is about 50% larger on bonds new to it, but still well below matrix pricing.

| | |
|---|---|
| ![SHAP summary](figures/shap_summary.png) | ![Permutation importance by grade](figures/importance_by_grade.png) |
| ![Spread drivers](figures/spread_drivers.png) | ![Spread distribution](figures/spread_distribution.png) |

## Data

Bond trades come from **TRACE** (FINRA's record of US corporate bond trades, via WRDS), joined with the US Treasury yield curve, FRED market series (high-yield index spread, VIX) and the issuers' stock prices and balance sheets.

**The data is not included in this repository** because TRACE / WRDS data is licensed. Every result, table and chart can be seen in the rendered notebooks. Column definitions, sources and cleaning rules are in [`DATA_DICTIONARY.md`](DATA_DICTIONARY.md).

## Repository contents

| File | Description |
|---|---|
| `credit_spread_model.ipynb` | Full analysis and modelling, with outputs |
| `prepare_data.ipynb` | Builds the modelling file `bonds.parquet` from the raw bond-month panel: column selection, leakage checks, cleaning and the date split |
| `DATA_DICTIONARY.md` | Every column, its source and why columns or rows were dropped |
| `figures/` | Plots exported from the notebook |

## Running it

```bash
pip install -r requirements.txt
jupyter notebook credit_spread_model.ipynb
```

Requires `bonds.parquet` in the repository root. Tested with Python 3.13. On macOS, XGBoost also needs `brew install libomp`. A full run takes about 10–15 minutes.
