# Data

## Raw Data

### `Energy.xlsx`

**Source:** U.S. Energy Information Administration (EIA)  
**URL:** https://www.eia.gov/totalenergy/data/browser/?tbl=T01.01  
**Downloaded:** January 2026  

| Attribute | Value |
|---|---|
| Variable | Total Primary Energy Consumption |
| Units | Quadrillion British Thermal Units (Quad BTU) |
| Frequency | Monthly |
| Coverage | January 1973 – September 2025 |
| Observations | 633 |

**Columns:**
- `Month` — Year-month index (e.g., "Jan 1973")
- `Total Primary Energy Consumption` — Monthly total U.S. primary energy consumption in Quad BTU

**Preprocessing applied in code:**
1. Column names cleaned (spaces → underscores)
2. `Month` converted to `yearmonth` tsibble index
3. COVID-19 intervention dummy created: `covid = 1` for March–December 2020, else `0`
4. Training split: Jan 1973–Dec 2023 (n = 612)
5. Test split: Jan 2024–Sep 2025 (n = 21)

## Data Access

To update the dataset with newer EIA releases:
1. Visit the [EIA Data Browser](https://www.eia.gov/totalenergy/data/browser/?tbl=T01.01#/?f=M)
2. Select: Table 1.1 — Primary Energy Overview → Total Energy
3. Export as Excel and replace `data/raw/Energy.xlsx`
