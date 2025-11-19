# Keywords: alpaca_config/keys.py

## A

### Alpaca Markets
- **Type**: Service Provider
- **Description**: Commission-free stock trading API and brokerage platform
- **Context**: Provides market data and trade execution capabilities
- **Website**: alpaca.markets
- **Related**: [keys.py Documentation](keys.py_docs.md#alpaca-markets-credentials)

### API Key
- **Type**: Authentication Credential
- **Description**: Public identifier for API authentication
- **Field**: `key_id`
- **Format**: String (alphanumeric)
- **Related**: [keys.py Documentation](keys.py_docs.md#alpaca-markets-credentials)

### Authentication
- **Type**: Security Concept
- **Description**: Process of verifying identity before granting access
- **Context**: API keys authenticate requests to Alpaca and Slack
- **Related**: [keys.py Documentation](keys.py_docs.md#security-issues)

## B

### base_url
- **Type**: Configuration Field
- **Description**: Base URL for Alpaca market data API
- **Value**: `https://data.alpaca.markets/v1beta1/`
- **Purpose**: Endpoint for historical and real-time market data
- **Related**: [keys.py Documentation](keys.py_docs.md#alpaca-market-data-endpoint)

### Broker
- **Type**: Message System Component
- **Description**: Kafka/RedPanda message broker servers
- **Field**: `redpanda_brokers`
- **Format**: Comma-separated host:port pairs
- **Related**: [keys.py Documentation](keys.py_docs.md#redpandakafka-brokers)

## C

### Configuration
- **Type**: Software Pattern
- **Description**: Centralized settings and credentials management
- **Implementation**: Python dictionary
- **Related**: [keys.py Documentation](keys.py_docs.md#high-level-overview)

### config
- **Type**: Variable/Dictionary
- **Description**: Main configuration dictionary containing all settings
- **Structure**: Key-value pairs for credentials and endpoints
- **Related**: [keys.py Documentation](keys.py_docs.md#configuration-dictionary-structure)

### Credentials
- **Type**: Security Concept
- **Description**: Secrets used to authenticate with external services
- **Examples**: API keys, tokens, secrets
- **Security Level**: HIGH - Must be protected
- **Related**: [keys.py Documentation](keys.py_docs.md#security-issues)

## D

### Dictionary
- **Type**: Data Structure
- **Description**: Python built-in key-value mapping
- **Usage**: Stores configuration as dict
- **Access Pattern**: `config['key_name']`
- **Related**: [keys.py Documentation](keys.py_docs.md#usage-examples)

## E

### Endpoint
- **Type**: Network Concept
- **Description**: URL where API services are accessed
- **Examples**: `base_url`, `trade_api_base_url`
- **Related**: [keys.py Documentation](keys.py_docs.md#field-breakdown)

### Environment Variables
- **Type**: Configuration Pattern
- **Description**: System-level variables for configuration
- **Recommendation**: Should be used instead of hardcoded values
- **Related**: [keys.py Documentation](keys.py_docs.md#recommended-secure-pattern)

## K

### Kafka
- **Type**: Message Broker
- **Description**: Distributed streaming platform (RedPanda is compatible)
- **Field**: `redpanda_brokers`
- **Ports**: 9092, 9093
- **Related**: [keys.py Documentation](keys.py_docs.md#redpandakafka-brokers)

### key_id
- **Type**: Configuration Field
- **Description**: Alpaca API key identifier (public part of key pair)
- **Security**: PUBLIC component (but should still be protected)
- **Format**: String
- **Related**: [keys.py Documentation](keys.py_docs.md#alpaca-markets-credentials)

## L

### localhost
- **Type**: Network Address
- **Description**: Loopback address referring to local machine
- **Usage**: RedPanda brokers run on localhost in development
- **Value**: 127.0.0.1
- **Related**: [keys.py Documentation](keys.py_docs.md#redpandakafka-brokers)

## P

### Paper Trading
- **Type**: Trading Mode
- **Description**: Simulated trading with virtual money
- **URL**: `https://paper-api.alpaca.markets/`
- **Purpose**: Testing strategies without financial risk
- **Alternative**: Live trading at `https://api.alpaca.markets/`
- **Related**: [keys.py Documentation](keys.py_docs.md#alpaca-trading-endpoint)

## R

### RedPanda
- **Type**: Message Broker
- **Description**: Kafka-compatible streaming platform
- **Field**: `redpanda_brokers`
- **Instances**: 2 (ports 9092, 9093)
- **Related**: [keys.py Documentation](keys.py_docs.md#redpandakafka-brokers)

### redpanda_brokers
- **Type**: Configuration Field
- **Description**: Comma-separated list of Kafka broker addresses
- **Value**: `'localhost:9092,localhost:9093'`
- **Format**: `host:port,host:port`
- **Related**: [keys.py Documentation](keys.py_docs.md#redpandakafka-brokers)

## S

### Secret Key
- **Type**: Authentication Credential
- **Description**: Private secret for API authentication
- **Field**: `secret_key`
- **Security**: HIGHLY SENSITIVE - Never expose publicly
- **Related**: [keys.py Documentation](keys.py_docs.md#alpaca-markets-credentials)

### secret_key
- **Type**: Configuration Field
- **Description**: Alpaca API secret key (private part of key pair)
- **Security**: SECRET component - Must be protected
- **Format**: String (alphanumeric)
- **Related**: [keys.py Documentation](keys.py_docs.md#alpaca-markets-credentials)

### Security
- **Type**: Concept/Concern
- **Description**: Protection of sensitive credentials and data
- **Issues**: File not in .gitignore, hardcoded credentials
- **Risk Level**: HIGH
- **Related**: [keys.py Documentation](keys.py_docs.md#security-issues)

### Slack
- **Type**: Service Integration
- **Description**: Team communication platform used for trade alerts
- **Fields**: `slack_token`, `slack_channel_id`
- **Purpose**: Send trading signal notifications
- **Related**: [keys.py Documentation](keys.py_docs.md#slack-integration)

### slack_channel_id
- **Type**: Configuration Field
- **Description**: Identifier for Slack channel to receive notifications
- **Format**: String starting with 'C' (e.g., 'C01234ABCDE')
- **Current Value**: Empty (optional)
- **Related**: [keys.py Documentation](keys.py_docs.md#slack-integration)

### slack_token
- **Type**: Configuration Field
- **Description**: Slack bot OAuth token for API authentication
- **Format**: String starting with 'xoxb-'
- **Security**: SECRET - Provides workspace access
- **Current Value**: Empty (optional)
- **Related**: [keys.py Documentation](keys.py_docs.md#slack-integration)

## T

### trade_api_base_url
- **Type**: Configuration Field
- **Description**: Base URL for Alpaca trading API
- **Value**: `https://paper-api.alpaca.markets/`
- **Purpose**: Order submission and account management
- **Environment**: Paper trading (simulated)
- **Related**: [keys.py Documentation](keys.py_docs.md#alpaca-trading-endpoint)

### Trading API
- **Type**: Service
- **Description**: Alpaca API for executing trades and managing positions
- **Field**: `trade_api_base_url`
- **Mode**: Paper trading (development/testing)
- **Related**: [keys.py Documentation](keys.py_docs.md#alpaca-trading-endpoint)

## V

### v1beta1
- **Type**: API Version
- **Description**: Beta version of Alpaca data API
- **Stability**: Beta (may have breaking changes)
- **URL Path**: `/v1beta1/`
- **Related**: [keys.py Documentation](keys.py_docs.md#alpaca-market-data-endpoint)

## Total Keywords: 26

## Summary Statistics
- **Services**: 3 (Alpaca Markets, RedPanda/Kafka, Slack)
- **Credential Fields**: 4 (key_id, secret_key, slack_token, slack_channel_id)
- **Endpoint Fields**: 3 (base_url, trade_api_base_url, redpanda_brokers)
- **Security Concerns**: HIGH (credentials not properly protected)

## Configuration Categories

### Required for Core Functionality
- `key_id` - Alpaca API key
- `secret_key` - Alpaca API secret
- `redpanda_brokers` - Kafka brokers

### Optional Integrations
- `slack_token` - Slack notifications
- `slack_channel_id` - Slack channel target

### System Endpoints (Configurable)
- `base_url` - Market data API
- `trade_api_base_url` - Trading API
