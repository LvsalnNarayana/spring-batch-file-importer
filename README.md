
# Spring-Batch-File-Importer

## Overview

This project is a **multi-microservice demonstration** of **Spring Batch** integrated with **Spring Boot 3.x** for **large-scale file import and ETL (Extract-Transform-Load)** processing. It showcases how Spring Batch handles **chunk-oriented processing**, **job orchestration**, **fault tolerance**, **restartability**, and **monitoring** — making it the standard choice for batch workloads in enterprise systems.

The focus is on **production-grade batch patterns**: chunking, skip/retry policies, job parameters, partitioning, and integration with external monitoring.

## Real-World Scenario (Simulated)

In banking and financial systems:
- Daily/weekly imports of millions of transaction records from CSV files (e.g., from payment processors, ATMs, partner banks).
- Data must be validated, transformed (currency conversion, enrichment), and loaded into core systems.
- Processing must be reliable: if it fails mid-way, it should restart from the last committed chunk.
- High volume requires chunked processing to manage memory and enable parallelism.

We simulate a **daily transaction import job** that reads large CSV files containing bank transactions, validates and enriches them, and persists to a database — with full restartability and monitoring.

## Microservices Involved

| Service                  | Responsibility                                                                 | Port  |
|--------------------------|--------------------------------------------------------------------------------|-------|
| **eureka-server**        | Service discovery (Netflix Eureka)                                             | 8761  |
| **batch-importer-service**| Core service: defines and launches Spring Batch jobs                           | 8081  |
| **job-monitor-service**  | Exposes job execution details, progress, and metrics via REST                 | 8082  |
| **notification-service** | Sends alerts on job completion/failure (simulated)                             | 8083  |

## Tech Stack

- Spring Boot 3.x
- Spring Batch Core + Spring Batch Admin (or custom monitoring)
- Spring Data JPA + PostgreSQL (job repository + business data)
- FlatFileItemReader (CSV parsing)
- Custom ItemProcessor (validation + enrichment)
- JpaItemWriter
- JobLauncher + JobExplorer
- Spring Cloud Netflix Eureka
- Micrometer + Actuator (batch metrics)
- Lombok
- Maven (multi-module)
- Docker & Docker Compose

## Docker Containers

```yaml
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: batchdb
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"

  eureka-server:
    build: ./eureka-server
    ports:
      - "8761:8761"

  batch-importer-service:
    build: ./batch-importer-service
    depends_on:
      - postgres
      - eureka-server
    ports:
      - "8081:8081"

  job-monitor-service:
    build: ./job-monitor-service
    depends_on:
      - postgres
      - eureka-server
    ports:
      - "8082:8082"

  notification-service:
    build: ./notification-service
    depends_on:
      - eureka-server
    ports:
      - "8083:8083"
```

Run with: `docker-compose up --build`

## Batch Job Design

| Component                  | Implementation Details                                                  |
|----------------------------|-------------------------------------------------------------------------|
| **Job**                    | `importTransactionsJob` — single step                                     |
| **Step**                   | Chunk-oriented: read → process → write                                  |
| **Reader**                 | `FlatFileItemReader` — CSV with header, mapping to `TransactionDTO`     |
| **Processor**              | Custom `TransactionProcessor` — validation, enrichment, currency conversion |
| **Writer**                 | `JpaItemWriter` — persists to `Transaction` entity                      |
| **Chunk Size**             | Configurable (default 1000)                                             |
| **Skip/Retry Policy**      | Skip invalid records (log), retry on transient DB errors                |
| **Job Parameters**         | `file.path`, `run.date` — supports multiple imports                     |
| **Partitioning**           | Optional slave step for parallel file processing (demo included)        |

## Key Features

- Chunk-based processing for memory efficiency
- Automatic job repository (tracks executions, steps, restarts)
- Restartability — failed job resumes from last commit
- Skip policy for bad records with logging
- Custom listeners (job/step execution logging)
- Job parameters for dynamic imports
- REST API to launch and monitor jobs
- Metrics: records read/written/skipped, execution time
- Sample large CSV generation script

## Expected Endpoints

### Batch Importer Service (`http://localhost:8081`)

| Method | Endpoint                              | Description                                      |
|--------|---------------------------------------|--------------------------------------------------|
| POST   | `/api/batch/jobs/import/launch`       | Launch import job with parameters (file path)    |
| GET    | `/api/batch/jobs/{executionId}`       | Get job execution details                        |

### Job Monitor Service (`http://localhost:8082`)

| Method | Endpoint                              | Description                                      |
|--------|---------------------------------------|--------------------------------------------------|
| GET    | `/api/monitor/jobs`                   | List recent job executions                       |
| GET    | `/api/monitor/jobs/{executionId}`     | Detailed step execution + metrics                |
| GET    | `/api/monitor/jobs/{executionId}/progress` | Real-time progress (read/write counts)       |

### Actuator
- `/actuator/metrics/batch.*`
- `/actuator/health`

## Architecture Overview

```
Admin / Scheduler
   ↓
Batch Importer Service → JobLauncher
   ↓
Spring Batch Framework
   ├── Job Repository (PostgreSQL metadata)
   ├── Reader → CSV file
   ├── Processor → validate/enrich
   └── Writer → JPA to business tables
   ↓
Job Monitor Service → JobExplorer
   ↓
Notification Service (on completion)
```

**Job Flow**:
1. Launch job with file path
2. Reader reads chunks → Processor → Writer commits
3. On failure → mark step failed → job restartable
4. Monitor via REST → see progress and stats

## How to Run

1. Clone repository
2. Start Docker: `docker-compose up --build`
3. Generate sample CSV (10k–1M records) using provided script
4. Launch job: POST `/api/batch/jobs/import/launch` with JSON `{ "file.path": "/data/transactions.csv" }`
5. Monitor progress: GET `/api/monitor/jobs/latest/progress`
6. On completion → success/failure notification
7. Simulate failure → restart job → continues from last chunk

## Testing Batch Processing

1. Import 1M records → completes with metrics
2. Corrupt record → skipped (logged), job continues
3. Kill mid-job → restart → resumes from last commit
4. Partitioned mode → faster with multiple threads
5. Check job repository tables → full audit trail

## Skills Demonstrated

- Full Spring Batch job/step configuration
- Chunk-oriented processing patterns
- Fault tolerance: skip, retry, restart
- Job parameters and dynamic launches
- Custom processors and listeners
- Batch monitoring and progress tracking
- Partitioning for performance
- Integration with relational job repository

## Future Extensions

- Remote partitioning with messaging (RabbitMQ/Kafka)
- Spring Batch Admin UI
- Integration with Spring Cloud Data Flow
- Multi-file import with grid
- Validation with Bean Validation + skip
- Reporting job (export to CSV)
- Scheduling with Spring Scheduler or Quartz

