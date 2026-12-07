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
# TCP Facts 2026-12-07: anti-ddos

- Anti-DDoS on T Cloud Public (TCP) supports traffic cleaning only for ECSs, ELB instances and BMSs. (KB-IWU2, V1 docs, checked 2026-11-28)
- When CC defense is enabled in Anti-DDoS on T Cloud Public (TCP), the maximum recommended HTTP request threshold for EIP protection is 5000 qps. (KB-OIIE, V1 docs, checked 2026-11-28)
- In Anti-DDoS on T Cloud Public (TCP) the default protection setting fixes the traffic cleaning threshold at 300 Mbps. Scrubbing starts when UDP traffic is above 300 Mbps or TCP traffic is above 90000 pps. (KB-PTF3, V1 docs, checked 2026-11-28)
- The Anti-DDoS interception report of T Cloud Public (TCP) can be queried for the last four weeks, with a report range of one week. (KB-RKWE, V1 docs, checked 2026-11-28)
- The Anti-DDoS monitoring report of T Cloud Public (TCP) shows a 24-hour defense traffic chart built from data points taken in five-minute intervals. (KB-VMQ5, V1 docs, checked 2026-11-28)
