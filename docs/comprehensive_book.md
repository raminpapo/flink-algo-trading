# Flink Algorithmic Trading - Comprehensive Documentation

## Overview

Real-time algorithmic trading system using Apache Flink for stream processing, Kafka for message streaming, and Alpaca Markets for data and trade execution.

## Architecture

### Components
1. **Data Ingestion**: Python producers → Kafka
2. **Stream Processing**: Flink SQL → Trading signals
3. **Execution**: PyFlink consumer → Alpaca API
4. **Backtesting**: Backtrader framework

### Data Flow
```
Alpaca API → Producers → Kafka → Flink SQL → Signals → Execution → Alpaca Trading API
                                                              ↓
                                                         Slack Alerts
```

## Key Files

### Infrastructure
- [docker-compose.yml](docker-compose.yml_docs.md): Orchestrates Flink + Kafka
- [Dockerfile-sql](Dockerfile-sql_docs.md): Flink SQL image with connectors

### Configuration
- [alpaca_config/keys.py](alpaca_config/keys.py_docs.md): API credentials

### Data Pipeline
- [news-producer.py](news-producer.py_docs.md): News + sentiment → Kafka
- [prices-producer.py](prices-producer.py_docs.md): Stock prices → Kafka
- [ddl.sql](ddl.sql_docs.md): Flink SQL schema and signal logic
- [signal_handler.py](signal_handler.py_docs.md): Signal consumer + trade executor

### Trading Strategies
- [MomentumStrategy.py](strategies/MomentumStrategy.py_docs.md): Momentum-based
- [GoldenCrossStrategy.py](strategies/GoldenCrossStrategy.py_docs.md): EMA crossover
- [AllWeatherStrategy.py](strategies/AllWeatherStrategy.py_docs.md): Portfolio rebalancing

### Backtesting
- [backtester.py](backtester.py_docs.md): Historical validation framework

### Utilities
- [utils.py](utils.py_docs.md): Sentiment analysis (VADER)

## Trading Logic (ddl.sql)

**BUY Signal**: Positive news sentiment + price dips below 20-SMA  
**SELL Signal**: Negative news sentiment + price rises above 20-SMA

**Strategy**: News-driven mean reversion

## Getting Started

1. Configure API keys: `alpaca_config/keys.py`
2. Start infrastructure: `docker-compose up -d`
3. Load SQL: Execute `ddl.sql` in Flink SQL client
4. Run producers: `python news-producer.py` and `python prices-producer.py`
5. Start signal handler: `python signal_handler.py`

## For More Details

- [Root Documentation](doc.md): Full architecture overview
- [Keywords Index](keywords.md): A-Z keyword reference
- [Verification Report](verification_report.md): Documentation completeness

---

*Generated: 2025-11-19T02:19:17.338819Z*  
*Commit: d505ca1431f7ba6ad7ac82390cf0238e70ef5b90*
