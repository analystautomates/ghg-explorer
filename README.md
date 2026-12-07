Canada's Industrial Emissions: Who, Where, and Is It Falling?

An end-to-end analysis of facility-level greenhouse gas (GHG) emissions in Canada: cleaning, exploratory analysis, statistical testing, and next-year emissions forecasting.

Questions
How have reported facility emissions changed over time, and how much of that change is real?
Which provinces and sectors drive emissions, and how does Alberta compare with the rest of Canada?
How concentrated are emissions among the largest facilities?
Can a facility's emissions next year be predicted better than "same as last year"?
Data

Environment and Climate Change Canada, Greenhouse Gas Reporting Program (GHGRP), facility-level emissions by gas, 2004–2024. Source: open.canada.ca (Open Government Licence – Canada)

About 20,700 facility-year rows, 15 columns
One row = one facility in one year; gases (CO2, CH4, N2O, HFC, PFC, SF6) as columns, plus a total in tonnes CO2e

The raw data is not stored in this repo. Download the facility CSV into data/raw/ to reproduce.

Key findings

1. The raw trend is misleading. Reported emissions jump by about 30 Mt in 2017. That's not a pollution spike: the reporting threshold was lowered, and the number of reporting facilities nearly tripled (about 600 to about 1,700). Tracking only the 1,179 facilities that reported every year from 2017 to 2024, emissions fell from about 278 Mt to 261 Mt (roughly −6%), with a sharp dip in 2020 during COVID-19.

2. Alberta produces over half of Canada's reported facility emissions. In 2024, Alberta accounted for 52.4% (about 152 Mt), more than Ontario (17.5%), Saskatchewan (9.5%) and Quebec (7.5%) combined. Mining, oil & gas makes up 65.6% of Alberta's facility emissions, compared with 18.3% in the rest of Canada, where manufacturing leads (44.7%).

3. Emissions are highly concentrated. Just 237 of 1,879 facilities (12.6%) produce 80% of reported emissions. Eight of the ten largest emitters are in Alberta, led by oil sands operations; the largest single facility emitted about 13.7 Mt in 2024.

4. The decline comes from a few coal power plants, not from typical facilities. The three largest reductions since 2017 were all Alberta coal-fired generating stations (Sundance −11.8 Mt, Keephills −5.6 Mt, Genesee −5.0 Mt), which together cut about 22 Mt. That's more than the whole group's net decline of about 17 Mt, which means the remaining facilities grew slightly on balance. This is consistent with Alberta's coal-power phase-out. A Wilcoxon signed-rank test confirms that the typical facility barely changed (median change −583 t, p = 0.79).

5. Year-over-year emissions are hard to beat with ML. For predicting a facility's emissions next year, the naive baseline ("next year = this year") had the lowest error (log MAE 0.172). Ridge regression came close (0.175); random forest (0.181) and gradient boosting (0.194) did worse, even when modelling the year-on-year change. Emissions are very persistent, and most large errors come from structural events (closures, conversions, new projects) that past emissions cannot signal.

Method
Notebook	What it does
01_first_look	Load the data, understand its structure
02_cleaning	Rename columns, fill missing gas values with 0, map NAICS codes to sectors, flag the 2017 threshold change
03_eda	Trends, provincial and sector breakdowns, concentration analysis, largest reductions
04_stats	Kruskal-Wallis (sector differences), Wilcoxon signed-rank (paired change 2017–2024)
05_forecasting	Lag features, time-based train/validation/test split, naive baseline vs Ridge, random forest and gradient boosting

Design choices

Non-parametric tests, because emissions are heavily right-skewed.
Trends and forecasting use 2017+ data (one consistent reporting threshold), and the forecast uses a time-based split, so the model never sees the future.
Log MAE is the main metric, so large and small facilities count equally. MAE in tonnes is dominated by a handful of giant sites.
Limitations
Facilities below the reporting threshold are not included, so these are not Canada's total emissions.
The analysis shows where emissions changed, not why. Policy, commodity prices, production levels and COVID-19 all play a part.
Facility totals can change when operations are split, merged or re-registered under a new ID.
How to run
bash
pip install -r requirements.txt
Download the GHGRP facility CSV into data/raw/
Run the notebooks in notebooks/ in order (01 → 05)
