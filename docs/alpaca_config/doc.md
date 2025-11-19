# alpaca_config Directory Documentation

## Role

Centralizes all external service configuration in one location.

## Configuration Management

Current approach uses a Python dictionary (`config`). Recommended improvements:
1. Use environment variables
2. Create `keys.py.template` with placeholders
3. Add `keys.py` to `.gitignore`
4. Use secret management systems (AWS Secrets Manager, HashiCorp Vault) for production

## Files

### keys.py
Contains configuration dictionary with 7 fields:
- Alpaca API credentials (key_id, secret_key)
- Service endpoints (base_url, trade_api_base_url)
- Kafka brokers (redpanda_brokers)
- Slack integration (slack_token, slack_channel_id)
