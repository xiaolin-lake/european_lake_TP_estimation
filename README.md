Total phosphorus estimation at monitored European lake stations

Code and processed data accompanying:

**Beyond Water Color Alone: Multisource Estimation of Epilimnion Total Phosphorus across Monitored European Lakes**

## Overview

This project estimates epilimnion total phosphorus (TP) concentrations at monitored European lake stations using Sentinel-2 spectral information, meteorological variables, seasonal features, and lake and surrounding landscape characteristics.

The intended application is to supplement existing monitoring records with TP estimates on dates with usable satellite observations between field sampling visits. Performance at monitored stations should not be interpreted as evidence of reliable spatial extrapolation to unmonitored lakes or stations.

## Repository contents

- `training dataset.csv`: processed TP–Sentinel-2 matchup dataset with associated predictor variables.
- `data_training.ipynb`: notebook for model training and SHAP analysis.
- `README.md`: project overview, variable descriptions, and analysis workflow.

## Dataset

The public CSV contains a subset of the processed TP–Sentinel-2 matchup data and associated predictors. The full dataset cannot currently be redistributed because of third-party copyright restrictions. We are seeking permission from the original data providers and will expand the shared dataset as permissions are obtained. The public subset may not reproduce all results reported in the manuscript.

- Satellite-to-sampling time differences: 0–7 days.
- Dates are stored as `YYYY/MM/DD`.
- Station identifiers have been replaced with project-specific codes, and latitude and longitude coordinates have been omitted.

`log_TP` and derived spectral indices are not included as columns in the supplied CSV; they must be generated during analysis. The analysis uses `log10(TP)` for positive TP concentrations.

### Matching and processing

The supplementary methods describe the following workflow:

1. Standardize monitoring records, including sampling dates, station identifiers, TP concentrations, and depth information.
2. Retrieve Sentinel-2 L2A metadata through the Planetary Computer STAC API.
3. Identify satellite images overlapping each station.
4. Retain candidate images acquired on the sampling date or within the following seven days, rank them by temporal difference and cloud cover, and retain up to five candidates per sample.
5. Apply pixel-level quality screening using Sentinel-2 scene classification and Google Earth Engine cloud probability over a 3 × 3 pixel window.
6. Check extraction-window alignment between platforms and extract spectral information.

## Variable dictionary

Column names below are preserved exactly as they occur in the CSV, including capitalization and spaces.

### Observation identifiers and quality information

| Column | Description |
|---|---|
| `time_diff_days` | Difference between satellite acquisition date and TP sampling date. |
| `RS_datetime` | Satellite observation date. |
| `station_id` | Monitoring-station identifier used to group repeated observations. | 
| `TP_sample_date` | Date of the field TP observation. | 
| `gee_cloud_prob_mean` | Mean GEE cloud probability over the quality-assessment window. | 
| `gee_cloud_prob_min` | Minimum GEE cloud probability over the quality-assessment window. | 
| `gee_cloud_prob_max` | Maximum GEE cloud probability over the quality-assessment window. |
| `TP` | Observed total phosphorus concentration, used as the response variable. | 
| `TP sample depth` | Sampling-depth value or category associated with the TP observation. |

### Sentinel-2 spectral bands

The following columns contain values extracted from Sentinel-2 L2A imagery.

| Column | Spectral region |
|---|---|
| `B02` | Blue |
| `B03` | Green |
| `B04` | Red |
| `B05` | Red edge |
| `B06` | Red edge |
| `B07` | Red edge |
| `B8A` | Narrow near-infrared |
| `B08` | Near-infrared |
| `B11` | Shortwave infrared |
| `B12` | Shortwave infrared |

### Seasonal variables

| Column | Description |
|---|---|
| `DOY` | Day of year. | 
| `DOY_sin` | Sine encoding of day of year. | 
| `DOY_cos` | Cosine encoding of day of year. | 

### Meteorological variables

The supplementary methods anchor meteorological variables to the satellite observation date. `day0` denotes the satellite overpass date; `lag3` and `lag7` refer to the preceding three-day and seven-day windows, respectively.

| Columns | Description |
|---|---|
| `SSRD_day0`, `SSRD_lag3`, `SSRD_lag7` | Surface solar radiation downwards on the satellite date and over the three-day and seven-day windows. |
| `temperature_day0`, `temperature_lag3`, `temperature_lag7` | Air temperature on the satellite date and over the three-day and seven-day windows. The supplementary methods identify day-0 temperature as mean air temperature at 2 m. |
| `total_precipitation_day0`, `total_precipitation_lag3`, `total_precipitation_lag7` | Total-precipitation variables for the satellite date and the three-day and seven-day windows. | 
| `wind_speed_mean_day0`, `wind_speed_mean_lag3`, `wind_speed_mean_lag7` | Mean-wind-speed variables for the satellite date and the three-day and seven-day windows. | 
| `wind_speed_max_day0`, `wind_speed_max_lag3`, `wind_speed_max_lag7` | Maximum-wind-speed variables for the satellite date and the three-day and seven-day windows. |

### Lake and landscape characteristics

| Column | Description | 
|---|---|
| `Lake_area` | Lake surface area. | 
| `Depth_avg` | Average lake depth. | 
| `water_residence_time` | Lake water residence time. | 
| `Forest` | Forest cover within the 2 km lake buffer described in the supplementary methods. | 
| `Grassland` | Grassland cover within the lake buffer. |
| `Urban` | Urban cover within the lake buffer. | 
| `mean topsoil total P` | Mean topsoil total phosphorus; the supplementary methods specify 0–20 cm soil depth. |
| `soil_P_median` | Median soil phosphorus variable. | 
| `lake_size` | Lake-size category. | 
| `cropland` | Cropland cover within the lake buffer. |

## Analysis workflow

The analysis uses Random Forest and XGBoost regression, with log-transformed TP as the response variable.

Open `data_training.ipynb` in Jupyter Notebook or JupyterLab, set the CSV input path to the location of `training dataset.csv`, and run the cells in order. The workflow includes the following steps:

1. Load the CSV and check data types and missing values.
2. Apply the documented cleaning rules and generate `log_TP`.
3. Calculate the spectral indices and prepare the selected predictors.
4. Run the documented training, validation, and evaluation steps.
5. Generate model diagnostics and interpret feature contributions using SHAP.

## Data sources and attribution
The monitoring data sources described in the supplementary materials include GEMStat, IGB long-term monitoring datasets, German governmental portals, and the Austrian water-information portal. The satellite matching workflow uses Sentinel-2 L2A data accessed through Planetary Computer and Google Earth Engine. See the supplementary materials for monitoring-data sources and links. These sources describe the study dataset; their inclusion here does not imply that all source records are included in the public subset.


