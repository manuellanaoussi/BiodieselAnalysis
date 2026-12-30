
# What Drives Biodiesel Prices?
### An Analysis of U.S. Renewable Fuel Market Dynamics

**Author:** Manuella Naoussi  
**Institution:** Kennesaw State University  
**Program:** M.S. in Data Science and Analytics  
**Semester:** Fall 2025  

## Project Overview

As the world transitions toward more sustainable energy
sources, understanding the economic dynamics of renewable
fuels is increasingly important.

This project investigates the factors associated with
biodiesel price fluctuations in the United States, with
a particular focus on fossil diesel prices, agricultural
feedstock costs, energy policies, and global market
disruptions.

## Research Questions

- How have biodiesel and conventional diesel prices
  evolved over time?
- What economic and policy events coincide with major
  price fluctuations?
- How closely are biodiesel prices associated with
  diesel and agricultural feedstock prices?
- Can statistical and machine learning models help
  forecast future biodiesel prices?

## Data Sources

- [USDA Bioenergy Statistics](https://www.ers.usda.gov/)
- [U.S. Energy Information Administration (EIA)](https://www.eia.gov/)

## Methodology

The analytical workflow included:

1. Data collection, cleaning, and transformation
2. Exploratory data analysis
3. Historical price trend and volatility analysis
4. Correlation and multiple regression analysis
5. Policy and economic event analysis
6. Time-series forecasting using ARIMA
7. Predictive modeling using Random Forest
8. Scenario analysis

## Data Visualization

### Biodiesel vs. Conventional Diesel Price Trends

![Biodiesel and diesel price trends](biodiesel_event_plot.png)

*Figure 1. Historical biodiesel and conventional diesel
prices, highlighting major economic, geopolitical,
and policy events associated with market fluctuations.*

## Key Findings

| Metric | Reported Result |
|---|---:|
| Correlation with diesel prices | 0.83 |
| Correlation with feedstock prices | 0.87 |
| Multiple regression R² | 0.82 |
| Average biodiesel price premium | $0.61/gallon |
| Relative price volatility | 1.23x |

The original analysis suggests that biodiesel prices
are strongly associated with conventional diesel and
feedstock prices, while exhibiting greater volatility
than conventional diesel.

## Tools and Technologies

- R
- RStudio
- dplyr
- ggplot2
- forecast
- randomForest

## Repository Contents

| File | Description |
|---|---|
| `final_biodiesel_analysis_code.R` | Original analytical workflow |
| `US_Bioenergy_Statistics.csv` | USDA bioenergy dataset |
| `MDIUPUS2m.xls` | EIA dataset |

## Limitations

This exploratory academic study uses historical data
and statistical models to investigate market
relationships. The reported associations should not
be interpreted as causal effects. Forecasts are
subject to model assumptions, data limitations, and
changing market conditions.

## Project Reflection

This was my first end-to-end data science project,
completed during the first semester of my master's
program.

It introduced me to the challenges of working with
real-world data, applying statistical and predictive
models, and translating analytical findings into
meaningful insights.

This experience laid the foundation for my subsequent
work in data science and analytics.
