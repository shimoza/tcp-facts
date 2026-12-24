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
# TCP Facts 2026-12-24: identity

- Microsoft Entra ID: an app registration created through Graph without requiredResourceAccess, used as an OpenID Connect client for TCP console sign-in, showed 'Need admin approval' to a member user and the portal button 'Grant admin consent' was disabled; after a PATCH that added the Microsoft Graph delegated scopes openid, email and profile to requiredResourceAccess the button was active and admin consent for the three scopes made the sign-in pass that screen (2026-12-17). The consent itself was given in the portal. (KB-KVUS, V3 live, checked 2026-12-17)
