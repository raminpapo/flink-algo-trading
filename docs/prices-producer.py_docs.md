# Documentation: prices-producer.py

## File Metadata
- **File Path**: `prices-producer.py`
- **Lines of Code**: 73
- **Purpose**: Fetch historical stock prices from Alpaca and stream to Kafka

## Functions

### get_producer(brokers)
Creates Kafka producer.

### produce_historical_price(client, topic, start, end, symbol)
Fetches minute-level price bars and produces to Kafka topic 'stock-prices'.

**Data Fields**: symbol, open, high, low, close, volume, trade_count, vwap, timestamp

## Usage
```python
python prices-producer.py
# Produces AAPL prices from 2024-12-01 to 2024-12-08
```

## Related Files
- [alpaca_config/keys.py](alpaca_config/keys.py_docs.md): API credentials
- [ddl.sql](ddl.sql_docs.md): Consumes from stock-prices topic

**Score**: 8/10 - Clean implementation with error handling.
