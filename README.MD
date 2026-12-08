
# Formula 1 Qualifying Telemetry Analysis

## Project Overview

This project was for SDA 100, where I investigated the relationship between braking behaviour and sector performance in Formula 1 qualifying sessions.

**Research Question:**

"How is braking behaviour, particularly estimated deceleration and braking duration, associated with sector performance among Formula 1 drivers across different circuits?"

The analysis uses 2025 Formula 1 qualifying telemetry from five circuits to examine whether estimated braking behaviour is associated with the difference between a driver's sector time and the fastest sector time recorded in that session.

## Data Source

Data was retrieved from the [OpenF1 API](https://openf1.org/).

The analysis covers five 2025 Grand Prix qualifying sessions:

- Australian Grand Prix – Melbourne
- Japanese Grand Prix – Suzuka
- Bahrain Grand Prix – Sakhir
- Saudi Arabian Grand Prix – Jeddah
- Monaco Grand Prix – Monte Carlo

The dataset contains 99 selected fastest valid driver-laps, producing 297 sector-level observations.

## Project Files

| File | Description |
|---|---|
| `F1_final.Rmd` | Main R Markdown file containing data retrieval, cleaning, analysis and visualisations. |
| `README.md` | Project overview, data source and instructions for reproducing the analysis. |
| Dataset files | Stored data used by the analysis, if included in the project folder. |

## Requirements

To run this project, you will need:

- R
- RStudio (recommended)
- An internet connection to retrieve data from the OpenF1 API
- The R packages listed in the setup section of `F1_final.Rmd`

## How to Run

1. Download or extract the project folder.
2. Open `F1_final.Rmd` in RStudio.
3. Ensure the required R packages are installed.
4. Run the R Markdown file.
5. The document will retrieve the required data, process it, perform the analysis and generate the visualisations.

## Methodology

The analysis follows these main steps:

1. Retrieve qualifying session, driver, lap and telemetry data from OpenF1.
2. Select the fastest valid qualifying lap for each driver in each session.
3. Match telemetry observations to the selected laps.
4. Estimate braking duration and deceleration using consecutive telemetry observations.
5. Divide lap times into three sectors.
6. Calculate sector gaps relative to the fastest sector time in each session.
7. Visualise braking behaviour and sector performance.
8. Calculate Spearman rank correlations to examine associations between braking measurements and sector gaps.

## Important Notes

- Braking duration and deceleration are estimates derived from sampled telemetry, not direct measurements of brake force or exact pedal application time.
- Telemetry sampling frequency limits the precision of these estimates.
- Sector boundaries are estimated using cumulative sector durations.
- The analysis identifies associations, not causal relationships.
- Results are limited to the five selected qualifying sessions.

## Attribution

Telemetry data was obtained through the [OpenF1 API](https://openf1.org/).

The project was developed using R and its associated packages. External data sources and tools are acknowledged in the research report.
