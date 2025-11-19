# libs Directory Documentation

## Role

Houses binary dependencies (JAR files) required by PyFlink applications but not available via pip.

## Current Contents

### flink-sql-connector-kafka-3.1.0-1.18.jar
- **Purpose**: Enables Kafka source/sink in PyFlink
- **Version**: For Flink 1.18
- **Size**: 5.4 MB
- **Used by**: signal_handler.py

## Version Management

**Issue**: Version mismatch between local JAR (1.18) and Docker image (1.19)

**Recommendation**:
```bash
# Download Flink 1.19 compatible version
wget -P libs/ https://repo1.maven.org/maven2/org/apache/flink/flink-sql-connector-kafka/3.2.0-1.19/flink-sql-connector-kafka-3.2.0-1.19.jar

# Update signal_handler.py reference
env.add_jars('./libs/flink-sql-connector-kafka-3.2.0-1.19.jar')
```
