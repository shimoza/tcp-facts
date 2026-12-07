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
# TCP Facts 2026-12-07: config

- Config on T Cloud Public (TCP) keeps resource configurations for 7 years (2,557 days) by default. It is a global service, so authorization is not repeated per region. (KB-3SBZ, V1 docs, checked 2026-11-28)
- Config on T Cloud Public (TCP) synchronizes resource data within 24 hours and only when the resource recorder is enabled. Resource snapshots are kept for 24 hours and change notifications for 6 hours. (KB-GOJS, V1 docs, checked 2026-11-28)
- A single advanced query statement in Config on T Cloud Public (TCP) can join tables at most twice. (KB-M5DZ, V1 docs, checked 2026-11-28)
- Config on T Cloud Public (TCP) allows at most 500 rules and at most 200 advanced queries per account. (KB-QBMH, V1 docs, checked 2026-11-28)
- An advanced query in Config on T Cloud Public (TCP) returns up to 4,000 records. A query that runs longer than 15 seconds returns a timeout error. (KB-W6K5, V1 docs, checked 2026-11-28)
