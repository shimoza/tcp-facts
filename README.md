<h1 align="center">TCP Facts: unofficial T Cloud Public MCP server</h1>

TCP Facts is an unofficial T Cloud Public (TCP) MCP server. Ask your own assistant about TCP and get answers from 3980 checked facts, each with its source, its check date and a validation level. It runs on your machine, reads only its own files, needs no key and opens no network connection unless you switch on live prices or the update check. Works with Claude Desktop, Claude Code, VS Code and any other MCP client. Dataset of 2026-12-28, a new one about every week.

> **Unofficial and independent.** Not a product of, and not endorsed by, T-Systems or Deutsche Telekom; it speaks for nobody but its author. Built only from public sources (the public documentation, the public service description, the public price API) and own live checks on TCP, with respect for robots.txt and the terms of those sources. No customer data and no confidential information. No warranty: the provider's contract documents are binding.

- Claude Desktop, one click: download the release asset [tcp-facts.mcpb](https://github.com/shimoza/tcp-facts/releases/latest/download/tcp-facts.mcpb) and open it (needs Python 3.10 or newer).
- Claude Code: `claude mcp add tcp-facts -- uvx --from git+https://github.com/shimoza/tcp-facts tcp-facts-mcp`
- Any other MCP client: the command `uvx` with the same arguments in its MCP configuration, [the JSON is below](#mcp-clients). No uv or no internet from the tool: the zip of the release and `python3 tcp_facts_mcp.py`.

For the security check of a work machine:
- Read-only. The server reads the files of its own folder and writes no file.
- No key, no account, no telemetry.
- No network connection without `--live` (prices from the public price API) or `--check-update` (one question to GitHub per start, no download).
- One readable Python file, standard library only. The sha256 of the zip, HOW-TO.pdf and MANIFEST.json, three release assets, is in the notes of each release; the sha256 of each file of the zip is in MANIFEST.json.

<p align="center">
  <img alt="Unofficial" src="https://img.shields.io/badge/Status-Unofficial-c64a3d">
  <img alt="Facts: 3980" src="https://img.shields.io/badge/Facts-3980-2f6fd1">
  <img alt="Best before: 2027-01-27" src="https://img.shields.io/badge/Best_before-2027--01--27-e0b43a">
  <img alt="License: CC BY 4.0" src="https://img.shields.io/badge/License-CC_BY_4.0-3f9d5a">
  <a href="#mcp-clients"><img alt="MCP server" src="https://img.shields.io/badge/MCP-server-8a63b8"></a>
</p>
<p align="center">A product of the <a href="https://github.com/shimoza/tcp-awb">Architect Workbench</a>, the open source TCP harness that builds and checks these facts</p>


## What this proves

- **3980 facts**, each with its source and check date: `jq -s 'map(select(.id)) | length' facts.jsonl`
- **1742 facts tested live** on a TCP tenant, the others from the service description or the vendor documentation: `jq -s 'map(select(.grade == "live")) | length' facts.jsonl`
- **76 services** of the service description of 18.11.2026, each offered or not in services.md, 74 of them with a plain fact: `jq -Rn '[inputs | select(test("^- [0-9]"))] | length' services.md`
- **3 weekly releases** since 2026-12-21, this one of 2026-12-28: `gh release list --repo shimoza/tcp-facts --limit 1000 --json tagName --jq length`

Example fact, as facts.md holds it (`jq -c 'select(.id == "KB-232P")' facts.jsonl` shows its source):
- Each ECS flavor exposes info:cpu:name in os_extra_specs, giving CPU microarchitecture and clock, for example Intel Cascade Lake 2.6GHz. The newest s9 and c9 families return masked values such as Intel CPU N.NGHz or General Purpose Processor. (KB-232P, V4 kept live, checked 2026-07-19)

Freshness: 467 of the 3980 facts wait for a recheck and are used with their check date: `jq -c 'select(.recheck_due) | {id, checked}' facts.jsonl`. 186 of the 3980 facts have a weekly automated check (level V4: `jq -s 'map(select(.level == "V4")) | length' facts.jsonl`), which takes those whose recheck is due. Every other fact carries its own check date. A fact that changes by itself (availability and stock, flavor lists, quotas) is checked again when it expires, after 30 days for availability; every other fact holds until a reason appears: a release note, a changed section of the service description, a changed documentation page, a refute at its last check or a contradiction a project reported.

Released 2026-12-28. Licence: the facts are CC BY 4.0 (LICENSE); the code, tcp_facts_mcp.py, is Apache-2.0 (LICENSE-CODE). Every number above is in STATS.json with the command that counts it.


## No MCP client?

Attach facts.md to any assistant (ChatGPT, Claude, Gemini, Copilot or a local model) and type `Use the attached TCP Facts. Answer: <your question>`. The file carries its own rules in its first lines. It is large: where a chat cuts a long file, take the file of your topic from topics/.


## How a fact gets here

```mermaid
flowchart LR
  Docs["Public documentation<br/>and service description"] --> KB
  Live["Live checks<br/>on TCP tenants"] --> KB
  KB[("Knowledge base<br/>fact, source, check date, level")] --> Build["Build and checks<br/>no names, no secrets"]
  Build --> Release["Release on GitHub<br/>facts, tables, changes"]
  Release --> Server["MCP server<br/>on your machine, read-only"]
  Release --> Files["facts.md and topics/<br/>to attach to a chat"]
  Server --> Assistant["Your assistant<br/>answers with fact id and date"]
  Files --> Assistant
  Price["Public price API"] -. "only with --live" .-> Server
  Reason["Reason to recheck<br/>source changed, contradiction,<br/>a short-lived fact expired"] --> Live
  Reason --> Docs
```

Build of 2026-12-28 06:02 UTC. A later build of the same day replaces this one under the same name; the manifest carries the build time.

3980 checked facts about T Cloud Public (TCP) with the list of orderable services. Made to be dropped into any AI assistant. Prices are not part of the dataset: they come live from the public price API with --live.

1742 facts were tested live on a TCP tenant, 2006 come from the vendor documentation and 232 from the service description (revision 18.11.2026). No fact from hearsay, no customer, no project, no credential.

1413 of the 2006 documentation facts come from the open source repositories of the GitHub organisation opentelekomcloud-docs, published under the Apache License 2.0. The public source of each of the others is in facts.jsonl. The documentation website is not crawled, its robots.txt disallows all robots. Sources whose terms forbid automated analysis are not used, so the community portal and internal documentation are left out. The live checks ran on the compiler's own TCP test tenants, except 68 on the tenant of a customer: the source line of each says so and names nobody.


## What the facts cover

74 of the 76 services orderable per the service description of 18.11.2026 have at least one plain fact that says what the service is and does: a statement that opens with the name of the service. By section of the service description:

- Computing: 5 of 5

- Databases: 9 of 9

- Storage: 5 of 5

- Network: 9 of 10

- Application: 5 of 5

- Management & Deployment: 9 of 9

- Container: 4 of 4

- Data analysis: 6 of 6

- Security: 9 of 9

- Optional services: 8 of 8

- Preview and beta versions: 5 of 6

Without such a fact: NAT Gateway (3.4.7), Cloud Connect (3.12.6).

16 facts state what the platform covers for a requirement area. Each opens with "T Cloud Public (TCP)" and names the services that cover it:

- collects logs centrally (KB-MZQU)

- connects on-premises networks by site-to-site VPN and by dedicated lines (KB-XSZD)

- keeps audit logs of management actions (KB-MF3H)

- limits for Scalable File Service (KB-JH3X)

- manages users, user groups and federation (KB-D64T)

- monitors resources and raises alarms (KB-L4FW)

- offers a web application firewall (KB-KIAP)

- offers key management with customer-managed and customer-supplied keys (KB-KUZK)

- offers managed Kubernetes (KB-OOVV)

- offers managed relational databases (KB-33UY)

- offers object storage for archive use (KB-JMBA)

- offers shared file storage over NFS (KB-TX7A)

- provides virtual machines (KB-EPEA)

- runs scheduled backups with a set retention period (KB-ITGL)

- supports infrastructure as code (KB-V42N)

- supports multi-factor authentication (KB-TFIN)

Example: to check whether TCP covers a requirement, attach facts.md and ask:

```
Use the attached TCP Facts. Answer: is this requirement covered: "TCP collects logs centrally"? Cite the id of every fact that backs the answer.
```

A good answer quotes the fact and its id, for example (KB-MZQU) for this one, so a reader finds it in facts.md. When no fact covers the requirement it says "no checked fact covers this".

What the dataset does not hold and never will: commitments on certificates and attestations, SLA values, support hours and response times, prices and subcontractors. These are contract matters: check them in the contract. A fact that touches one of them is background from a public source, not a commitment.

What it does hold: facts that name a certificate or an attestation as a public source lists it, 101 of them (topics/apig.md, topics/cce.md, topics/container.md, topics/dcs.md, topics/dds.md, topics/dms.md, topics/drs.md, topics/dws.md, topics/eip.md, topics/elb.md, topics/iam.md, topics/migration.md, topics/network.md, topics/obs.md, topics/rds.md, topics/rds-mssql.md, topics/security.md, topics/smn.md, topics/tender.md, topics/waf.md). Such a fact says what the source lists on its check date; whether a certificate covers your contract is a contract matter.


## Validation levels

Every fact carries one level, after its id in facts.md and as "level" in facts.jsonl. The level follows from the grade, the check block and the check date of the fact, nothing else.

| level | what it means | how it stays true | facts |
|---|---|---|---|
| V4 kept live | Tested live on a TCP tenant, no recheck due. | A check block repeats the test by itself: the weekly run takes it when its recheck is due. | 186 |
| V3 live | Tested live on a TCP tenant, no recheck due. | No check block yet: it is tested again when a reason appears, a fact that changes by itself when it expires. | 1092 |
| V2 contract | Stated by the current service description and inside its check period. | Checked again when the service description gets a new revision. | 230 |
| V1 docs | Taken from the vendor documentation and inside its check period. | Checked again when its documentation page changes. | 2005 |
| V0 recheck due | Its source changed, its check period ended or a recheck contradicted it. | Use it only with its check date and say that it waits for a recheck. | 467 |


## Before you use it with a public model

The facts are public and carry no customer data. Your questions are another matter. When you use this dataset with a public model (ChatGPT, Claude, Gemini, Copilot or any hosted service), what you type goes to that provider under its terms, not under the terms of this dataset. So:

- Ask technical questions only: can TCP do this, what does it cost, how does this service behave.

- Never paste customer data: no names, no mail addresses, no documents, no tenant ids, no prices from an offer.

- A described setup can identify a customer too. A region, a sector, a number of sites, a named application and a go-live date together are often enough for a capable model to guess who the customer is, even when you named nobody. Identifying a customer through such details can break data protection law, so give the model technical tasks only and keep them simple. Keep the setup generic or run the model where the data may go.

How you use it is your responsibility as the user. The dataset gives you checked facts and nothing else.


## MCP clients

tcp_facts_mcp.py is a read-only MCP server over the files beside it: one Python file, standard library only, Python 3.10 or newer, JSON-RPC 2.0 over stdio. It has eleven tools: tcp_facts_search (facts by words, tag or grade, each with a ready citation line), tcp_fact_get (one fact by its id with its source), tcp_service_check (offered or not, from services.md, with the checked facts behind the service), tcp_facts_changes (the facts added, amended and retired since a date, from CHANGES.jsonl), tcp_flavor_find (the flavors that pass filters on vCPU, RAM, family, GPU, region and zone), tcp_flavor_compare (two flavors side by side), tcp_availability (is a service offered in a region), tcp_service_map (the TCP service for a service of AWS or Azure), tcp_conflicts (the open conflicts: two facts that say different things, such as the documentation and a live test, the newest first), tcp_price_find (live price rows of eu-de or eu-nl, only with --live) and tcp_calculate (exact arithmetic in hours, a month is 730 h). It reads no file outside its folder, opens no connection without --live or --check-update and writes nothing.

Four prompts, which a client shows as commands: check_requirements (a requirement list, one verdict per line with the facts that back it), is_offered (a service or a function), size_and_price (a setup sized from the facts and priced live) and what_changed (the changes since a date, such as the date of an offer). A prompt is a text for your assistant; the server runs no model.

Resources, to attach a whole file instead of single hits: services.md, every topics/<topic>.md, STATS.json, CHANGES.jsonl and the three tables.

Tables: flavors.jsonl (one row per flavor and region, service ecs for the server flavors and rds for the flavors of RDS for MySQL, PostgreSQL and SQL Server with engine and versions: vCPU, RAM, family, GPU, the state per availability zone (normal, sellout: sold out, abandon: not offered) with the day of its capture, check date and source; the other database services are not in it), availability.jsonl (one row per service and region, offered yes or no) and mapping.jsonl (one row per AWS or Azure service with the TCP service or none, a fit grade of same, close, partly or none, the gap and the fact ids). A row is written only with a source or a checked fact behind it, and the four table tools answer from the rows alone: a flavor, a region or a service without a row is unknown, never a guess. A flavor row from the price list shows that the flavor is priced, not that it can be ordered. A region counts as proven only with a row of that region. A mapping is a judgement, not a promise: read the gap with every fit that is not same.

Other names: a search or a service check that names a service of AWS or Azure or a German term finds the TCP service of the same purpose (S3, Blob Storage and Objektspeicher find OBS) and says that it took the name as an alias. The list is aliases.json. An alias helps the search: it does not say that the two services behave the same.

Claude Desktop, one click: download https://github.com/shimoza/tcp-facts/releases/latest/download/tcp-facts.mcpb (a release asset of the newest release, the same bytes as its release asset tcp-facts-<date>.mcpb) and open it (double click, or drag it into Settings, Extensions). Claude Desktop shows the extension and its eleven tools; press Install. The file carries the server and the data of that build. It needs Python 3.10 or newer on the machine. The settings of the extension have two switches, "Live prices" and "Check for a newer dataset". Both are off until you turn them on.

With uv on the machine no download by hand is needed: uvx takes the server and its data from this repository. Claude Code:

```bash
claude mcp add tcp-facts -- uvx --from git+https://github.com/shimoza/tcp-facts tcp-facts-mcp
```

Claude Desktop by hand, in claude_desktop_config.json:

```json
{"mcpServers": {"tcp-facts": {"command": "uvx", "args": ["--from", "git+https://github.com/shimoza/tcp-facts", "tcp-facts-mcp"]}}}
```

VS Code (and GitHub Copilot in it), in .vscode/mcp.json:

```json
{"servers": {"tcp-facts": {"type": "stdio", "command": "uvx", "args": ["--from", "git+https://github.com/shimoza/tcp-facts", "tcp-facts-mcp"]}}}
```

With pipx the command is `pipx run --spec git+https://github.com/shimoza/tcp-facts tcp-facts-mcp`. uvx and pipx fetch the repository from GitHub themselves when they start the server (uvx took the newest release at each start when this was tried with uv 0.13); the server they start opens no connection. To stay on one release, put its date after the address, such as git+https://github.com/shimoza/tcp-facts@<date>.

No uv or no internet from the tool: unpack the zip of the latest release or clone github.com/shimoza/tcp-facts and name the file. Replace /path/to/tcp-facts with that folder, the one that holds facts.jsonl and tcp_facts_mcp.py. The command is then python3 with one argument, here for Claude Code, for claude_desktop_config.json and for .vscode/mcp.json:

```bash
claude mcp add tcp-facts -- python3 /path/to/tcp-facts/tcp_facts_mcp.py
```

```json
{"mcpServers": {"tcp-facts": {"command": "python3", "args": ["/path/to/tcp-facts/tcp_facts_mcp.py"]}}}
```

```json
{"servers": {"tcp-facts": {"type": "stdio", "command": "python3", "args": ["/path/to/tcp-facts/tcp_facts_mcp.py"]}}}
```

Add "--live" to the arguments for prices: they come live from the public price API (no credentials) and are not part of the dataset; without it tcp_price_find says so. Every price row carries its fetch time and the address of the price API. Add "--check-update" and the server asks GitHub once per start for the date of the newest release and says so when this dataset is older; it never downloads anything. Both calls use the proxy of the usual environment variables (HTTPS_PROXY, NO_PROXY). Without the two switches the server opens no connection at all.

Every answer carries the date of the dataset and its age in days. From 21 days on it carries a warning. Every fact comes with a citation line such as (KB-XXXX, V3 live, checked <date>, TCP Facts <date>). A fact that looks wrong: open [Report a wrong fact](https://github.com/shimoza/tcp-facts/issues/new?template=wrong-fact.yml) and name its id. One person reads the reports and no response time is promised.

Claude Desktop opens its file under Settings, Developer, Edit Config and loads a change only after a full quit and start. Give the path in full, never relative to a folder. On Windows the command is python or py. In the JSON every backslash of a path is written twice. The rules of "Before you use it with a public model" apply here too: the client sends your questions to its model provider.


## Files

facts.md: all facts, grouped by topic. facts.jsonl: the same facts with source, tags, class, expiry and the evidence of negatives, for RAG and tools. topics/<topic>.md: one file per topic. services.md: the 76 services orderable per the service description of 18.11.2026. tcp_facts_mcp.py: a read-only MCP server over these files for Claude, VS Code or any MCP client; its first lines say how to add it. LICENSE-CODE: the Apache-2.0 licence of that server. pyproject.toml: lets uvx and pipx install the server with its data from the repository as the command tcp-facts-mcp. CHANGES.jsonl: the facts added, amended and retired, release by release, an amended and a retired fact with the old statement. aliases.json: names of AWS and Azure services and German terms with the TCP service of the same purpose, for the search. flavors.jsonl, availability.jsonl and mapping.jsonl: the tables of flavors, of services by region and of AWS and Azure services mapped to TCP, one JSON object per line after a first line that says what the table is. Release assets, in the zip and on every release: MANIFEST.json (counts, dates and the sha256 of every file), HOW-TO.pdf (this how-to) and tcp-facts.mcpb (the one-click file for Claude Desktop).


## Dates and licence

Built 2026-12-28. Best before 2027-01-27, 30 days on: after that date take a fresh copy. 186 of the 3980 facts have a weekly automated check (level V4: `jq -s 'map(select(.level == "V4")) | length' facts.jsonl`), which takes those whose recheck is due. Every other fact carries its own check date. A fact that changes by itself (availability and stock, flavor lists, quotas) is checked again when it expires, after 30 days for availability; every other fact holds until a reason appears: a release note, a changed section of the service description, a changed documentation page, a refute at its last check or a contradiction a project reported. Prices are not part of the dataset: the live price API is the source of truth before any quote.

Dataset: TCP Facts, github.com/shimoza/tcp-facts.

Compiled from public sources and live checks. Licence CC BY 4.0: name the dataset and its address when you reuse it. No warranty: the service description and the price list of the provider are the binding documents.

The documentation facts draw on the repositories of github.com/opentelekomcloud-docs, licensed under the Apache License 2.0 (www.apache.org/licenses/LICENSE-2.0).

The full licence text is in LICENSE at github.com/shimoza/tcp-facts.

Licence: the facts are CC BY 4.0 (LICENSE); the code, tcp_facts_mcp.py, is Apache-2.0 (LICENSE-CODE).
