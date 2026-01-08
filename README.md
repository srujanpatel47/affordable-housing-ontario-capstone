# Affordable Housing in Ontario (SMAIRs 2011–2021)

## Overview
This project analyzes Ontario affordable housing delivery using SMAIR workbook data (2011–2021). 
I built a Service Manager × Year panel dataset and created indicators to compare RGI delivery via
public units vs. private-market rent supplements.

## Key Questions
- How did affordable housing delivery change over time (2011–2021)?
- How does delivery differ by Service Manager / region?
- What is the split between public units and rent supplements?

## Data
Source: SMAIR (2011–2021) workbooks.
Note: Raw data is not included in this repo. Processed, aggregated outputs are provided.

## Methods
- Cleaning + standardization across yearly workbooks
- Panel dataset construction (Service Manager × Year)
- KPI engineering (RGI/public units vs. rent supplements)
- Visual trend + regional comparisons

## Repo Structure
- `src/` scripts for cleaning + dataset creation
- `data/processed/` cleaned tables used for analysis
- `outputs/` charts and summary tables

## How to Run
1. Install requirements (if applicable)
2. Run scripts in `src/` to generate processed outputs
