# Documentation: docker-compose.yml

## File Metadata
- **File Path**: `docker-compose.yml`
- **File Type**: Docker Compose Configuration
- **Services**: 6 (redpanda-1, redpanda-2, redpanda-console, jobmanager, taskmanager, sql-client)
- **Last Modified**: [Repository Commit: d505ca1431f7ba6ad7ac82390cf0238e70ef5b90]

## High-Level Overview

Orchestrates a complete streaming infrastructure with:
1. **RedPanda Cluster**: 2-node Kafka-compatible message broker
2. **RedPanda Console**: Web UI for monitoring topics and messages
3. **Flink Cluster**: JobManager + TaskManager for stream processing
4. **Flink SQL Client**: Interactive SQL interface

## Services

### redpanda-1 & redpanda-2
Two RedPanda brokers forming a Kafka-compatible cluster.
- **Ports**: 9092, 9093 (Kafka), 8082, 8083 (HTTP proxy)
- **Network**: flinkalgotrading

### redpanda-console
Web UI at http://localhost:8080 for Kafka monitoring.

### jobmanager
Flink JobManager (coordinator) on port 8081.

### taskmanager  
Flink TaskManager with 20 task slots for parallel execution.

### sql-client
Interactive Flink SQL shell.

## Usage

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Access SQL client
docker exec -it sql-client /opt/flink/bin/sql-client.sh
```

## Related Files
- **[Dockerfile-sql](Dockerfile-sql_docs.md)**: Build image for Flink services
- **[ddl.sql](ddl.sql_docs.md)**: SQL to execute in sql-client

## Summary
Production-ready distributed infrastructure for real-time algorithmic trading.

**Score**: 9/10 - Well-configured with appropriate resource allocation.
