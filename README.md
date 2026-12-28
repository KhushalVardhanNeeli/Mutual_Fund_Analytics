# Indian mutual fund analytics

How do funds compare on performance and risk? This Bluestock capstone brings fund prices, holdings, and transaction data into a common database, then uses those records to compare schemes. Net asset value (NAV) is the value per fund unit.

## Explore a result first

Open the [fund scorecard](reports/fund_scorecard.csv) for a fund-by-fund comparison. Use the [data dictionary](reports/data_dictionary.md) to interpret its inputs, or follow the [performance notebook](notebooks/04_performance_analytics.ipynb) to see how the analysis is built.

## Run locally

```sh
python -m pip install -r requirements.txt
python scripts/etl_pipeline.py
streamlit run dashboard/streamlit_app.py
```

The pipeline prepares the data for analysis. The dashboard opens in your browser. For a SQL walkthrough, start with the [schema](sql/schema.sql) and [example queries](sql/queries.sql). The [live NAV script](scripts/live_nav_fetch.py) retrieves updated prices from MFAPI.

## Further analysis

The [Monte Carlo simulation](scripts/monte_carlo_nav.py) explores hypothetical price paths. The [portfolio analysis](scripts/markowitz_efficient_frontier.py) examines the trade-off between modeled return and risk. The [weekly report generator](scripts/email_report_generator.py) presents results in HTML. These are educational analyses.

![Fund NAV over time](charts/nav_trend.png)
