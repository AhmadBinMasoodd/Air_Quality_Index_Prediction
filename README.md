# Global Air Quality Analysis & AQI Modeling

Notebook-driven analysis of the `Data/global_air_quality_data_10000.csv` dataset, covering exploratory data analysis, AQI computation, visualization, and both regression and classification models for air quality prediction.

## Repository Contents
- `colution.ipynb` — main notebook with EDA, AQI feature engineering, visualizations, and modeling workflows.
- `Notebook_Annotations.md` — cell-by-cell markdown notes to place before each notebook cell.
- `Data/global_air_quality_data_10000.csv` — source dataset (10k records of global air quality measurements).
- `IDS-Report.pdf` — existing project report.

## Dataset Overview
Core fields used in the notebook:
- Location/time: `Date`, `city`, `country`
- Pollutants: `pm2.5`, `pm10`, `no2`, `so2`, `co`, `o3`
- Weather context: `temperature`, `humidity`, `wind_speed`
- Engineered: `aqi`, `aqi_category`, `month`, `month_name`, `year`

## Setup
1) Use Python 3.10+ (any recent 3.x works).  
2) Install dependencies:
```
pip install pandas numpy matplotlib seaborn scipy scikit-learn
```

## How to Run
1) Open `colution.ipynb` in VS Code or Jupyter.  
2) Run cells sequentially (or Run All). The notebook reads the CSV from `Data/` relative to the repo root.  
3) Outputs include:
   - Data quality checks (missing values, duplicates, outliers).
   - AQI computation per record with category distribution plots.
   - City/country pollutant comparisons and pairwise correlations.
   - Multiple regression models predicting AQI and classification models predicting `aqi_category`.
   - Model comparison tables and feature importance visualizations.

## Notes
- The notebook currently contains saved code and a technical report cell; execute cells to regenerate metrics and figures in your environment.
- If you modify the dataset path or add columns, update the feature lists in the modeling section accordingly.

## Reusing the Notebook
- To attach markdown explanations directly in the notebook, copy the relevant sections from `Notebook_Annotations.md` and insert them as markdown cells above each code cell.
- Plots save to the output of each cell; no files are written to disk by default.
