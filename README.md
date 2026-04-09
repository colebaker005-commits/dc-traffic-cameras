# DC Traffic Cameras and Crash Rates: A Ward-Level Analysis

## Overview

This project examines whether the presence of automated traffic enforcement (ATE) cameras in Washington, D.C. correlates with changes in vehicle crash rates across the city's eight wards. As D.C. expands its camera network, this analysis asks a straightforward question: **are wards with more cameras seeing fewer crashes?**

The findings are mixed. Wards 5 and 7 — which have the highest camera density per capita — saw the largest decreases in crash rates between 2022 and 2025. But wards with fewer cameras, like Ward 3, saw crash rates increase despite having some camera coverage. The data suggests camera density may play a role, but is far from the only factor.

## Data Sources

| Dataset | Source | Description |
|---------|--------|-------------|
| ATE Camera Locations | [DC Open Data](https://opendata.dc.gov/) | All automated traffic enforcement camera locations, including enforcement type, status, and ward |
| Crash Data | [DC Open Data](https://opendata.dc.gov/) | Individual crash records from 2021–2025, including date, location, and ward |
| Ward Population | U.S. Census Bureau, 2020 Decennial Census | Population counts by ward used to calculate per-capita rates |

## Methodology

1. **Data collection**: Downloaded ATE camera location data and crash records from DC Open Data. Population figures come from the 2020 Census.
2. **Cleaning**: Filtered camera data to include only active, live cameras. Filtered crash data to isolate 2022 and 2025 records with valid ward assignments. Removed records with missing ward or date fields.
3. **Analysis**: Counted cameras and crashes per ward. Normalized both by ward population (per 10,000 residents) to allow fair comparison across wards of different sizes. Calculated the percentage change in crash rate from 2022 to 2025.
4. **Visualization**: Created a grouped bar chart comparing camera density to crash rate changes by ward.

## Key Findings

- **Wards 5 and 7** have the highest camera density (7.38 and 9.31 per 10,000 residents) and saw the largest crash rate decreases (−9.9% and −9.0%).
- **Ward 6** has the lowest camera density (1.66 per 10,000) and saw a slight crash rate increase (+2.1%).
- **Ward 3** saw the largest crash rate increase (+12.1%) despite moderate camera coverage.
- **Ward 2** saw a 4.8% increase in crashes, the highest raw crash rate in the city.

## Visuals

![DC Traffic Cameras vs. Crash Rate Changes by Ward](visuals/cameras_vs_crashes.png)

## Limitations

- **Correlation, not causation.** Camera placement is not random — cameras are installed in high-crash areas, which means the relationship runs in both directions.
- **No control for other interventions.** Road redesigns, speed limit changes, new bike lanes, and other infrastructure improvements are not accounted for.
- **2025 data may be incomplete.** Depending on when the data was pulled, 2025 crash totals may not represent a full year, which would skew comparisons.
- **Ward 8 excluded from final analysis** due to missing population data in the census table used.
- **Population figures are from 2020.** D.C. ward populations have shifted since the census, which could affect per-capita calculations.

## Repository Structure

```
├── README.md
├── data/
│   └── final_analysis.csv
└── visuals/
    └── cameras_vs_crashes.png
```

## Author

Cole Baker — Communications, Data Journalism
