# Keywords: backtester.py

## B

### Backtrader
- **Type**: Library/Framework
- **Description**: Python library for backtesting trading strategies
- **Usage**: Core engine for strategy simulation
- **Related**: [backtester.py Documentation](backtester.py_docs.md)

### Backtesting
- **Type**: Concept
- **Description**: Testing trading strategy on historical data
- **Purpose**: Validate strategy profitability before risking real capital
- **Related**: [backtester.py Documentation](backtester.py_docs.md#high-level-overview)

## C

### Cerebro
- **Type**: Class
- **Description**: Backtrader's main engine class
- **Responsibilities**: Coordinate strategy execution, data feeds, brokers
- **Related**: [backtester.py Documentation](backtester.py_docs.md#step-2-configure-backtrader-engine)

## H

### Historical Data
- **Type**: Concept
- **Description**: Past price and volume data for backtesting
- **Source**: Alpaca Markets API
- **Related**: [backtester.py Documentation](backtester.py_docs.md#step-4-fetch-and-load-historical-data)

## P

### PandasData
- **Type**: Class
- **Description**: Backtrader data feed from pandas DataFrame
- **Usage**: Converts Alpaca DataFrames to backtrader format
- **Related**: [backtester.py Documentation](backtester.py_docs.md#step-4-fetch-and-load-historical-data)

## R

### run_backtest()
- **Type**: Function
- **Description**: Main function to execute strategy backtests
- **Parameters**: strategy, symbols, start, end, timeframe, cash
- **Returns**: Backtest results with performance metrics
- **Related**: [backtester.py Documentation](backtester.py_docs.md#function-run_backtest)

## S

### Sharpe Ratio
- **Type**: Performance Metric
- **Description**: Risk-adjusted return measure
- **Formula**: (Return - Risk-Free Rate) / Standard Deviation
- **Interpretation**: Higher is better (>2 is good)
- **Related**: [backtester.py Documentation](backtester.py_docs.md#sharpe-ratio)

### Strategy
- **Type**: Class/Concept
- **Description**: Trading logic defining buy/sell rules
- **Examples**: MomentumStrategy, GoldenCrossStrategy, AllWeatherStrategy
- **Related**: [backtester.py Documentation](backtester.py_docs.md#detailed-walkthrough)

## Total Keywords: 8
