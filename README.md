# Data center cooling optimization

## Run sequence

Run from the project root using a Jupyter kernel.

1. **`data.ipynb` — first pass:** Run from the start through **Align weather with electrical observations**. Stop before **Weather forecast archive**.
2. **`forecasting.ipynb`:** Run all cells to create validation results and test load forecasts (`load_forecasts_test.csv`).
3. **`data.ipynb` — second pass:** Run from **Weather forecast archive** to the end. This step reads the test planning times, downloads or resumes the forecast archive, and writes `demand_weather_test.csv`.
4. **`cooling_inputs.ipynb`:** Run all cells to create cooling coefficients, assumptions, and optimization inputs.
5. **`optimization.ipynb`:** Run all cells to calibrate caps, optimize day-ahead schedules, run the fixed replay, and summarize results.
6. **`periodic_replanning.ipynb`:** Run all cells to compare 1-, 3-, 6-, 12-, and 24-hour replanning with schedules held between replans. Writes `results/periodic_replanning/`.
7. **`operational_response.ipynb`:** Run all cells to add the hourly operating response, re-run the no-response benchmark through the same code, test both, and compare them. Writes `results/operational_response/`. The full run takes about 2–3 minutes (Gurobi 12, Apple laptop).

The first pass of `data.ipynb` reads the C3 workbook and ERA5 JSON from `data/raw/`. Forecast archive download requires internet access. Steps 5–7 require `gurobipy` and a valid Gurobi license. Steps 6–7 also refit the ARIMA model with `statsmodels`.

`optimization_tests.ipynb` was an earlier working copy of `periodic_replanning.ipynb`. It is deleted in the working tree and still in git history; it is not part of the run order.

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

## `periodic_replanning.ipynb` — scheduled replanning, schedule held between replans (implemented)

```text
COMPARE replanning every 1, 3, 6, 12, and 24 hours.
START each day with the existing day-ahead schedule and water cap.
AT each update, USE only load observations available before the cutoff.
UPDATE the load forecast for the remaining hours (ARIMA (1,1,0), fixed parameters).
KEEP the existing day-ahead weather forecast for the remaining hours.
SUBTRACT realized water use from the daily water budget.
REOPTIMIZE remaining hours under equipment, power, and water constraints.
MINIMIZE forecast unmet cooling, then minimize cost.
HOLD the latest hourly schedule until the next update (no response between updates).
REPLAY each hour against actual load and weather.
RECORD unmet cooling, water and electricity use, costs, violations, and replans.
TEST zero water, capacity shortfall, rolling water accounting, and information cutoffs.
PLOT scenario-by-interval heatmaps and same-day costs.
```

Because the schedule is held, any hour where actual load is above the schedule is counted as unmet, even when spare capacity exists. In the saved outputs, spare dry capacity within the power limit could have covered every such hour. These results are the benchmark for the next notebook.

## `operational_response.ipynb` — scheduled replanning plus hourly operating response (implemented)

```text
REBUILD the forecast snapshots and CHECK them against the saved periodic snapshots.
KEEP the replan solver from periodic_replanning.ipynb unchanged.
EACH HOUR, OBSERVE that hour's actual load and weather (idealized: known at the start of the hour, instant response).
IF the planned dispatch meets load and respects capacity, power, and the remaining cap, RUN it unchanged.
ELSE ADJUST dry/wet output with a small LP:
    hard limits: dry and wet capacity, electrical power limit, remaining daily water cap;
    minimize unmet cooling, then deviation from the schedule, then hourly cost.
FOR A (50/50), KEEP dry = wet unless that leaves load unmet; FLAG any emergency split exception.
REPORT any cooling still unmet; never relax the cap or add capacity.
ACCUMULATE water per UTC day; RESET at 00:00 UTC.
RUN both modes for every scenario and interval:
    NR_xxh = original no-response replay (NR_24h = original fixed replay);
    HR_xxh = same interval plus hourly response (HR_24h is NOT the fixed replay).
AUDIT that NR reproduces periodic_replanning and optimization outputs.
TEST 10 synthetic cases: no response needed, dry covers a gap, wet covers a gap within the cap,
    depleted cap, capacity/power limits, actual-weather effects, causality, water reset,
    benchmark reproducibility, and policy labels.
SUMMARIZE service, unmet cooling, water, remaining cap, cap exceedances, electricity, cost,
    violations, replans, forecast shortfalls, and response size, on the same eligible days.
COMPARE costs only where policies deliver the same service. Report benchmark-vs-response
    differences on unequal-service days as the cost of the extra service, not as savings.
SAVE day-level, hour-level (gzipped), and replan-event tables, figures, and a run manifest.
```

## Future work (not implemented)

- Response realism: ramp limits, part-load efficiency curves, start-up costs, sensor and reporting delays, and sub-hourly peaks.
- Updating the weather forecast during the day (replans currently keep the day-ahead weather forecast).
- Water-aware response: reserving water for later hours instead of covering the current hour's gap with the cheapest path.
- Trimming scheduled overproduction (the replay currently counts planned output above demand as resource use). In `operational_response.ipynb` this accounts for almost all of the cost difference between replanning intervals; see `excess_cost_usd`.
- Replaying the price and efficiency sensitivities through the replanning and response notebooks (currently base case only).
- Verifying the publication times of the historical weather forecasts.

## Model boundaries

- Use native C3 power as an HPC-load proxy and assume 1 kW of electrical load produces 1 kW of heat.
- Use 24-hour UTC planning blocks; exclude incomplete test boundary days.
- Use retrospective weather forecasts; historical publication times are unverified.
- Treat equipment curves, capacities, and price inputs as representative assumptions.
- Treat fixed-schedule replay as an energy-balance check, not a record of actual C3 operation.
- Treat the hourly operating response as an idealized control assumption: current-hour load and weather are known at the start of the hour, and the response is instant. It does not describe how C3 actually operates.
- Count a cost difference as a saving only when the compared policies deliver the same service on the same days.
