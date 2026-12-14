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
# TCP Facts 2026-12-14: dc

- The TCP-side BGP ASN for Direct Connect is 65146 in eu-de and 64512 in eu-nl. (KB-2245, V0 recheck due, docs, checked 2026-09-25)
- A Direct Connect (DC) virtual gateway can be associated with only two different devices. (KB-2AEG, V1 docs, checked 2026-11-28)
- Direct Connect API error messages expose the underlay design: 802.1Q tagging at the edge, VXLAN inside the fabric, one VRF per virtual gateway and BGP. The platform-side BGP ASN is 65146 in eu-de and 64512 in eu-nl. (KB-3OCO, V3 live, checked 2026-05-29)
- Direct Connect (DC) answers ICMP echo packets (type 8, code 0, no IP options) for ping detection, with at most 30 ping detections per second on the local gateway IP address of a connection. (KB-4AQD, V1 docs, checked 2026-11-28)
- The TCP Direct Connect API reference marks the virtual interface field rate_limit (Boolean, default false) and the neighbor field route_limit (Integer, 50) as reserved fields. (KB-6WOJ, V1 docs, checked 2026-11-28)
- On 2026-09-25 GET /v1/{project_id}/quotas on vpc.eu-de reported physicalConnect 10 and virtualInterface 50 for the checked account, the same as the documented Direct Connect quotas. (KB-7UBZ, V3 live, checked 2026-09-25)
- Direct Connect (DC) provides a dedicated network connection between the customer's on-premises network and VPCs, through a network provider the customer engages for the data center connection; the cloud side uses a virtual gateway and virtual interfaces. Dedicated ports and hosted ports are offered, a redundant two-port setup is possible and a colocation space can be rented to terminate the line on own equipment such as a crypto box or firewall. The Regions and Endpoints page lists API endpoints for DC in eu-de and eu-nl. (KB-APXI, V0 recheck due, contract, checked 2026-10-14)
- Direct Connect is billed as three separate items: the port (§6.5.5), the bandwidth and a one-off setup fee. (KB-B2OA, V0 recheck due, live, checked 2026-11-12)
- Two Direct Connect (DC) connections from different locations in the same region are mutually redundant and work in active/standby mode. Services switch automatically to the other connection if one fails. (KB-D4AG, V1 docs, checked 2026-11-28)
- When a Direct Connect (DC) connection is used to reach Elastic Load Balancing (ELB), the load balancer must use Source IP hash as the load balancing algorithm and sticky sessions must be disabled. (KB-DUMS, V1 docs, checked 2026-11-28)
- The Direct Connect guide warns that 100.64.0.0/10 as a remote subnet may make services such as OBS, DNS and API Gateway unavailable. (KB-EW2O, V0 recheck due, docs, checked 2026-09-25)
- The Direct Connect API error codes on TCP name VLANs of hosted connections and virtual interfaces, VNIs and VTEP devices of virtual gateways, virtual gateway VRFs that can run out and BGP ASNs, which points to VLAN tagging at the edge, VXLAN inside the fabric and BGP routing. (KB-JYZY, V1 docs, checked 2026-09-25)
- A Direct Connect virtual interface takes up to 100 routes for BGP sessions or up to 50 static routes. Per account and region the quotas are 10 connections, 50 virtual interfaces and 5 virtual gateways with up to 50 local subnets per virtual gateway. (KB-MVSW, V1 docs, checked 2026-09-25)
- The Direct Connect virtual interface object carries a rate_limit field (Boolean, default false) and a route_limit field (Integer, default 50), both documented as reserved fields that are not used currently. The GRE tunnel IP fields are marked reserved as well. (KB-OOEC, V1 docs, checked 2026-11-28)
- The maximum bandwidth supported by a Direct Connect (DC) connection on T Cloud Public (TCP) is 100,000 Mbit/s. (KB-QKKL, V1 docs, checked 2026-11-28)
- The on-premises network behind Direct Connect must not overlap the VPC CIDR block and cannot use 100.64.0.0/10, 127.0.0.0/8, 169.254.0.0/16 or 224.0.0.0/3, which are reserved for the VPC service. (KB-SZZT, V1 docs, checked 2026-09-25)
- The bandwidth value configured on a hosted connection slice of a Direct Connect port does not cap throughput. A slice configured at 2 Gbit/s passed 8 to 9 Gbit/s in a field test, so the value is descriptive only. (KB-UQSS, V3 live, checked 2026-05-29)
- EthernetConnect & IntraSelect & Equinix Cloud Exchange (EIECE) is an optional Telekom offer that provides the line for a Direct Connect connection: Telekom EthernetConnect at layer 2, IntraSelect Cloud Connect at layer 3 or an Equinix Cloud Exchange connection, ordered through the T Cloud Support Center team. (KB-UUV3, V0 recheck due, contract, checked 2026-10-14)
- Direct Connect on TCP is billed on three rows in the service description: a one-time setup, a port, and a fixed bandwidth tier between 10 Mbit/s and 10 Gbit/s charged at a flat hourly rate. (KB-UWKH, V0 recheck due, contract, checked 2026-09-09)
- Direct Connect (DC) on T Cloud Public (TCP) offers 1GE, 10GE, 40GE and 100GE port types. The connection locations are Biere and Magdeburg in eu-de and Amsterdam-Aalsmeer and Amsterdam-Almere in eu-nl. (KB-VQHQ, V1 docs, checked 2026-11-28)
- The Direct Connect virtual gateway, virtual interface and endpoint group APIs do not support IPv6 addresses. (KB-W45L, V1 docs, checked 2026-09-25)
- Direct Connect quotas cannot be raised online. A higher quota is requested from the administrator with the domain name, project name, project ID and the quota needed. (KB-WI7M, V1 docs, checked 2026-09-25)
