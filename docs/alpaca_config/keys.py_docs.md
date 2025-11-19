# Documentation: alpaca_config/keys.py

## File Metadata
- **File Path**: `alpaca_config/keys.py`
- **File Type**: Python Configuration Module
- **Lines of Code**: 10
- **Purpose**: Central configuration dictionary for API credentials and service endpoints
- **Last Modified**: [Repository Commit: d505ca1431f7ba6ad7ac82390cf0238e70ef5b90]
- **Security Level**: HIGH RISK - Contains sensitive credentials

## Original Source

```python
config = {
    'key_id': '',
    'secret_key': '',
    'redpanda_brokers': 'localhost:9092,localhost:9093',
    'base_url': 'https://data.alpaca.markets/v1beta1/',
    'trade_api_base_url': 'https://paper-api.alpaca.markets/',
    'slack_token': '',
    'slack_channel_id': '',
}

```

## High-Level Overview

This module provides a centralized configuration dictionary that stores API credentials, service endpoints, and integration tokens for:
1. **Alpaca Markets API**: Stock market data and trading
2. **RedPanda/Kafka**: Message broker addresses
3. **Slack**: Notification integration

### Key Responsibilities
1. **Credential Storage**: API keys and secrets for external services
2. **Service Discovery**: Endpoint URLs and broker addresses
3. **Configuration Management**: Single source of truth for all integrations

### Design Pattern
Simple dictionary-based configuration that can be imported throughout the application.

## Detailed Walkthrough

### Configuration Dictionary Structure

```python
config = {
    'key_id': '',
    'secret_key': '',
    'redpanda_brokers': 'localhost:9092,localhost:9093',
    'base_url': 'https://data.alpaca.markets/v1beta1/',
    'trade_api_base_url': 'https://paper-api.alpaca.markets/',
    'slack_token': '',
    'slack_channel_id': '',
}
```

### Field Breakdown

#### Alpaca Markets Credentials
```python
'key_id': ''
'secret_key': ''
```
- **Purpose**: Authentication for Alpaca Markets API
- **Type**: API key pair (public/private)
- **Current State**: Empty strings (must be populated by user)
- **Where to Get**: Alpaca Markets dashboard → API Keys
- **Security**: SECRET - Do not commit actual values to version control

#### Alpaca Market Data Endpoint
```python
'base_url': 'https://data.alpaca.markets/v1beta1/'
```
- **Purpose**: Base URL for market data API (stocks, news)
- **Version**: v1beta1 (beta API version)
- **Usage**: Historical and real-time market data retrieval
- **Note**: Beta version may have breaking changes

#### Alpaca Trading Endpoint
```python
'trade_api_base_url': 'https://paper-api.alpaca.markets/'
```
- **Purpose**: Base URL for paper trading API
- **Environment**: **Paper Trading** (simulated, not real money)
- **Safety**: Safe for testing without financial risk
- **Production Alternative**: `https://api.alpaca.markets/` for live trading

#### RedPanda/Kafka Brokers
```python
'redpanda_brokers': 'localhost:9092,localhost:9093'
```
- **Purpose**: Comma-separated list of Kafka broker addresses
- **Format**: `host:port,host:port`
- **Brokers**: Two RedPanda instances (Kafka-compatible)
- **Ports**: 9092, 9093 (standard Kafka ports)
- **Assumption**: Services running on localhost (development setup)

#### Slack Integration
```python
'slack_token': ''
'slack_channel_id': ''
```
- **Purpose**: Slack bot authentication and target channel
- **slack_token**: Bot OAuth token (starts with `xoxb-`)
- **slack_channel_id**: Channel ID where trade alerts are sent
- **Current State**: Empty (optional integration)
- **Security**: SECRET - Slack token provides workspace access

## Usage Examples

### Importing Configuration

```python
# In other modules
from alpaca_config.keys import config

# Access individual values
api_key = config['key_id']
api_secret = config['secret_key']
brokers = config['redpanda_brokers'].split(',')  # Convert to list
```

### Used in Price Producer
```python
# prices-producer.py
from alpaca_config.keys import config

api = StockHistoricalDataClient(
    api_key=config['key_id'],
    secret_key=config['secret_key']
)
```

### Used in News Producer
```python
# news-producer.py
from alpaca_config.keys import config

api = REST(
    key_id=config['key_id'],
    secret_key=config['secret_key'],
    base_url=URL(config['base_url'])
)
```

### Used in Signal Handler
```python
# signal_handler.py
from alpaca_config.keys import config

api = trade_api.REST(
    config['key_id'],
    config['secret_key'],
    config['trade_api_base_url'],
    api_version='v2'
)

send_to_slack(
    message,
    config['slack_token'],
    config['slack_channel_id']
)
```

### Proper Setup Process

```python
# 1. Copy template (this file should be a template)
cp alpaca_config/keys.py.template alpaca_config/keys.py

# 2. Edit with actual credentials
config = {
    'key_id': 'PKA1B2C3D4E5F6G7H8I9',  # Your Alpaca key ID
    'secret_key': 'abc123xyz789...',     # Your Alpaca secret
    'redpanda_brokers': 'localhost:9092,localhost:9093',
    'base_url': 'https://data.alpaca.markets/v1beta1/',
    'trade_api_base_url': 'https://paper-api.alpaca.markets/',
    'slack_token': 'xoxb-your-slack-token',  # Optional
    'slack_channel_id': 'C01234ABCDE',        # Optional
}

# 3. Ensure keys.py is in .gitignore
echo "alpaca_config/keys.py" >> .gitignore
```

## Performance & Security Considerations

### Security Issues

#### CRITICAL: Credentials in Version Control
**Current State**: This file is NOT in `.gitignore`, meaning credentials could be committed to Git.

**Risk Level**: CRITICAL
- Exposed API keys can lead to unauthorized trading
- Slack token exposes workspace access
- Public repositories would leak all credentials

**Solution**:
```gitignore
# Add to .gitignore
alpaca_config/keys.py
*.env
secrets.json
```

#### Recommended Secure Pattern

```python
# keys.py.template (committed to Git)
config = {
    'key_id': 'YOUR_ALPACA_KEY_ID_HERE',
    'secret_key': 'YOUR_ALPACA_SECRET_KEY_HERE',
    'redpanda_brokers': 'localhost:9092,localhost:9093',
    'base_url': 'https://data.alpaca.markets/v1beta1/',
    'trade_api_base_url': 'https://paper-api.alpaca.markets/',
    'slack_token': 'YOUR_SLACK_BOT_TOKEN_HERE',
    'slack_channel_id': 'YOUR_SLACK_CHANNEL_ID_HERE',
}
```

```python
# Alternative: Environment Variables
import os

config = {
    'key_id': os.getenv('ALPACA_KEY_ID', ''),
    'secret_key': os.getenv('ALPACA_SECRET_KEY', ''),
    'redpanda_brokers': os.getenv('KAFKA_BROKERS', 'localhost:9092,localhost:9093'),
    'base_url': os.getenv('ALPACA_DATA_URL', 'https://data.alpaca.markets/v1beta1/'),
    'trade_api_base_url': os.getenv('ALPACA_TRADE_URL', 'https://paper-api.alpaca.markets/'),
    'slack_token': os.getenv('SLACK_TOKEN', ''),
    'slack_channel_id': os.getenv('SLACK_CHANNEL', ''),
}
```

### Best Practices Violations
1. ❌ Hardcoded credentials (even if empty)
2. ❌ Not using environment variables
3. ❌ Not excluded from version control
4. ❌ No validation or error handling
5. ❌ No documentation of required values

### Performance
- **Import Time**: Negligible (simple dictionary)
- **Memory**: Minimal (~1KB)
- **Access Speed**: O(1) dictionary lookups

## Related Files

- **[.gitignore](.gitignore_docs.md)**: Should include this file but currently doesn't
- **[prices-producer.py](prices-producer.py_docs.md)**: Uses config for Alpaca API access
- **[news-producer.py](news-producer.py_docs.md)**: Uses config for Alpaca API and Kafka
- **[signal_handler.py](signal_handler.py_docs.md)**: Uses config for trading API and Slack
- **[backtester.py](backtester.py_docs.md)**: Uses config for historical data access

## Environment-Specific Configuration

### Development
```python
config = {
    # ... other fields ...
    'trade_api_base_url': 'https://paper-api.alpaca.markets/',  # Paper trading
    'redpanda_brokers': 'localhost:9092,localhost:9093',         # Local Kafka
}
```

### Production
```python
config = {
    # ... other fields ...
    'trade_api_base_url': 'https://api.alpaca.markets/',  # LIVE TRADING - REAL MONEY
    'redpanda_brokers': 'kafka-1:9092,kafka-2:9092',      # Production Kafka
}
```

**WARNING**: Switching to production API requires:
1. Real Alpaca Markets account with funding
2. Understanding of trading risks
3. Proper testing and validation
4. Risk management controls

## Validation and Error Handling

### Missing Validation
The current implementation doesn't validate:
- Empty credentials
- Malformed URLs
- Invalid broker addresses

### Recommended Validation

```python
import os
from urllib.parse import urlparse

def validate_config(config):
    """Validate configuration values."""
    errors = []

    # Check required fields
    required = ['key_id', 'secret_key']
    for field in required:
        if not config.get(field):
            errors.append(f"Missing required field: {field}")

    # Validate URLs
    for url_field in ['base_url', 'trade_api_base_url']:
        url = config.get(url_field, '')
        if url and not urlparse(url).scheme:
            errors.append(f"Invalid URL for {url_field}: {url}")

    # Validate brokers
    brokers = config.get('redpanda_brokers', '')
    if not brokers or ',' not in brokers:
        errors.append("redpanda_brokers should be comma-separated list")

    if errors:
        raise ValueError(f"Configuration errors: {'; '.join(errors)}")

    return True

# Usage
validate_config(config)
```

## Summary

This configuration module is functional but has significant security and maintainability issues. It provides a simple, centralized way to manage credentials and endpoints, but should be refactored to use environment variables and proper secret management.

**Security Assessment**: ⚠️ HIGH RISK
- Credentials could be committed to version control
- No encryption or secret management
- Not excluded from .gitignore

**Recommendations**:
1. **Immediate**: Add `alpaca_config/keys.py` to `.gitignore`
2. **Short-term**: Create `keys.py.template` with placeholders
3. **Long-term**: Migrate to environment variables or secret management system (AWS Secrets Manager, HashiCorp Vault)
4. **Add validation**: Ensure required fields are populated before runtime
5. **Document setup**: Add README section explaining configuration

**Functionality Score**: 7/10
**Security Score**: 2/10
**Overall Score**: 4/10
