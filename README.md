# Data center cooling optimization

## Run sequence

Run from the project root using a Jupyter kernel.

1. **`data.ipynb` — first pass:** Run from the start through **Align weather with electrical observations**. Stop before **Weather forecast archive**.
2. **`forecasting.ipynb`:** Run all cells to create validation results and test load forecasts.
3. **`data.ipynb` — second pass:** Resume at **Weather forecast archive**. Run the remaining cells to prepare weather and demand inputs. Keep the original data notebook kernel active, or rerun its first pass.
4. **`cooling_inputs.ipynb`:** Run all cells to create cooling coefficients, assumptions, and optimization inputs.
5. **`optimization.ipynb`:** Run all cells to calibrate caps, optimize, replay, and summarize results.

The first pass of `data.ipynb` reads the C3 workbook and ERA5 JSON from `data/raw/`. Forecast archive download requires internet access. Optimization requires `gurobipy` and a valid Gurobi license.

## `data.ipynb` — data preparation

```text
LOAD C3 hourly power workbook.
SELECT July 2024–August 2025 readings.
INSPECT timestamps, duplicates, missing values, and extremes.
GROUP consecutive missing readings.
PLOT the study period and low-reading event.
SAVE inspected readings and missing-block summary.
LOAD and inspect ERA5 weather.
CHECK weather coverage and humidity values.
CONVERT C3 timestamps from assumed America/Boise time to UTC.
SPLIT readings into training, validation, and test periods.
PLOT training load patterns and hourly-change correlations.
BUILD and score the 24-hour validation baseline.
CHECK weather alignment with electrical timestamps.
READ test planning times from forecasting output.
DOWNLOAD or resume archived weather runs into one JSON file.
CHECK forecast coverage for each test day.
EXPORT realized and forecast weather tables.
TREAT native C3 power as modeled heat demand.
JOIN test load forecasts, observed load, and weather.
CHECK and save the combined demand–weather table.
```

## `forecasting.ipynb` — load forecasts

```text
LOAD training readings and validation baseline.
FIT two ARIMA and two seasonal ARIMA candidates.
CHECK convergence, parameters, and 24-hour forecast outputs.
GENERATE rolling 24-hour validation forecasts.
COMPARE candidate MAE, RMSE, and bias on common hours.
SELECT ARIMA (1,1,0).
REFIT the selected model on training and validation data.
GENERATE rolling 24-hour test forecasts with fixed parameters.
COMPARE test forecasts with the 24-hour baseline.
SAVE test forecasts, scores, and validation results.
```

## `cooling_inputs.ipynb` — modeled cooling inputs

```text
LOAD split electrical data, test demand–weather data, and ERA5 weather.
SET electricity and water price proxies.
CALCULATE test forecast errors by forecast horizon.
SET native-scale equipment capacities, limits, and performance assumptions.
ESTIMATE wet-bulb temperature from air temperature and humidity.
CALCULATE dry-path electricity and wet-path electricity and water coefficients.
CHECK weather, heat demand, operating ranges, and input readiness.
CREATE forecast-weather planning and actual-weather replay tables.
CREATE July–August 2024 reference inputs using training mean load.
SAVE input tables, configuration, quality summary, and source-file hashes.
```

## `optimization.ipynb` — day-ahead optimization and fixed replay

```text
LOAD configuration and cooling input tables.
CHECK matching plan-hour keys and complete daily inputs.
DEFINE base and one-at-a-time price and efficiency sensitivities.
DEFINE 24-hour Gurobi cooling dispatch with equipment and power limits.
DEFINE A as a fixed 50/50 split, B as uncapped minimum cost, and C as capped minimum cost.
SOLVE reference days and set five water caps from peak daily reference use.
SOLVE A, B, and C for each test day and sensitivity.
REPLAY fixed schedules against actual load and weather.
CHECK cooling shortfall, excess cooling, equipment limits, and water caps.
SOLVE known-load and known-weather diagnostic benchmarks.
SAVE daily results, hourly schedules, and replay data.
CHECK B-versus-A cost ordering and water-cap cost monotonicity.
IDENTIFY the hottest seven consecutive test days.
COMPARE replay costs on days when both scenarios meet service constraints.
SUMMARIZE full-test and hottest-week results.
DIAGNOSE shortfall days, equipment violations, and water-cap exceedances.
PLOT an example cooling mix and save run metadata.
```

## Next to be coded — periodic replanning

```text
COMPARE replanning every 1, 3, 6, 12, and 24 hours.
START each day with the existing day-ahead schedule and water cap.
AT each update, USE only load observations available before the cutoff.
UPDATE the load forecast for the remaining hours.
KEEP the existing day-ahead weather forecast for the remaining hours.
SUBTRACT realized water use from the daily water budget.
REOPTIMIZE remaining hours under equipment, power, and water constraints.
MINIMIZE forecast unmet cooling, then minimize cost.
FOLLOW the latest hourly schedule until the next update.
REPLAY each hour against actual load and weather.
RECORD unmet cooling, water and electricity use, costs, and violations.
RECORD replans and infeasible replans.
COMPARE policies on the same test days and cap scenarios.
TEST forecast errors, water limits, capacity shortfalls, and information cutoffs.
```

## Model boundaries

- Use native C3 power as an HPC-load proxy and assume 1 kW of electrical load produces 1 kW of heat.
- Use 24-hour UTC planning blocks; exclude incomplete test boundary days.
- Use retrospective weather forecasts; historical publication times are unverified.
- Treat equipment curves, capacities, and price inputs as representative assumptions.
- Treat fixed-schedule replay as an energy-balance check, not a record of actual C3 operation.
