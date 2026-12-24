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
# TCP Facts 2026-12-24: anti-ddos

- Anti-DDoS on T Cloud Public (TCP) is enabled automatically for every purchased EIP. A default protection policy for new public IP addresses can be set beforehand; without it the Default protection settings apply. When an EIP is deleted, Anti-DDoS disables its protection and Cloud Trace Service (CTS) records it. (KB-3DZG, V1 docs, checked 2026-12-23)
- In Manual mode of Anti-DDoS on T Cloud Public (TCP) the user guide advises a traffic cleaning threshold closest to the purchased bandwidth but not above it. With the threshold set to Unlimited a public IP address gets almost no DDoS protection. Scrubbing starts only when traffic exceeds the threshold. Then only attack traffic is intercepted. (KB-D36Z, V1 docs, checked 2026-12-23)
- In Anti-DDoS on T Cloud Public (TCP) CC defense (HTTP flood) is off when Protection Settings is Default and can only be enabled in Manual mode. It works by redirection or redirection plus verification code, so it suits only clients with a full HTTP protocol stack; for other clients (for example API or machine clients) the user guide advises to leave it disabled. Once the HTTP request threshold is reached, each request is checked and normal requests are answered slower. (KB-H7O2, V1 docs, checked 2026-12-23)
- Anti-DDoS on T Cloud Public (TCP) supports traffic cleaning only for ECSs, ELB instances and BMSs. (KB-IWU2, V1 docs, checked 2026-11-28)
- When CC defense is enabled in Anti-DDoS on T Cloud Public (TCP), the maximum recommended HTTP request threshold for EIP protection is 5000 qps. (KB-OIIE, V1 docs, checked 2026-11-28)
- In Anti-DDoS on T Cloud Public (TCP) the default protection setting fixes the traffic cleaning threshold at 300 Mbps. Scrubbing starts when UDP traffic is above 300 Mbps or TCP traffic is above 90000 pps. (KB-PTF3, V1 docs, checked 2026-11-28)
- The Anti-DDoS interception report of T Cloud Public (TCP) can be queried for the last four weeks, with a report range of one week. (KB-RKWE, V1 docs, checked 2026-11-28)
- Anti-DDoS on T Cloud Public (TCP) knows two event types for an EIP: traffic cleaning and black hole (traffic is discarded). The API returns both for the last 24 hours and the EIP status list carries a black hole end time. Neither the user guide nor the API reference (mirror state 2026-12-05) states at which attack volume an EIP is put into a black hole, for how long or how it is lifted. (KB-SXIN, V1 docs, checked 2026-12-23)
- The Anti-DDoS monitoring report of T Cloud Public (TCP) shows a 24-hour defense traffic chart built from data points taken in five-minute intervals. (KB-VMQ5, V1 docs, checked 2026-11-28)
- The Anti-DDoS API of T Cloud Public (TCP) sets the thresholds of an EIP by position IDs, not by free values: traffic_pos_id 1 to 9, 99 or 33 to 36, http_request_pos_id 1 to 15 and cleaning_access_pos_id 1 to 8. The selectable values come from GET /v1/{project_id}/antiddos/query_config_list. The update call is asynchronous and returns a task ID. (KB-XCYS, V1 docs, checked 2026-12-23)
