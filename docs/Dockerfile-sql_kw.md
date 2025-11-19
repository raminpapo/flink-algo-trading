# Keywords: Dockerfile-sql

## A

### Apache Flink
- **Type**: Framework
- **Description**: Distributed stream processing framework for real-time analytics
- **Context**: Base platform for SQL-based streaming queries
- **Version**: 1.19
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#base-image-selection)

## C

### Connector
- **Type**: Component
- **Description**: Software module that integrates external systems with Flink
- **Context**: Kafka connector enables reading/writing to Kafka topics from Flink SQL
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#connector-downloads)

### Container Image
- **Type**: Concept
- **Description**: Packaged software environment with all dependencies
- **Context**: This Dockerfile builds a Flink container with SQL capabilities
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#high-level-overview)

## D

### Dockerfile
- **Type**: Configuration File
- **Description**: Text document containing instructions to build a Docker image
- **Context**: Defines Flink SQL environment with Kafka and JSON support
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md)

### Docker
- **Type**: Platform
- **Description**: Containerization platform for packaging and running applications
- **Context**: Used to create isolated Flink SQL environments
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#usage-examples)

## F

### Flink SQL
- **Type**: API/Language
- **Description**: SQL interface for stream and batch processing in Apache Flink
- **Context**: Primary use case for this Docker image
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#sql-query-examples-enabled-by-these-connectors)

### flink-json
- **Type**: Library/JAR
- **Description**: Flink format library for JSON serialization/deserialization
- **Version**: 1.19.0
- **Context**: Enables parsing JSON messages in Flink SQL queries
- **Maven Coordinates**: org.apache.flink:flink-json:1.19.0
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#json-format-library-1190)

### flink-sql-connector-kafka
- **Type**: Library/JAR
- **Description**: Flink connector for Kafka sources and sinks in SQL
- **Version**: 3.2.0-1.19
- **Context**: Enables reading from and writing to Kafka topics using SQL
- **Maven Coordinates**: org.apache.flink:flink-sql-connector-kafka:3.2.0-1.19
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#kafka-sql-connector-320-119)

### FROM
- **Type**: Dockerfile Instruction
- **Description**: Specifies the base image for the Docker build
- **Context**: FROM flink:1.19-scala_2.12-java11
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#base-image-selection)

## J

### JAR
- **Type**: File Format
- **Description**: Java Archive file containing compiled Java classes and resources
- **Context**: Connector libraries packaged as JAR files
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#connector-downloads)

### Java 11
- **Type**: Runtime Environment
- **Description**: Java Development Kit version 11 (LTS release)
- **Context**: Runtime for Flink execution
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#base-image-selection)

### JSON
- **Type**: Data Format
- **Description**: JavaScript Object Notation - lightweight data interchange format
- **Context**: Format used for messages in Kafka topics
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#json-format-library-1190)

## K

### Kafka
- **Type**: Message Broker
- **Description**: Distributed streaming platform for building real-time data pipelines
- **Context**: Data source/sink for Flink SQL queries
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#kafka-sql-connector-320-119)

## M

### Maven Central
- **Type**: Repository
- **Description**: Central repository for Java libraries and dependencies
- **URL**: https://repo1.maven.org/maven2/
- **Context**: Source for downloading Flink connector JARs
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#connector-downloads)

## O

### /opt/sql-client/lib/
- **Type**: Directory Path
- **Description**: Flink SQL client library directory
- **Context**: Target location for connector JARs; automatically scanned by SQL client
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#directory-structure)

## R

### RUN
- **Type**: Dockerfile Instruction
- **Description**: Executes commands in a new layer during image build
- **Context**: Downloads connector JARs using wget
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#connector-downloads)

## S

### Scala 2.12
- **Type**: Programming Language Version
- **Description**: Scala programming language version 2.12
- **Context**: Required for Flink 1.19 compatibility
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#base-image-selection)

### SQL Client
- **Type**: Tool
- **Description**: Interactive command-line interface for Flink SQL
- **Context**: Primary interface for executing streaming SQL queries
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#usage-examples)

### Streaming
- **Type**: Processing Model
- **Description**: Continuous processing of unbounded data streams
- **Context**: Flink's primary processing model for real-time analytics
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#high-level-overview)

## V

### Version Pinning
- **Type**: Best Practice
- **Description**: Specifying exact versions of dependencies
- **Context**: 3.2.0-1.19 and 1.19.0 are explicitly versioned for reproducibility
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#security)

## W

### wget
- **Type**: Command-Line Tool
- **Description**: Network downloader for retrieving files from web servers
- **Context**: Downloads connector JARs from Maven Central
- **Related**: [Dockerfile-sql Documentation](Dockerfile-sql_docs.md#connector-downloads)

## Component Versions

| Component | Version | Purpose |
|-----------|---------|---------|
| Flink | 1.19 | Stream processing engine |
| Scala | 2.12 | Flink dependency |
| Java | 11 | Runtime environment |
| Kafka Connector | 3.2.0-1.19 | Kafka integration |
| JSON Format | 1.19.0 | JSON parsing |

## Total Keywords: 21

## Summary Statistics
- **Infrastructure**: Docker, containers, images
- **Data Technologies**: Kafka, Flink, streaming
- **File Formats**: JSON, JAR
- **Build Tools**: Maven Central, wget
- **Languages/Runtimes**: Java 11, Scala 2.12
