![Awesome Enterprise Data Connectors Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Data-Connectors/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Enterprise-Data-Connectors?style=flat-square&logo=github&color=gold" alt="GitHub Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Data-Connectors/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔌 Awesome Enterprise Data Connectors

**Curated List of SaaS / Commercial Platforms & Open-Source GitHub Projects for Enterprise Data Integration, ELT/ETL Pipelines, Change Data Capture (CDC), iPaaS, Industrial IoT, and Arrow/Singer Ingestion**

*Last updated: December 2026*

This repository tracks the leading **enterprise data connectors**, **managed ELT/ETL platforms**, **log-based Change Data Capture (CDC) engines**, **enterprise integration buses (iPaaS / ESB)**, and **open-source data movement frameworks**. Whether you are building real-time streaming pipelines, syncing SaaS APIs and ERP/CRM systems into cloud data warehouses (Snowflake, BigQuery, Databricks, Redshift), or connecting industrial IoT edge telemetry, this guide helps data engineers, integration architects, and platform teams compare commercial pricing, free tiers, and open-source alternatives.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **data integration, ELT/ETL connectors, and iPaaS market** is estimated at **$13B–$19B+ in 2026** (with the broader iPaaS segment adding another **$14B–$17B+**), growing at ~9%–12% CAGR as enterprises connect hundreds of fragmented SaaS apps and real-time AI/agentic workflows. Market structure is **moderately concentrated at the top**—with hyperscalers and enterprise giants (Salesforce/MuleSoft, Informatica, Boomi, Palantir) capturing large enterprise budgets—while the **modern ELT, CDC, and developer-first connector layer remains highly fragmented** and fiercely competitive among agile challengers like Fivetran, Airbyte, Workato, and Estuary.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by Company Size (Valuation / Annual Revenue, descending).*

| Platform | Description | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir Foundry Data Connection & Connectors](https://palantir.com)** | Enterprise data ingestion suite featuring 200+ native connectors for SAP, JDBC databases, REST APIs, S3/cloud storage, and industrial IoT edge agents with automatic schema sync and lineage. | **~$415B–$470B** market cap; ~$4.5B–$8.5B annual revenue | Enterprise contracts typically start at ~$100,000+/yr (custom quote) | **Free Developer Tier:** $0 forever for prototyping; capped at ~50 Ontology object types, small team collaboration, and fixed compute/storage quotas |
| **[MuleSoft Anypoint Platform (Salesforce)](https://mulesoft.com)** | Enterprise API-led connectivity and integration platform connecting legacy mainframes, SAP, Salesforce, databases, and cloud services via reusable Anypoint Connectors. | **~$6.5B** acquisition valuation (Salesforce unit); ~$450M+ est. ARR | $2,000/mo ($24,000/yr billed annually, Mule Credits model) | **Free Trial:** 30-day free trial with full access to core Anypoint Platform design and API tools (no credit card required) |
| **[Fivetran](https://fivetran.com)** | Fully managed, zero-maintenance automated ELT data movement platform offering 500+ pre-built connectors with automated schema migration, incremental syncs, and log-based CDC. | **~$5.6B** valuation; ~$600M+ pro-forma ARR (post-dbt Labs merger) | $5/mo minimum per connection (Standard plan averages ~$500/1M MAR) | **Free Plan:** $0 forever up to 500,000 Monthly Active Rows (MAR)/mo, 3,500 Activation MAR/mo, and 5,000 transformation model runs/mo |
| **[Workato](https://workato.com)** | Enterprise Integration Platform-as-a-Service (iPaaS) uniting 1,200+ SaaS, ERP, and database connectors with event-driven recipes, RBAC governance, and API management. | **~$1.7B–$5.7B** valuation; ~$150M–$190M est. ARR | $75/mo (Self-Service Pro plan) | **Free Plan:** $0 forever with a one-time allocation of ~50,000 platform credits for recipe building and testing |
| **[Boomi Enterprise Platform](https://boomi.com)** | Cloud-native iPaaS and data integration suite featuring low-code visual pipelines, master data hub synchronization, EDI/B2B connectors, and hybrid runtime Atoms. | **~$4B+** PE-backed valuation; ~$500M+ est. annual revenue | $99/mo base fee + $0.05 per Boomi Message (Pay-As-You-Go) | **Free Trial:** 30-day free trial with full access to core integration, data mapping, and basic API management |
| **[Airbyte Cloud](https://airbyte.com)** | Managed cloud ELT platform built on the open-source Airbyte connector ecosystem featuring a no-code Connector Builder, AI-assisted API mapping, and automated warehouse loading. | **~$1.5B** valuation; ~$15M–$30M est. ARR | $20/mo (Standard plan, includes 5 credits; $5 per additional credit) | **Free Trial:** 14-day free trial with ~400 trial credits (no credit card required); Airbyte Core (self-hosted) is $0 forever |
| **[CData Sync & CData Drivers](https://cdata.com)** | Enterprise connectivity suite providing standardized JDBC, ODBC, ADO.NET, and Python drivers alongside automated ELT replication across 270+ SaaS, NoSQL, and ERP sources. | Privately held; **~$50M–$100M+** est. annual revenue | $7,999/yr (Standard license, up to 5 connections & 100M rows/mo) | **Free Trial:** 14-day free trial via direct download or AWS/Azure marketplace |
| **[Stitch (by Qlik / Talend)](https://stitchdata.com)** | Cloud-first, developer-friendly ETL service built on the open-source Singer specification for rapidly replicating SaaS and database sources into cloud data warehouses. | Subsidiary of **Qlik / Talend** (SMB ETL unit) | $100/mo (Standard plan, starting at 5M replicated rows/mo) | **Free Trial:** 14-day free trial with unlimited data volume/rows and access to all plan integrations (no credit card required) |
| **[Rivery (by Boomi)](https://rivery.io)** | SaaS ELT and data orchestration platform combining pre-built API/database connectors, CDC replication, Python transformations, and reusable data pipeline kits. | Private / acquired by Boomi; **~$10M–$25M** est. ARR | $0.90 per BDU credit (Pay-As-You-Go Base tier) | **Free Trial:** 14-day free trial or up to 1,000 free credits (~$1,200 value), whichever comes first |
| **[Estuary Flow](https://estuary.dev)** | Real-time DataOps and streaming ELT platform uniting sub-second log-based CDC, SaaS connectors, and lakehouse materializations backed by cloud storage. | **~$10M–$17M** est. valuation; ~$3M–$5M est. ARR | $100/mo per connector instance (first 6) + $0.50/GB moved | **Free Developer Plan:** $0 forever up to 10 GB/mo data movement and 2 connector instances (no credit card required) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars (descending).*

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Self-hostable workflow and API integration platform uniting 400+ pre-built SaaS/database nodes, webhook listeners, pagination helpers, and custom JavaScript/Python code steps.

- **[Activepieces (`activepieces/activepieces`)](https://github.com/activepieces/activepieces)** [![GitHub stars](https://img.shields.io/github/stars/activepieces/activepieces?style=social&color=white)](https://github.com/activepieces/activepieces/stargazers)  
  Open-source, TypeScript-first integration platform featuring an extensible npm-based "Pieces" connector framework for connecting SaaS APIs, databases, and webhooks.

- **[Node-RED (`node-red/node-red`)](https://github.com/node-red/node-red)** [![GitHub stars](https://img.shields.io/github/stars/node-red/node-red?style=social&color=white)](https://github.com/node-red/node-red/stargazers)  
  Popular open-source visual low-code wiring tool with thousands of community nodes for bridging REST webhooks, MQTT, Modbus, OPC-UA, and databases.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com/airbytehq/airbyte)** [![GitHub stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Flagship open-source ELT data integration platform offering 350+ containerized connectors, a low-code YAML/UI Connector Builder, and CDK SDKs in Python and Java.

- **[DataX (`alibaba/DataX`)](https://github.com/alibaba/DataX)** [![GitHub stars](https://img.shields.io/github/stars/alibaba/DataX?style=social&color=white)](https://github.com/alibaba/DataX/stargazers)  
  Mature open-source offline heterogeneous data synchronization framework supporting high-throughput parallel transfers across RDBMS, Hive, HBase, and HDFS.

- **[Trino (`trinodb/trino`)](https://github.com/trinodb/trino)** [![GitHub stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  High-concurrency distributed SQL query engine featuring 50+ federated connectors to query PostgreSQL, MySQL, MongoDB, Kafka, Iceberg, and Elasticsearch in place without prior ETL.

- **[Debezium (`debezium/debezium`)](https://github.com/debezium/debezium)** [![GitHub stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white)](https://github.com/debezium/debezium/stargazers)  
  Industry-standard open-source distributed platform for Change Data Capture (CDC)—streaming row-level database changes from PostgreSQL, MySQL, MongoDB, Oracle, SQL Server, and Db2 into Kafka, NATS, or Pulsar.

- **[ElectricSQL (`electric-sql/electric`)](https://github.com/electric-sql/electric)** [![GitHub stars](https://img.shields.io/github/stars/electric-sql/electric?style=social&color=white)](https://github.com/electric-sql/electric/stargazers)  
  Postgres sync engine that streams subsets of data over HTTP into local apps, edge caches, and reactive frontends with low-latency logical replication.

- **[Apache SeaTunnel (`apache/seatunnel`)](https://github.com/apache/seatunnel)** [![GitHub stars](https://img.shields.io/github/stars/apache/seatunnel?style=social&color=white)](https://github.com/apache/seatunnel/stargazers)  
  High-performance, distributed open-source data integration platform engineered for massive-scale batch and real-time CDC synchronization across 100+ databases, lakes, and message queues.

- **[Redpanda Connect (`redpanda-data/connect`)](https://github.com/redpanda-data/connect)** [![GitHub stars](https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white)](https://github.com/redpanda-data/connect/stargazers)  
  Ultra-fast, single-binary open-source stream processor and connector hub written in Go (formerly Benthos) with stateless Bloblang mappings and native connectors for Kafka, S3, HTTP, gRPC, SQL, and NATS.

- **[Steampipe (`turbot/steampipe`)](https://github.com/turbot/steampipe)** [![GitHub stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers)  
  Developer-loved open-source tool exposing 140+ cloud, SaaS, and security APIs (AWS, GitHub, Okta, Cloudflare, Jira) as live queryable PostgreSQL foreign tables.

- **[CloudQuery (`cloudquery/cloudquery`)](https://github.com/cloudquery/cloudquery)** [![GitHub stars](https://img.shields.io/github/stars/cloudquery/cloudquery?style=social&color=white)](https://github.com/cloudquery/cloudquery/stargazers)  
  High-performance open-source ELT framework for extracting, transforming, and loading cloud infrastructure, SaaS, and security configurations into any database or data lake.

- **[Apache Camel (`apache/camel`)](https://github.com/apache/camel)** [![GitHub stars](https://img.shields.io/github/stars/apache/camel?style=social&color=white)](https://github.com/apache/camel/stargazers)  
  Versatile open-source enterprise integration framework implementing Enterprise Integration Patterns (EIP) across 300+ components (SAP, JMS, Kafka, JDBC, REST, AMQP, FTP) with Camel K and Kamelets.

- **[Apache NiFi (`apache/nifi`)](https://github.com/apache/nifi)** [![GitHub stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white)](https://github.com/apache/nifi/stargazers)  
  Comprehensive open-source visual dataflow automation system providing hundreds of built-in processors for REST/HTTP, JDBC, Kafka, SFTP, MQTT, and IoT edge telemetry (`MiNiFi`).

- **[dlt (`dlt-hub/dlt` - data load tool)](https://github.com/dlt-hub/dlt)** [![GitHub stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers)  
  Modern, lightweight open-source Python library for building declarative, self-healing ELT data pipelines with automatic schema inference, state management, and incremental loading.

- **[PeerDB (`PeerDB-io/peerdb`)](https://github.com/PeerDB-io/peerdb)** [![GitHub stars](https://img.shields.io/github/stars/PeerDB-io/peerdb?style=social&color=white)](https://github.com/PeerDB-io/peerdb/stargazers)  
  Fast, open-source Postgres-native ETL & CDC tool optimized for streaming terabytes of data from PostgreSQL to ClickHouse, BigQuery, Snowflake, and Kafka.

- **[Meltano (`meltano/meltano`)](https://github.com/meltano/meltano)** [![GitHub stars](https://img.shields.io/github/stars/meltano/meltano?style=social&color=white)](https://github.com/meltano/meltano/stargazers)  
  Open-source DataOps platform and CLI orchestrating the Singer ecosystem of 600+ open-source `tap-*` extractors and `target-*` loaders with Git-native configuration and `dbt` integration.

- **[Apache Hop (`apache/hop`)](https://github.com/apache/hop)** [![GitHub stars](https://img.shields.io/github/stars/apache/hop?style=social&color=white)](https://github.com/apache/hop/stargazers)  
  Visual, metadata-driven open-source data orchestration and data engineering platform (successor to Pentaho Kettle) with rich database, file, and cloud connectors.

- **[Singer Specification & Open Taps (`singer-io/getting-started`)](https://github.com/singer-io/getting-started)** [![GitHub stars](https://img.shields.io/github/stars/singer-io/getting-started?style=social&color=white)](https://github.com/singer-io/getting-started/stargazers)  
  Foundational open-source JSON-based data exchange standard powering hundreds of community-maintained Python extractors (`tap-*`) and loaders (`target-*`).

- **[sling (`slingdata-io/sling-cli`)](https://github.com/slingdata-io/sling-cli)** [![GitHub stars](https://img.shields.io/github/stars/slingdata-io/sling-cli?style=social&color=white)](https://github.com/slingdata-io/sling-cli/stargazers)  
  Fast, single-binary open-source data movement CLI written in Go for streaming data seamlessly between 30+ SQL databases and cloud storage formats.

- **[Arrow Database Connectivity (`apache/arrow-adbc`)](https://github.com/apache/arrow-adbc)** [![GitHub stars](https://img.shields.io/github/stars/apache/arrow-adbc?style=social&color=white)](https://github.com/apache/arrow-adbc/stargazers)  
  Next-generation open-source columnar database connectivity standard (successor to row-oriented JDBC/ODBC) delivering zero-copy Apache Arrow data transfers from Postgres, DuckDB, Flight SQL, and Snowflake.

- **[Conduit (`conduitio/conduit`)](https://github.com/conduitio/conduit)** [![GitHub stars](https://img.shields.io/github/stars/conduitio/conduit?style=social&color=white)](https://github.com/conduitio/conduit/stargazers)  
  Lightweight, Go-based real-time data integration and CDC engine designed for low-latency streaming between databases, message brokers, and object storage.

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update SaaS platforms, pricing details, or open-source data connector repositories. Keep descriptions factual, include official links, and follow the existing sorting order.

## 💖 Support

Thank you for exploring **Awesome Enterprise Data Connectors**! If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new connectors or updates
- 📢 **Sharing** it with your data engineering and platform teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Data-Connectors&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Data-Connectors&type=date&legend=top-left)

## ⚠️ Disclaimer

All pricing, valuation, revenue, and free-tier figures are based on publicly available information as of late 2026 and are subject to change by each vendor. Always verify current terms on the vendor's official pricing page.
