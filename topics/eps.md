<!-- TCP Facts, dataset of 2026-12-14. Instructions for the assistant that reads this file:
1. Answer only from the facts in this dataset. Put the id of every fact you use after it, like (KB-XXXX).
   If no fact covers the question, say "no checked fact covers this" and what would need to be checked. Never guess.
2. Every fact has a level (V4 kept live, V3 live, V2 contract, V1 docs, V0 recheck due; see README) and a check date.
   Name the level when it is V0 and the check date when it is older than 90 days.
3. The dataset holds no price list. Prices come live from the public price API. Give every price with its unit, currency
   and the date of its source, and say that the live price API is the source of truth before any quote.
4. Best before 2027-01-13. If today is later, tell the user to download a fresh copy of the dataset first.
5. Technical questions only; no customer data in your prompts (see README).
-->
# TCP Facts 2026-12-14: eps

- Enterprise projects cannot be deleted, in the console or by API; an unused one is disabled and still counts against the quota. When the quota does not suffice, O&M (support) can enable deletion of enterprise projects for the tenant on request. (KB-24K6, V1 docs, checked 2026-11-27)
- A quota increase of Enterprise Project Management Service (EPS) goes through the service hotline or the customer service mailbox: the quota page offers no online adjustment path. (KB-7HB4, V1 docs, checked 2026-11-28)
- Enterprise Project Management Service (EPS) allows the default quota of 100 enterprise projects per account to be raised up to 256. (KB-FGD7, V1 docs, checked 2026-11-28)
- POST /v1.0/enterprise-projects with only name and description and a domain-scoped token answered 201 in eu-de and returned the new enterprise project with type prod and status 1 (enabled); a project-scoped token is refused by EPS with 401 EPS.0003. (KB-QJX2, V3 live, checked 2026-12-10)
- On 2026-12-10 GET /v1.0/enterprise-projects/quotas signed with the AK/SK pair of an admin group member for the eu-de project still answers 401 EPS.0003 Unauthorized user: the enterprise project service takes an account-level login only, also for the quota read. (KB-WYRJ, V3 live, checked 2026-12-10)
