Canada's Industrial Emissions: Who, Where, and Is It Falling?

An end-to-end analysis of facility-level greenhouse gas (GHG) emissions in Canada: cleaning, exploratory analysis, statistical testing, and next-year emissions forecasting.

Questions
How have reported facility emissions changed over time, and how much of that change is real?
Which provinces and sectors drive emissions, and how does Alberta compare with the rest of Canada?
How concentrated are emissions among the largest facilities?
Can a facility's emissions next year be predicted from its history?
Data

Environment and Climate Change Canada, Greenhouse Gas Reporting Program (GHGRP), facility-level emissions by gas. Source: open.canada.ca (Open Government Licence – Canada)

About 20,700 facility-year rows, 15 columns
One row = one facility in one year; gases (CO2, CH4, N2O, HFC, PFC, SF6) as columns, plus a total in tonnes CO2e

The raw data is not stored in this repo. Download the facility CSV into data/raw/ to reproduce.

Key findings

Numbers below come from the notebooks. Replace each [ ] with your result.

The raw trend is misleading. The reporting threshold was lowered in 2017, adding [N] smaller facilities. Among the [N] facilities that reported every year since 2017, emissions changed by [X]% from 2017 to [latest year].
Alberta dominates. Alberta produced [X]% of Canada's reported facility emissions in [latest year], with [sector] making up [X]% of the province's total, compared with [X]% in the rest of Canada.
Emissions are highly concentrated. Just [N] facilities ([X]%) produce 80% of reported emissions.
Sectors differ significantly. A Kruskal-Wallis test across the four largest sectors gave p = [p], with median facility emissions ranging from [X] t to [X] t.
Simple models forecast best. For next-year emissions, Ridge regression had the lowest log MAE (0.175), ahead of random forest (0.188) and gradient boosting (0.201). A naive baseline ("next year = this year") scored [X].
Method
Notebook	What it does
01_first_look	Load the data, understand its structure
02_cleaning	Rename columns, fill missing gas values with 0, map NAICS codes to sectors, flag the 2017 threshold change
03_eda	Trends, provincial and sector breakdowns, concentration analysis
04_stats	Kruskal-Wallis (sector differences), Wilcoxon signed-rank (paired change over time)
05_forecasting	Lag features, time-based train/validation/test split, naive baseline vs Ridge, random forest and gradient boosting

Design choices

Non-parametric tests, because emissions are heavily right-skewed.
Forecasting uses only 2017+ data (one consistent reporting threshold) and a time-based split, so the model never sees the future.
Log MAE is the main metric, so large and small facilities count equally. MAE in tonnes is dominated by a handful of giant sites.
Limitations
Facilities below the reporting threshold are not included, so these are not Canada's total emissions.
Statistical tests show that emissions changed, not why. Policy, commodity prices, production levels and COVID-19 (2020) all play a part.
Forecasting errors are largest for facilities that open, close or change operations, which history alone cannot predict.
How to run
bash
pip install -r requirements.txt
Download the GHGRP facility CSV into data/raw/
Run the notebooks in notebooks/ in order (01 → 05)
