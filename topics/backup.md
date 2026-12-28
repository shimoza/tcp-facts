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
# TCP Facts 2026-12-28: backup

- A manual CBR backup (one checkpoint, crash consistent, full) of two running g7v.2xlarge.8 Windows ECS with 100 GB plus 250 GB ESSD each was available for both servers 9 minutes after the checkpoint call, without stopping the servers. (KB-BGBL, V3 live, checked 2026-11-13)
- PUT /v3/{project_id}/policies/{policy_id} on CBR changes an existing backup policy in place, name, operation_definition and trigger together: a weekly policy became daily with the pattern FREQ=DAILY;INTERVAL=1;BYHOUR=22;BYMINUTE=00 and timezone UTC+01:00, keeping its id and its vault association. (KB-BTCX, V3 live, checked 2026-11-16)
- AWS Backup marks these resource types among others with full management: S3, EFS, EKS, DynamoDB with advanced features, Aurora DSQL, Timestream, SAP HANA databases on EC2 and VMware virtual machines. Their recovery points are encrypted with the key of the backup vault and carry ARNs of AWS Backup instead of the source service. EC2, EBS, RDS, Aurora, FSx and standard DynamoDB are not under full management. For data that has to leave AWS, an RDS snapshot can be exported to S3 as Parquet and a DynamoDB table to S3 as DynamoDB JSON or Amazon Ion. (KB-D6KV, V1 docs, checked 2026-12-24)
- POST /v3/{project_id}/vaults/{vault_id}/removeresources on CBR also deletes the backups of the removed server: its only backup turned to status deleting 20 s after the call, while the vault still listed the server in resources at that moment (eu-de, 2026-11-16). The CBR user guide states it as a rule: after a resource is dissociated from a vault, all manual and automatic backups of this resource are deleted and can no longer be used to restore data. (KB-PYHJ, V3 live, checked 2026-11-16)
- A CBR backup policy is attached to a vault with POST /v3/{project_id}/vaults/{vault_id}/associatepolicy and the body policy_id; PUT on that path answers 404 APIGW.0101. A weekly policy is created with POST /v3/{project_id}/policies, operation_definition max_backups and timezone, and trigger.properties.pattern FREQ=WEEKLY;BYDAY=SA;BYHOUR=22;BYMINUTE=00. (KB-T7WV, V3 live, checked 2026-11-16)
- After POST .../vaults/{vault_id}/removeresources the CBR vault still listed the removed server and its allocated size for at least 80 s; about one minute later resources showed only the remaining server and billing.allocated had dropped by that server's disk size (700 to 350 GB). (KB-VO5W, V3 live, checked 2026-11-16)
