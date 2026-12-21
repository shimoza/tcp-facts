<!-- TCP Facts, dataset of 2026-12-21. Instructions for the assistant that reads this file:
1. Answer only from the facts in this dataset. Put the id of every fact you use after it, like (KB-XXXX).
   If no fact covers the question, say "no checked fact covers this" and what would need to be checked. Never guess.
2. Every fact has a level (V4 kept live, V3 live, V2 contract, V1 docs, V0 recheck due; see README) and a check date.
   Name the level when it is V0 and the check date when it is older than 90 days.
3. The dataset holds no price list. Prices come live from the public price API. Give every price with its unit, currency
   and the date of its source, and say that the live price API is the source of truth before any quote.
4. Best before 2027-01-20. If today is later, tell the user to download a fresh copy of the dataset first.
5. Technical questions only; no customer data in your prompts (see README).
-->
# TCP Facts 2026-12-21: cci

- On a tenant where CCI was never agreed to in the console, the CCI API in eu-de answers GET of namespaces with 404 CCI.01.404101 'no agency found for user'. (KB-26MJ, V3 live, checked 2026-12-14)
- Cloud Container Instance (CCI) 2.0 supports only Linux as operating system and only VPC as network type. (KB-3JI7, V1 docs, checked 2026-11-28)
- Two CCI namespaces (API cci/v2, network yangtse/v2, eu-de) can use the same VPC subnet, each with its own security group. The network needs the annotations yangtse.io/project-id and yangtse.io/domain-id with the ids that the namespace carries in tenant.kubernetes.io/project-id and domain-id, otherwise it is refused with 400. (KB-F4YG, V0 recheck due, live, checked 2026-12-14)
- In CCI (preview, eu-de) DELETE /apis/cci/v2/namespaces/{name} answers 200 for a namespace that still holds running pods and a network (yangtse/v2): pods and network go with the namespace. Seven minutes later GET /apis/cci/v2/namespaces returned an empty list, and Terraform deleted the subnet the two namespaces had used ten minutes after the calls. (KB-GWPH, V0 recheck due, live, checked 2026-12-16)
- CCI (preview, eu-de) accepts and runs a pod with securityContext.privileged true in a new namespace (2026-12-14). (KB-IR6Y, V0 recheck due, live, checked 2026-12-14)
- A CCI API that answers on eu-de is not proof that CCI can be ordered for production use. The service description, revision 18.11.2026, lists CCI in section 3.12 among the preview and beta versions for testing purposes only and the CCI user manual still marks it as beta. (KB-KA35, V2 contract, checked 2026-11-28)
- In Cloud Container Instance (CCI) 2.0 a pod can have 0.25, 0.5, 1, 2, 4, 8, 16, 32, 48 or 64 vCPUs and 1 GiB to 512 GiB of memory in integer multiples of 1 GiB. (KB-KTIW, V1 docs, checked 2026-11-28)
- In Cloud Container Instance (CCI, preview, eu-de) two pods of one namespace show different values in /proc/sys/kernel/random/boot_id, so each pod runs on a kernel of its own. Two pods on one CCE node show the same value. (KB-LFC3, V0 recheck due, live, checked 2026-12-14)
- Cloud Container Instance (CCI) is a serverless container engine in preview that runs containers without creating or managing server clusters; pods get CPU, memory and, depending on the pod type, GPU. As a preview version it is meant for testing and Telekom advises against live use (see KB-KA35). The Regions and Endpoints page lists the CCI API endpoint in eu-de. (KB-SNAP, V0 recheck due, contract, checked 2026-10-14)
- On the CCI endpoint the paths / and /healthz answered HTTP 404 with error code APIGW.0101, so only the published API paths are reachable through the gateway. (KB-XNOI, V0 recheck due, live, checked 2026-07-02)
- In Cloud Container Instance (CCI) 2.0 a pod can hold a maximum of five containers and the vCPU to memory ratio must be between 1:1 and 1:8. (KB-ZDXG, V1 docs, checked 2026-11-28)
