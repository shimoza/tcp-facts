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
# TCP Facts 2026-12-14: linux

- scp to MRS nodes fails with 'subsystem request failed on channel 0' because the sftp subsystem is disabled. Copy files by piping over ssh instead: ssh host "cat > /path" < file. (KB-23NN, V3 live, checked 2026-07-28)
- On MRS nodes, sourcing /opt/Bigdata/client/bigdata_env under set -u aborts the script silently because bigdata_env references unset variables. Use set -o pipefail alone. (KB-CEIK, V3 live, checked 2026-07-28)
- On a helper ECS, find attached EVS volumes by their volume id in /dev/disk/by-id (the id appears in the name), never by size: a 10 GB data volume and the 10 GB system disk of the helper have the same size, and a size match picked the helper's own root disk as the write target. (KB-VY5K, V0 recheck due, live, checked 2026-11-25)
