<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Horizontally Sharded Database Banner" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🗄️ Awesome-Horizontally-Sharded-Database

## 🚀 Top Horizontally Sharded Database Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Distributed NewSQL, Horizontal MySQL/PostgreSQL Sharding Middleware, Shared-Nothing NoSQL & Columnar OLAP Clusters, Raft/Paxos Consensus & Geo-Partitioning*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Horizontally Sharded Databases**. These systems partition data across multiple commodity nodes—using hash, range, or geo-location sharding keys, distributed consensus protocols (Raft/Paxos), scatter-gather query routers, and automatic shard rebalancing—to scale transactional throughput (OLTP), analytical scans (OLAP), and petabyte-scale storage linearly without single-node hardware bottlenecks.

**Examples** include MongoDB Sharded Clusters (Atlas), Vitess (PlanetScale), Citus (Azure Cosmos DB for PostgreSQL), CockroachDB Cloud, YugabyteDB Aeon, TiDB Cloud, Apache Cassandra (DataStax Astra), ScyllaDB Cloud, Elasticsearch (Elastic Cloud), and ClickHouse Cloud (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for horizontal MySQL & PostgreSQL sharding middleware (`Vitess`, `Citus`, `Apache ShardingSphere`, `PgCat`, `SPQR`), distributed NewSQL databases (`CockroachDB`, `TiDB`, `YugabyteDB`, `OceanBase`), wide-column & distributed NoSQL/document engines (`Apache Cassandra`, `ScyllaDB`, `MongoDB Community`, `CouchDB`, `TiKV`, `FoundationDB`), and sharded search/OLAP engines (`OpenSearch`, `ClickHouse`, `StarRocks`, `Apache Doris`, `QuestDB`, `Apache Pinot`) — ideal for database architects, distributed systems engineers, SREs, and high-scale backend builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global distributed and horizontally sharded database market is estimated at **$14.7 billion to $29.5 billion in 2026** (growing at ~15–22.5% CAGR) within the broader $132B–$171B DBMS industry. The sector is **moderately fragmented** rather than winner-take-all: hyperscalers (Microsoft, AWS, Google) and incumbent cloud leaders (MongoDB, Elastic) hold strong positions, while specialized NewSQL (`CockroachDB`, `TiDB`, `YugabyteDB`), real-time OLAP (`ClickHouse`, `Apache Doris`), and sharding middleware (`Vitess`, `Citus`) platforms capture distinct high-scale workloads.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing (Starting) | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Azure Cosmos DB for PostgreSQL (Managed Citus)](https://microsoft.com)** | Fully managed distributed PostgreSQL service powered by Citus enabling multi-tenant SaaS horizontal sharding, distributed transactions, and parallel analytical queries. | Pay-as-you-go hourly compute & managed disk storage (varies by region/vCore) | 30-day Azure free trial with $200 in credits (no permanent free tier) | ~$3.45T Market Cap / $331.8B FY26 Revenue (Microsoft) |
| **[ClickHouse Cloud](https://clickhouse.com)** | Serverless cloud edition of ClickHouse horizontally sharding columnar tables across distributed clusters using MergeTree engines and ClickHouse Keeper coordination. | From $0.22–$0.39+/compute-unit-hr (8 GiB RAM, 2 vCPU) + $25.30/TB-mo storage | 30-day free trial with $300 in credits (no permanent free tier) | $25B Valuation (Series E, Dec 2026) / ~$400M ARR |
| **[MongoDB Atlas (Sharded Clusters)](https://mongodb.com)** | Managed multi-cloud document database supporting hash-based, ranged, and zone-based horizontal sharding with automated chunk balancing and global write isolation. | Flex from $0.011/hr ($8–$30/mo cap); Dedicated (M10+) from ~$0.08/hr (~$57/mo) | Free forever (M0): 512 MB storage, shared RAM/vCPU, ~100 ops/sec, no backups | ~$22B–$27B Market Cap / ~$2.5B FY26 Revenue |
| **[Elastic Cloud (Managed Elasticsearch)](https://elastic.co)** | Managed distributed search, observability, and vector database platform scaling petabytes of data across sharded Lucene indices with automated shard allocation and ILM tiering. | Standard from $99/mo; Gold from $114/mo; Platinum from $131+/mo | 14-day free trial (up to 8 GB RAM and 240 GB storage; no permanent free tier) | ~$8.2B–$8.4B Market Cap / $1.74B FY26 Revenue |
| **[CockroachDB Cloud](https://cockroachlabs.com)** | Cloud-native distributed SQL database automatically range-sharding tables across availability zones and regions with Raft consensus and serializable ACID guarantees. | Basic (serverless) from $0/mo (scales to zero); + 30-day $400 credit trial for higher tiers | Free forever (Basic): 50M Request Units (RUs)/mo and 10 GiB storage/mo | $5B Valuation (Series F) / ~$150M+ est. Revenue |
| **[TiDB Cloud](https://pingcap.com)** | Serverless and dedicated cloud HTAP database built on TiDB and TiKV providing automatic Region range sharding, MySQL compatibility, and real-time TiFlash columnar analytics. | Starter (serverless) from $0/mo; overages from $0.10/1M RUs, $0.20/GiB-mo row, $0.05/GiB-mo columnar | Free forever (Starter): 50M RUs/mo, 5 GiB row + 5 GiB columnar storage per instance (up to 5 instances) | $3B Valuation (Series D) / ~$70M est. Revenue (PingCAP) |
| **[DataStax Astra DB (Serverless Cassandra)](https://datastax.com)** | Managed serverless wide-column NoSQL and vector database built on Apache Cassandra offering linear horizontal partition scaling and zero-downtime multi-region replication. | Pay-as-you-go from $0 upfront (~$0.60–$0.90/1M reads/writes); paid plans from ~$83–$100+/mo | Free forever: $25/mo in credits, up to 40–80 GB storage, up to 5 serverless databases | $1.6B last standalone Valuation (acquired by IBM May 2025) / ~$145M–$170M est. ARR |
| **[YugabyteDB Aeon](https://yugabyte.com)** | Managed distributed PostgreSQL-compatible database delivering automatic tablet sharding, geo-partitioned data residency, and active-active multi-region high availability. | Dedicated from ~$0.17–$0.25/vCPU-hr (~$125+/vCPU-mo) + ~$0.10/GB-mo storage | Free forever (Sandbox): 1 single-node cluster, 1–2 vCPU, 8–10 GB storage, 15 connections | $1.3B Valuation (Series C) / ~$45M–$50M+ est. Revenue |
| **[PlanetScale (Managed Vitess)](https://planetscale.com)** | Serverless, horizontally sharded MySQL database platform powered by Vitess delivering automatic shard routing, non-blocking online schema migrations, and database branching. | Single-node Postgres from $5/mo; HA Postgres from $15/mo; MySQL/Vitess from $39/mo | No permanent free tier or standard free trial (retired) | $565M Valuation (Series C) / ~$10M–$15M est. Revenue |
| **[ScyllaDB Cloud](https://scylladb.com)** | Fully managed, shard-per-core C++ wide-column NoSQL database compatible with Cassandra and DynamoDB APIs delivering predictable sub-millisecond tail latencies at massive scale. | Resource-provisioned by instance vCPU, RAM, and NVMe storage (Standard/Pro/Premium) | 30-day Developer free trial (e.g. `t3.micro`) or 48-hour Production evaluation trial (1 per account) | ~$410M–$580M est. Valuation / ~$36M–$83M est. Revenue |



## 🛠️ Open-Source GitHub Projects

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Apache-2.0 distributed column-oriented OLAP database supporting `Distributed` tables, `ReplicatedMergeTree` shards, and asynchronous multi-master sharded ingestion.

- **[TiDB (`pingcap/tidb`)](https://github.com/pingcap/tidb)** [![GitHub_Stars](https://img.shields.io/github/stars/pingcap/tidb?style=social&color=white)](https://github.com/pingcap/tidb/stargazers)  
  Apache-2.0 CNCF graduated MySQL-compatible NewSQL layer in Go featuring automatic range-based Region splitting and HTAP analytics.

- **[CockroachDB (`cockroachdb/cockroach`)](https://github.com/cockroachdb/cockroach)** [![GitHub_Stars](https://img.shields.io/github/stars/cockroachdb/cockroach?style=social&color=white)](https://github.com/cockroachdb/cockroach/stargazers)  
  BSL-1.1 / open-source cloud-native distributed SQL database written in Go automatically splitting data into 64 MB Raft-replicated ranges with survivable multi-region consensus.

- **[Dragonfly (`dragonflydb/dragonfly`)](https://github.com/dragonflydb/dragonfly)** [![GitHub_Stars](https://img.shields.io/github/stars/dragonflydb/dragonfly?style=social&color=white)](https://github.com/dragonflydb/dragonfly/stargazers)  
  BSL-1.1 modern multi-threaded in-memory data store supporting hash-slot sharded (`16,384` slots) distributed clusters with high throughput.

- **[MongoDB Community Server (`mongodb/mongo`)](https://github.com/mongodb/mongo)** [![GitHub_Stars](https://img.shields.io/github/stars/mongodb/mongo?style=social&color=white)](https://github.com/mongodb/mongo/stargazers)  
  SSPL-1.0 document database supporting self-hosted `mongos` router, config-server replica set, and sharded `mongod` clusters with hashed and ranged shard keys.

- **[Valkey (`valkey-io/valkey`)](https://github.com/valkey-io/valkey)** [![GitHub_Stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social&color=white)](https://github.com/valkey-io/valkey/stargazers)  
  BSD-3-Clause Linux Foundation open-source in-memory key-value store supporting hash-slot sharded (`16,384` slots) distributed clusters.

- **[Vitess (`vitessio/vitess`)](https://github.com/vitessio/vitess)** [![GitHub_Stars](https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white)](https://github.com/vitessio/vitess/stargazers)  
  CNCF graduated Apache-2.0 database clustering and horizontal sharding middleware for MySQL (powering Slack, YouTube, and PlanetScale) with transparent query routing, connection pooling, and VReplication resharding.

- **[Apache ShardingSphere (`apache/shardingsphere`)](https://github.com/apache/shardingsphere)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/shardingsphere?style=social&color=white)](https://github.com/apache/shardingsphere/stargazers)  
  Apache-2.0 distributed database ecosystem acting as a transparent proxy or JDBC driver to horizontally shard, read-write split, and encrypt existing MySQL, PostgreSQL, and SQL Server databases.

- **[rqlite (`rqlite/rqlite`)](https://github.com/rqlite/rqlite)** [![GitHub_Stars](https://img.shields.io/github/stars/rqlite/rqlite?style=social&color=white)](https://github.com/rqlite/rqlite/stargazers)  
  MIT-licensed lightweight, Raft-replicated distributed SQLite engine ideal for edge and control-plane metadata clustering.

- **[QuestDB (`questdb/questdb`)](https://github.com/questdb/questdb)** [![GitHub_Stars](https://img.shields.io/github/stars/questdb/questdb?style=social&color=white)](https://github.com/questdb/questdb/stargazers)  
  Apache-2.0 high-performance time-series database with time-partitioned storage, SIMD-accelerated SQL queries, and horizontal replication/sharding support.

- **[TiKV (`tikv/tikv`)](https://github.com/tikv/tikv)** [![GitHub_Stars](https://img.shields.io/github/stars/tikv/tikv?style=social&color=white)](https://github.com/tikv/tikv/stargazers)  
  Apache-2.0 CNCF graduated distributed transactional key-value store written in Rust, powering TiDB with Raft consensus and automatic Region splitting.

- **[FoundationDB (`apple/foundationdb`)](https://github.com/apple/foundationdb)** [![GitHub_Stars](https://img.shields.io/github/stars/apple/foundationdb?style=social&color=white)](https://github.com/apple/foundationdb/stargazers)  
  Apache-2.0 distributed, ordered key-value store engineered by Apple with strict serializability, deterministic simulation testing, and automatic range partitioning across clusters.

- **[Apache Doris (`apache/doris`)](https://github.com/apache/doris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  Apache-2.0 MPP real-time analytical database utilizing hash-bucketed tablets and vectorized execution engines to scale sub-second OLAP queries horizontally across dozens of nodes.

- **[ScyllaDB (`scylladb/scylladb`)](https://github.com/scylladb/scylladb)** [![GitHub_Stars](https://img.shields.io/github/stars/scylladb/scylladb?style=social&color=white)](https://github.com/scylladb/scylladb/stargazers)  
  AGPL-3.0 high-performance C++ rewrite of Apache Cassandra utilizing a shared-nothing, shard-per-core Seastar architecture to eliminate JVM garbage collection pauses and maximize NVMe IOPS.

- **[OpenSearch (`opensearch-project/OpenSearch`)](https://github.com/opensearch-project/OpenSearch)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  Apache-2.0 community-driven distributed search and analytics engine horizontally partitioning documents across primary and replica Lucene shards with SQL/PPL and vector search.

- **[Citus (`citusdata/citus`)](https://github.com/citusdata/citus)** [![GitHub_Stars](https://img.shields.io/github/stars/citusdata/citus?style=social&color=white)](https://github.com/citusdata/citus/stargazers)  
  AGPL-3.0 PostgreSQL extension transforming Postgres into a horizontally sharded distributed database via hash-distributed tables, reference tables, and parallel scatter-gather execution.

- **[StarRocks (`StarRocks/starrocks`)](https://github.com/StarRocks/starrocks)** [![GitHub_Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Apache-2.0 next-generation sub-second MPP analytical database with vectorized execution, hash-bucketed tablet sharding, and real-time mutable data updates.

- **[YugabyteDB (`yugabyte/yugabyte-db`)](https://github.com/yugabyte/yugabyte-db)** [![GitHub_Stars](https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white)](https://github.com/yugabyte/yugabyte-db/stargazers)  
  Apache-2.0 high-performance distributed SQL database reusing the PostgreSQL query layer atop a Raft-replicated, auto-sharded DocDB storage engine for geo-distributed OLTP.

- **[OceanBase (`oceanbase/oceanbase`)](https://github.com/oceanbase/oceanbase)** [![GitHub_Stars](https://img.shields.io/github/stars/oceanbase/oceanbase?style=social&color=white)](https://github.com/oceanbase/oceanbase/stargazers)  
  Apache-2.0 enterprise-grade distributed relational database built in C++ with Paxos consensus, LSM-tree storage, MySQL/Oracle compatibility, and automatic partition load balancing.

- **[Apache Cassandra (`apache/cassandra`)](https://github.com/apache/cassandra)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/cassandra?style=social&color=white)](https://github.com/apache/cassandra/stargazers)  
  Apache-2.0 masterless, ring-based distributed wide-column NoSQL database utilizing consistent hashing and tunable quorum consistency for linear write scalability across global data centers.

- **[Apache CouchDB (`apache/couchdb`)](https://github.com/apache/couchdb)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/couchdb?style=social&color=white)](https://github.com/apache/couchdb/stargazers)  
  Apache-2.0 distributed JSON document database implementing Dynamo-style consistent-hashing shard rings (`q` and `n` factors) and bi-directional multi-master replication.

- **[Apache Pinot (`apache/pinot`)](https://github.com/apache/pinot)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/pinot?style=social&color=white)](https://github.com/apache/pinot/stargazers)  
  Apache-2.0 real-time distributed OLAP datastore designed for low-latency, high-throughput analytical queries over sharded segments from Kafka and batch sources.

- **[CrateDB (`crate/crate`)](https://github.com/crate/crate)** [![GitHub_Stars](https://img.shields.io/github/stars/crate/crate?style=social&color=white)](https://github.com/crate/crate/stargazers)  
  Apache-2.0 distributed SQL database combining relational SQL querying with Lucene-backed automatic sharding and partitioning for high-ingest time-series and IoT workloads.

- **[Dqlite (`canonical/dqlite`)](https://github.com/canonical/dqlite)** [![GitHub_Stars](https://img.shields.io/github/stars/canonical/dqlite?style=social&color=white)](https://github.com/canonical/dqlite/stargazers)  
  LGPL-3.0 fast, embedded, persistent SQL database with Raft consensus by Canonical, ideal for fault-tolerant edge and cluster metadata.

- **[PgCat (`postgresml/pgcat`)](https://github.com/postgresml/pgcat)** [![GitHub_Stars](https://img.shields.io/github/stars/postgresml/pgcat?style=social&color=white)](https://github.com/postgresml/pgcat/stargazers)  
  MIT-licensed next-generation PostgreSQL pooler and sharding proxy written in Rust supporting query-based horizontal shard routing, automated failover, and read-replica load balancing.

- **[SPQR (`pg-sharding/spqr`)](https://github.com/pg-sharding/spqr)** [![GitHub_Stars](https://img.shields.io/github/stars/pg-sharding/spqr?style=social&color=white)](https://github.com/pg-sharding/spqr/stargazers)  
  BSD-3-Clause stateless router and distributed coordinator written in Go engineered specifically for horizontal sharding of PostgreSQL clusters with online shard migration.

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Horizontally-Sharded-Database&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Horizontally-Sharded-Database&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Horizontally-Sharded-Database&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Horizontally-Sharded-Database&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome-Horizontally-Sharded-Database**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new projects or updates
- 📢 **Sharing** it with your team and fellow distributed systems engineers

☕ You can also support my open-source work by buying me a coffee via my **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)**.
