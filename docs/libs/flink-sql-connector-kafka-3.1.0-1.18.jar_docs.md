# Documentation: libs/flink-sql-connector-kafka-3.1.0-1.18.jar

## File Metadata
- **File Path**: `libs/flink-sql-connector-kafka-3.1.0-1.18.jar`
- **File Type**: Java Archive (JAR) - Binary
- **File Size**: 5.4 MB
- **Purpose**: Flink SQL Kafka connector library
- **Version**: 3.1.0-1.18 (for Flink 1.18)

## Description
Binary JAR file containing the Flink SQL Kafka connector. This allows Flink SQL to read from and write to Kafka topics.

**Note**: This is version 3.1.0-1.18 (for Flink 1.18), but the Dockerfile downloads version 3.2.0-1.19 (for Flink 1.19). This local JAR may be outdated or for a different environment.

## Usage
Referenced in signal_handler.py:
```python
env.add_jars('./libs/flink-sql-connector-kafka-3.1.0-1.18.jar')
```

## Version Mismatch Warning
- Local JAR: Flink 1.18
- Docker image: Flink 1.19
- Recommendation: Update local JAR or use Docker version

## Related Files
- [Dockerfile-sql](Dockerfile-sql_docs.md): Downloads Flink 1.19 version
- [signal_handler.py](signal_handler.py_docs.md): Uses this JAR

**Score**: 6/10 - Functional but version mismatch with Docker setup.
