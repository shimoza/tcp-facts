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
# TCP Facts 2026-12-28: rfs

- Auto-rollback and deletion protection of an RFS stack on T Cloud Public (TCP) are both off by default (API fields enable_auto_rollback and enable_deletion_protection, default false). With auto-rollback a failed deployment returns the stack to its previous stable state. Both can be changed later on the stack. A stack can also be deleted with the choice to retain its resources. (KB-3SOP, V1 docs, checked 2026-12-23)
- RFS on T Cloud Public (TCP) takes templates as .tf, .tf.json or .zip: an uploaded file must not exceed 50 KB, a decompressed .zip 1 MB and a template file fetched from an OBS URL 1 MB. The deployment code must be HCL in a .tf or .tf.json file. The provider block needs no access_key and secret_key. (KB-4OVJ, V1 docs, checked 2026-12-23)
- A stack of RFS on T Cloud Public (TCP) that has no IAM agency is deployed with the permissions of the user who starts the deployment. The guide advises an agency because it limits what RFS can do to cloud resources when a template or a parameter is wrong. (KB-5SSG, V1 docs, checked 2026-12-23)
- In Resource Formation Service (RFS) on T Cloud Public (TCP) the documented quotas are 100 templates and 100 stacks per account, 100 versions per template and 100 execution plans per stack. (KB-AWWW, V1 docs, checked 2026-12-22)
- RFS on T Cloud Public (TCP) uses, logs, shows and stores template body and variable values in plaintext. Sensitive values go into vars_structure with the encryption field set (KMS only). They still show in plaintext in stack events unless declared sensitive in the template. (KB-FF6J, V1 docs, checked 2026-12-25)
- Execution plans of RFS on T Cloud Public (TCP) have three limits the API reference names: when one plan of a stack is applied all its other plans expire, whether the run succeeds or not; a plan is fixed at its creation time and does not follow later manual changes of the resources; a plan does not check whether the user has the permission to create or change the resources. No plan can be created while the stack is deploying, rolling back or deleting (403). (KB-GMGA, V1 docs, checked 2026-12-23)
- The user guide of Resource Formation Service (RFS) on T Cloud Public (TCP), state 2026-12-05, names eu-de as the only region of the service: the region table on the page Accessing RFS has the single row eu-de. No page of the guide or the API reference names eu-nl or eu-ch2. (KB-MQOS, V1 docs, checked 2026-12-23)
- RFS on T Cloud Public (TCP) has no stack change records. To see change details the user guide recommends an execution plan before the update. Deployment events stay visible on the Events tab and in the API. (KB-MTYB, V1 docs, checked 2026-12-25)
- In Resource Formation Service (RFS) the timeout interval for creating a stack is 6 hours. (KB-OHJI, V1 docs, checked 2026-12-24)
- Resource Formation Service (RFS) on T Cloud Public (TCP) lists OpenTelekomCloud Provider versions 1.35.13 and 1.36.15 as supported and says RFS updates the provider version monthly. (KB-SH6Z, V1 docs, checked 2026-12-24)
