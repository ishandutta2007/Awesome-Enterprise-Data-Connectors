# Awesome-Enterprise-Data-Connectors

## Top Enterprise Data Connectors Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on ELT/ETL Data Connectors, Change Data Capture (CDC), Enterprise Integration & ESBs, Industrial IoT Protocol Adapters & Singer/Arrow Data Ingestion*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Data Connectors**. These connectors, sync engines, and integration buses extract, stream, normalize, and load data across relational databases, SaaS APIs, ERP/CRM systems, REST/GraphQL endpoints, and industrial IoT devices—handling incremental state checkpoints, schema drift evolution, rate-limit backoffs, and low-latency Change Data Capture (CDC).



**Examples** include Palantir Foundry Connectors (REST, JDBC, SAP, IoT), Fivetran, Airbyte, Workato, MuleSoft Anypoint Platform, Boomi, CData, Stitch (Talend), Rivery, and Estuary Flow (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, high-volume ELT connector hubs (Airbyte, Meltano, Singer, dlt), real-time log-based CDC engines (Debezium, PeerDB, SeaTunnel), enterprise integration/ESB routers (Apache Camel, Apache NiFi, Redpanda Connect), and zero-copy Arrow/JDBC bridges — ideal for data engineers, integration architects, platform teams, and backend developers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Palantir Foundry Data Connection & Connectors](https://palantir.com)** | Enterprise data ingestion suite featuring 200+ native connectors for SAP, JDBC databases, REST APIs, S3/cloud storage, and industrial IoT edge agents with automatic schema sync and lineage. | Enterprise contracts typically start at ~$100,000+/yr (custom quote) | **Free Developer Tier:** $0 forever for prototyping; capped at ~50 Ontology object types, small team collaboration, and fixed compute/storage quotas |
| **[Fivetran](https://fivetran.com)** | Fully managed, zero-maintenance automated ELT data movement platform offering 500+ pre-built connectors with automated schema migration, incremental syncs, and log-based CDC. | $5/mo minimum per connection (Standard plan averages ~$500/1M MAR) | **Free Plan:** $0 forever up to 500,000 Monthly Active Rows (MAR)/mo, 3,500 Activation MAR/mo, and 5,000 transformation model runs/mo |
| **[Airbyte Cloud](https://airbyte.com)** | Managed cloud ELT platform built on the open-source Airbyte connector ecosystem featuring a no-code Connector Builder, AI-assisted API mapping, and automated warehouse loading. | $20/mo (Standard plan, includes 5 credits; $5 per additional credit) | **Free Trial:** 14-day free trial with ~400 trial credits (no credit card required); Airbyte Core (self-hosted) is $0 forever |
| **[Workato](https://workato.com)** | Enterprise Integration Platform-as-a-Service (iPaaS) uniting 1,200+ SaaS, ERP, and database connectors with event-driven recipes, RBAC governance, and API management. | $75/mo (Self-Service Pro plan) | **Free Plan:** $0 forever with a one-time allocation of ~50,000 platform credits for recipe building and testing |
| **[MuleSoft Anypoint Platform (Salesforce)](https://mulesoft.com)** | Enterprise API-led connectivity and integration platform connecting legacy mainframes, SAP, Salesforce, databases, and cloud services via reusable Anypoint Connectors. | $2,000/mo ($24,000/yr billed annually, Mule Credits model) | **Free Trial:** 30-day free trial with full access to core Anypoint Platform design and API tools (no credit card required) |
| **[Boomi Enterprise Platform](https://boomi.com)** | Cloud-native iPaaS and data integration suite featuring low-code visual pipelines, master data hub synchronization, EDI/B2B connectors, and hybrid runtime Atoms. | $99/mo base fee + $0.05 per Boomi Message (Pay-As-You-Go) | **Free Trial:** 30-day free trial with full access to core integration, data mapping, and basic API management |
| **[CData Sync & CData Drivers](https://cdata.com)** | Enterprise connectivity suite providing standardized JDBC, ODBC, ADO.NET, and Python drivers alongside automated ELT replication across 270+ SaaS, NoSQL, and ERP sources. | $7,999/yr (Standard license, up to 5 connections & 100M rows/mo) | **Free Trial:** 14-day free trial via direct download or AWS/Azure marketplace |
| **[Stitch (by Qlik / Talend)](https://stitchdata.com)** | Cloud-first, developer-friendly ETL service built on the open-source Singer specification for rapidly replicating SaaS and database sources into cloud data warehouses. | $100/mo (Standard plan, starting at 5M replicated rows/mo) | **Free Trial:** 14-day free trial with unlimited data volume/rows and access to all plan integrations (no credit card required) |
| **[Rivery (by Boomi)](https://rivery.io)** | SaaS ELT and data orchestration platform combining pre-built API/database connectors, CDC replication, Python transformations, and reusable data pipeline kits. | $0.90 per BDU credit (Pay-As-You-Go Base tier) | **Free Trial:** 14-day free trial or up to 1,000 free credits (~$1,200 value), whichever comes first |
| **[Estuary Flow](https://estuary.dev)** | Real-time DataOps and streaming ELT platform uniting sub-second log-based CDC, SaaS connectors, and lakehouse materializations backed by cloud storage. | $100/mo per connector instance (first 6) + $0.50/GB moved | **Free Developer Plan:** $0 forever up to 10 GB/mo data movement and 2 connector instances (no credit card required) |



## Open-Source GitHub Projects



- **[Airbyte (`airbytehq/airbyte`)](https://github.com)**  

  Flagship open-source ELT data integration platform offering 350+ containerized connectors, a low-code YAML/UI Connector Builder, and CDK SDKs in Python and Java.



- **[dlt (`dlt-hub/dlt` - data load tool)](https://github.com)**  

  Modern, lightweight open-source Python library for building declarative, self-healing ELT data pipelines with automatic schema inference, state management, and incremental loading.



- **[Meltano (`meltano/meltano`)](https://github.com)**  

  Open-source DataOps platform and CLI orchestrating the Singer ecosystem of 600+ open-source `tap-*` extractors and `target-*` loaders with Git-native configuration and `dbt` integration.



- **[Debezium (`debezium/debezium`)](https://github.com)**  

  Industry-standard open-source distributed platform for Change Data Capture (CDC)—streaming row-level database changes from PostgreSQL, MySQL, MongoDB, Oracle, SQL Server, and Db2 into Kafka, NATS, or Pulsar.



- **[Apache SeaTunnel (`apache/seatunnel`)](https://github.com)**  

  High-performance, distributed open-source data integration platform engineered for massive-scale batch and real-time CDC synchronization across 100+ databases, lakes, and message queues.



- **[Apache NiFi (`apache/nifi`)](https://github.com)**  

  Comprehensive open-source visual dataflow automation system providing hundreds of built-in processors for REST/HTTP, JDBC, Kafka, SFTP, MQTT, and IoT edge telemetry (`MiNiFi`).



- **[Apache Camel (`apache/camel`)](https://github.com)**  

  Versatile open-source enterprise integration framework implementing Enterprise Integration Patterns (EIP) across 300+ components (SAP, JMS, Kafka, JDBC, REST, AMQP, FTP) with Camel K and Kamelets.



- **[Redpanda Connect (formerly Benthos)](https://github.com)**  

  Ultra-fast, single-binary open-source stream processor and connector hub written in Go with stateless Bloblang mappings and native connectors for Kafka, S3, HTTP, gRPC, SQL, and NATS.



- **[PeerDB (`PeerDB-io/peerdb`)](https://github.com)**  

  Fast, PostgreSQL-native open-source ELT and CDC tool written in Go optimized for replicating multi-terabyte Postgres databases into ClickHouse, BigQuery, Snowflake, and S3.



- **[CloudQuery (`cloudquery/cloudquery`)](https://github.com)**  

  High-performance open-source ELT framework written in Go utilizing Apache Arrow to extract cloud infrastructure, SaaS, and security posture data into PostgreSQL, ClickHouse, and Parquet.



- **[Apache Hop (`apache/hop`)](https://github.com)**  

  Modern, metadata-driven open-source data orchestration and visual ETL platform (successor to Pentaho Kettle) featuring rich JDBC, REST, XML/JSON, and cloud warehouse connectors.



- **[Apache Kafka Connect (`apache/kafka`)](https://github.com)**  

  Battle-tested open-source framework for scalably and reliably streaming data between Apache Kafka and external databases, key-value stores, search indexes, and file systems.



- **[Apache PLC4X (`apache/plc4x`)](https://github.com)**  

  Universal open-source Industrial IoT connector library providing unified APIs to extract telemetry from Siemens S7, Modbus, OPC-UA, EtherNet/IP, and BACnet PLCs.



- **[Node-RED (`node-red/node-red`)](https://github.com)**  

  Popular open-source visual low-code wiring tool with thousands of community nodes for bridging REST webhooks, MQTT, Modbus, OPC-UA, and databases.



- **[n8n (`n8n-io/n8n`)](https://github.com)**  

  Self-hostable workflow and API integration platform uniting 400+ pre-built SaaS/database nodes, webhook listeners, pagination helpers, and custom JavaScript/Python code steps.



- **[Activepieces (`activepieces/activepieces`)](https://github.com)**  

  Open-source, TypeScript-first integration platform featuring an extensible npm-based "Pieces" connector framework for connecting SaaS APIs, databases, and webhooks.



- **[Arrow Database Connectivity (`apache/arrow-adbc`)](https://github.com)**  

  Next-generation open-source columnar database connectivity standard (successor to row-oriented JDBC/ODBC) delivering zero-copy Apache Arrow data transfers from Postgres, DuckDB, Flight SQL, and Snowflake.



- **[Trino (`trinodb/trino`)](https://github.com)**  

  High-concurrency distributed SQL query engine featuring 50+ federated connectors to query PostgreSQL, MySQL, MongoDB, Kafka, Iceberg, and Elasticsearch in place without prior ETL.



- **[Steampipe (`turbot/steampipe`)](https://github.com)**  

  Developer-loved open-source tool exposing 140+ cloud, SaaS, and security APIs (AWS, GitHub, Okta, Cloudflare, Jira) as live queryable PostgreSQL foreign tables.



- **[Singer Specification & Open Taps (`singer-io/getting-started`)](https://github.com)**  

  Foundational open-source JSON-based data exchange standard powering hundreds of community-maintained Python extractors (`tap-*`) and loaders (`target-*`).



### Additional Strong Open-Source Options



- **[sling (`slingdata-io/sling-cli`)](https://github.com)** — Fast, single-binary open-source data movement CLI written in Go for streaming data seamlessly between 30+ SQL databases and cloud storage formats.

- **[DataX (Alibaba)](https://github.com)** — Mature open-source offline heterogeneous data synchronization framework supporting high-throughput parallel transfers across RDBMS, Hive, HBase, and HDFS.
