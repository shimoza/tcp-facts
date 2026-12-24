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
# TCP Facts 2026-12-24: smg

- To use Secure Mail Gateway (SMG) of T Cloud Public (TCP) the customer sets the smarthost otc-de-out.mms.t-systems-service.com in the mail server or application and authenticates with a username that the support provides on request. The limit of 100 mails per minute is not active by default; when it is active and exceeded the sender gets 451 Ratelimit reached. (KB-2ZCC, V1 docs, checked 2026-12-23)
- Secure Mail Gateway (SMG) of T Cloud Public (TCP) checks every outgoing mail for spam and routes by the result: unremarkable mail leaves through the Good Gateways, mail classified as spam leaves through a separate Bad Gateway (otc-de-mta03.mms.t-systems-service.com), which may be on blacklists. Mail with a virus is rejected and the sender gets a non-delivery report. A bounce from the Bad Gateway means the customer's mail was rated as spam. (KB-DHLL, V1 docs, checked 2026-12-23)
- Secure Mail Gateway (SMG) of T Cloud Public (TCP) handles outgoing mail only: virus scanning takes place outbound only and the guide refers customers who need incoming mail to a separate managed product outside TCP. The guide gives no delivery guarantee in time. (KB-DYLW, V1 docs, checked 2026-12-23)
- Secure Mail Gateway (SMG) of T Cloud Public (TCP) discards mail whose sender domain is not a valid public domain: the domain needs a public MX record or at least a public A record, otherwise the gateway answers 550 Sender Domain must resolve. The guide advises an MX record that points to a server able to take replies and non-delivery reports or a reply-to header to an existing mailbox. (KB-OOW4, V1 docs, checked 2026-12-23)
