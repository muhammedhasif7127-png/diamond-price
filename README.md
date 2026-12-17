# Diamond Price Prediction

Predicting diamond price from the 4Cs and dimensions using R and tidymodels.

## Question
How accurately can we predict diamond price from carat, cut, color, clarity, depth, table, and x/y/z — and which features matter most?

## Data
`ggplot2::diamonds` — 53,940 rows; 20 invalid-dimension rows removed → 53,920.

## Methods
- 80/20 train/test split (43,136 / 10,784)
- Recipe: `log10(price)`, normalize numeric predictors
- Linear regression vs. random forest (`ranger`, 500 trees), 5-fold CV
- Held-out test evaluation; feature importance via `ranger` impurity

## Results
| Model | CV RMSE (log10) | CV R² |
|---|---|---|
| Linear regression | 0.0694 | 0.9739 |
| Random forest | 0.0403 | 0.9917 |

Test-set log10 RMSE: ~0.04. Feature importance: `y`, `carat`, `z`, `x` dominate; `clarity` second tier.

## Files
- `analysis.qmd` — full report source
- `analysis.html` — rendered report
