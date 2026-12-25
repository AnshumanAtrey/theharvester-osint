---
name: theharvester-osint
description: "Use when the user wants to find the subdomains, IP addresses and emails of a domain. Runs the Email & Subdomain Finder - theHarvester OSINT | 69 Sources Apify actor through its MCP server: confirm the inputs, make one run, then fetch and show every row."
---

# Email & Subdomain Finder - theHarvester OSINT | 69 Sources

Find the subdomains, IPs and emails behind any domain: theHarvester in the cloud reads 69 sources (crt.sh, Shodan, Hunter) and marks which are live.

Follow this plan. It is the README prompt, in the user's words:

> Find the subdomains, IP addresses and emails of a domain with theHarvester (anshumanatrey/theharvester-osint).
> 1. Ask me for the domain, and confirm it.
> 2. Run ONE search with only the domain: the default sources are enough. No test runs, no repeats.
> 3. Fetch every result the run returns, not just the first page, and show them all, grouped: live subdomains first, then the others, IP addresses and emails, with the sources of each.

## Using the tool

- The `theharvester-osint` MCP server (`https://mcp.apify.com?tools=anshumanatrey/theharvester-osint`) runs the Apify actor `anshumanatrey/theharvester-osint`. The first call asks the user to sign in to Apify; runs bill to their account.
- A run returns a dataset ID and an item count. Fetch the rows with the dataset tool using a `limit` equal to the item count (page with `offset` past 100). The server suggests 20, but the user pays for every row, so show them all.
- Make one run with every input together; do not start test runs or one run per item.
- Price: $0.003 per result, with no run fee and platform compute included.
- No Apify account yet: https://apify.com/anshumanatrey/theharvester-osint?fpr=free-access (Try for free: $5 of free usage every month, no card).
