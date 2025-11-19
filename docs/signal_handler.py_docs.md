# Documentation: signal_handler.py

## File Metadata
- **File Path**: `signal_handler.py`
- **Lines of Code**: 102
- **Purpose**: PyFlink consumer that receives trading signals and executes orders via Alpaca API

## Functions

### send_to_slack(message, token, channel_id)
Posts trade alerts to Slack channel.

### place_order(symbol, qty, side, order_type, time_in_force)
Submits orders to Alpaca trading API.

**Parameters**:
- symbol: Stock ticker
- qty: Number of shares
- side: 'buy' or 'sell'
- order_type: 'market' or 'limit'
- time_in_force: 'gtc' (good-til-canceled)

### process_message(message, token, channel_id)
Parses trading signal JSON, sends Slack alert, and places order.

### main()
Sets up PyFlink environment, Kafka consumer, and processes trading-signals topic.

## Architecture
```
Kafka (trading-signals) → PyFlink Consumer → Alpaca Trading API + Slack
```

## Usage
```python
python signal_handler.py
# Starts PyFlink job 'Flink Algorithmic Trading'
```

## Security Note
Places real/paper trades automatically. Ensure paper trading mode is enabled.

## Related Files
- [alpaca_config/keys.py](alpaca_config/keys.py_docs.md): API credentials and Slack tokens
- [ddl.sql](ddl.sql_docs.md): Produces trading signals

**Score**: 7/10 - Functional but could add risk management controls.
