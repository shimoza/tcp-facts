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
# TCP Facts 2026-12-07: container

- The Neutron port API on TCP deviates from upstream OpenStack, so the OpenShift Machine API fails to create network ports when a MachineSet scales workers. The documented workaround replaces machine-api-provider-openstack with a patched image published in SWR. The deviation affects OpenStack-native tooling in general. (KB-5ZKF, V0 recheck due, docs, checked 2026-06-08)
- OpenShift is orderable on TCP through the Cloud Create self-service catalogue as self-managed Red Hat OpenShift Container Platform, bring your own subscription, installed UPI on the OpenStack-compatible API. Template versions 4.16.19 and 4.18.30 are offered, further versions on request. (KB-6EFK, V1 docs, checked 2026-11-28)
- On the eu-de UCS endpoint a GET of /v1/clusters with a project-scoped token returns HTTP 401 UCS.01000003 (can not request with project token), so the path exists and wants a domain-scoped token. With the same project-scoped token GET /v1/fleets, /v1/permissions and /v1/ccechecks return HTTP 404 APIGW.0101 (the API does not exist or has not been published). (KB-DIDW, V3 live, checked 2026-12-05)
- UCS on T Cloud Public (TCP) is domain-scoped. GET /v1/clusters on the eu-de UCS endpoint answered HTTP 200 with an empty item list when signed with a domain-scoped IAM token, and answered HTTP 401 UCS.01000003 when signed with project-scoped AK/SK. (KB-L6UF, V3 live, checked 2026-09-01)
- A Cloud Create OpenShift deployment builds 3 master nodes, at least 2 workers, a bootstrap node that is deleted after installation and a bastion. It needs about 30 minutes or more until the cluster is ready. (KB-UE2E, V1 docs, checked 2026-06-08)
- UCS carries a stated availability date of 01.09.2026 on T Cloud Public (TCP). A signed call reached its eu-de API, while ordering and consumption of the service were not tested. (KB-X3HG, V2 contract, checked 2026-11-28)
