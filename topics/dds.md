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
# TCP Facts 2026-12-21: dds

- The DDS lifecycle table gives 4.0, 4.2 and 4.4 planned end of marketing dates that have passed (January 2022, November 2022 and September 2023) and plans their end of service for April 2027, April 2028 and April 2029. It gives no dates for 5.0 and marks the older 3.2 and 3.4 unavailable. (KB-4V3I, V1 docs, checked 2026-11-28)
- The document database DDS offers the versions 4.0, 4.2, 4.4 and 5.0 in eu-de and eu-nl: on 2026-09-25 GET /v3/{project_id}/datastores/DDS-Community/versions returned exactly these four in both regions. (KB-C2YH, V4 kept live, checked 2026-12-05)
- A Document Database Service (DDS) instance can be scaled up in storage a maximum of eight times. Storage can never be scaled down. Each step adds a multiple of 10 GB up to a maximum of 2000 GB. The instance does not restart during the scale-up. (KB-DTDA, V1 docs, checked 2026-11-28)
- Document Database Service (DDS) on T Cloud Public (TCP) enables an automated backup policy by default with a retention period of 7 days. The retention period can be set from 1 to 732 days. Once the policy is on an incremental backup runs every 5 minutes. (KB-F7ON, V1 docs, checked 2026-11-28)
- On 2026-11-19 in eu-de, GET /v3/{project_id}/datastores/DDS-Community/versions returned 4.0, 4.2, 4.4 and 5.0. (KB-II7Z, V0 recheck due, live, checked 2026-11-19)
- A Document Database Service (DDS) cluster instance contains 2 to 32 dds mongos nodes and 2 to 32 shards. Every shard is a three-node replica set. (KB-ISYY, V1 docs, checked 2026-11-28)
- DDS 4.2, 4.4 and 5.0 run the RocksDB storage engine, while DDS 4.0 runs WiredTiger. (KB-JP6W, V1 docs, checked 2026-09-25)
- When a Document Database Service (DDS) instance is deleted, its automated backups are deleted with it but its manual backups are retained. A manual backup name is 4 to 64 characters long. (KB-KEDM, V1 docs, checked 2026-11-28)
- Point-in-time restore of a Document Database Service (DDS) replica set instance works only while the automated backup policy is enabled. The default local database is not restored. Data is restored at an average speed of 30 MB/s. (KB-LXSP, V1 docs, checked 2026-11-28)
- DDS is reached with a client driver compatible with MongoDB 3.0 or later. For the distributed transactions of DDS 4.2 and later the version table notes that the MongoDB drivers must be updated for MongoDB 4.2. (KB-ML3K, V1 docs, checked 2026-09-25)
- DDS is a MongoDB-compatible service, not the MongoDB community engine itself: DDS 4.0 (since 16 October 2018) and DDS 4.2 and later use community version 4.0.3 as their baseline and add independently developed features. A DDS version number states compatibility and does not correspond to a community release. (KB-MNLG, V1 docs, checked 2026-09-25)
- The default port of Document Database Service (DDS) is 8635 and it can be changed. An ECS in another security group needs an inbound rule in the security group of the DDS instance to reach it. (KB-NWVK, V1 docs, checked 2026-11-28)
- The DDS docs offer version 5.0 only as replica set or cluster, while 4.0, 4.2 and 4.4 also come as single node. The live flavor list of 2026-09-25 does not show this limit: in eu-de and eu-nl it tags all 21 flavors, the five single node flavors included, with 4.0, 4.2, 4.4 and 5.0 (creating a 5.0 single node was not tried). (KB-OKUT, V0 recheck due, live, checked 2026-09-25)
- Document Database Service (DDS) on T Cloud Public (TCP) can deploy replica sets across three AZs for disaster recovery. Selecting multiple AZs distributes the nodes between them. (KB-OMQ5, V1 docs, checked 2026-11-28)
- Document Database Service (DDS) is a managed document-oriented NoSQL database compatible with MongoDB, with a high availability architecture, disaster recovery failover, online scaling, backup and restore. It is deployed as a single node, as a three-node replica set with automatic failover, or as a sharded cluster with config nodes, shards and mongos nodes. The Regions and Endpoints page lists API endpoints for DDS in eu-de and eu-nl. (KB-OUE6, V0 recheck due, contract, checked 2026-10-14)
- A Document Database Service (DDS) replica set consists of a primary, a secondary and a hidden node. The hidden node is used only for backups. A manual primary/secondary switchover is allowed only while the synchronization delay stays within 300s. (KB-PPK4, V1 docs, checked 2026-11-28)
- In Document Database Service (DDS) the recycling policy is enabled by default. Deleted instances stay in the recycle bin for 7 days by default (adjustable from 1 to 7 days) and up to 100 instances fit in it. (KB-QDI2, V1 docs, checked 2026-11-28)
- Document Database Service (DDS) instance specifications depend on vCPUs and memory. The default maximum number of connections for a shard, dds mongos, replica set or single node ranges from 400 for 1 vCPU and 4 GB to 8000 for 16 vCPUs and 64 GB. The limit can be changed with the net.maxIncomingConnections parameter. (KB-YKV3, V1 docs, checked 2026-11-28)
