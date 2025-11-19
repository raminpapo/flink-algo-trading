# Documentation: ddl.sql

## File Metadata
- **File Path**: `ddl.sql`
- **File Type**: Flink SQL DDL Script
- **Lines of Code**: 114
- **Purpose**: Define streaming tables, views, and trading signal logic using Flink SQL
- **Dependencies**: Kafka connectors, JSON format library
- **Last Modified**: [Repository Commit: d505ca1431f7ba6ad7ac82390cf0238e70ef5b90]

## High-Level Overview

This SQL script defines the complete streaming data pipeline for algorithmic trading using Flink SQL. It creates:
1. **Source Tables**: Kafka-backed tables for market news and stock prices
2. **Views**: Calculated metrics like moving averages and trading signals
3. **Sink Table**: Output table for trading signals sent back to Kafka

### Data Flow
```
Kafka Topics → Flink SQL Tables → Views (Calculations) → Trading Signals → Kafka Sink
```

## Key Components

### 1. market_news Table
Streams financial news with sentiment scores from Kafka topic 'market-news'.

**Schema**:
- id, author, headline, source, summary, data_provider, url, symbol
- sentiment (DECIMAL) - Sentiment score from VADER
- timestamp_ms (BIGINT) - Event time in milliseconds
- event_time (computed) - TIMESTAMP_LTZ from timestamp_ms
- WATERMARK - 5-second late event tolerance

### 2. stock_prices Table
Streams real-time stock OHLCV data from Kafka topic 'stock-prices'.

**Schema**:
- symbol, open, high, low, close, volume, trade_count, vwap, provider
- timestamp (BIGINT) - Event time
- event_time, WATERMARK

### 3. sma_20 View
Calculates 20-period Simple Moving Average using window function.

```sql
AVG(`close`) OVER (PARTITION BY symbol ORDER BY event_time ROWS BETWEEN 19 PRECEDING AND CURRENT ROW)
```

### 4. sma_50 View
Calculates 50-period Simple Moving Average.

### 5. price_with_movavg View
Joins sma_20 and sma_50 to provide prices with both moving averages.

### 6. news_and_prices View
Joins market news with price data within 1-minute time window.

**Join Condition**:
```sql
n.event_time BETWEEN p.event_time - INTERVAL '1' MINUTE AND p.event_time + INTERVAL '1' MINUTE
```

### 7. trading_signals View
Generates BUY/SELL signals based on:
- **BUY**: Positive sentiment AND price crosses below SMA-20
- **SELL**: Negative sentiment AND price crosses above SMA-20

### 8. trading_signals_sink Table
Kafka sink table publishing signals to 'trading-signals' topic.

## Trading Logic

```sql
CASE
    WHEN sentiment > 0 AND `close` < sma_20 AND lag(`close`, 1) >= sma_20 THEN 'BUY'
    WHEN sentiment < 0 AND `close` > sma_20 AND lag(`close`, 1) <= sma_20 THEN 'SELL'
    ELSE NULL
END AS signal
```

**Strategy**: News-driven mean reversion
- Positive news + price dip below SMA-20 = BUY (expecting bounce)
- Negative news + price spike above SMA-20 = SELL (expecting drop)

## Related Files

- **[Dockerfile-sql](Dockerfile-sql_docs.md)**: Provides Kafka and JSON connectors required by this SQL
- **[docker-compose.yml](docker-compose.yml_docs.md)**: Runs Flink cluster and SQL client
- **[news-producer.py](news-producer.py_docs.md)**: Populates market-news Kafka topic
- **[prices-producer.py](prices-producer.py_docs.md)**: Populates stock-prices Kafka topic
- **[signal_handler.py](signal_handler.py_docs.md)**: Consumes trading-signals and executes trades

## Summary

Comprehensive streaming SQL pipeline implementing news-driven mean reversion strategy. Uses event-time processing with watermarks for late-arriving data handling.

**Score**: 8/10 - Production-ready SQL with proper watermarks and time-based joins.
