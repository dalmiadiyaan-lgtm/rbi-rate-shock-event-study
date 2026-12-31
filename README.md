# RBI Rate-Shock Event Study

How did Indian bank stocks and the rupee react to RBI interest rate decisions between 2020 and 2026?

## What I did
- Collected 43 RBI Monetary Policy Committee announcement dates and labelled each as a hike, cut or hold.
- Downloaded daily prices for Nifty Bank and USD/INR from Yahoo Finance.
- Measured the % change in each market at Day 0, +1, +5 and +15 trading days after every announcement.
- Compared 8 rate-hike events with 35 hold/cut events.

## Chart
![Average market reaction](event_study_chart.png)

## Findings
- Bank stocks did not swing more after rate hikes than after holds or cuts. The average size of the move by Day 15 was about 3.9% in both groups.
- The rupee moved more after hikes. By Day 15, USD/INR rose about 0.75% after hikes (a weaker rupee) against about 0.07% after holds/cuts, and the moves were larger (1.14% vs 0.77%).

## Limitations
- Only 8 hike events, so these results suggest a pattern but do not prove one.
- Most hikes happened in 2022, when the US dollar was strong worldwide, so the rupee move may not be caused by RBI alone.
- The December 2026 decision does not yet have 15 trading days of data, so it is left out of the Day 15 figures.
- Three decisions were off-cycle (March 2020, May 2020, May 2022) and are included with the others.

## Tools
Python (pandas, matplotlib, yfinance) in Google Colab.

## Data
- RBI decision dates: rbi.org.in
- Prices: Yahoo Finance
