<p align="center">
  <img src="assets/banner.svg" alt="Awesome Declarative ETL & Streaming Pipelines Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Declarative-ETL-Streaming-Pipelines/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Declarative-ETL-Streaming-Pipelines?style=flat-square&color=gold" alt="Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome Declarative ETL & Streaming Pipelines

> **The definitive curated directory of Declarative ETL, Streaming SQL, Incremental Materialized Views, Change Data Capture (CDC), and Dataflow-as-Code platforms & open-source engines.**

**Last updated: December 2026**

This repository tracks leading **SaaS/commercial platforms** and **open-source GitHub projects** for **Declarative ETL & Streaming Data Pipelines**. These tools empower data engineers, analytics engineers, and streaming architects to define batch and real-time pipelines using declarative SQL, YAML, or Python—automatically handling DAG dependency resolution, incremental state management, schema evolution, data quality expectations, exactly-once processing, and continuous materialized view updates across lakehouses, warehouses, and event streams.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🚀 Open-Source GitHub Projects](#-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The **streaming analytics and modern data pipeline** market is valued at roughly **$38.5B–$49.9B** (growing at ~26–28% CAGR), alongside a **$17B–$33B** core data integration & ETL market. Historically **highly fragmented** across point solutions for ingestion, transformation, CDC, and streaming, the sector is now undergoing **rapid consolidation** as hyperscalers, lakehouses (Databricks, Snowflake), and enterprise acquirers (IBM/Confluent/StreamSets, Fivetran/Tobiko) bundle end-to-end declarative pipelines into unified platforms.

---

## ☁️ SaaS/Hosted Platforms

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

---

## 🚀 Open-Source GitHub Projects

Sorted by GitHub_Stars (descending):

- **[Pathway (`pathwaycom/pathway`)](https://github.com/pathwaycom/pathway)** [![GitHub_Stars](https://img.shields.io/github/stars/pathwaycom/pathway?style=social&color=white)](https://github.com/pathwaycom/pathway/stargazers)  
  High-throughput open-source Python data processing framework with a Rust differential dataflow engine for unified real-time streaming ETL, live RAG pipelines, and incremental SQL joins.

- **[Apache Spark (`apache/spark`)](https://github.com/apache/spark)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers)  
  Unified open-source analytics engine supporting declarative micro-batch and continuous streaming SQL/DataFrame pipelines with native Delta Lake and Apache Iceberg integration.

- **[Apache Flink (`apache/flink`)](https://github.com/apache/flink)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers)  
  Industry-standard open-source distributed stream processing engine featuring declarative Flink SQL for stateful streaming ETL, windowing, joins, and lakehouse sinks (Iceberg, Paimon, Hudi).

- **[Vector (`vectordotdev/vector`)](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  Ultra-fast, memory-safe open-source observability and event data pipeline written in Rust featuring declarative TOML/YAML routing and Vector Remap Language (VRL) transformations.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com/airbytehq/airbyte)** [![GitHub_Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Leading open-source data integration platform with 500+ connectors, declarative YAML connector builder, and CDC replication for syncing databases and APIs into warehouses and lakehouses.

- **[Dagster (`dagster-io/dagster`)](https://github.com/dagster-io/dagster)** [![GitHub_Stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers)  
  Modern open-source data orchestrator built around Software-Defined Assets, enabling declarative modeling of data pipelines, freshness policies, and tight dbt/Spark/dlt integration.

- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Flagship open-source declarative transformation framework enabling data teams to build modular SQL models, automated schema tests, snapshots, and DAG documentation in version control.

- **[Debezium (`debezium/debezium`)](https://github.com/debezium/debezium)** [![GitHub_Stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white)](https://github.com/debezium/debezium/stargazers)  
  Distributed open-source Change Data Capture (CDC) platform that streams row-level database inserts, updates, and deletes from PostgreSQL, MySQL, MongoDB, and Oracle into event pipelines.

- **[Apache SeaTunnel (`apache/seatunnel`)](https://github.com/apache/seatunnel)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/seatunnel?style=social&color=white)](https://github.com/apache/seatunnel/stargazers)  
  High-performance, distributed open-source data integration framework using declarative HOCON/JSON configs to synchronize and transform batch and streaming data across 100+ connectors.

- **[RisingWave (`risingwavelabs/risingwave`)](https://github.com/risingwavelabs/risingwave)** [![GitHub_Stars](https://img.shields.io/github/stars/risingwavelabs/risingwave?style=social&color=white)](https://github.com/risingwavelabs/risingwave/stargazers)  
  Open-source distributed SQL streaming database written in Rust that maintains incremental materialized views over Kafka, Pulsar, Kinesis, and database CDC streams with PostgreSQL wire compatibility.

- **[Redpanda Connect / Benthos (`redpanda-data/connect`)](https://github.com/redpanda-data/connect)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white)](https://github.com/redpanda-data/connect/stargazers)  
  Declarative, stateless stream processor written in Go configured via single YAML files with Bloblang mapping, windowing, enrichment, and dozens of streaming sources/sinks.

- **[Apache Beam (`apache/beam`)](https://github.com/apache/beam)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/beam?style=social&color=white)](https://github.com/apache/beam/stargazers)  
  Unified open-source programming model for defining portable batch and streaming data-parallel pipelines in Python, Java, Go, and YAML that execute across Flink, Spark, and Dataflow.

- **[Materialize (`MaterializeInc/materialize`)](https://github.com/MaterializeInc/materialize)** [![GitHub_Stars](https://img.shields.io/github/stars/MaterializeInc/materialize?style=social&color=white)](https://github.com/MaterializeInc/materialize/stargazers)  
  Incremental view maintenance engine built on Differential Dataflow allowing developers to express complex multi-way joins and aggregations in standard SQL over streaming data.

- **[Apache NiFi (`apache/nifi`)](https://github.com/apache/nifi)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white)](https://github.com/apache/nifi/stargazers)  
  Visual, flow-based open-source data routing and transformation system with real-time backpressure, provenance tracking, and schema registry support.

- **[dlt — data load tool (`dlt-hub/dlt`)](https://github.com/dlt-hub/dlt)** [![GitHub_Stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers)  
  Open-source Python-first declarative data ingestion library that automatically infers schemas, normalizes nested JSON, handles incremental state, and loads into SQL/lakehouse targets.

- **[Fluvio (`infinyon/fluvio`)](https://github.com/infinyon/fluvio)** [![GitHub_Stars](https://img.shields.io/github/stars/infinyon/fluvio?style=social&color=white)](https://github.com/infinyon/fluvio/stargazers)  
  Distributed, programmable data streaming platform written in Rust with WebAssembly-based SmartModules for inline declarative stream transformations.

- **[Arroyo (`ArroyoSystems/arroyo`)](https://github.com/ArroyoSystems/arroyo)** [![GitHub_Stars](https://img.shields.io/github/stars/ArroyoSystems/arroyo?style=social&color=white)](https://github.com/ArroyoSystems/arroyo/stargazers)  
  Cloud-native open-source distributed stream processing engine written in Rust designed for high-throughput SQL streaming pipelines, sliding windows, and Parquet/Iceberg sinks.

- **[SQLMesh (`TobikoData/sqlmesh`)](https://github.com/TobikoData/sqlmesh)** [![GitHub_Stars](https://img.shields.io/github/stars/TobikoData/sqlmesh?style=social&color=white)](https://github.com/TobikoData/sqlmesh/stargazers)  
  Next-generation open-source data transformation and modeling framework offering virtual data environments, stateful incremental execution, built-in unit testing, and multi-dialect SQL transpilation.

- **[PeerDB (`PeerDB-io/peerdb`)](https://github.com/PeerDB-io/peerdb)** [![GitHub_Stars](https://img.shields.io/github/stars/PeerDB-io/peerdb?style=social&color=white)](https://github.com/PeerDB-io/peerdb/stargazers)  
  Fast, open-source Postgres-native ETL and CDC tool purpose-built for streaming PostgreSQL tables into data warehouses (ClickHouse, Snowflake, BigQuery) and object stores.

- **[Numaflow (`numaproj/numaflow`)](https://github.com/numaproj/numaflow)** [![GitHub_Stars](https://img.shields.io/github/stars/numaproj/numaflow?style=social&color=white)](https://github.com/numaproj/numaflow/stargazers)  
  Kubernetes-native stream processing platform for building declarative, massively parallel data and AI streaming pipelines with YAML CRDs.

- **[Meltano (`meltano/meltano`)](https://github.com/meltano/meltano)** [![GitHub_Stars](https://img.shields.io/github/stars/meltano/meltano?style=social&color=white)](https://github.com/meltano/meltano/stargazers)  
  Open-source declarative DataOps CLI combining Singer taps/targets with dbt transformations in Git-versioned YAML projects.

- **[Feldera (`feldera/feldera`)](https://github.com/feldera/feldera)** [![GitHub_Stars](https://img.shields.io/github/stars/feldera/feldera?style=social&color=white)](https://github.com/feldera/feldera/stargazers)  
  Continuous analytics and incremental view maintenance engine powered by DBSP theory, executing standard SQL queries incrementally over streaming changes with exact consistency.

- **[Bytewax (`bytewax/bytewax`)](https://github.com/bytewax/bytewax)** [![GitHub_Stars](https://img.shields.io/github/stars/bytewax/bytewax?style=social&color=white)](https://github.com/bytewax/bytewax/stargazers)  
  Open-source Python stateful stream processing framework powered by Timely Dataflow, letting Python engineers build declarative streaming ETL pipelines without JVM complexity.

- **[Bruin (`bruin-data/bruin`)](https://github.com/bruin-data/bruin)** [![GitHub_Stars](https://img.shields.io/github/stars/bruin-data/bruin?style=social&color=white)](https://github.com/bruin-data/bruin/stargazers)  
  All-in-one open-source CLI data pipeline tool unifying declarative SQL/Python transformations, data ingestion, and built-in data quality checks.

- **[Quix Streams (`quixio/quix-streams`)](https://github.com/quixio/quix-streams)** [![GitHub_Stars](https://img.shields.io/github/stars/quixio/quix-streams?style=social&color=white)](https://github.com/quixio/quix-streams/stargazers)  
  Cloud-native, pure-Python stream processing library for Apache Kafka featuring stateful transformations, tumbling/hopping windows, and DataFrame-like declarative APIs.

- **[Apache Hop (`apache/hop`)](https://github.com/apache/hop)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/hop?style=social&color=white)](https://github.com/apache/hop/stargazers)  
  Open-source metadata-driven visual data orchestration and ETL platform (successor to Pentaho Kettle) supporting portable metadata pipelines across Spark, Flink, and Beam.

- **[Sling (`slingdata-io/sling-cli`)](https://github.com/slingdata-io/sling-cli)** [![GitHub_Stars](https://img.shields.io/github/stars/slingdata-io/sling-cli?style=social&color=white)](https://github.com/slingdata-io/sling-cli/stargazers)  
  Fast, lightweight open-source data movement and ETL CLI written in Go using declarative YAML replication configs between databases and files.

- **[ksqlDB (`confluentinc/ksql`)](https://github.com/confluentinc/ksql)** [![GitHub_Stars](https://img.shields.io/github/stars/confluentinc/ksql?style=social&color=white)](https://github.com/confluentinc/ksql/stargazers)  
  Event streaming database purpose-built for Apache Kafka enabling continuous streaming transformations, aggregations, and materialized tables using familiar SQL syntax.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Declarative-ETL-Streaming-Pipelines&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Declarative-ETL-Streaming-Pipelines&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Declarative ETL & Streaming Pipelines**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with your data engineering & streaming architecture community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and curation!
