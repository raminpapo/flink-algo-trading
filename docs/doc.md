# Repository Documentation

## Overview

This repository implements a real-time algorithmic trading system using Apache Flink for stream processing. The system integrates market data and financial news to generate trading signals automatically.

## Architecture

### Data Flow
```
Alpaca Markets API
    ↓
Python Producers → Kafka/RedPanda → Flink SQL → Trading Signals → PyFlink Consumer → Alpaca Trading API
                                                                            ↓
                                                                       Slack Alerts
```

### Components

#### 1. Data Ingestion Layer
- **news-producer.py**: Streams financial news with sentiment analysis
- **prices-producer.py**: Streams real-time stock prices (OHLCV data)

#### 2. Message Broker
- **RedPanda Cluster**: 2-node Kafka-compatible message broker
- Topics: `market-news`, `stock-prices`, `trading-signals`

#### 3. Stream Processing Layer
- **Flink SQL**: Calculates moving averages, joins news with prices
- **Trading Logic**: News-driven mean reversion strategy
  - BUY: Positive news + price below SMA-20
  - SELL: Negative news + price above SMA-20

#### 4. Signal Execution Layer
- **signal_handler.py**: Consumes signals and places orders
- **Slack Integration**: Real-time trade notifications

#### 5. Backtesting Framework
- **backtester.py**: Historical strategy validation
- **Strategies**: Momentum, Golden Cross, All Weather

## Key Concepts

### Event-Time Processing
Uses watermarks to handle late-arriving data, ensuring correct temporal joins between news and prices.

### Sentiment-Driven Trading
Combines NLP sentiment analysis (VADER) with technical indicators (moving averages) for signal generation.

### Distributed Architecture
Scales horizontally with Flink's distributed processing and Kafka's partitioning.

## Technology Stack

- **Stream Processing**: Apache Flink 1.19 (SQL + PyFlink)
- **Message Broker**: RedPanda (Kafka-compatible)
- **Market Data**: Alpaca Markets API
- **Backtesting**: Backtrader
- **NLP**: NLTK VADER
- **Infrastructure**: Docker Compose

## Getting Started

1. Configure API keys in `alpaca_config/keys.py`
2. Start infrastructure: `docker-compose up -d`
3. Load SQL schema: Execute `ddl.sql` in Flink SQL client
4. Run producers: `python news-producer.py` and `python prices-producer.py`
5. Start signal handler: `python signal_handler.py`

## Related Documentation

- [Global Keywords Index](keywords.md): A-Z index of all concepts
- [Comprehensive Book](comprehensive_book.md): Full system documentation
- [Verification Report](verification_report.md): Documentation completeness check
