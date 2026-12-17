# Awesome-Declarative-ETL-Streaming-Pipelines

## Top Declarative ETL & Streaming Pipelines Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Declarative Data Transformations, Streaming SQL, Incremental Materialized Views, Change Data Capture (CDC) & Dataflow-as-Code*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Declarative ETL & Streaming Pipelines**. These tools enable data engineers to define batch and real-time data pipelines using declarative SQL, YAML, or Python—automatically handling dependency resolution (DAGs), incremental state management, schema evolution, data quality expectations, exactly-once processing, and continuous materialized view updates across lakehouses, warehouses, and event streams.



**Examples** include Databricks Delta Live Tables (Lakeflow Declarative Pipelines), dbt Cloud, SQLMesh, Materialize, Confluent Flink, RisingWave, Estuary Flow, StreamSets, Matillion, and Prophecy (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, streaming SQL databases, declarative transformation engines, unified batch/stream frameworks, and real-time CDC connectors — ideal for data engineers, analytics engineers, streaming architects, and platform teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[StreamSets DataOps Platform (IBM)](https://ibm.com)** | Enterprise hybrid data integration platform for designing resilient, drift-aware streaming and batch ETL pipelines with visual drag-and-drop canvases and continuous monitoring. | Starts at **$1,050/VPC/month** (4 VPC minimum) or **$4,250/month** (Team package, ~12–20 pipelines). | **30-day free trial** for evaluating real-time and batch pipeline design. | **~$250B+ Market Cap** (~$67.5B–$69.8B annual revenue, IBM) |
| **[Databricks Lakeflow Declarative Pipelines (formerly Delta Live Tables / DLT)](https://databricks.com)** | Declarative ETL framework on Databricks that automates pipeline orchestration, incremental table refreshes, auto-scaling compute, schema evolution, and built-in data quality expectations using SQL or Python. | Starts at **~$0.20–$0.30/DBU-hour** (Classic Core), **~$0.25–$0.38/DBU-hour** (Classic Pro), or **~$0.45–$0.47/DBU-hour** (Serverless). | **14-day free trial** with **$400 in trial credits** (underlying cloud VM costs apply unless serverless). | **~$40B–$62B+ Valuation** (Multi-billion ARR) |
| **[Confluent Cloud for Apache Flink](https://confluent.io)** | Serverless, cloud-native stream processing service offering unified batch and streaming SQL pipelines tightly integrated with Apache Kafka and Schema Registry. | Starts at **~$0.21/CFU-hour** (~$0.0035/CFU-minute), plus standard Confluent Cloud networking rates. | **30-day free trial** with **$400 in promotional credits** (Basic Kafka cluster tier also includes free base eCKU components). | **~$11B Valuation** (~$1.17B annual revenue; acquired by IBM) |
| **[dbt Cloud](https://getdbt.com)** | Managed analytics engineering platform for developing, testing, documenting, and scheduling declarative SQL and Python data transformations with CI/CD, semantic layer, and lineage tracking. | Starter plan starts at **~$100/user/month** (up to 5 seats, 15,000 model builds/month, 5,000 queried metrics). | **Free forever** (Developer plan): **1 developer seat**, 1 project, up to **3,000 successful model builds/month**. | **$4.2B Valuation** ($100M+ ARR) |
| **[Matillion Data Productivity Cloud](https://matillion.com)** | Cloud-native ETL/ELT platform combining visual low-code pipeline builders, pushdown SQL transformations, AI-assisted pipeline generation, and Git integration for cloud data warehouses. | Credit-based (1–3 credits/task hour); Developer/Small team contracts typically start at **~$20,000–$35,000/year**. | **14-day free trial** with **500 free credits** to test orchestration and transformation pipelines. | **$1.5B Valuation** (~$50M–$100M est. ARR, $312M raised) |
| **[Materialize Cloud](https://materialize.com)** | Operational streaming data warehouse powered by Timely and Differential Dataflow that maintains incrementally updated SQL materialized views over live Kafka, PostgreSQL, and MySQL streams. | Credit/consumption-based compute pricing (sales-quoted based on cluster sizing). | **7-day free cloud trial** (plus free **Materialize Emulator** container for local development). | **~$600M Est. Valuation** ($100M+ raised) |
| **[Prophecy](https://prophecy.io)** | Low-code data engineering copilot and visual pipeline builder that compiles visual workflows directly into clean, version-controlled Apache Spark, dbt, and Airflow code. | Professional plan starts at **$150/user/month** (50 credits/user/month); Enterprise Express at **$4,000/month** (up to 20 users). | **Free forever** (Starter plan): **20 credits/month**, local DuckDB execution; plus **21-day free trial** on paid tiers. | **~$260M–$540M Est. Valuation** ($114M+ raised) |
| **[RisingWave Cloud](https://risingwave.com)** | Fully managed Postgres-compatible streaming database delivering continuous materialized views, real-time ETL, and sub-second analytical queries over event streams and CDC sources. | Basic plan starts at **$0.227/RWU/hour** (1 RWU = 1 vCPU or 4 GB RAM, up to 64 cores). | **7-day free trial** on the Basic plan (up to 64 cores; premium feature trials scoped up to 4 RWUs / 4 CPU cores, 16 GiB RAM). | **$40M Total Funding** (RisingWave Labs) |
| **[Estuary Flow](https://estuary.dev)** | Real-time DataOps and declarative pipeline platform unifying streaming CDC ingestion, sub-second SQL/TypeScript transformations, and materialization to warehouses and operational stores. | Cloud plan starts at **$0.50/GB** of change data plus **$100/month per connector** (first 6 connectors; $50/month thereafter). | **Free forever** (Developer plan): up to **10 GB/month** of change data and **2 connector instances** (no credit card required). | **$24M Total Funding** (Estuary) |
| **[Tobiko Cloud (Enterprise SQLMesh)](https://tobikodata.com)** | Cloud data transformation platform built on SQLMesh featuring virtual data environments, column-level lineage, automated plan/apply state management, and cross-warehouse SQL transpilation. | Enterprise/sales-quoted pricing (aligned with Fivetran packaging after acquisition). | **PoC / free trial upon request** (core **SQLMesh** & **SQLGlot** are 100% free open-source for self-hosting). | **$21.8M Total Funding** (prior to Fivetran acquisition) |



## Open-Source GitHub Projects



- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com)**  

  Flagship open-source declarative transformation framework enabling data teams to build modular SQL models, automated schema tests, snapshots, and DAG documentation in version control.



- **[SQLMesh](https://github.com)**  

  Next-generation open-source data transformation and modeling framework offering virtual data environments, stateful incremental execution, built-in unit testing, and multi-dialect SQL transpilation.



- **[Apache Flink (Flink SQL & Table API)](https://github.com)**  

  Industry-standard open-source distributed stream processing engine featuring declarative Flink SQL for stateful streaming ETL, windowing, joins, and lakehouse sinks (Iceberg, Paimon, Hudi).



- **[RisingWave](https://github.com)**  

  Open-source distributed SQL streaming database written in Rust that maintains incremental materialized views over Kafka, Pulsar, Kinesis, and database CDC streams with PostgreSQL wire compatibility.



- **[Materialize (Source-Available / Open Core)](https://github.com)**  

  Incremental view maintenance engine built on Differential Dataflow allowing developers to express complex multi-way joins and aggregations in standard SQL over streaming data.



- **[Apache Spark (Structured Streaming & Spark Declarative Pipelines)](https://github.com)**  

  Unified open-source analytics engine supporting declarative micro-batch and continuous streaming SQL/DataFrame pipelines with native Delta Lake and Apache Iceberg integration.



- **[Apache Beam](https://github.com)**  

  Unified open-source programming model for defining portable batch and streaming data-parallel pipelines in Python, Java, Go, and YAML that execute across Flink, Spark, and Dataflow.



- **[Apache SeaTunnel](https://github.com)**  

  High-performance, distributed open-source data integration framework using declarative HOCON/JSON configs to synchronize and transform batch and streaming data across 100+ connectors.



- **[Benthos / Redpanda Connect](https://github.com)**  

  Declarative, stateless stream processor written in Go configured via single YAML files with Bloblang mapping, windowing, enrichment, and dozens of streaming sources/sinks.



- **[Vector (Datadog)](https://github.com)**  

  Ultra-fast, memory-safe open-source observability and event data pipeline written in Rust featuring declarative TOML/YAML routing and Vector Remap Language (VRL) transformations.



- **[Bytewax](https://github.com)**  

  Open-source Python stateful stream processing framework powered by Timely Dataflow, letting Python engineers build declarative streaming ETL pipelines without JVM complexity.



- **[Pathway](https://github.com)**  

  High-throughput open-source Python data processing framework with a Rust differential dataflow engine for unified real-time streaming ETL, live RAG pipelines, and incremental SQL joins.



- **[Arroyo](https://github.com)**  

  Cloud-native open-source distributed stream processing engine written in Rust designed for high-throughput SQL streaming pipelines, sliding windows, and Parquet/Iceberg sinks.



- **[Feldera](https://github.com)**  

  Continuous analytics and incremental view maintenance engine powered by DBSP theory, executing standard SQL queries incrementally over streaming changes with exact consistency.



- **[Debezium](https://github.com)**  

  Distributed open-source Change Data Capture (CDC) platform that streams row-level database inserts, updates, and deletes from PostgreSQL, MySQL, MongoDB, and Oracle into event pipelines.



- **[PeerDB](https://github.com)**  

  Fast, open-source Postgres-native ETL and CDC tool purpose-built for streaming PostgreSQL tables into data warehouses (ClickHouse, Snowflake, BigQuery) and object stores.



- **[dlt (data load tool)](https://github.com)**  

  Open-source Python-first declarative data ingestion library that automatically infers schemas, normalizes nested JSON, handles incremental state, and loads into SQL/lakehouse targets.



- **[Dagster](https://github.com)**  

  Modern open-source data orchestrator built around Software-Defined Assets, enabling declarative modeling of data pipelines, freshness policies, and tight dbt/Spark/dlt integration.



- **[ApacheHop](https://github.com)**  

  Open-source metadata-driven visual data orchestration and ETL platform (successor to Pentaho Kettle) supporting portable metadata pipelines across Spark, Flink, and Beam.



- **[ksqlDB](https://github.com)**  

  Event streaming database purpose-built for Apache Kafka enabling continuous streaming transformations, aggregations, and materialized tables using familiar SQL syntax.



### Additional Strong Open-Source Options



- **[Apache NiFi](https://github.com)** — Visual, flow-based open-source data routing and transformation system with real-time backpressure, provenance tracking, and schema registry support.

- **[Meltano](https://github.com)** — Open-source declarative DataOps CLI combining Singer taps/targets with dbt transformations in Git-versioned YAML projects.

- **[Sling](https://github.com)** — Fast, lightweight open-source data movement and ETL CLI written in Go using declarative YAML replication configs between databases and files.
