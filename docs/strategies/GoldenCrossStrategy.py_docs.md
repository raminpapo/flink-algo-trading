# Documentation: strategies/GoldenCrossStrategy.py

## File Metadata
- **File Path**: `strategies/GoldenCrossStrategy.py`
- **Lines of Code**: 19
- **Purpose**: Classic trend-following strategy using EMA crossovers

## Parameters
- short_window: 50
- long_window: 200

## Logic
- **BUY**: When 50-EMA crosses above 200-EMA (golden cross - bullish)
- **SELL**: When 50-EMA crosses below 200-EMA (death cross - bearish)

## Indicators
- Short EMA (50): Fast-moving average
- Long EMA (200): Slow-moving average  
- CrossOver: Detects crossover points

**Score**: 8/10 - Proven long-term trend strategy.
