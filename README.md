# Pairs Trading: Visa / Mastercard

Statistical arbitrage study on Visa (V) and Mastercard (MA), using daily prices from 2015 to 2025. The project tests whether a cointegration relationship can be traded profitably **out of sample and net of costs**.

**Short answer: not convincingly.** The pair is cointegrated over the training period (Engle-Granger p-value = 0.0015), but the edge almost disappears on unseen data.

![Spread between Visa and Mastercard](images/spread.png)

## Results

Base parameters, net of transaction costs (5 bps per position change). Train: first 80% of the sample. Test: last 20%.

| | Cointegration (train) | Cointegration (test) | Residual returns (train) | Residual returns (test) |
|---|---|---|---|---|
| Total return | 9.23% | 0.57% | 0.50% | 1.34% |
| Annualized volatility | 4.03% | 3.60% | 3.85% | 3.59% |
| Sharpe ratio | 0.27 | 0.09 | 0.03 | 0.19 |
| Max drawdown | -8.89% | -4.95% | -9.79% | -5.46% |
| Number of trades | 78 | 16 | 74 | 17 |

![Equity curves of both strategies](images/equity_curves.png)

**What I take from it**
- Cointegration measured on past data does not guarantee future mean reversion: in 2025 the spread moved more than 4 standard deviations above its training mean.
- Transaction costs matter: they total 9.40% over the full sample for the cointegration strategy.
- Tuning does not fix it: the residual-return parameters selected on the training set (Sharpe 0.36) gave a Sharpe of -0.54 on the test set.

## Method

1. **Correlation vs cointegration**, with a Monte Carlo simulation of spurious correlation
2. **Chronological train / test split**
3. **Stationarity and cointegration tests** (ADF, Engle-Granger) and hedge ratio estimation
4. **Spread dynamics**: Ornstein-Uhlenbeck model, half-life of 28.5 trading days
5. **Trading rules** on a rolling z-score: entry at 2.0, exit at 0.5, stop-loss at 3.5
6. **Backtest** with a one-day execution lag and transaction costs
7. **Parameter sensitivity**
8. **Extension**: residual-return strategy inspired by Avellaneda & Lee (2010)

## Run it

```bash
git clone https://github.com/alexisgardy8-design/correlation_trading.git
cd correlation_trading
pip install -r requirements.txt
mkdir data
jupyter notebook pairs_trading.ipynb
```

Prices are downloaded from Yahoo Finance when the notebook runs. Adjusted prices can be revised, so results may differ slightly.

## Limitations

- One pair only, so the conclusions cannot be generalized.
- Market impact and securities lending fees are not modelled.
- The test period contains few trades (16 and 17), so its Sharpe ratios are imprecise.

## Author

Alexis Gardy, ESILV, Financial Engineering. Educational project, not investment advice.
