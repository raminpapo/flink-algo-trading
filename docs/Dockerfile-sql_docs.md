# Documentation: Dockerfile-sql

## File Metadata
- **File Path**: `Dockerfile-sql`
- **File Type**: Dockerfile
- **Lines of Code**: 6
- **Purpose**: Container image definition for Apache Flink with SQL and Kafka connectors
- **Last Modified**: [Repository Commit: d505ca1431f7ba6ad7ac82390cf0238e70ef5b90]
- **Base Image**: `flink:1.19-scala_2.12-java11`

## Original Source

```dockerfile
FROM flink:1.19-scala_2.12-java11

# Download connector libraries
RUN wget -P /opt/sql-client/lib/  https://repo1.maven.org/maven2/org/apache/flink/flink-sql-connector-kafka/3.2.0-1.19/flink-sql-connector-kafka-3.2.0-1.19.jar; \
    wget -P /opt/sql-client/lib/  https://repo1.maven.org/maven2/org/apache/flink/flink-json/1.19.0/flink-json-1.19.0.jar;

```

## High-Level Overview

This Dockerfile creates a custom Apache Flink image enhanced with SQL capabilities for Kafka streaming and JSON processing. It extends the official Flink 1.19 base image by adding two critical connector JARs that enable:
1. **Kafka SQL Connector**: Allows Flink SQL to read from and write to Kafka topics
2. **JSON Format Library**: Enables parsing and serialization of JSON data in Flink SQL queries

### Key Responsibilities
1. **Base Environment**: Provides Flink 1.19 runtime with Scala 2.12 and Java 11
2. **Dependency Injection**: Downloads and installs Kafka and JSON connectors
3. **SQL Client Ready**: Prepares the SQL client library directory for streaming SQL workloads

## Detailed Walkthrough

### Base Image Selection
```dockerfile
FROM flink:1.19-scala_2.12-java11
```
- **Image**: Official Apache Flink image from Docker Hub
- **Version**: Flink 1.19 (released 2024)
- **Scala Version**: 2.12 (required for compatibility)
- **Java Version**: Java 11 LTS (long-term support)
- **Why This Combination**: Ensures compatibility between Flink, Scala, and connector versions

### Connector Downloads
```dockerfile
RUN wget -P /opt/sql-client/lib/  https://repo1.maven.org/maven2/org/apache/flink/flink-sql-connector-kafka/3.2.0-1.19/flink-sql-connector-kafka-3.2.0-1.19.jar; \
    wget -P /opt/sql-client/lib/  https://repo1.maven.org/maven2/org/apache/flink/flink-json/1.19.0/flink-json-1.19.jar;
```

#### Kafka SQL Connector (3.2.0-1.19)
- **Purpose**: Enables Kafka source and sink in Flink SQL
- **Features**:
  - Read from Kafka topics as SQL tables
  - Write query results back to Kafka topics
  - Support for watermarks and event time processing
- **Download Location**: `/opt/sql-client/lib/`
- **Maven Coordinates**: `org.apache.flink:flink-sql-connector-kafka:3.2.0-1.19`

#### JSON Format Library (1.19.0)
- **Purpose**: Provides JSON serialization/deserialization for Flink SQL
- **Features**:
  - Parse JSON messages from Kafka
  - Serialize Flink SQL results as JSON
  - Schema evolution support
- **Download Location**: `/opt/sql-client/lib/`
- **Maven Coordinates**: `org.apache.flink:flink-json:1.19.0`

### Directory Structure
The `/opt/sql-client/lib/` directory is automatically scanned by Flink's SQL client, making these JARs available to all SQL queries without additional configuration.

## Usage Examples

### Building the Image

```bash
# Build the image
docker build -f Dockerfile-sql -t flink-sql:latest .

# Verify the image
docker images | grep flink-sql
```

### Running Containers

```bash
# Run as JobManager
docker run -d \
  --name jobmanager \
  -p 8081:8081 \
  flink-sql:latest jobmanager

# Run as TaskManager
docker run -d \
  --name taskmanager \
  --link jobmanager:jobmanager \
  flink-sql:latest taskmanager

# Run SQL Client (interactive)
docker run -it \
  --link jobmanager:jobmanager \
  flink-sql:latest /opt/flink/bin/sql-client.sh embedded
```

### In Docker Compose

This Dockerfile is used in `docker-compose.yml` for the Flink cluster:

```yaml
jobmanager:
  build:
    context: .
    dockerfile: Dockerfile-sql
  ports:
    - 8081:8081
  command: jobmanager

taskmanager:
  build:
    context: .
    dockerfile: Dockerfile-sql
  command: taskmanager
  depends_on:
    - jobmanager

sql-client:
  build:
    context: .
    dockerfile: Dockerfile-sql
  command:
    - /opt/flink/bin/sql-client.sh
    - embedded
```

### SQL Query Examples (Enabled by These Connectors)

Once the container is running, you can execute Kafka-connected SQL:

```sql
-- Create a table backed by Kafka (enabled by flink-sql-connector-kafka)
CREATE TABLE market_news (
    symbol STRING,
    headline STRING,
    sentiment DECIMAL,
    event_time TIMESTAMP(3)
) WITH (
    'connector' = 'kafka',
    'topic' = 'market-news',
    'properties.bootstrap.servers' = 'redpanda-1:29092',
    'format' = 'json'  -- enabled by flink-json
);

-- Query streaming data
SELECT symbol, COUNT(*) as news_count
FROM market_news
GROUP BY symbol;
```

## Performance & Security Considerations

### Performance
- **Image Size**: Adding JARs increases image size by ~15MB
- **Download Time**: JARs are downloaded at build time, not runtime (good for reproducibility)
- **Caching**: Docker layer caching makes rebuilds fast if base image hasn't changed
- **Alternative**: Could copy JARs from local file system instead of wget for faster builds

### Security
- **HTTPS Downloads**: Uses HTTPS from Maven Central (secure)
- **Version Pinning**: Specific versions prevent supply chain attacks from version drift
- **No Authentication**: wget doesn't validate JAR signatures (potential risk)
- **Base Image Trust**: Relies on official Flink image security

### Best Practices Followed
1. ✅ Version pinning (3.2.0-1.19, 1.19.0)
2. ✅ Multi-line RUN command with line continuation (reduces layers)
3. ✅ HTTPS for downloads
4. ⚠️ Missing: Checksum validation for downloaded JARs
5. ⚠️ Missing: Non-root user configuration

### Improvement Recommendations

```dockerfile
FROM flink:1.19-scala_2.12-java11

# Download and verify connector libraries
RUN wget -P /opt/sql-client/lib/ \
    https://repo1.maven.org/maven2/org/apache/flink/flink-sql-connector-kafka/3.2.0-1.19/flink-sql-connector-kafka-3.2.0-1.19.jar && \
    wget -P /opt/sql-client/lib/ \
    https://repo1.maven.org/maven2/org/apache/flink/flink-json/1.19.0/flink-json-1.19.0.jar && \
    # Validate downloads
    ls -lh /opt/sql-client/lib/ && \
    # Clean up
    rm -rf /var/lib/apt/lists/*

# Run as non-root user (security)
USER flink
```

## Related Files

- **[docker-compose.yml](docker-compose.yml_docs.md)**: Uses this Dockerfile to build jobmanager, taskmanager, and sql-client services
- **[ddl.sql](ddl.sql_docs.md)**: Contains SQL DDL statements that depend on these Kafka and JSON connectors
- **[libs/flink-sql-connector-kafka-3.1.0-1.18.jar](libs/flink-sql-connector-kafka-3.1.0-1.18.jar_docs.md)**: Local JAR file (different version) in the repository
- **[signal_handler.py](signal_handler.py_docs.md)**: PyFlink application that also requires Kafka connectors

## Integration Points

### With Kafka Cluster
The Kafka connector enables Flink SQL to:
- Consume from topics `market-news`, `stock-prices`
- Produce to topic `trading-signals`
- Use RedPanda (Kafka-compatible) brokers

### With Flink SQL DDL
The `ddl.sql` file relies on these connectors:
```sql
'connector' = 'kafka'  -- requires flink-sql-connector-kafka
'format' = 'json'      -- requires flink-json
```

### With Docker Compose
Three services share this image:
1. **jobmanager**: Coordinates Flink cluster
2. **taskmanager**: Executes streaming jobs
3. **sql-client**: Interactive SQL shell

## Troubleshooting

### Common Issues

**Issue**: JAR download fails
```
ERROR: failed to download JAR from Maven Central
```
**Solution**: Check network connectivity, Maven Central availability, or use local JARs

**Issue**: Connector not found in SQL
```
ValidationException: Could not find any factory for identifier 'kafka'
```
**Solution**: Verify JARs are in `/opt/sql-client/lib/` and restart SQL client

**Issue**: Version mismatch errors
```
LinkageError: incompatible Flink version
```
**Solution**: Ensure connector version matches Flink version (both 1.19)

## Version Compatibility Matrix

| Component | Version | Compatibility |
|-----------|---------|---------------|
| Flink | 1.19 | Base |
| Scala | 2.12 | Required by Flink 1.19 |
| Java | 11 | LTS, supported by Flink 1.19 |
| Kafka Connector | 3.2.0-1.19 | Built for Flink 1.19 |
| JSON Format | 1.19.0 | Matches Flink version |
| Local JAR | 3.1.0-1.18 | **Mismatch** - for Flink 1.18 |

**Note**: The repository contains `flink-sql-connector-kafka-3.1.0-1.18.jar` which is for Flink 1.18, not 1.19. This Dockerfile correctly downloads the 1.19-compatible version.

## Summary

This Dockerfile is a minimal, focused build file that extends the official Flink image with essential SQL streaming capabilities. It's production-ready but could benefit from checksum validation and security hardening. The connector versions are correctly matched to Flink 1.19, enabling robust Kafka-based streaming SQL workloads.

**Effectiveness Score**: 8/10
- Simple and maintainable
- Correct version matching
- Missing security hardening
- Could use multi-stage builds for optimization
