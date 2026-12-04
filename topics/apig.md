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
# TCP Facts 2026-12-04: apig

- By default a single API of API Gateway (dedicated) (APIG) on T Cloud Public (TCP) can be accessed up to 6,000 times per second and one API request package can be up to 12 MB. (KB-2M7Z, V1 docs, checked 2026-11-28)
- API Gateway (dedicated) (APIG) on T Cloud Public (TCP) supports only SSL certificates in PEM format. (KB-543M, V1 docs, checked 2026-11-28)
- API Gateway (dedicated) (APIG) on T Cloud Public (TCP) needs 3, 5, 6 or 7 free private IP addresses in the subnet for the basic, professional, enterprise and platinum edition. (KB-KDJI, V1 docs, checked 2026-11-28)
- API Gateway (dedicated) (APIG) on T Cloud Public (TCP) supports TLS 1.1 and TLS 1.2 and recommends TLS 1.2. (KB-NL6J, V1 docs, checked 2026-11-28)
- A user of API Gateway (dedicated) (APIG) on T Cloud Public (TCP) can create a maximum of five gateway instances by default (the limit can be modified). (KB-OYTQ, V1 docs, checked 2026-11-28)
- The number of APIs per instance of API Gateway (dedicated) (APIG) on T Cloud Public (TCP) depends on the edition: Basic 250, Professional 800, Enterprise 2,000 and Platinum 8,000. (KB-XXFI, V1 docs, checked 2026-11-28)
- In API Gateway (dedicated) (APIG) on T Cloud Public (TCP) each API belongs to only one group and a maximum of 1,000 APIs can be created in each API group. (KB-ZFWK, V1 docs, checked 2026-11-28)
