# Household Electricity Consumption Forecasting

**Course:** STA3050 – Time Series Analysis and Forecasting  
**Project title:** Analysis of Historical Household Electricity Consumption Patterns and Forecasting Future Electricity Consumption

## Project overview

This project analyses historical household electricity consumption and compares forecasting approaches for hourly **Global Active Power (kW)**. The data come from the UCI Individual Household Electric Power Consumption dataset, which records measurements at one-minute intervals for a single household in Sceaux, France.

The supplied project notebook downloads the dataset from UCI, validates its timestamps, examines missing measurements, aggregates minute-level readings to hourly averages, explores temporal patterns, tests stationarity, fits forecasting models and compares their forecast accuracy.

## Repository contents

```text
STA3050-Household-Electricity-Forecasting/
├── README.md
├── notebooks/
│   └── STA3050_Household_Electricity_Forecasting_Project_Final.html
├── reports/
│   ├── STA3050_Full_Project_Report.pdf
│   └── STA3050_Household_Electricity_Forecasting_Notebook_Export.pdf
└── data/
    └── README.md
```

- **Notebook HTML:** An executed HTML export of the Colab notebook, including code cells, outputs, tables and figures.
- **Full project report:** A concise written report describing the data, methods, findings, limitations and references.
- **Notebook PDF export:** A longer print-style export of the executed notebook.
- **Data:** The raw UCI dataset is not stored in this repository. The notebook downloads it directly from UCI when run.

> The uploaded ZIP contained the HTML notebook export, not the original editable `.ipynb` notebook. For a fully reproducible GitHub project, add the original `.ipynb` file from Google Colab to the `notebooks/` folder when available. The HTML file is useful for viewing the recorded work but is not a substitute for the editable notebook source.

## Dataset

- **Source:** [UCI Individual Household Electric Power Consumption](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption)
- **Original observations:** 2,075,259 one-minute records
- **Original variables:** 9 columns (Date, Time and seven electricity measurements)
- **Study period:** 16 December 2006 to 26 November 2010
- **Forecasting target:** Global Active Power, measured in kilowatts (kW)

The observations describe one household. Findings should therefore not be generalised automatically to all households or the national electricity grid.

## Main workflow

1. Download and inspect the original minute-level dataset.
2. Combine the date and time fields and validate chronological order and timestamp intervals.
3. Examine missing values. The notebook reports 25,979 missing rows (about 1.252%) across all seven measurement variables; these occur together at the same timestamps.
4. Aggregate Global Active Power to hourly averages, retaining an hourly value only when at least 48 of 60 minute readings are available (an 80% coverage rule).
5. Explore monthly, daily/hourly, weekday, distributional and seasonal patterns.
6. Apply ADF and KPSS stationarity tests and inspect ACF/PACF behaviour.
7. Fit and compare statistical and machine-learning forecasting approaches, including ARIMA, SARIMA, Random Forest, Seasonal Naive and Holt-Winters.
8. Evaluate forecast errors using the comparison protocols documented in the report.

## Selected reported results

The hourly aggregation produced **34,589 hourly timestamps**, of which **34,150** met the 80% data-coverage rule; **439** hourly values were left missing. The mean hourly Global Active Power among valid hours was approximately **1.0916 kW**.

In the report's common-sample 24-hour walk-forward comparison (6,490 shared timestamps), the Random Forest model recorded MAE **0.437681 kW**, RMSE **0.597299 kW** and MAPE **64.8071%**. The original SARIMA was close behind, with MAE **0.445840 kW** and RMSE **0.606230 kW**. The report explicitly notes that walk-forward results for ARIMA(1,0,1) and the simplified SARIMA were not available in that common-sample comparison, so it does not claim a final ranking across every model.

## Reproducing the analysis

1. Download the original `.ipynb` notebook from Google Colab and place it in `notebooks/` (the uploaded ZIP for this repository contained only the HTML export).
2. Open the `.ipynb` file in Google Colab or Jupyter Notebook.
3. Run the cells in order. The notebook downloads the UCI dataset as part of its workflow.
4. Refer to the PDFs in `reports/` for the documented methodology and recorded results.

The exact package versions and runtime environment should be recorded in a future `requirements.txt` or environment file if the notebook is to be reproduced outside the original Colab session.

## References

- Hebrail, G., & Berard, A. (2012). *Individual household electric power consumption* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C58K54
- Hyndman, R. J., & Koehler, A. B. (2006). Another look at measures of forecast accuracy. *International Journal of Forecasting, 22*(4), 679–688. https://doi.org/10.1016/j.ijforecast.2006.03.001

See the full project report for the complete reference list.
