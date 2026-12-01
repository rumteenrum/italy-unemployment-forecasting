# Forecasting Italy’s Unemployment Rate

An R project that compares approaches to modelling Italy’s monthly unemployment rate. It explores trends and seasonality in the unemployment series and examines how industrial production, the euro–US dollar exchange rate, retail turnover, and consumer prices relate to unemployment.

![Italy’s monthly unemployment rate from January 2000 to April 2025](Plots/unemployment_time_series.png)

## Data

The five monthly CSV exports are from Eurostat. They start in January 2000 and end between March and May 2025. `Main.R` reads the dates and observation values from `TIME_PERIOD` and `OBS_VALUE` and joins the series by month for the models that use economic indicators.

| File | Series | Eurostat dataset |
| --- | --- | --- |
| `Unemployment Rate.csv` | Italy’s unadjusted total unemployment rate, as a percentage of the labour force | [ei_lmhr_m](https://ec.europa.eu/eurostat/databrowser/view/ei_lmhr_m/default/table?lang=en) |
| `Production in Industry.csv` | Italy’s seasonally and calendar-adjusted industrial production volume index, 2021 = 100 | [sts_inpr_m](https://ec.europa.eu/eurostat/databrowser/view/sts_inpr_m/default/table?lang=en) |
| `EUR-USD Exchange Rate.csv` | Monthly average US dollars per euro | [ert_bil_eur_m](https://ec.europa.eu/eurostat/databrowser/view/ert_bil_eur_m/default/table?lang=en) |
| `Retail Trade Volume.csv` | Italy’s seasonally and calendar-adjusted retail net turnover index, excluding motor vehicles and motorcycles, 2021 = 100 | [sts_trtu_m](https://ec.europa.eu/eurostat/databrowser/view/sts_trtu_m/default/table?lang=en) |
| `Harmonized Index of Consumer Prices.csv` | Italy’s all-items HICP, 2015 = 100 | [prc_hicp_midx](https://ec.europa.eu/eurostat/databrowser/view/prc_hicp_midx/default/table?lang=en) |

Eurostat describes the terms for reusing these data in its [copyright and reuse notice](https://ec.europa.eu/eurostat/help/copyright-notice).

## Models and evaluation

- **Time-series forecasts.** Quadratic trend regression with monthly seasonality, Holt–Winters, and two seasonal ARIMA specifications use January 2020 as the start of the holdout period.
- **Smoothed fits.** LOESS, linear through cubic regression splines, and a smoothing spline show how the estimated trend changes with the smoothing method.
- **Economic indicators.** Generalized additive models explore nonlinear relationships. Gradient boosting uses an 80/20 split created with `caret::createDataPartition`, which yields a different evaluation setup from the chronological holdout.
- **Diagnostics.** The script reports RMSE and MAPE for selected models and AIC and BIC where calculated. [Plots/](Plots/) contains saved time-series charts, model fits, forecasts, and residual diagnostics.

## Run locally

Open `Project.Rproj` in RStudio or start R from the repository root. The project was configured for R 4.3.1. The supplied `renv.lock` records the `renv` version, so install the analysis packages explicitly on first setup.

```r
renv::restore()
renv::install(c(
  "ggplot2", "forecast", "tseries", "gridExtra", "dplyr", "DIMORA",
  "pdp", "ggcorrplot", "gbm", "caret", "tinytex", "reshape2"
))
```

Run the analysis from the same directory.

```r
library(reshape2)
source("Main.R")
```

The script prints model summaries and metrics and draws plots in the active R graphics device. The saved PNGs in `Plots/` are included for browsing on GitHub.
