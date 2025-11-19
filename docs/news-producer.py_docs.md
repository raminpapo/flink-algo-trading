# Documentation: news-producer.py

## File Metadata
- **File Path**: `news-producer.py`
- **Lines of Code**: 83
- **Purpose**: Fetch financial news from Alpaca API and stream to Kafka with sentiment scores

## Functions

### get_producer(brokers)
Creates Kafka producer with JSON serialization.

### produce_historical_news(client, start, end, symbols, topic)
Fetches news from Alpaca API, adds sentiment scores, and produces to Kafka topic 'market-news'.

**Key Features**:
- Sentiment analysis using utils.get_sentiment()
- Symbol filtering
- Timestamp preservation for event-time processing

## Usage
```python
python news-producer.py
# Produces AAPL news from 2024-01-01 to 2024-12-08
```

## Related Files
- [alpaca_config/keys.py](alpaca_config/keys.py_docs.md): API credentials
- [utils.py](utils.py_docs.md): Sentiment analysis
- [ddl.sql](ddl.sql_docs.md): Consumes from market-news topic

**Score**: 8/10 - Robust producer with error handling.
