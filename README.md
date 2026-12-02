# Forecasting New York Electricity Demand with LSTMs

Predicting **hourly electricity demand on the New York grid (NYISO)** with LSTM networks: how much history to look back on, how far ahead to forecast, which architecture to use, and whether to forecast all at once or step by step.

## Experiments
- **Lookback and horizon:** varied the history window and forecast length around a 7-day-lookback, 1-hour-ahead baseline (scaled validation MAE 0.076). Error grew steeply with the horizon, reaching 0.385 for a full 24-hour forecast.
- **Architecture:** three alternative LSTM designs on the 1-hour task. The best reached **0.072 scaled validation MAE**, beating the baseline's 0.076.
- **Direct vs. autoregressive:** predicting all 24 hours in one pass beat feeding predictions back in recursively (**0.385 vs. 0.487** MAE), because recursive errors compound.

## Final test-set result (24-hour direct forecast)
**MAE of 954 MW**, from about 726 MW for the first hour ahead and growing as the forecast reaches further out. The selected model was evaluated on the test set once, after all choices were made on validation data.

**Skills:** time-series deep learning · sliding-window datasets · multi-step forecasting · proper train/validation/test discipline

<sub>Built for Advanced Machine Learning & AI (DX703), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2026.</sub>
