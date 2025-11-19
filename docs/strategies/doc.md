# strategies Directory Documentation

## Role

Houses trading strategy implementations using the Backtrader framework.

## Strategy Types

### 1. Momentum Strategy (MomentumStrategy.py)
**Type**: Mean reversion / Momentum  
**Indicators**: Momentum Oscillator (12), EMA (26)  
**Logic**:
- Entry: Momentum > 100
- Exit: Price < 26-EMA

**Best For**: Trending markets with strong momentum

### 2. Golden Cross Strategy (GoldenCrossStrategy.py)
**Type**: Trend following  
**Indicators**: 50-EMA, 200-EMA  
**Logic**:
- Entry: 50-EMA crosses above 200-EMA (golden cross)
- Exit: 50-EMA crosses below 200-EMA (death cross)

**Best For**: Long-term trend identification, low-frequency trading

### 3. All Weather Strategy (AllWeatherStrategy.py)
**Type**: Portfolio allocation / Rebalancing  
**Allocation**: VTI (30%), TLT (40%), IEF (15%), GLD (7.5%), DBC (7.5%)  
**Logic**: Annual rebalancing to target weights

**Best For**: Long-term, diversified, risk-parity portfolio

## Usage

All strategies inherit from `bt.Strategy` and are used with `backtester.py`:

```python
from strategies.MomentumStrategy import MomentumStrategy
run_backtest(MomentumStrategy, 'AAPL', '2023-01-01', '2024-06-20', TimeFrame.Day, 100000)
```

## Adding New Strategies

```python
import backtrader as bt

class MyStrategy(bt.Strategy):
    params = (
        ('param1', default_value),
    )
    
    def __init__(self):
        # Initialize indicators
        self.indicator = bt.indicators.SMA(period=20)
    
    def next(self):
        # Trading logic
        if condition:
            self.buy()
        elif other_condition:
            self.sell()
```
