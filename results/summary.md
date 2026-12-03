# Results

Monthly data, January 2018 to November 2026 (107 months).

## Headline

- A 1% rise in the oil price (in pounds) is associated with a **1.88%** change in the UK wholesale gas price, holding the time of year fixed (robust t = 10.8).
- Oil price and season together explain **66%** of the month-to-month variation in log gas prices (adjusted R² 0.61).
- Relative to January, prices are highest in Dec and lowest in May at the same oil price.
- The rolling 24-month elasticity ranged from -0.47 to 4.67, so the gas-oil link is not stable over time.

## Largest misses (model residuals)

| Month | Actual p/kWh | Fitted p/kWh | Miss |
|---|---|---|---|
| Dec 2019 | 1.12 | 3.04 | -63% |
| Sep 2019 | 0.87 | 2.30 | -62% |
| Dec 2021 | 9.15 | 3.56 | +157% |
| Apr 2020 | 0.49 | 0.20 | +147% |
| Jan 2020 | 0.97 | 2.23 | -56% |

## Coefficients

| Term | Coefficient | Robust SE | t |
|---|---|---|---|
| const | -6.503 | 0.713 | -9.1 |
| log_brent_gbp | 1.880 | 0.175 | 10.8 |
| month_Feb | -0.133 | 0.192 | -0.7 |
| month_Mar | -0.082 | 0.183 | -0.5 |
| month_Apr | -0.189 | 0.212 | -0.9 |
| month_May | -0.355 | 0.187 | -1.9 |
| month_Jun | -0.340 | 0.190 | -1.8 |
| month_Jul | -0.288 | 0.203 | -1.4 |
| month_Aug | -0.079 | 0.219 | -0.4 |
| month_Sep | -0.052 | 0.221 | -0.2 |
| month_Oct | -0.086 | 0.216 | -0.4 |
| month_Nov | 0.087 | 0.191 | 0.5 |
| month_Dec | 0.211 | 0.254 | 0.8 |

![Actual vs fitted](actual_vs_fitted.png)

![Gas vs oil](gas_vs_oil.png)

![Seasonality](seasonality.png)

![Rolling elasticity](rolling_elasticity.png)
