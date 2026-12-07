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
# TCP Facts 2026-12-07: taurusdb

- The default port of a TaurusDB instance is 3306 and it can be changed. An ECS in a different security group needs an inbound rule in the security group of the TaurusDB instance to reach it. (KB-CSIE, V1 docs, checked 2026-11-28)
- The TaurusDB engine versions are read with GET /v3/{project_id}/datastores/gaussdb-mysql on the gaussdb-mysql endpoint. The singular path /v3/{project_id}/datastore/gaussdb-mysql answers HTTP 404 APIGW.0101. On 2026-11-19 in eu-de it returned one datastore, name 8.0, version 8.0.22. (KB-VWNM, V3 live, checked 2026-11-19)
