# Real-Time Stock Market Data Pipeline

## Overview
This project implements a comprehensive real-time data pipeline for stock market data using modern data engineering technologies. The pipeline captures live stock market data from external APIs, processes it through various data layers, and provides analytics-ready insights through automated workflows.

## Architecture
The pipeline follows a modern data stack architecture with the following components:
- **Data Ingestion**: Real-time streaming with Apache Kafka
- **Data Storage**: MinIO for object storage and Snowflake as data warehouse
- **Data Processing**: DBT for transformations and data modeling
- **Orchestration**: Apache Airflow for workflow management
- **Visualization**: Power BI for business intelligence dashboards

## Technology Stack
- **Apache Kafka**: Real-time data streaming
- **Python**: Data fetching and API integration
- **MinIO**: S3-compatible object storage
- **Snowflake**: Cloud data warehouse
- **DBT**: SQL-based data transformations
- **Apache Airflow**: Workflow orchestration
- **Docker**: Containerization and service management
- **Power BI**: Data visualization and analytics

## Key Features
- Real-time stock market data ingestion from live APIs
- Streaming data pipeline with Kafka producers and consumers
- Multi-layered data architecture (Bronze, Silver, Gold)
- Automated ETL workflows with Airflow orchestration
- Scalable cloud-based data warehouse
- Interactive business intelligence dashboards

## Project Structure
```
real-time-stocks-mds-main/
├── producer/
│   └── producer.py              # Kafka producer for stock data
├── consumer/
│   └── consumer.py              # Kafka consumer to MinIO
├── dbt_stocks/
│   └── models/
│       ├── bronze/              # Raw data models
│       │   ├── bronze_stg_stock_quotes.sql
│       │   └── sources.yml
│       ├── silver/              # Cleaned data models
│       │   └── silver_clean_stock_quotes.sql
│       └── gold/                # Analytics-ready models
│           ├── gold_candlestick.sql
│           ├── gold_kpi.sql
│           └── gold_treechart.sql
├── dag/
│   └── minio_to_snowflake.py    # Airflow DAG
├── docker-compose.yml           # Service orchestration
├── requirements.txt             # Python dependencies
└── README.md
```

## Quick Start

### Prerequisites
- Docker and Docker Compose
- Python 3.8+
- Snowflake account
- Stock market API key (Finnhub or similar)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd real-time-stocks-mds-main
   ```

2. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Start infrastructure services**
   ```bash
   docker-compose up -d
   ```

4. **Configure environment variables**
   - Set up API keys for stock market data
   - Configure Snowflake connection parameters
   - Set MinIO access credentials

5. **Initialize data pipeline**
   - Start the Kafka producer to begin data ingestion
   - Activate Airflow DAGs for orchestration
   - Run DBT models for data transformations

## Data Pipeline Flow

### 1. Data Ingestion
- **Producer**: Fetches real-time stock market data from external APIs
- **Kafka Streams**: Handles high-throughput data streaming
- **Topics**: Organized by stock symbols and data types

### 2. Data Storage
- **Raw Data**: Stored in MinIO buckets for durability
- **Staging**: Loaded into Snowflake staging tables
- **Partitioning**: Data organized by date and stock symbol

### 3. Data Transformation
- **Bronze Layer**: Raw data with minimal processing
- **Silver Layer**: Cleaned and validated data
- **Gold Layer**: Business-ready analytical models

### 4. Orchestration
- **Airflow DAGs**: Automated scheduling and monitoring
- **Data Quality**: Built-in validation and error handling
- **Scalability**: Configurable for different data volumes

### 5. Analytics and Visualization
- **Power BI Integration**: Direct connection to Snowflake
- **Dashboard Components**:
  - Candlestick charts for price movements
  - KPI metrics for performance tracking
  - Tree maps for portfolio visualization
  - Real-time data refresh capabilities

## Data Models

### Bronze Layer
- Raw stock quotes with original API structure
- Timestamp and metadata preservation
- No data quality enforcement

### Silver Layer
- Cleaned and standardized stock data
- Data type conversions and validations
- Duplicate removal and error handling

### Gold Layer
- **Candlestick**: OHLC data for technical analysis
- **KPI**: Key performance indicators and metrics
- **Tree Chart**: Hierarchical data for portfolio views

## Monitoring and Maintenance

### Health Checks
- Kafka cluster status monitoring
- Airflow task success/failure tracking
- Snowflake query performance metrics

### Error Handling
- Dead letter queues for failed messages
- Retry mechanisms for transient failures
- Alert notifications for critical issues

### Performance Optimization
- Kafka partition strategy for parallel processing
- Snowflake warehouse auto-scaling
- DBT incremental model updates

## Deployment Considerations

### Scalability
- Horizontal scaling with additional Kafka brokers
- Snowflake compute scaling based on workload
- Container orchestration with Kubernetes

### Security
- API key management and rotation
- Network security with VPCs
- Data encryption in transit and at rest

### Cost Optimization
- Snowflake resource management
- Data retention policies
- Efficient query patterns in DBT models

## Contributing
This project follows standard software development practices:
- Code reviews for all changes
- Comprehensive testing for data pipelines
- Documentation updates with new features
- Version control with Git

## License
This project is licensed under the MIT License - see the LICENSE file for details.
