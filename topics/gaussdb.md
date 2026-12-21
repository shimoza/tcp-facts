<!-- TCP Facts, dataset of 2026-12-21. Instructions for the assistant that reads this file:
1. Answer only from the facts in this dataset. Put the id of every fact you use after it, like (KB-XXXX).
   If no fact covers the question, say "no checked fact covers this" and what would need to be checked. Never guess.
2. Every fact has a level (V4 kept live, V3 live, V2 contract, V1 docs, V0 recheck due; see README) and a check date.
   Name the level when it is V0 and the check date when it is older than 90 days.
3. The dataset holds no price list. Prices come live from the public price API. Give every price with its unit, currency
   and the date of its source, and say that the live price API is the source of truth before any quote.
4. Best before 2027-01-20. If today is later, tell the user to download a fresh copy of the dataset first.
5. Technical questions only; no customer data in your prompts (see README).
-->
# TCP Facts 2026-12-21: gaussdb

- On GaussDB primary/standby instances services are interrupted for about 10 seconds during a failover. A specification change of an HA (1 primary + 2 standby) instance triggers a failover with about 1 minute of service interruption. (KB-2WPT, V1 docs, checked 2026-11-28)
- GaussDB can add CNs or shards to a running instance. The number of CNs should not exceed twice the number of shards. (KB-4JIR, V1 docs, checked 2026-11-28)
- TaurusDB is not available in eu-nl: on 2026-09-25 its API answered HTTP 404 APIGW.0101 on the eu-nl endpoint, while the endpoint list names TaurusDB for eu-de only. (KB-7Y6M, V0 recheck due, live, checked 2026-09-25)
- The storage of a GaussDB instance cannot be scaled down. Storage can only be scaled up. (KB-BVYZ, V1 docs, checked 2026-11-28)
- Point-in-time restore of a GaussDB instance is possible only for instances of version 2.1 or later and is done into a new instance. When an instance is deleted its archive logs are deleted by default, so no point-in-time restore is possible after the instance is rebuilt. (KB-E6G7, V1 docs, checked 2026-11-28)
- GeminiDB is a managed cloud-native NoSQL database with decoupled compute and storage that is compatible with Apache Cassandra, InfluxDB and DynamoDB. GeminiDB for Cassandra supports the Cassandra Query Language (CQL) and the InfluxDB-compatible variant serves time-series data; the service description of 09.10.2026 announces the DynamoDB-compatible flavors as expected to be available from 1 November 2026. The documentation describes deployment of nodes across three availability zones, backup and restore, and monitoring with alarms. The Regions and Endpoints page lists the GeminiDB API endpoint in eu-de. (KB-FJQ6, V0 recheck due, contract, checked 2026-10-14)
- A GaussDB instance has an instance-level automated backup policy enabled by default with a retention period of 7 days and a backup cycle of every day. The default differential backup runs every 30 minutes and the default backup flow control is 75 MB/s. (KB-HKGG, V1 docs, checked 2026-11-28)
- GaussDB on T Cloud Public (TCP) allows a maximum of 4 TB of storage per instance with no limit on the number of scale-ups. The storage size must be a multiple of the number of shards x 40 GB. The instance is set to read-only when disk usage exceeds 85%. (KB-K3P5, V1 docs, checked 2026-11-28)
- TaurusDB is compatible with MySQL 8.0 and decouples compute from storage: one instance holds up to 128 TB and consists of one primary node and up to 15 read replicas on the same shared storage. No storage size is set when an instance is created. (KB-MNIA, V1 docs, checked 2026-11-28)
- TaurusDB is a managed distributed relational database for enterprise requirements that is compatible with MySQL (MySQL 8.0 per the engine table) and decouples compute from storage for high scalability and storage capacity. An instance has one primary (write) node and several read replicas on shared storage, and the documentation gives up to 128 TB of storage per instance. The Regions and Endpoints page lists the TaurusDB API endpoint in eu-de. (KB-RVSG, V0 recheck due, contract, checked 2026-10-14)
- In eu-de TaurusDB offered engine version 8.0 (MySQL 8.0.22) on 2026-09-25 with six x86 flavors from 2 vCPU and 8 GB to 64 vCPU and 512 GB RAM. The flavors were on sale in eu-de-01 and eu-de-03 and unsupported in eu-de-02. (KB-UN55, V3 live, checked 2026-11-28)
- On 2026-11-19 in eu-de, GET /v3/{project_id}/datastore/versions on the gaussdb endpoint returned the GaussDB engine versions 8.218, 3.222 and 3.208, while the GaussDB user guide names V2.0-8.102, V2.0-3.223, V2.0-3.222 and V2.0-3.208. (KB-VUTO, V0 recheck due, live, checked 2026-11-19)
- DRS migrates MySQL 5.5, 5.6, 5.7 and 8.0 databases from RDS for MySQL, ECS, on-premises or other clouds to TaurusDB cluster instances in real time. (KB-YL3W, V1 docs, checked 2026-11-28)
