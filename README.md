# SimpleUnivariateStockPrediction


# Introduction
Stock price forecasting is a long-standing problem in finance because prices are noisy, volatile, and influenced by many factors at once. Long Short-Term Memory (LSTM) networks have emerged as powerful tools for time series forecasting because they retain long-term dependencies and uncover hidden patterns in noisy, non-stationary data. This study applies an LSTM to predict the daily closing price of Astra International (ASII.JK) on the Indonesia Stock Exchange

# Case Description
Given the closing prices of the previous 60 trading days, predict the closing price of the next trading day. This is a one-step-ahead univariate time series regression task.

# Data Description
**Source**: Yahoo Finance, accessed through the yfinance Python library

**Instrument**:	ASII.JK (Astra International, Indonesia Stock Exchange)

**Period**:	2026-01-01 to 2026-12-01

**Frequency**:	Daily (trading days only)

**Observations**:	[N] trading days after removing missing values

**Variable used**:	Close (daily closing price, in rupiah)

**Training / test split**:	80% / 20%, chronological [N_train] and [N_test] days

**Scaling**: Min-Max scaling to 0–1

**Windowing**:	30-day input window, 1-day-ahead target

# Performance analysis
**MAE**: 223.71

**RMSE**: 261.71

If we take a look at Astra price since January 1, 2026, the price is between 4700-7000. If we take average at 5000, that means the MAE and RMSE is about 3.87% and 4.53%. A quite good performance. Also there's training vs val loss graphics that show the model isn't overfit/underfit. However, this doesn't mean that LSTM can beat the market. Research from Hong and Hwang about Long Short-Term Memory Networks in Learning Memory Inconsistencies of Stock Markets, show that LSTM has a beneficial from history dataset. But the future doesn't always depend only from the history. Too many factors beside history that affect stock price.

# Coding 
The code is in SimpleStockPrediction.ipynb. Also, there's google collab link here: https://colab.research.google.com/drive/1dibeAQEkSps-QYY_3lAc21IYVLDFc-U5?usp=sharing
