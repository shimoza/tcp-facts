<!-- TCP Facts, dataset of 2026-12-24. Instructions for the assistant that reads this file:
1. Answer only from the facts in this dataset. Put the id of every fact you use after it, like (KB-XXXX).
   If no fact covers the question, say "no checked fact covers this" and what would need to be checked. Never guess.
2. Every fact has a level (V4 kept live, V3 live, V2 contract, V1 docs, V0 recheck due; see README) and a check date.
   Name the level when it is V0 and the check date when it is older than 90 days.
3. The dataset holds no price list. Prices come live from the public price API. Give every price with its unit, currency
   and the date of its source, and say that the live price API is the source of truth before any quote.
4. Best before 2027-01-23. If today is later, tell the user to download a fresh copy of the dataset first.
5. Technical questions only; no customer data in your prompts (see README).
-->
# TCP Facts 2026-12-24: ucs

- Ubiquitous Cloud Native Service (UCS) needs a Kubernetes cluster version of 1.19 or later to register a CCE standard or CCE Turbo cluster. (KB-3ZDJ, V1 docs, checked 2026-11-28)
- Ubiquitous Cloud Native Service (UCS) on T Cloud Public (TCP) was released in the EU-DE region with the release note of 2026-12-03. The note is later than the service description of 18.11.2026, the contract, which still lists UCS under the services expected to be available from 01.09.2026 (before section 3.7.4) and carries its price table in section 6.8.5. UCS registers and manages Kubernetes clusters of the platform, of other clouds, on premises and at the edge from one control plane and is built on Karmada. Clusters from outside have to be registered and attached first. The note says the UCS APIs are available and that infrastructure-as-code tooling such as the Terraform provider follows later. (KB-FSWO, V1 docs, checked 2026-12-23)
