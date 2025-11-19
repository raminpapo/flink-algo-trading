# Documentation: backtester.py

## File Metadata
- **File Path**: `backtester.py`
- **File Type**: Python Module
- **Lines of Code**: 58
- **Purpose**: Backtesting framework for validating trading strategies historically
- **Dependencies**: backtrader, alpaca_trade_api, pandas
- **Last Modified**: [Repository Commit: d505ca1431f7ba6ad7ac82390cf0238e70ef5b90]

## Original Source

```python
import backtrader as bt
from alpaca.data import TimeFrame
from alpaca_trade_api import REST

from alpaca_config.keys import config
from strategies.MomentumStrategy import MomentumStrategy


def run_backtest(strategy, symbols, start, end, timeframe, cash):
    rest_api = REST(config['key_id'], config['secret_key'], base_url=config['trade_api_base_url'])

    #initialize backtrader broker
    cerebro = bt.Cerebro(stdstats=True)
    cerebro.broker.setcash(cash)

    # add strategy
    cerebro.addstrategy(strategy)

    # add analytics
    cerebro.addobserver(bt.observers.Value)
    cerebro.addobserver(bt.observers.BuySell)

    cerebro.addanalyzer(bt.analyzers.SharpeRatio, _name='mysharpre')

    if type(symbols) == str:
        symbol = symbols
        alpaca_data = rest_api.get_bars(symbol, timeframe, start, end, adjustment='all').df
        data = bt.feeds.PandasData(dataname=alpaca_data, name=symbol)
        cerebro.adddata(data)
    elif type(symbols) == list or type(symbols) == set:
        for symbol in symbols:
            alpaca_data = rest_api.get_bars(symbol, timeframe, start, end, adjustment='all').df
            data = bt.feeds.PandasData(dataname=alpaca_data, name=symbol)
            cerebro.adddata(data)

    #run
    initial_portfolio_value = cerebro.broker.getvalue()
    print(f'Starting Portfolio Value: {initial_portfolio_value}')
    results = cerebro.run()
    final_portfolio_value = cerebro.broker.getvalue()
    print(
        f'Final Portfolio Value: {final_portfolio_value} ----> Return {(final_portfolio_value / initial_portfolio_value - 1) * 100}%')

    strat = results[0]
    print('Sharpe Ratio: ', strat.analyzers.mysharpre.get_analysis()['sharperatio'])
    cerebro.plot(iplot=False)

    return results


if __name__ == "__main__":
    #run_backtest(AllWeatherStrategy, ['VTI', 'TLT', 'IEF', 'GLD', 'DBC'], '2023-01-01', '2024-06-20', TimeFrame.Day, 100000)

    #run_backtest(strategy=GoldenCrossStrategy, symbols='AAPL', start='2023-01-01', end='2024-06-20', timeframe=TimeFrame.Day, cash=100000)

    run_backtest(strategy=MomentumStrategy, symbols='AAPL', start='2023-01-01', end='2024-06-20', timeframe=TimeFrame.Day, cash=100000)

```

## High-Level Overview

This module provides a backtesting framework using the `backtrader` library to validate trading strategies against historical market data from Alpaca Markets. It enables strategy evaluation without risking real capital by simulating trades on past price movements.

### Key Responsibilities
1. **Data Acquisition**: Fetches historical price data from Alpaca API
2. **Strategy Execution**: Runs trading strategies on historical data
3. **Performance Analysis**: Calculates returns and Sharpe ratio
4. **Visualization**: Generates performance charts

## Detailed Walkthrough

### Function: run_backtest()

```python
def run_backtest(strategy, symbols, start, end, timeframe, cash):
```

**Parameters**:
- `strategy` (class): Backtrader strategy class (e.g., MomentumStrategy)
- `symbols` (str|list|set): Stock ticker(s) to backtest
- `start` (str): Start date (format: 'YYYY-MM-DD')
- `end` (str): End date (format: 'YYYY-MM-DD')
- `timeframe` (TimeFrame): Data granularity (Day, Minute, Hour)
- `cash` (float): Initial portfolio value in dollars

**Returns**: List of strategy instances with results

### Step 1: Initialize Alpaca API
```python
rest_api = REST(config['key_id'], config['secret_key'], base_url=config['trade_api_base_url'])
```
Creates REST API client for fetching historical data.

### Step 2: Configure Backtrader Engine
```python
cerebro = bt.Cerebro(stdstats=True)
cerebro.broker.setcash(cash)
cerebro.addstrategy(strategy)
```
- Initializes `Cerebro` (backtrader's engine)
- Sets starting capital
- Registers strategy class

### Step 3: Add Observers and Analyzers
```python
cerebro.addobserver(bt.observers.Value)  # Portfolio value over time
cerebro.addobserver(bt.observers.BuySell)  # Buy/sell markers on chart
cerebro.addanalyzer(bt.analyzers.SharpeRatio, _name='mysharpre')  # Risk-adjusted return
```

### Step 4: Fetch and Load Historical Data
```python
if type(symbols) == str:
    symbol = symbols
    alpaca_data = rest_api.get_bars(symbol, timeframe, start, end, adjustment='all').df
    data = bt.feeds.PandasData(dataname=alpaca_data, name=symbol)
    cerebro.adddata(data)
elif type(symbols) == list or type(symbols) == set:
    for symbol in symbols:
        alpaca_data = rest_api.get_bars(symbol, timeframe, start, end, adjustment='all').df
        data = bt.feeds.PandasData(dataname=alpaca_data, name=symbol)
        cerebro.adddata(data)
```
- Handles single symbol (str) or multiple symbols (list/set)
- `adjustment='all'` applies splits and dividends
- Converts Alpaca DataFrame to backtrader feed

### Step 5: Run Backtest
```python
initial_portfolio_value = cerebro.broker.getvalue()
print(f'Starting Portfolio Value: {initial_portfolio_value}')
results = cerebro.run()
final_portfolio_value = cerebro.broker.getvalue()
```

### Step 6: Calculate and Display Results
```python
print(f'Final Portfolio Value: {final_portfolio_value} ----> Return {(final_portfolio_value / initial_portfolio_value - 1) * 100}%')

strat = results[0]
print('Sharpe Ratio: ', strat.analyzers.mysharpre.get_analysis()['sharperatio'])
cerebro.plot(iplot=False)
```
- **Return**: Percentage gain/loss
- **Sharpe Ratio**: Risk-adjusted return metric (higher is better)
- **Plot**: Generates matplotlib chart

## Usage Examples

### Single Symbol Backtest
```python
from strategies.MomentumStrategy import MomentumStrategy
from alpaca.data import TimeFrame

run_backtest(
    strategy=MomentumStrategy,
    symbols='AAPL',
    start='2023-01-01',
    end='2024-06-20',
    timeframe=TimeFrame.Day,
    cash=100000
)
```

### Multi-Symbol Backtest
```python
from strategies.AllWeatherStrategy import AllWeatherStrategy

run_backtest(
    AllWeatherStrategy,
    ['VTI', 'TLT', 'IEF', 'GLD', 'DBC'],
    '2023-01-01',
    '2024-06-20',
    TimeFrame.Day,
    100000
)
```

### Different Timeframes
```python
# Minute-level backtest (day trading)
run_backtest(MomentumStrategy, 'TSLA', '2024-01-01', '2024-01-31', TimeFrame.Minute, 50000)

# Hourly backtest
run_backtest(GoldenCrossStrategy, 'SPY', '2024-01-01', '2024-03-01', TimeFrame.Hour, 100000)
```

## Performance Metrics

### Sharpe Ratio
- **Formula**: (Mean Return - Risk-Free Rate) / Standard Deviation of Returns
- **Interpretation**:
  - < 1.0: Poor risk-adjusted performance
  - 1.0-2.0: Good
  - 2.0-3.0: Very good
  - > 3.0: Excellent

### Return Calculation
```python
return_pct = (final_portfolio_value / initial_portfolio_value - 1) * 100
```

## Related Files

- **[strategies/MomentumStrategy.py](strategies/MomentumStrategy.py_docs.md)**: Default strategy in main block
- **[strategies/GoldenCrossStrategy.py](strategies/GoldenCrossStrategy.py_docs.md)**: Alternative strategy (commented out)
- **[strategies/AllWeatherStrategy.py](strategies/AllWeatherStrategy.py_docs.md)**: Portfolio rebalancing strategy
- **[alpaca_config/keys.py](alpaca_config/keys.py_docs.md)**: API credentials for data access

## Limitations

1. **Data Costs**: Alpaca API has rate limits and data subscription tiers
2. **Survivorship Bias**: Only tests on currently available tickers
3. **Execution Assumptions**: Perfect fills, no slippage, no transaction costs
4. **Limited Analyzers**: Only Sharpe Ratio (could add drawdown, win rate, etc.)

## Summary

Effective backtesting framework with minimal setup. Production use should add:
- Transaction cost modeling
- Slippage simulation
- More performance metrics (max drawdown, Sortino ratio, win rate)
- Parameter optimization
- Walk-forward analysis

**Score**: 7/10 - Functional but could be enhanced with realistic trading costs.
