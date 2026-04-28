# The Digital Gold Narrative: Macroeconomic Factors Driving Global Cryptocurrency Adoption

Cross-country econometric analysis examining the relationship between macroeconomic indicators and cryptocurrency adoption (2020–2024). Part of **CCST9080 Fintech: Financial Inclusion, Emerging Markets, and Social Value** at HKU.

## Overview

This project investigates whether inflation, remittances, internet penetration, financial exclusion, and GDP per capita explain national cryptocurrency adoption patterns. Using panel data from 50 countries, we compare OLS regression against Random Forest models to test for linear vs. non-linear relationships.

**Key Finding:** While linear regression shows weak explanatory power (R² = 0.053), Random Forest reveals strong non-linear relationships (R² = 0.753), suggesting macroeconomic factors interact conditionally rather than additively.

## Data

- **Source:** Chainalysis Global Crypto Adoption Index, World Bank Open Data  
- **Coverage:** 50 countries across 6 regions (2020–2024)  
- **Variables:** Crypto Adoption Index, Inflation Rate, Remittances (% GDP), Internet Penetration, Bank Account Ownership, GDP per Capita

## Requirements

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels scipy
```

## Repository Structure

```
├── data/
│   └── crypto_adoption_data.csv    # Input dataset
├── crypto_adoption_analysis.ipynb  # Main analysis notebook
└── README.md
```

## Usage

1. Run the analysis:

   ```bash
   jupyter notebook crypto_adoption_analysis.ipynb
   ```

2. Output files:
   - `data/crypto_adoption_cleaned.csv` — processed dataset
   - `model_results.csv` — R² and RMSE comparison metrics

## Group 1 Members

- Cheng, Yuk Sum
- Delafontenelle, Lena Liv Emma
- James, William Thomas Bevan
- Ukai, Koki
- Wu, Xiaohan
