# Pairs Trading — a statistical arbitrage study on Visa and Mastercard

![Python](https://img.shields.io/badge/python-3-blue)
![Period](https://img.shields.io/badge/period-2015--2025-lightgrey)
![Costs](https://img.shields.io/badge/backtest-net%20of%20costs-orange)

Can the relationship between two similar stocks be **traded profitably on unseen data, net of costs**?
This project tests it on Visa (V) and Mastercard (MA), with daily prices from 2015 to 2025.

**Short answer: not convincingly.** The pair is cointegrated over the training period (Engle-Granger
p-value = 0.0015), but the edge almost disappears out of sample.

Two strategies are compared:

| Strategy | Signal |
|---|---|
| **Cointegration** | Rolling z-score of the spread between the two log prices |
| **Residual returns** | Extension inspired by Avellaneda & Lee (2010) |

> A relationship measured on the past is not a promise. In 2025, the spread moved more than 4 standard
> deviations above its training mean.

![Spread between Visa and Mastercard](images/spread.png)

---

## Contents

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Results](#results)
- [Architecture](#architecture)
- [Trading rules](#trading-rules)
- [Project structure](#project-structure)
- [Design choices and limitations](#design-choices-and-limitations)

## What it does

- **Correlation vs cointegration**, with a Monte Carlo simulation of spurious correlation.
- **Statistical tests**: ADF, Engle-Granger and hedge ratio estimation.
- **Spread dynamics**: Ornstein-Uhlenbeck model, with a half-life of 28.5 trading days.
- **Backtest** with a one-day execution lag and transaction costs.
- **Parameter sensitivity**, with parameters selected on the training set and checked on the test set.

## Quick start

```bash
git clone https://github.com/alexisgardy8-design/correlation_trading.git
cd correlation_trading
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
mkdir data

jupyter notebook pairs_trading.ipynb
```

Prices are downloaded from Yahoo Finance when the notebook runs. Adjusted prices can be revised, so
results may differ slightly.

## Results

Base parameters, net of transaction costs (5 bps per position change). Train: first 80% of the sample.
Test: last 20%.

| | Cointegration (train) | Cointegration (test) | Residual returns (train) | Residual returns (test) |
|---|---|---|---|---|
| Total return | 9.23% | 0.57% | 0.50% | 1.34% |
| Annualized volatility | 4.03% | 3.60% | 3.85% | 3.59% |
| Sharpe ratio | 0.27 | 0.09 | 0.03 | 0.19 |
| Max drawdown | -8.89% | -4.95% | -9.79% | -5.46% |
| Number of trades | 78 | 16 | 74 | 17 |

![Equity curves of both strategies](images/equity_curves.png)

- **Transaction costs matter:** they total 9.40% over the full sample for the cointegration strategy.
- **Tuning does not fix it:** the residual-return parameters selected on the training set (Sharpe 0.36)
  gave a Sharpe of -0.54 on the test set.

## Architecture

```mermaid
flowchart LR
    A[Daily prices<br/>V and MA] --> B[Train / test split]
    B --> C[Cointegration tests<br/>and hedge ratio]
    C --> D[Spread]
    D --> E[Rolling z-score]
    E --> F[Positions]
    F --> G[Backtest:<br/>one-day lag, costs]
    G --> H[Train and test<br/>performance]
```

## Trading rules

| Rule | Z-score threshold |
|---|---|
| Entry | 2.0 |
| Exit | 0.5 |
| Stop-loss | 3.5 |

## Project structure

```text
pairs_trading.ipynb   full study, from the data to the conclusion
images/               figures used in this README
requirements.txt      Python dependencies
```

## Design choices and limitations

Choices a reviewer is likely to ask about:

- **One-day execution lag.** A signal is traded the next day, to avoid using information not yet known.
- **Rolling z-score.** The strategy adapts to slow changes of the spread, but can also follow a drift.
- **One pair only.** The conclusions cannot be generalised.
- **Simplified costs.** Market impact and securities lending fees are not modelled.
- **Few test trades** (16 and 17), so the test Sharpe ratios are imprecise.

---

*Personal project by Alexis Gardy, ESILV. Educational project, not investment advice.*
