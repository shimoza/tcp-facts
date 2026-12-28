<!-- TCP Facts, dataset of 2026-12-28. Instructions for the assistant that reads this file:
1. Answer only from the facts in this dataset. Put the id of every fact you use after it, like (KB-XXXX).
   If no fact covers the question, say "no checked fact covers this" and what would need to be checked. Never guess.
2. Every fact has a level (V4 kept live, V3 live, V2 contract, V1 docs, V0 recheck due; see README) and a check date.
   Name the level when it is V0 and the check date when it is older than 90 days.
3. The dataset holds no price list. Prices come live from the public price API. Give every price with its unit, currency
   and the date of its source, and say that the live price API is the source of truth before any quote.
4. Best before 2027-01-27. If today is later, tell the user to download a fresh copy of the dataset first.
5. Technical questions only; no customer data in your prompts (see README).
-->
# TCP Facts 2026-12-28: database

- Outside its Authorized Cloud Environments Oracle's general Processor metric applies: all processors where the programs are installed or running, the cores multiplied by the core factor of Oracle's table and rounded up. Current Intel Xeon and AMD EPYC processors have the factor 0.5. For Standard Edition 2 a processor counts as an occupied socket. (KB-2V3G, V1 docs, checked 2026-12-23)
- Oracle allows Database Standard Edition 2 only on servers with a maximum capacity of 2 sockets. Each Standard Edition 2 database may use at most 16 CPU threads at any time and Named User Plus needs at least 10 licences per server. (KB-FO6Z, V1 docs, checked 2026-12-24)
- Oracle's cloud policy of 04.09.2026 names as Authorized Cloud Environments Amazon EC2 and RDS, Microsoft Azure and Google Cloud Platform only. T Cloud Public (TCP) is not named, and Oracle's Database 19c licensing manual says that all other public clouds are not Authorized Cloud Environments. The vCPU rule of the policy (two vCPUs count as one processor licence with multi-threading) is written for these vendors only. The policy calls itself educational and no part of a contract. (KB-OBB6, V1 docs, checked 2026-12-23)
- Oracle's Partitioning Policy accepts only the hard partitioning technologies it names as a way to license fewer cores than the server has. Soft partitioning, VMware among it, is not accepted. Of KVM it names Oracle Linux KVM only, with specific cores allocated to the machine. The policy does not name T Cloud Public (TCP) or its Elastic Cloud Server, so no Oracle document gives a vCPU count for a shared ECS or for part of a Dedicated Host: Oracle has to confirm the count in writing. (KB-YGDP, V1 docs, checked 2026-12-23)
