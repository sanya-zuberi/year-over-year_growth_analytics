# Year-over-Year Growth Analytics

Tracking how the EV charging network grew from 2022 to 2024 across stations, chargers, sessions, revenue and customers, with the drivers and inhibitors of growth and strategic recommendations.

## The Question

How did the network grow, what drove the growth and what held it back? This project builds the growth KPIs, compares each year with the one before, follows the monthly trend, splits the change in revenue across its four causes, checks whether new stations ramp up, follows customers year by year, compares regions and chargers, and shows what a new station adds. Station numbers grew from 8 to 33 over the period, so alongside totals the analysis uses per-station and per-customer measures to separate real growth in demand from the effect of adding stations.

## Repo Structure

```
├── notebooks/        → full analysis notebook
├── output/           → CSV outputs and chart images
├── dashboard/        → Power BI .pbix file + page screenshot
├── slides/           → presentation deck
└── documentation/    → trend analysis report
```

## Data

The source is the EV charging dataset: `stations` (33 stations in 9 regions, with activation year and number of chargers), `chargers` (199 chargers) and `sessions` (294,024 sessions from 8,000 customers, January 2022 to December 2024). The raw file is not included in this repo. It is hosted as a Kaggle Dataset: https://www.kaggle.com/datasets/sanyazuberi/ev-charging-raw-dataset.

There are no missing values in the key columns. 8 stations opened in 2022, 9 in 2023 and 16 in 2024, and all 33 have their first session on 1 January of their activation year, so each station is treated as open from that date. Revenue is the total cost of sessions, in the dataset's price units.

Output files (in `output/`):
- `growth_kpis_yearly.csv` and `growth_kpis_yoy.csv`: the growth KPIs by year, with YoY growth and the compound annual growth rate (CAGR)
- `monthly_trend.csv`: stations open, sessions, revenue, active customers and sessions per station-day by month, with growth on the same month a year earlier
- `revenue_bridge.csv`: the change in revenue split across the number of stations, sessions per station-day, energy per session and price per kWh
- `station_cohort_productivity.csv` and `station_ramp_up.csv`: sessions and revenue per station-day by the year a station opened and by months since opening
- `customer_flows_yearly.csv`, `customer_frequency_yearly.csv` and `customer_concentration_yearly.csv`: new, returning, reactivated and lost customers, sessions per customer and revenue concentration
- `region_year.csv` and `region_growth_summary.csv`: stations, sessions and revenue by region and year
- `chargers_by_type_year.csv`, `revenue_by_charger_type_year.csv` and `revenue_by_user_type_year.csv`: the mix by charger type and user type
- `price_and_demand.csv`: price changes against changes in demand per station
- `growth_drivers_inhibitors.csv`: the drivers and inhibitors with their evidence
- `station_scenarios.csv`: what a larger network would earn at 2024 productivity and price
- `kpi_summary.json`: headline figures
- `figures/`: the 6 charts saved by the notebook

## How the Analysis Was Done

- **Growth KPIs.** Stations and chargers at year end, active customers, new customers, sessions, energy, revenue, price per kWh, revenue and energy per session, sessions and revenue per station per day, sessions and revenue per active customer and charger busy time. YoY growth compares each year with the previous one, and CAGR is the steady yearly rate from 2022 to 2024.
- **Station-days.** The number of stations times the days they were open. Using station-days and sessions per station-day separates the effect of adding stations from the productivity of a station.
- **Revenue bridge.** The change in revenue is split exactly across four factors that multiply to give revenue: station-days, sessions per station-day, energy per session and price per kWh. The contributions add up to the change in revenue.
- **Same-store and ramp-up.** Stations are grouped by the year they opened, and sessions per station per day are compared across years and across months since opening.
- **Customer flows.** An active customer has at least one session in the year. New customers have their first ever session that year, returning customers were active the year before, reactivated customers had stopped for a year or more, and lost customers were active the year before but not this year.
- **Concentration.** The share of revenue from the top 1% and 10% of customers, and from customers with 25 or more sessions in the year.
- **Charger busy time.** The minutes chargers were in use as a share of the minutes they were available. Overlapping sessions are not merged.
- **New-station scenario.** An illustration, not a forecast: sessions and revenue at 2024 productivity and price for 33, 40, 50 and 60 stations, and what each would need from customers.

## Key Findings

- **Revenue and sessions quadrupled.** Revenue grew 4.4 times, from 1,028,772 to 4,554,554 (CAGR 110.4%), and sessions 4.1 times, from 40,640 to 167,252 (CAGR 102.9%), exactly in line with stations (8, 17 and 33).
- **The growth is the number of stations.** It explains 95.4% of the 3.5 million of revenue added since 2022 and 117.8% of the 2024 gain. Station-days explain 99.95% of the variation in monthly sessions (R² = 0.9995).
- **Growth comes in yearly steps,** each January when stations open. Within each year, December sessions are within 2% of January.
- **New stations do not ramp up and old stations do not grow.** A station sells 13.9 sessions a day in its first 3 months and 13.8 after 24 months. The stations opened in 2022 sold 13.92, 13.83 and 13.81 sessions a day in 2022, 2023 and 2024.
- **Price was the swing factor.** The 2023 rise of 25% added 376,851 (24.2% of that year's gain) and the 2024 cut of 8% took back 290,767 (14.8%), while sessions per station per day changed by only -0.26% and -0.24%.
- **The customer base did not grow.** Active customers went from 7,669 to 5,977 to 6,000. Only 8,000 customers have ever charged: 7,669 first appeared in 2022, 329 in 2023 and 2 in 2024. The 2,021 customers lost in 2023 had one session on average, against 6.8 for those who stayed.
- **Growth came from frequency.** Sessions per active customer rose from 5.3 to 14.4 to 27.9, and customers with 25 or more sessions now earn 75% of revenue (35% in 2022).
- **Growth is spread across regions** and follows the number of stations. The North West added the most (621,701) and Wales the least (97,857). Revenue per station is 129,955 to 151,093 everywhere except Wales (97,857).
- **The value of a session is falling.** Revenue per session went from 30.04 to 27.23 in 2024 and energy per session from 49.5 to 46.3 kWh over two years, as 50 kW chargers grew to 48% of the network. The 300 kW share of revenue fell from 39.3% to 30.8%.
- **Chargers are idle most of the time.** They are in use 5.7% of the time, so more chargers add capacity, not demand.

## Growth KPIs

| Measure | 2022 | 2023 | 2024 | YoY 2023 | YoY 2024 |
|---|---|---|---|---|---|
| Stations (year end) | 8 | 17 | 33 | +112.5% | +94.1% |
| Chargers (year end) | 43 | 102 | 199 | +137.2% | +95.1% |
| Active customers | 7,669 | 5,977 | 6,000 | -22.1% | +0.4% |
| Sessions | 40,640 | 86,132 | 167,252 | +111.9% | +94.2% |
| Revenue | 1,028,772 | 2,587,774 | 4,554,554 | +151.5% | +76.0% |
| Price per kWh | 0.51 | 0.64 | 0.59 | +25.0% | -8.0% |
| Revenue per session | 25.31 | 30.04 | 27.23 | +18.7% | -9.4% |
| Sessions per station per day | 13.92 | 13.88 | 13.85 | -0.3% | -0.2% |
| Sessions per active customer | 5.30 | 14.41 | 27.88 | +171.9% | +93.4% |

## What Drove the Growth in Revenue

| Factor | 2022 to 2023 | Share | 2023 to 2024 | Share |
|---|---|---|---|---|
| Number of stations | +1,273,949 | 81.7% | +2,317,117 | 117.8% |
| Price per kWh | +376,851 | 24.2% | -290,767 | -14.8% |
| Energy per session | -87,330 | -5.6% | -51,187 | -2.6% |
| Sessions per station-day | -4,468 | -0.3% | -8,383 | -0.4% |
| **Total change in revenue** | **+1,559,002** | | **+1,966,780** | |

Without the 2024 price cut, revenue would have grown by about 2.26 million in 2024 instead of 1.97 million.

## Customers

| Year | Active | New | Returning | Reactivated | Lost | Retention |
|---|---|---|---|---|---|---|
| 2022 | 7,669 | 7,669 | | | | |
| 2023 | 5,977 | 329 | 5,648 | 0 | 2,021 | 73.6% |
| 2024 | 6,000 | 2 | 5,977 | 21 | 0 | 100% |

## Growth Drivers and Inhibitors

| Type | Factor | Evidence |
|---|---|---|
| Driver | Station roll-out | Stations grew from 8 to 33, and station-days explain 118% of the 2024 revenue gain |
| Driver | Fully productive from day one | 13.9 sessions a day in a station's first 3 months, the same as after 24 months |
| Driver | Price rise in 2023 | +25% added 24% of the 2023 gain with no visible loss of demand |
| Driver | Existing customers charging more often | Sessions per active customer rose from 5.3 to 27.9 |
| Inhibitor | No customer acquisition | Only 2 new customers in 2024 |
| Inhibitor | No same-station growth | Sessions per station-day: 13.92, 13.88, 13.85 |
| Inhibitor | Price cut in 2024 | -8% removed 15% of the 2024 gain, with no extra demand |
| Inhibitor | Falling value of a session | Revenue per session 30.0 to 27.2, energy per session 49.5 to 46.3 kWh |
| Inhibitor | Low use of chargers | In use 5.7% of the time |
| Inhibitor | Revenue rests on frequent customers | Customers with 25+ sessions earn 75% of revenue (35% in 2022) |

## What a New Station Adds

An illustration at the 2024 productivity and price, where one station adds about 138,000 in revenue a year:

| Stations | Sessions | Revenue | Growth on 2024 | Sessions per customer (6,000) | Customers needed |
|---|---|---|---|---|---|
| 33 (2024) | 167,252 | 4,554,554 | 0% | 28 | 6,000 |
| 40 | 202,730 | 5,520,672 | +21% | 34 | 7,273 |
| 50 | 253,412 | 6,900,840 | +52% | 42 | 9,091 |
| 60 | 304,095 | 8,281,008 | +82% | 51 | 10,909 |

The data has no costs, capacity limits or demand forecast, so this shows what growth would need, not what will happen.

## Recommendations

**Growth**
1. **Plan customers together with stations.** A station adds about 138,000 a year at 2024 levels, but only if there are customers to charge. Going to 50 stations needs 42 sessions per customer (from 28) or about 9,100 customers.
2. **Win new customers.** Only 2 joined in 2024. Set an acquisition target, test channels such as fleet and public users, and track new and active customers every month.
3. **Hold the price and test changes first.** The 2023 rise kept demand and the 2024 cut cost 290,767 with no extra sessions. Test price changes at a few stations before a network change.
4. **Use the spare capacity.** Chargers are in use 5.7% of the time, so fill the existing chargers before adding more.

**Monitoring**
5. **Track a small set of KPIs every month:** new customers, active customers, sessions per active customer, sessions per station per day (about 13.9), revenue per station and price per kWh.
6. **Watch the value of a session.** Revenue and energy per session are falling as 50 kW chargers grow, so look at the charger mix of new stations.
7. **Review the Wales station.** It earns 97,857 a year against 129,955 to 151,093 per station elsewhere.

## Dashboard

Built in Power BI as one page: YoY growth cards and a table of the growth KPIs by year, an index chart (2022 = 100) for stations, sessions, revenue and customers, revenue with price per kWh, monthly sessions with stations open, sessions per station per day, the revenue bridge, the customer base by year, revenue added by region and the drivers and inhibitors table.

See `dashboard/` for the `.pbix` file and a screenshot.

## Reproducing This Project

1. Download the raw dataset from the Kaggle link above.
2. Run the notebook in `notebooks/` from top to bottom in a fresh session. Set `DATA_PATH` to the location of the dataset. It writes the CSV files, `kpi_summary.json` and the `figures/` folder, and takes under a minute.
3. Open the `.pbix` in `dashboard/` and refresh the data sources if the CSV paths have changed.

## Tools Used

Python (pandas, NumPy, Matplotlib, Seaborn) · Kaggle Notebooks · Power BI

## Limitations

- The data appears simulated: every station sells the same amount from its first day, with no seasonality, no ramp-up and no response to price, and customers are a fixed pool. Real networks usually behave differently, so these findings describe this dataset.
- Costs, margins and capacity limits are not in the data, so the analysis measures revenue, not profit, and the new-station table is an illustration based on 2024 averages.
- The price findings rest on two price changes, so they are a pattern and not a measurement of how customers react to price.
- Stations are treated as open from 1 January of their activation year, which matches each station's first session. Charger busy time does not merge overlapping sessions.
- Revenue is in the dataset's price units.
