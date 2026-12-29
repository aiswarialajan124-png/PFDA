# Irish Wind Analysis
Data Analytics project for *Programming for Data Analytics*. It analysis hourly Met Éireann weather records to assess wind energy potential across Ireland.

## Contents
| File | Description |
|---|---|
| `wind_analysis.ipynb` | The full analysis, saved with all outputs. |
| `requirements.txt` | Python packages needed. |
| `data/` | Raw station CSV files (not committed, see below). |
| `data/wind.db` | SQLite database built by the notebook |

## Data
Hourly observations from eight Met Éireann stations: Malin Head, Belmullet, Valentia Observatory, Shannon Airport, Cork Airport, Dublin Airport, Mullingar and Gurteen. Records start between 1946 and 2008 and run to October 2026. Source: [Met Éireann Historical Data](https://www.met.ie/climate/available-data/historical-data), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The raw files total about 375 MB, so they are not stored in this repository. To download them:

1. Open the Historical Data page, set the toggle to **Open** and the data type to **Hourly Data**.
2. Search for each station and click **Download Full CSV**.
3. Save each file in `data/` as `<station>_hourly.csv`, for example `malin_head_hourly.csv`, `dublin_airport_hourly.csv`, `cork_airport_hourly.csv`, `belmullet_hourly.csv`, `shannon_airport_hourly.csv`, `valentia_observatory_hourly.csv`, `mullingar_hourly.csv` and `gurteen_hourly.csv`.

## Running the notebook
Requires Python 3.9 or later.

```bash
pip install -r requirements.txt
jupyter notebook wind_analysis.ipynb
```

Run all cells in order from the `project` folder. Running everything takes several minutes (loading the data, building the database and training the models).

## What the notebook does 
1. Loads and cleans the station files (different headers, quality codes, knots to m/s, calm winds, missing hours).
2. Summarises and plots wind speed by station, month and hour of day.
3. Estimates the capacity factor of a generic 3 MW turbine at each station.
4. Tests for long-term trends in annual mean wind speed.
5. Compares the results with Met Éireann's published 1991-2020 averages.
6. Stores the cleaned data in SQLite and predicts wind speed up to 48 hours ahead at Malin Head with scikit-learn, compared with persistence and mean baselines.

## Findings
Malin Head is the windiest station (mean 7.8 m/s) and Mullingar the calmest (3.7 m/s).
- Wind is strongest in winter and calmest in July and August at every station.
- A generic 3 MW turbine at 80 m hub height would have a capacity factor of about 56% at Malin Head and 14% at Mullingar. These are best read as a ranking, not a forecast.
- Annual mean wind speed has declined significantly at five stations (about 0.1 to 0.15 m/s per decade, 0.35 at Mullingar) and shows no significant trend at the others. Mullingar's wind quality code changes in 2008, and Met Éireann lists the station as closed in 2007/2008, so its trend needs caution.
- A gradient boosting model predicts Malin Head wind speed 24 hours ahead with an RMSE of 3.28 m/s (R² 0.23), about 12% better than predicting the average. Pressure change over the last 3 hours is its most important feature. Beyond about a day the model adds little over climatology.

## References
- Curley, M., Coonan, B., Ruth, C.E. and Ryan, C. (2023). *Ireland's Climate Averages 1991-2020*. Climatological Note No. 22. Met Éireann. https://www.met.ie/cms/assets/uploads/2023/09/Irelands-Climate-Averages_1991-2020.pdf. Used to check station mean wind speeds.
- Irish Times. *Irish climate warming in line with global trends*. https://www.irishtimes.com/news/irish-climate-warming-in-line-with-global-trends-1.1193158. Compared with trend results.
- Kildare County Council. *Climate Change Adaptation Strategy 2019-2024*, Table 5.1. https://kildarecoco.ie/YourCouncil/Publications/ClimateAction/KildareClimateChangeAdaptationStrategy2019-2024/inc/html/36.html. Compared with trend results.