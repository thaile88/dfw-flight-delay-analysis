[DFW_GitHub_README.md](https://github.com/user-attachments/files/36516758/DFW_GitHub_README.md)
# Exploring Flight Delay Patterns at Dallas/Fort Worth International Airport (2025)

**Python | Pandas | NumPy | SciPy | Matplotlib | Seaborn | Power BI | Google Colab**

## Project Overview

This project investigates departure delay patterns at Dallas/Fort Worth International Airport (DFW) during 2025. It combines flight performance records from the U.S. Bureau of Transportation Statistics (BTS) with weather observations from the National Oceanic and Atmospheric Administration (NOAA) to explore how delays vary over time, across airlines and routes, and under different weather conditions.

The workflow includes data inspection, preprocessing, flight–weather integration, exploratory data analysis (EDA), statistical hypothesis testing, and an interactive Power BI dashboard. The analysis is observational: identified associations do not, by themselves, establish causation.

## Research Questions

1. How do DFW departure delays vary by month, day of week, and scheduled departure hour?
2. How do departure delay rates differ among airlines and destination routes?
3. What associations exist between departure delays and weather conditions, particularly wind speed, visibility, and precipitation?

## Data Sources and Scope

| Source | Data | Use |
| --- | --- | --- |
| [Bureau of Transportation Statistics (BTS)](https://www.transtats.bts.gov/) | 2025 monthly on-time flight performance records | Flight schedules, airline and route information, departure delays, and cancellation indicators |
| [NOAA National Centers for Environmental Information](https://www.ncei.noaa.gov/) | 2025 weather observations for the DFW area | Wind speed, visibility, precipitation, and other meteorological measurements |

The initial inspection covered 12 monthly BTS files (approximately **7.0 million** flight records across U.S. airports) and **12,892** NOAA weather observations. After filtering to DFW departures and excluding canceled flights, the principal flight analysis dataset contains **307,148 departures**.

A **significant departure delay** is defined as a departure delay of **15 minutes or more**. Early departures and delays shorter than 15 minutes are classified as not significantly delayed for this metric.

## Tools and Methods

- **Python / Google Colab:** notebook-based data processing and analysis.
- **Pandas and NumPy:** cleaning, transforming, joining, validating, and summarizing data.
- **Matplotlib and Seaborn:** exploratory visualizations.
- **SciPy:** chi-square tests of independence, Kruskal–Wallis tests, and Spearman rank correlations.
- **Power BI:** interactive reporting of flight performance, temporal patterns, airline/route comparisons, and weather associations.

### Analysis Workflow

1. **Data inspection:** inspect schemas, data types, missingness, duplicates, and the validity of delay indicators.
2. **Preprocessing:** combine monthly flight files, select DFW departures, handle cancellations, and prepare weather measurements.
3. **Data integration:** align flight records with weather observations for joint analysis.
4. **Exploratory analysis:** examine distributions and delay rates by time, airline, route, and weather category.
5. **Statistical analysis:** test whether observed differences and associations are statistically significant; consider effect sizes.
6. **Dashboard preparation:** engineer display-friendly categories and export a Power BI-ready dataset.

## Key Findings

| Metric | Result |
| --- | ---: |
| DFW departures analyzed (excluding canceled flights) | **307,148** |
| Departures delayed by 15+ minutes | **87,794** |
| Significant departure delay rate | **28.58%** |
| Mean departure delay | **19.16 minutes** |

- **Temporal patterns:** June had the highest monthly significant-delay rate (**37.26%**), while February had the lowest (**22.20%**). Sunday had the highest day-of-week rate (**31.87%**).
- **Airlines and routes:** American Airlines (AA) accounted for **159,293** analyzed departures, with a **35.04%** significant-delay rate. Among destination routes with at least 1,000 flights, **MSN** had the highest rate (**41.40%**).
- **Wind:** significant-delay rates rose across the displayed wind-speed categories, from **26.39%** in the lowest category to **51.15%** in the highest. Spearman correlation with departure delay minutes was positive but **very weak** (ρ = **0.0557**, p < 0.001).
- **Precipitation:** flights with recorded positive precipitation had a **57.97%** significant-delay rate, compared with **28.71%** for recorded zero precipitation. The chi-square association was statistically significant but relatively weak (Cramér's V = **0.1477**).
- **Visibility:** Spearman correlation with departure delay minutes was not statistically significant (ρ = **−0.0029**, p = **0.1047**).

**Interpretation:** Statistical significance should not be confused with a large practical effect. The weather findings describe associations in observational data and should not be interpreted as proof of a causal effect.

## Power BI Dashboard

The four-page dashboard includes:

1. **Departure Performance Overview** — total flights, delayed flights, delay rate, and delay distributions.
2. **Temporal Delay Patterns** — monthly, hourly, and day-of-week comparisons.
3. **Airlines & Routes Performance** — airline volumes, airline delay rates, and higher-delay destination routes.
4. **Weather Impact on Flight Delays** — delay rates by wind speed, visibility, and precipitation categories.

See the [dashboard files](dashboard/) for the Power BI project and PDF export.

<!-- Optional: add a dashboard screenshot after uploading images/dashboard_overview.png -->
<!-- ![DFW flight delay dashboard overview](images/dashboard_overview.png) -->


### Departure Performance Overview
![Departure Performance Overview](images/dashboard_overview.png)

### Temporal Delay Patterns
![Temporal Delay Patterns](images/temporal_patterns.png)

### Airlines & Routes Performance
![Airlines and Routes Performance](images/airlines_routes.png)

### Weather Impact Analysis
![Weather Impact Analysis](images/weather_analysis.png)

## Repository Structure

<box border radius="lg" padding={3} gap={2}>
  <row justify="end">
    <button size="sm" variant="outline" color="secondary" onClick={()=>GenUI.copy("## Repository Structure\n\n```text\ndfw-flight-delay-analysis/\n├── notebooks/\n├── dashboard/\n├── reports/\n├── images/\n├── README.md\n├── requirements.txt\n└── .gitignore\n```")}>
      <icon name="copy" size="xs"/> Copy
    </button>
  </row>
  <text preserveWhitespace size="sm">{'## Repository Structure\n\n```text\ndfw-flight-delay-analysis/\n├── notebooks/\n├── dashboard/\n├── reports/\n├── images/\n├── README.md\n├── requirements.txt\n└── .gitignore\n```'}</text>
</box>

## Running the Notebooks in Google Colab

1. Download the notebooks from this repository and open them in [Google Colab](https://colab.research.google.com/).
2. Obtain the 2025 BTS flight files and NOAA weather observations from the source websites above.
3. Place the input files in Google Drive using the directory structure expected by the notebooks. The existing notebooks reference:

   ```text
   /content/drive/MyDrive/Colab Notebooks/Flight_Delay_Analysis_2025/
   ```

4. Mount Google Drive when prompted and adjust the project path or input filenames if your Drive layout differs.
5. Run the notebooks **in numeric order**, since later steps use outputs from earlier processing stages.
6. If a required package is missing in Colab, install dependencies with `!pip install -r requirements.txt` after making the file accessible in the Colab runtime.

**Reproducibility note:** Raw and intermediate datasets are not included in this repository. The notebooks retain their original Google Drive-based workflow; recreating the analysis requires obtaining the source datasets and matching the expected input layout. The notebooks have not been independently re-executed end to end in a fresh Colab environment as part of this GitHub preparation.

## Limitations and Future Work

- Observational relationships cannot establish that weather conditions caused individual delays.
- Weather measurements from a nearby station and the timing of flight–weather matching may not fully capture conditions affecting each flight.
- Airline operations, network congestion, and other unmeasured factors may influence observed differences.
- Future work could explore multivariable models, additional airports or years, and predictive evaluation while accounting for confounding variables.

## Project Context

Independent data analysis and visualization project focused on applying data cleaning, integration, exploratory analysis, statistical inference, and business intelligence techniques to real-world aviation data.
