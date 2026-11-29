# IEX Day-Ahead Market Price Analysis

Analysis and baseline forecasting of electricity prices on the Indian Energy Exchange (IEX) Day-Ahead Market, using Python, Pandas and LightGBM.

## Data
- Source: IEX Day-Ahead Market, Market Snapshot (public data)
- Period: 29 Oct 2026 to 28 Nov 2026 (31 days)
- 2,976 records at 15-minute block level
- Variable analysed: MCP (Market Clearing Price, Rs/MWh)

## What I did
1. Cleaned the raw IEX export (removed title rows, built timestamps, converted numeric columns)
2. Explored hourly and weekday/weekend price patterns
3. Built a baseline LightGBM forecasting model (features: time block, weekday, 1-day and 2-day lagged prices)
4. Compared the model against a naive baseline (previous day's price)

## Key findings
- Evening peak: prices are highest between 5 PM and 7 PM (average about 9,000 Rs/MWh at 6 PM)
- Midday low: prices fall to about 900-1,000 Rs/MWh around 12-1 PM
- Weekday vs weekend: average price is about 4,218 Rs/MWh on weekdays vs 3,690 on weekends (about 12% lower). Based on only 31 days, so treat as an observation, not a rule.

## Model result
- LightGBM MAE: 443.8
- Naive baseline MAE: 337.2
- The model did not beat the naive baseline. With only 31 days of data, the model cannot learn seasonal patterns yet.

## Next steps
- Add more historical data (1+ year)
- Add weather features
- Compare with time series foundation models (TimesFM, Kronos)
- Build a dashboard

## Tools
Python, Pandas, LightGBM, scikit-learn, Google Colab
