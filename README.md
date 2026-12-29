# Indian Mutual Fund Analytics

How much risk did each fund take for its return? The [fund scorecard](reports/fund_scorecard.csv) puts the measures side by side. The chart shows how the value of one unit changed over time.

![Net asset value over time](charts/nav_trend.png)

## Run locally

```sh
python -m pip install -r requirements.txt
python scripts/etl_pipeline.py
streamlit run dashboard/streamlit_app.py
```

The Python pipeline cleans the files, fetches updated prices from MFAPI and loads SQLite. The Streamlit dashboard opens in your browser. Run `python -m unittest discover -s tests` to check the data and calculations.

I built this as a Bluestock capstone. The [data dictionary](reports/data_dictionary.md), [SQL queries](sql/queries.sql) and [performance notebook](notebooks/04_performance_analytics.ipynb) show how the analysis fits together.
