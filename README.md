# Cryptocurrency Market Sentiment Analysis

Exploratory analysis of historical cryptocurrency trading records alongside the Crypto Fear & Greed Index. The notebook examines activity, trade sizes, and opening long/short positions across sentiment categories.

## Repository layout

- `data/`: place authorized source CSV files here (not committed).
- `notebooks/Crypto_Market_Sentiment_Analysis.ipynb`: analysis notebook.
- `requirements.txt`: Python dependencies.

## Data setup

Place these files in `data/`:

- `historical_data.csv` — historical transaction-level records.
- `fear_greed_index.csv` — daily Fear & Greed Index values and classifications.

The raw transaction export is deliberately not included. It may contain account identifiers, transaction hashes, and other sensitive or proprietary fields. Only use datasets you are authorized to access, and do not commit personally identifying or confidential fields.

## Run locally

```bash
python -m venv .venv
pip install -r requirements.txt
jupyter notebook notebooks/Crypto_Market_Sentiment_Analysis.ipynb
```

## Method

1. Parse the human-readable `Timestamp IST` field and derive calendar dates.
2. Join trades to daily sentiment classifications.
3. Compare total trade records and per-observed-day activity.
4. Compare trade-level and daily-mean trade sizes.
5. Compare only `Open Long` and `Open Short` records for opening-position direction.

## Interpretation and limitations

This is descriptive exploratory analysis, not a causal study or a trading strategy. Trade totals depend on the number of observed dates in each sentiment category. Trade sizes may be skewed, so medians and daily summaries are included. Six trade records did not have a matching sentiment date in the recovered data and are left unmatched rather than assigned a neighbouring day's sentiment.

The notebook reports calculations from local input files when run. Do not treat descriptive patterns as investment signals.


## Visual results

### Average daily trading activity

![Mean daily trade records by sentiment](images/mean-daily-trades-by-sentiment.svg)

### Opening long vs short position share

![Opening position share by sentiment](images/opening-position-share-by-sentiment.svg)

These charts summarize the matched trade records in the supplied analysis dataset. They are descriptive and do not imply causation or provide trading advice.

## Tools

Python, Pandas, Matplotlib, Jupyter Notebook.
