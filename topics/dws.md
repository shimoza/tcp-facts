<!-- TCP Facts, dataset of 2026-12-07. Instructions for the assistant that reads this file:
1. Answer only from the facts in this dataset. Put the id of every fact you use after it, like (KB-XXXX).
   If no fact covers the question, say "no checked fact covers this" and what would need to be checked. Never guess.
2. Every fact has a level (V4 kept live, V3 live, V2 contract, V1 docs, V0 recheck due; see README) and a check date.
   Name the level when it is V0 and the check date when it is older than 90 days.
3. The dataset holds no price list. Prices come live from the public price API. Give every price with its unit, currency
   and the date of its source, and say that the live price API is the source of truth before any quote.
4. Best before 2027-01-06. If today is later, tell the user to download a fresh copy of the dataset first.
5. Technical questions only; no customer data in your prompts (see README).
-->
# TCP Facts 2026-12-07: dws

- Data Warehouse Service (DWS) on T Cloud Public (TCP) gives a recovery time objective of 60s and a recovery point objective of 0 after a single point of failure. After a cluster DR switchover both the RTO and the RPO are 60min. (KB-2PXS, V1 docs, checked 2026-11-28)
- In version 9.1.0 of Data Warehouse Service (DWS) on T Cloud Public (TCP) the decoupled storage and compute mode supports up to 256 virtual warehouses (VWs) with up to 1,024 DNs each. The total number of DNs of all VWs is at most 2,048. (KB-4HEJ, V1 docs, checked 2026-11-28)
- A multi-AZ cluster of Data Warehouse Service (DWS) on T Cloud Public (TCP) uses exactly three AZs and the number of nodes must be an integer multiple of 3. The Multi-AZ option appears only when the region has at least 3 AZs. (KB-7IGU, V1 docs, checked 2026-11-28)
- In DWS, CREATE EXTERNAL SCHEMA and ALTER EXTERNAL SCHEMA point at a metastore: source_type accepts dli, lakeformation or hive. The syntax is available from DWS 8.3.0. (KB-DB4T, V1 docs, checked 2026-07-29)
- An elastic specification change on a Data Warehouse Service (DWS) cluster on T Cloud Public (TCP) works only for storage-compute coupled clusters that use ECSs and EVS disks. The VM must be stopped. The change is offline and takes 5 to 10 minutes. (KB-EBAR, V1 docs, checked 2026-11-28)
- The technical maximums of Data Warehouse Service (DWS) on T Cloud Public (TCP) from version 8.1.3 on are 2048 cluster nodes and 20 PB of cluster data. A single table can hold 1 PB and a table can have 1600 columns. A partitioned table can have 32,768 partitions. (KB-H4A5, V1 docs, checked 2026-11-28)
- The number of deployed coordinator nodes (CNs) in a Data Warehouse Service (DWS) cluster on T Cloud Public (TCP) ranges from 3 to the number of cluster nodes. The maximum is 20 and the default is 3. (KB-IFGM, V1 docs, checked 2026-11-28)
- A DWS foreign table on OBS reads ORC, TEXT, JSON, CSV, CarbonData, Parquet and Hudi, and writes ORC and Parquet. Iceberg appears in neither list. (KB-JZIX, V1 docs, checked 2026-07-29)
- A new Data Warehouse Service (DWS) cluster on T Cloud Public (TCP) is limited to 256 nodes or the quota of the user, whichever is lower. Each cluster can have a maximum of 20 tags. (KB-MFEM, V1 docs, checked 2026-11-28)
- Data Warehouse Service (DWS) is a managed online analytical database for searching and analyzing large data sets on a distributed architecture. The documentation states that it supports ANSI/ISO SQL-92, SQL-99 and SQL:2003 syntax and is interoperable with the PostgreSQL, Oracle, Teradata and MySQL ecosystems. The Regions and Endpoints page lists the DWS API endpoint in eu-de. (KB-MQCW, V0 recheck due, contract, checked 2026-10-14)
- The snapshot backup device of a Data Warehouse Service (DWS) cluster on T Cloud Public (TCP) is OBS or NFS. If NFS is used, the NFS backup media must be mounted to the high-performance SFS Turbo. (KB-SOFD, V1 docs, checked 2026-11-28)
- Automated snapshots of a Data Warehouse Service (DWS) cluster on T Cloud Public (TCP) are enabled by default after cluster creation. The retention period can be set to 1 to 31 days and the default is 7 days. Without a full backup policy a full backup is made after every 15 incremental backups. (KB-SWEB, V1 docs, checked 2026-11-28)
- The DWS flavor dws.m3.xlarge in eu-de carries minAmount 3 in the price API, so the smallest cluster of that flavor is three nodes that run whether or not a query is issued. (KB-TP5W, V3 live, checked 2026-11-28)
- The TCP service description, revision 09.10.2026, section 6.9.2, prices DWS nodes for EU-DE only and marks every EU-NL price column n.a., so DWS is not offered in eu-nl under that contract revision. (KB-XFT6, V0 recheck due, contract, checked 2026-10-14)
- Only snapshots stored in OBS can restore a Data Warehouse Service (DWS) cluster on T Cloud Public (TCP) to a new cluster. The new cluster must match the original in number of nodes and node specifications. (KB-Y4BH, V1 docs, checked 2026-11-28)
