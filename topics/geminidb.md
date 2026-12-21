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
# TCP Facts 2026-12-21: geminidb

- A GeminiDB Cassandra cluster instance in the flavor geminidb.cassandra.8xlarge.8 has 32 vCPUs and 256 GB memory. Its maximum storage space is 192,000 GB, while the smaller flavors (4, 8 and 16 vCPUs) stop at 96,000 GB. (KB-3V7B, V1 docs, checked 2026-11-28)
- GeminiDB offers a compatible InfluxDB API in version 1.7 as a performance-enhanced cluster. The DynamoDB-compatible API is offered as a cluster with no version number given. (KB-ATRU, V1 docs, checked 2026-11-28)
- On 2026-11-19 in eu-de, GET /v3/{project_id}/datastores/redis/versions on the GeminiDB endpoint returned HTTP 500 DBS.280005 Server error. Try again later, while the cassandra and influxdb calls answered in the same second. (KB-F3VO, V3 live, checked 2026-11-19)
- On 2026-11-19 in eu-de, GET /v3/{project_id}/datastores/cassandra/versions on the GeminiDB endpoint returned only 3.11, not the 4.0 named in the GeminiDB user guide introduction, and the same call for influxdb returned an empty versions list. (KB-K7JN, V0 recheck due, live, checked 2026-11-19)
