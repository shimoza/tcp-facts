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
# TCP Facts 2026-12-14: functiongraph

- GET /v2/{project_id}/fgs/quotas on the FunctionGraph endpoint in eu-de returns 19 quota types with limit and used count, among them fgs_func_num 400 (functions), fgs_func_code_size 10240 MB, fgs_func_occurs 100 (concurrent executions), fgs_on_demand_instance_limit 1000 and fss_func_vpc_limit 5. The same call with an eu-nl project answers 404 APIGW.0101. (KB-2KK7, V3 live, checked 2026-12-10)
- In FunctionGraph the Max. Instances per Function setting accepts -1 (no limit) or an integer from 1 to 1000, with a default of 400. Requests above the processing capability of the instances are discarded. (KB-2YMW, V1 docs, checked 2026-11-28)
- FunctionGraph on T Cloud Public (TCP) allows 100 concurrent executions per account. The maximum number of reserved instances per account is 90 (concurrent executions per account x 90%). (KB-3DHJ, V1 docs, checked 2026-11-28)
- A FunctionGraph function on T Cloud Public (TCP) has 512 MB of ephemeral disk space in /tmp and a limit of 1024 for the total number of processes and threads. (KB-42HN, V1 docs, checked 2026-11-28)
- FunctionGraph on T Cloud Public (TCP) supports the runtimes Python, Node.js, Java, Go, C#, PHP, Cangjie and custom. Node.js versions are 6.10, 8.10, 10.16, 12.13, 14.18, 16.17, 18.15 and 20.15. Python versions are 2.7, 3.6, 3.9, 3.10 and 3.12. (KB-7VF3, V1 docs, checked 2026-11-28)
- FunctionGraph reserved instances are configured per function version or alias with a maximum of 1000 reserved instances. Excess requests go to on-demand instances, which involve a cold start. (KB-AU72, V1 docs, checked 2026-11-28)
- A FunctionGraph Kafka trigger discards records larger than 6 MB when Kafka data processing fails. The function needs VPC access enabled and the trigger polls a DMS for Kafka topic. (KB-B3J2, V1 docs, checked 2026-11-28)
- The regions and endpoints page of the TCP documentation lists a FunctionGraph endpoint for eu-de only (functiongraph.eu-de.otc.t-systems.com) and none for eu-nl; IAM has endpoints in eu-de and eu-nl. (KB-DJX4, V1 docs, checked 2026-12-10)
- The FunctionGraph API on T Cloud Public (TCP) uses the path prefix /v2/{project_id}/fgs, for example /v2/{project_id}/fgs/functions and /v2/{project_id}/fgs/dependencies. (KB-EP56, V1 docs, checked 2026-11-28)
- On FunctionGraph the memory of a function instance is chosen from fixed steps between 128 MB and 10,240 MB (128, 256, 512, 768, 1024, 1280, 1536, 1792, 2048, 2560, 3072, 3584, 4096, 8192, 10,240). The execution timeout is 3s to 259,200s. (KB-HWNF, V1 docs, checked 2026-11-28)
- The FunctionGraph metric failcount (Errors) counts invocation errors: function request errors and function syntax or execution errors, per function in 5-minute raw data. A timer trigger runs at a fixed rate of 1 to 60 minutes, 1 to 24 hours or 1 to 30 days, or by a cron expression, and puts its Additional Information text into the user_event field of the event. (KB-KXXH, V1 docs, checked 2026-12-10)
- FunctionGraph on T Cloud Public (TCP) allows a maximum of 400 functions per account and 20 versions per function (including the latest version). (KB-MM2G, V1 docs, checked 2026-11-28)
- FunctionGraph on T Cloud Public (TCP) accepts a code deployment package of up to 40 MB (ZIP or JAR) when it is uploaded on the console. (KB-REDK, V1 docs, checked 2026-11-28)
- For an asynchronous FunctionGraph invocation the maximum number of retries is 0 to 3 with a default of 1. The maximum message validity period is 1 to 86400 seconds. (KB-SV4M, V1 docs, checked 2026-11-28)
- FunctionGraph on T Cloud Public (TCP) states a maximum execution duration of 259,200s per request and advises asynchronous invocation when the execution takes longer than 90 seconds. (KB-SZFF, V1 docs, checked 2026-11-28)
- The FunctionGraph user guide says non-HTTP (event) functions read their environment variables with context.getUserData('key') and HTTP functions read them from the process environment; the preset variable RUNTIME_USERDATA holds the values passed through environment variables. Code of an event function that reads its settings only from the process environment is outside what the guide describes. (KB-TRNE, V1 docs, checked 2026-12-10)
- The FunctionGraph user guide lists as non-standard libraries built into the Python runtime: dateutil 2.6.0, requests 2.7.0, httplib2 0.10.3, numpy, redis 2.10.5, obsclient 3.0.3 and smnsdk 1.0.1, and says there are no other built-in third-party libraries. Any other library is packed as a ZIP, uploaded as a dependency and added to the function; a requirements.txt inside the code ZIP is not named as a way to get one. (KB-WLIE, V1 docs, checked 2026-12-10)
- FunctionGraph on T Cloud Public (TCP) supports Java 8, 11 and 17 and Go 1.x. C# runs on .NET Core 2.1, 3.1 and 6.0 and PHP versions are 7.3 and 8.3. (KB-YAIG, V1 docs, checked 2026-11-28)
- FunctionGraph on T Cloud Public (TCP) limits the request body of a synchronous invocation to 6 MB and the request body of an asynchronous invocation to 256 KB. (KB-YWQG, V1 docs, checked 2026-11-28)
