---
name: theharvester-osint
description: "Use when the user wants to find the emails, subdomains and hosts of a domain. Runs the Email & Subdomain Finder - theHarvester OSINT | 54 Sources Apify actor through its MCP server: confirm the inputs, make one run, then fetch and show every row."
---

# Email & Subdomain Finder - theHarvester OSINT | 54 Sources

Find the emails and subdomains behind any domain: cloud theHarvester reads 54+ sources (crt.sh, Shodan, Hunter) for emails, hosts, IPs and ASNs.

Follow this plan. It is the README prompt, in the user's words:

> Find the emails, subdomains and hosts of a domain with theHarvester (anshumanatrey/theharvester-osint).
> 1. Ask me for the domain, and confirm it.
> 2. Run ONE search on all sources. No test runs, no repeats.
> 3. Fetch every result the run returns, not just the first page, and show them all, grouped: emails, subdomains, hosts and IP addresses, with the source of each.

## Using the tool

- The `theharvester-osint` MCP server (`https://mcp.apify.com?tools=anshumanatrey/theharvester-osint`) runs the Apify actor `anshumanatrey/theharvester-osint`. The first call asks the user to sign in to Apify; runs bill to their account.
- A run returns a dataset ID and an item count. Fetch the rows with the dataset tool using a `limit` equal to the item count (page with `offset` past 100). The server suggests 20, but the user pays for every row, so show them all.
- Make one run with every input together; do not start test runs or one run per item.
- No Apify account yet: https://apify.com/anshumanatrey/theharvester-osint?fpr=free-access (Try for free: $5 of free usage every month, no card).
