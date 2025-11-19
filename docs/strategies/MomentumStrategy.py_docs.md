# Documentation: strategies/MomentumStrategy.py

## File Metadata
- **File Path**: `strategies/MomentumStrategy.py`
- **Lines of Code**: 20
- **Purpose**: Backtrader strategy based on momentum oscillator

## Parameters
- momentum_period: 12
- exit_period: 26

## Logic
- **BUY**: When momentum oscillator > 100 (price gaining momentum)
- **SELL**: When price < 26-period EMA (exit signal)

## Indicators
- MomentumOscillator: Measures rate of price change
- EMA: Exponential Moving Average for exit signal

## Usage
```python
from strategies.MomentumStrategy import MomentumStrategy
run_backtest(MomentumStrategy, 'AAPL', '2023-01-01', '2024-06-20', TimeFrame.Day, 100000)
```

**Score**: 7/10 - Simple effective momentum strategy.
