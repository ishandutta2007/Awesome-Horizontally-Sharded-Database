# Awesome-Horizontally-Sharded-Database

# Top Horizontally Sharded Database Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Distributed NewSQL, Horizontal MySQL/PostgreSQL Sharding Middleware, Shared-Nothing NoSQL & Columnar OLAP Clusters, Raft/Paxos Consensus & Geo-Partitioning*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Horizontally Sharded Databases**. These systems partition data across multiple commodity nodes—using hash, range, or geo-location sharding keys, distributed consensus protocols (Raft/Paxos), scatter-gather query routers, and automatic shard rebalancing—to scale transactional throughput (OLTP), analytical scans (OLAP), and petabyte-scale storage linearly without single-node hardware bottlenecks.

**Examples** include MongoDB Sharded Clusters (Atlas), Vitess (PlanetScale), Citus (Azure Cosmos DB for PostgreSQL), CockroachDB Cloud, YugabyteDB Aeon, TiDB Cloud, Apache Cassandra (DataStax Astra), ScyllaDB Cloud, Elasticsearch (Elastic Cloud), and ClickHouse Cloud (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for horizontal MySQL & PostgreSQL sharding middleware (`Vitess`, `Citus`, `Apache ShardingSphere`, `PgCat`, `SPQR`), distributed NewSQL databases (`CockroachDB`, `TiDB`, `YugabyteDB`, `OceanBase`), wide-column & distributed NoSQL/document engines (`Apache Cassandra`, `ScyllaDB`, `MongoDB Community`, `CouchDB`, `TiKV`, `FoundationDB`), and sharded search/OLAP engines (`OpenSearch`, `ClickHouse`, `StarRocks`, `Apache Doris`) — ideal for database architects, distributed systems engineers, SREs, and high-scale backend builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Atlas (Sharded Clusters)](https://mongodb.com)**  
  Managed multi-cloud document database supporting hash-based, ranged, and zone-based horizontal sharding with automated chunk balancing and global write isolation.

- **[PlanetScale (Managed Vitess)](https://planetscale.com)**  
  Serverless, horizontally sharded MySQL database platform powered by Vitess delivering automatic shard routing, non-blocking online schema migrations, and database branching.

- **[Azure Cosmos DB for PostgreSQL (Managed Citus)](https://microsoft.com)**  
  Fully managed distributed PostgreSQL service powered by Citus enabling multi-tenant SaaS horizontal sharding, distributed transactions, and parallel analytical queries.

- **[CockroachDB Cloud](https://cockroachlabs.com)**  
  Cloud-native distributed SQL database automatically range-sharding tables across availability zones and regions with Raft consensus and serializable ACID guarantees.

- **[YugabyteDB Aeon](https://yugabyte.com)**  
  Managed distributed PostgreSQL-compatible database delivering automatic tablet sharding, geo-partitioned data residency, and active-active multi-region high availability.

- **[TiDB Cloud](https://pingcap.com)**  
  Serverless and dedicated cloud HTAP database built on TiDB and TiKV providing automatic Region range sharding, MySQL compatibility, and real-time TiFlash columnar analytics.

- **[DataStax Astra DB (Serverless Cassandra)](https://datastax.com)**  
  Managed serverless wide-column NoSQL and vector database built on Apache Cassandra offering linear horizontal partition scaling and zero-downtime multi-region replication.

- **[ScyllaDB Cloud](https://scylladb.com)**  
  Fully managed, shard-per-core C++ wide-column NoSQL database compatible with Cassandra and DynamoDB APIs delivering predictable sub-millisecond tail latencies at massive scale.

- **[Elastic Cloud (Managed Elasticsearch)](https://elastic.co)**  
  Managed distributed search, observability, and vector database platform scaling petabytes of data across sharded Lucene indices with automated shard allocation and ILM tiering.

- **[ClickHouse Cloud](https://clickhouse.com)**  
  Serverless cloud edition of ClickHouse horizontally sharding columnar tables across distributed clusters using MergeTree engines and ClickHouse Keeper coordination.

## Open-Source GitHub Projects

- **[Vitess (`vitessio/vitess`)](https://github.com)**  
  CNCF graduated Apache-2.0 database clustering and horizontal sharding middleware for MySQL (powering Slack, YouTube, and PlanetScale) with transparent query routing, connection pooling, and VReplication resharding.

- **[Citus (`citusdata/citus`)](https://github.com)**  
  AGPL-3.0 PostgreSQL extension transforming Postgres into a horizontally sharded distributed database via hash-distributed tables, reference tables, and parallel scatter-gather execution.

- **[YugabyteDB (`yugabyte/yugabyte-db`)](https://github.com)**  
  Apache-2.0 high-performance distributed SQL database reusing the PostgreSQL query layer atop a Raft-replicated, auto-sharded DocDB storage engine for geo-distributed OLTP.

- **[TiDB (`pingcap/tidb`) & TiKV (`tikv/tikv`)](https://github.com)**  
  Apache-2.0 CNCF graduated distributed transactional key-value store (TiKV in Rust) and MySQL-compatible NewSQL layer (TiDB in Go) featuring automatic range-based Region splitting and HTAP analytics.

- **[CockroachDB (`cockroachdb/cockroach`)](https://github.com)**  
  BSL-1.1 / open-source cloud-native distributed SQL database written in Go automatically splitting data into 64 MB Raft-replicated ranges with survivable multi-region consensus.

- **[Apache ShardingSphere (`apache/shardingsphere`)](https://github.com)**  
  Apache-2.0 distributed database ecosystem acting as a transparent proxy or JDBC driver to horizontally shard, read-write split, and encrypt existing MySQL, PostgreSQL, and SQL Server databases.

- **[Apache Cassandra (`apache/cassandra`)](https://github.com)**  
  Apache-2.0 masterless, ring-based distributed wide-column NoSQL database utilizing consistent hashing and tunable quorum consistency for linear write scalability across global data centers.

- **[ScyllaDB (`scylladb/scylladb`)](https://github.com)**  
  AGPL-3.0 high-performance C++ rewrite of Apache Cassandra utilizing a shared-nothing, shard-per-core Seastar architecture to eliminate JVM garbage collection pauses and maximize NVMe IOPS.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)**  
  Apache-2.0 distributed column-oriented OLAP database supporting `Distributed` tables, `ReplicatedMergeTree` shards, and asynchronous multi-master sharded ingestion.

- **[OpenSearch (`opensearch-project/OpenSearch`)](https://github.com)**  
  Apache-2.0 community-driven distributed search and analytics engine horizontally partitioning documents across primary and replica Lucene shards with SQL/PPL and vector search.

- **[OceanBase (`oceanbase/oceanbase`)](https://github.com)**  
  Apache-2.0 enterprise-grade distributed relational database built in C++ with Paxos consensus, LSM-tree storage, MySQL/Oracle compatibility, and automatic partition load balancing.

- **[PgCat (`postgresml/pgcat`)](https://github.com)**  
  MIT-licensed next-generation PostgreSQL pooler and sharding proxy written in Rust supporting query-based horizontal shard routing, automated failover, and read-replica load balancing.

- **[SPQR (`pg-sharding/spqr`)](https://github.com)**  
  BSD-3-Clause stateless router and distributed coordinator written in Go engineered specifically for horizontal sharding of PostgreSQL clusters with online shard migration.

- **[FoundationDB (`apple/foundationdb`)](https://github.com)**  
  Apache-2.0 distributed, ordered key-value store engineered by Apple with strict serializability, deterministic simulation testing, and automatic range partitioning across clusters.

- **[StarRocks (`StarRocks/starrocks`) & Apache Doris (`apache/doris`)](https://github.com)**  
  Apache-2.0 MPP real-time analytical databases utilizing hash-bucketed tablets and vectorized execution engines to scale sub-second OLAP queries horizontally across dozens of nodes.

- **[Apache CouchDB (`apache/couchdb`)](https://github.com)**  
  Apache-2.0 distributed JSON document database implementing Dynamo-style consistent-hashing shard rings (`q` and `n` factors) and bi-directional multi-master replication.

- **[CrateDB (`crate/crate`)](https://github.com)**  
  Apache-2.0 distributed SQL database combining relational SQL querying with Lucene-backed automatic sharding and partitioning for high-ingest time-series and IoT workloads.

### Additional Strong Open-Source Options

- **[rqlite (`rqlite/rqlite`)](https://github.com)** and **[Dqlite (`canonical/dqlite`)](https://github.com)** for lightweight, Raft-replicated distributed SQLite engines ideal for edge and control-plane metadata clustering.
- **[MongoDB Community Server (`mongodb/mongo`)](https://github.com)** for self-hosted `mongos` router, config-server replica set, and sharded `mongod` clusters supporting hashed and ranged shard keys.
- **[Dragonfly (`dragonflydb/dragonfly`)](https://github.com)** and **[Valkey (`valkey-io/valkey`)](https://github.com)** for hash-slot sharded (`16,384` slots) distributed in-memory key-value clusters.
