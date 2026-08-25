# bootcamp_Zhuojia_Yin
# Project Title: Stock Trend Prediction Alert System 

**Stage:** Problem Framing & Scoping (Stage 01)

## Problem Statement
Retail investors often struggle to analyze daily stock market trends manually, causing them to miss good opportunities to buy or sell. This project will build a simple machine learning pipeline to predict whether a specific stock's price will go up or down the next trading day. This gives investors a clear, data-driven signal to help them manage their portfolios without needing to stare at charts all day.

## Stakeholder & User
*   **Stakeholder & User:** Retail Investors or Amateur Day Traders. In this case, the user who runs the tool is also the decision-maker who executes the trade.
*   **Timing & Workflow Context:** The user will check the model's output every morning before the stock market opens (e.g., at 9:00 AM) to plan their daily trading strategy.

## Useful Answer & Decision
*   **Answer Type:** **Predictive**.
*   **Key Metric:** The predicted direction of the stock price (Up / Down) and the historical accuracy rate of this prediction.
*   **Artifact to Deliver:** A daily summary table or text alert showing the prediction for a watchlist of 5-10 stocks.
*   **Decision:** The investor uses this signal to decide whether to Buy, Sell, or Hold a specific stock today.

## Assumptions & Constraints
*   **Data Availability:** We assume free daily stock data downloaded via Yahoo Finance (e.g., using the `yfinance` Python library) is accurate and reliable.
*   **Capacity/Latency:** The code needs to be lightweight enough to run on a personal laptop in under 5 minutes.
*   **Constraint:** The model only relies on historical price and volume data. It cannot read news, so it ignores fundamental market events.

## Known Unknowns / Risks
*   **Risk (Market Shocks):** Unexpected breaking news (like a sudden CEO resignation or an earnings surprise) can make the historical price prediction completely wrong.
*   **How we will test/monitor:** We will backtest the model to see its accuracy over the last 6 months. We will also monitor the "live" accuracy by comparing the prediction to the actual closing price at the end of each day.

## Lifecycle Mapping
- Define the business problem and set project boundaries → Problem Framing & Scoping (Stage 01) → README and Stakeholder Memo (docs/).

## Repo Plan
*   `data/`: Stores downloaded CSV files of raw stock prices.
*   `src/`: Python scripts for downloading data and generating the "Up/Down" signal.
*   `notebooks/`: Jupyter notebooks for data exploration and drawing simple trend charts.
*   `docs/`: Project scoping memo and future documentation.
*   **Cadence:** Code will be updated weekly before the next class.
