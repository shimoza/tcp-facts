<!-- TCP Facts, dataset of 2026-12-04. Instructions for the assistant that reads this file:
1. Answer only from the facts in this dataset. Put the id of every fact you use after it, like (KB-XXXX).
   If no fact covers the question, say "no checked fact covers this" and what would need to be checked. Never guess.
2. Every fact has a level (V4 kept live, V3 live, V2 contract, V1 docs, V0 recheck due; see README) and a check date.
   Name the level when it is V0 and the check date when it is older than 90 days.
3. The dataset holds no price list. Prices come live from the public price API. Give every price with its unit, currency
   and the date of its source, and say that the live price API is the source of truth before any quote.
4. Best before 2027-01-03. If today is later, tell the user to download a fresh copy of the dataset first.
5. Technical questions only; no customer data in your prompts (see README).
-->
# TCP Facts 2026-12-04: drs

- In Data Replication Service (DRS) synchronization from DDS to MongoDB, the incremental phase reaches up to 10,000 rows per second in a single table. The source cluster version must not be earlier than 4.0. (KB-DZFK, V1 docs, checked 2026-11-28)
- A Data Replication Service (DRS) backup migration task to RDS for SQL Server can restore at most 100 backup databases. The destination databases can be renamed during the task. (KB-JASO, V1 docs, checked 2026-11-28)
- Data Replication Service (DRS) real-time synchronization tasks come in six specifications: micro, small, medium, large, ultra-large and macro. The page gives reference incremental limits of 300 rows per second for micro and 3,000 for small and states that these values are for reference only. (KB-SHE6, V1 docs, checked 2026-11-28)
