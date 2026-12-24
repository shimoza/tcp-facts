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
# TCP Facts 2026-12-24: dr

- The data centre page of T Cloud Public (TCP), read on 2026-12-23, states that the German twin-core data centres are in Magdeburg and Biere in Saxony-Anhalt, 18 kilometres apart. It also states that there are 550 kilometres between the region in Germany and that in the Netherlands, where the twin-core site in Amsterdam went into operation at the end of 2020. Each region is divided into three physically separated availability zones, six in total. A separate Swiss offering exists near Bern (from the check of 2026-07-09, it is not on this page). (KB-A2NM, V1 docs, checked 2026-12-23)
- For Windows recovery, starting a prepared stopped ECS took 23 s plus about 43 s per data disk attached sequentially, while rebuilding from a backup took 11 to 19 s for the image plus 149 s to RDP with data disks included. The two meet at about three data disks. (KB-B4LD, V0 recheck due, live, checked 2026-09-02)
