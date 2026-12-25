# Email & Subdomain Finder - theHarvester OSINT | 69 Sources

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-246DFF?style=for-the-badge)](https://apify.com/anshumanatrey/theharvester-osint?fpr=free-access) [![Add to Claude](https://img.shields.io/badge/Add%20to-Claude-D97757?style=for-the-badge)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Email%20%26%20Subdomain%20Finder&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Ftheharvester-osint) [![API examples](https://img.shields.io/badge/API-examples-24292F?style=for-the-badge)](examples)

This repo is the public home of the [Email & Subdomain Finder - theHarvester OSINT | 69 Sources](https://apify.com/anshumanatrey/theharvester-osint?fpr=free-access) actor on Apify: its docs, API examples in [`examples/`](examples), MCP setup and issues. The actor runs on Apify; its source code is private.
In Gemini CLI: `gemini extensions install https://github.com/AnshumanAtrey/theharvester-osint` (asks for your Apify API token). Links to apify.com on this page carry a referral code that credits the author.

Email & Subdomain Finder runs theHarvester, the open-source OSINT tool, in the cloud. Enter a domain and get its subdomains, IP addresses, emails, web addresses and network numbers from 69 sources, with every subdomain checked live in DNS. **No install, no server, no API key needed to start.**

Use it for subdomain enumeration, attack surface mapping, bug bounty recon, due diligence or finding company emails, from the Apify Console, the Apify API, Python, n8n, Make or an AI agent, and export the rows as JSON, CSV or Excel. Available as an [Apify Actor](https://apify.com/anshumanatrey/theharvester-osint?fpr=free-access). $0.003 per result, with no run fee; Apify's compute is included in that price.

**⚡ Start in 60 seconds**

**[1] → Get a free Apify account:** [Create account](https://apify.com/anshumanatrey/theharvester-osint?fpr=free-access) (referral link: it credits this actor's author and costs you nothing). $5 of free usage every month, no card.

**[2] → Connect it to your AI**, signed in with that same Apify account.

One click:

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Email%20%26%20Subdomain%20Finder&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Ftheharvester-osint) [![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white)](https://cursor.com/en/install-mcp?name=theharvester-osint&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20%2FdG9vbHM9YW5zaHVtYW5hdHJleS90aGVoYXJ2ZXN0ZXItb3NpbnQifQ%3D%3D) [![Add to LM Studio](https://img.shields.io/badge/Add_to-LM_Studio-4338CA?style=for-the-badge&logo=lmstudio&logoColor=white)](https://lmstudio.ai/install-mcp?name=theharvester-osint&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20%2FdG9vbHM9YW5zaHVtYW5hdHJleS90aGVoYXJ2ZXN0ZXItb3NpbnQifQ%3D%3D) [![Add to Kiro](https://img.shields.io/badge/Add_to-Kiro-7C3AED?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTEyIDIuNWE3LjUgNy41IDAgMCAwLTcuNSA3LjV2MTAuNmwyLjUtMS42IDIuNSAxLjYgMi41LTEuNiAyLjUgMS42IDIuNS0xLjYgMi41IDEuNlYxMEE3LjUgNy41IDAgMCAwIDEyIDIuNXpNOS4zIDExLjVhMS4zIDEuMyAwIDEgMSAwLTIuNiAxLjMgMS4zIDAgMCAxIDAgMi42em01LjQgMGExLjMgMS4zIDAgMSAxIDAtMi42IDEuMyAxLjMgMCAwIDEgMCAyLjZ6IiBmaWxsPSJ3aGl0ZSIvPjwvc3ZnPg%3D%3D&logoColor=white)](https://kiro.dev/launch/mcp/add?name=theharvester-osint&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Ftheharvester-osint%22%7D)

**The whole OSINT kit in one connector:** [Add OSINT Kit to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=OSINT%20Kit&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Fholehe-email-osint%2Canshumanatrey%2Fmaigret-username-search%2Canshumanatrey%2Fghunt-email-osint%2Canshumanatrey%2Fphoneinfoga-phone-osint%2Canshumanatrey%2Fupi-id-osint%2Canshumanatrey%2Ftheharvester-osint): Holehe, Maigret, GHunt, PhoneInfoga, UPI ID OSINT and theHarvester as one set of tools, for an email to accounts to phone to UPI trail. Any other client: `https://mcp.apify.com?tools=anshumanatrey/holehe-email-osint,anshumanatrey/maigret-username-search,anshumanatrey/ghunt-email-osint,anshumanatrey/phoneinfoga-phone-osint,anshumanatrey/upi-id-osint,anshumanatrey/theharvester-osint`

One command:

- ![Claude Code](https://img.shields.io/badge/Claude_Code-1_command-1F1A17?style=for-the-badge&logo=claude&logoColor=D97757) `/plugin install theharvester-osint --marketplace AnshumanAtrey/theharvester-osint` (the tool plus a skill with the plan below), or `claude mcp add --transport http theharvester-osint "https://mcp.apify.com?tools=anshumanatrey/theharvester-osint"`; then run `/mcp` to sign in
- ![Codex](https://img.shields.io/badge/Codex-1_command-111111?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTQgNmw2IDYtNiA2IiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIuNiIgZmlsbD0ibm9uZSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPHBhdGggZD0iTTEyLjUgMThoNy41IiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIuNiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8%2BPC9zdmc%2B&logoColor=white) `codex mcp add theharvester-osint --url "https://mcp.apify.com?tools=anshumanatrey/theharvester-osint"`, then `codex mcp login theharvester-osint`
- ![VS Code](https://img.shields.io/badge/VS_Code-1_command-0078D4?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTE3LjUgMi41IDkgMTAuMyA0LjcgNyAzIDcuOXY4LjJsMS43LjlMOSAxMy43bDguNSA3LjggMy41LTEuN1Y0LjJ6TTUgMTQuOVY5LjFsMyAyLjl6bTEyLjMgMS44TDEyIDEybDUuMy00Ljd6IiBmaWxsPSJ3aGl0ZSIvPjwvc3ZnPg%3D%3D&logoColor=white) `code --add-mcp '{"name":"theharvester-osint","type":"http","url":"https://mcp.apify.com?tools=anshumanatrey/theharvester-osint"}'`, then start it from MCP: List Servers and sign in
- ![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-1_command-1A56DB?style=for-the-badge&logo=googlegemini&logoColor=white) `gemini extensions install https://github.com/AnshumanAtrey/theharvester-osint`

By hand:

- **Claude**, if the button opens Connectors without a form: Add → Add custom connector → paste the URL below → Add → sign in to Apify
- ![ChatGPT](https://img.shields.io/badge/Add_to-ChatGPT-0F0F0F?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTQgNS41QTIuNSAyLjUgMCAwIDEgNi41IDNoMTFBMi41IDIuNSAwIDAgMSAyMCA1LjV2OGEyLjUgMi41IDAgMCAxLTIuNSAyLjVIMTBsLTUgNHYtNC4yQTIuNSAyLjUgMCAwIDEgNCAxMy41eiIgZmlsbD0id2hpdGUiLz48L3N2Zz4%3D&logoColor=white) Plugins → Add → Add custom MCP server → paste the URL below, OAuth → tick "I understand" → Create as a plugin → sign in to Apify (a work account may need its admin to allow custom servers)
- ![Perplexity](https://img.shields.io/badge/Add_to-Perplexity-1A7F8E?style=for-the-badge&logo=perplexity&logoColor=white) Computer → Plugins → Add custom → Import plugin from GitHub → paste `https://github.com/AnshumanAtrey/theharvester-osint` → sign in to Apify
- **Any other AI app:** add a remote MCP server with `https://mcp.apify.com?tools=anshumanatrey/theharvester-osint`
- **Apify AI or Apify's MCP server:** ask for `anshumanatrey/theharvester-osint` by its ID

**[3] → Paste this prompt**:

```text
Find the subdomains, IP addresses and emails of a domain with theHarvester (anshumanatrey/theharvester-osint).
1. Ask me for the domain, and confirm it.
2. Run ONE search with only the domain: the default sources are enough. No test runs, no repeats.
3. Fetch every result the run returns, not just the first page, and show them all, grouped: live subdomains first, then the others, IP addresses and emails, with the sources of each.
```

$0.003 per result, with no run fee and platform compute included.

✅ It is the real theHarvester · ✅ You do not pay for guesses that prove nothing · ✅ Nothing is hidden · ✅ Every row names its sources

| Actor | Users, 30 days | Price | 40 results | 1,000 results |
|---|---|---|---|---|
| onescales/real-subdomain-finder | 10 | $0.20 per run on Free, $0.08 on Starter | $0.20 | $0.20 |
| logiover/subdomain-finder | 4 | $0.005 per result | $0.20 | $5.00 |
| thirdwatch/subdomain-finder | 4 | $0.001 per result | $0.04 | $1.00 |
| andok/subdomain-finder | 3 | $0.001 per result, $0.02 per run | $0.06 | $1.02 |
| This actor | 10 | $0.003 per result | $0.12 | $3.00 |

[Full comparison of 4 actors, and where others are cheaper ↓](#how-does-the-price-compare-with-other-subdomain-finders)

🛠 Something off? [Open an issue](https://apify.com/anshumanatrey/theharvester-osint/issues/open?fpr=free-access) → we reply within hours.

## What does it do?

- **One domain in, one row per finding out**: subdomains with their IP addresses, more IPs, emails, web addresses, network numbers, breaches and people, each with the sources that listed it.
- **Live or not.** Every subdomain is looked up in DNS while the run works, so `resolves` tells you which ones answer right now. Turn on Only live subdomains to get, and pay for, only those.
- **Five free sources by default** (crt.sh, crt.name, HackerTarget, RapidDNS and CertSpotter). We compared them with every source that needs no key on six websites on 2026-12-25: the extra sources added 0 to 4 live subdomains on five websites and 366 on tesla.com, for 2 to 64 times the rows.
- **All 69 sources when you want them**, including Shodan, Censys, VirusTotal, SecurityTrails, GitHub, Hunter.io and Brave Search with your own keys.
- **theHarvester's extra checks**: DNS brute force, deeper levels, takeover risk, exposed endpoints, page screenshots, hidden sites on the IPs found, nearby addresses, network numbers and Shodan details.

## How is it different from other subdomain finders?

- **It is the real theHarvester.** The project's own code (18,000+ GitHub stars), unchanged, at version 5.0.0 from its repository in December 2026, with every option it has.
- **You do not pay for guesses that prove nothing.** Some websites answer to any name you make up. DNS brute force then "finds" about 5,000 subdomains. The run tests for that with names nobody has, and leaves such guesses out of the results. The same goes for exposed endpoints.
- **Nothing is hidden.** What is left out stays in the free `report.jsonl` file, and the run says how many and why.
- **Every row names its sources**, so you can judge a finding or look it up again.
- **It says what did not answer.** Free sources are often busy or down. The summary lists how each one did, so an empty result is never a mystery.

## When should I use it?

- **Security and bug bounty:** map the subdomains and addresses of a target before you test it.
- **Due diligence:** see a company's external footprint before a deal or partnership.
- **Fraud and trust teams:** map the hosts and addresses tied to a suspect website.
- **IT and operations:** find forgotten subdomains of your own domain, and the ones pointing at a service nobody claims any more.
- **Sales and recruiting:** find email addresses at a company, with a key for an email source such as Hunter.io.

## How much does it cost to find the subdomains of a domain?

$0.003 per result, with no run fee and platform compute included.

| Event | Price | When it is charged |
|---|---|---|
| `OSINT Record` | $0.003 | Per row in the results: a subdomain, email, IP, web address, network number or other finding, and the run's one summary row |

On paid Apify plans a row costs $0.0027 on Scale and $0.0024 on Business and above.

| Website, default sources, 2026-12-25 | Rows | Cost |
|---|---|---|
| hackerone.com | 49 | $0.15 |
| itm.edu | 82 | $0.25 |
| apify.com | 145 | $0.44 |
| apify.com, only live subdomains | 87 | $0.26 |
| tesla.com | 1,429 | $4.29 |
| tesla.com, only live subdomains | 549 | $1.65 |

A large company can have thousands of old names. To stay in control, set the run's maximum cost: the run stops there and says how many results are left. Apify's free plan includes $5 of usage every month.

## How does the price compare with other subdomain finders?

Every actor on the Apify Store with "Subdomain Finder" in its title and 3 or more users in the last 30 days on 2026-12-25, ordered by users. Free-plan prices from each listing.

| Actor | Users, 30 days | Price | 40 results | 1,000 results |
|---|---|---|---|---|
| onescales/real-subdomain-finder | 10 | $0.20 per run on Free, $0.08 on Starter | $0.20 | $0.20 |
| This actor | 10 | $0.003 per result | $0.12 | $3.00 |
| logiover/subdomain-finder | 4 | $0.005 per result | $0.20 | $5.00 |
| thirdwatch/subdomain-finder | 4 | $0.001 per result | $0.04 | $1.00 |
| andok/subdomain-finder | 3 | $0.001 per result, $0.02 per run | $0.06 | $1.02 |

Where others are cheaper: thirdwatch and andok charge less per result, and onescales' price per run is lower for large websites. We did not compare what they find; try them on a domain you know.

## Which inputs does it take?

Only the website is needed. Every other field has a working default, so typing just `hackerone.com` gives a full run.

| Field | Default | What it does |
|---|---|---|
| Website to research (`domain`) | required | The website, like hackerone.com. A pasted link, www., email or port is cleaned to the domain. One per run. |
| Where to search (`sources`) | 5 free sources | Source names, or group words: `subdomains`, `emails`, `ips`, `asns`, `urls`, `breaches`, `all`. Names like "crt.sh" work. |
| Only live subdomains (`onlyLive`) | off | Get, and pay for, only the subdomains that answer in DNS right now. |
| Results per source (`limit`) | 500 | How many results to ask each source for; 0 means no limit. |
| Check if live (`resolveHosts`) | on | The DNS check of every subdomain. Turn off to only read the sources. |
| Leave out subdomains (`noHosts`) | off | Only emails, IPs, web addresses and other results. |
| Extra checks (`dnsBrute`, `dnsRecursiveDepth`, `takeOver`, `apiScan`, `screenshot`, `vhost`, `dnsLookup`, `routeviews`, `shodan`) | off | theHarvester's own deeper checks. Each makes the run slower. |
| Your own keys (`hunterApiKey`, `shodanApiKey`, ... , `extraApiKeys`) | blank | For the sources marked "needs key". 45 services are supported. |
| Technical settings (`timeout`, `dnsResolvers`, `proxies`, ...) | theHarvester's defaults | For advanced users. Each field names the theHarvester option it sets. |

**If something in your input is off, the run still works.** "yes", "no" and numbers as text are read, unknown sources and typos in field names are skipped, and each fix is written as a plain note in the log, the status message and the summary row's `inputNotes`. Only an unusable website, or options that contradict each other, stop the run, before anything is charged.

## What does the output look like?

One row per finding. A real subdomain row, from 2026-12-25:

```json
{
  "recordType": "host",
  "domain": "hackerone.com",
  "host": "support.hackerone.com",
  "ip": "162.159.140.147, 172.66.0.145",
  "resolves": true,
  "raw": "support.hackerone.com:162.159.140.147, 172.66.0.145",
  "sources": "certspotter, crt-name, rapiddns",
  "actions": "dns-resolve",
  "timestamp": "2026-12-25T02:54:39.905224+00:00"
}
```

| Column | What it holds |
|---|---|
| Kind of result (`recordType`) | `host`, `email`, `ip`, `url`, `asn`, `person`, `breach`, `shodan`, `takeover`, `summary`, or another theHarvester result under its own name |
| Subdomain (`host`), Live now? (`resolves`), IP address (`ip`) | The subdomain, whether it answers in DNS right now, and the addresses it points to |
| Email address (`email`), Web address (`url`), Network number (`asn`), Person found (`person`), Result (`value`) | The finding, for the other kinds |
| Where from (`sources`) | The sources that listed it |
| Seen by (`actions`) | theHarvester's own checks that saw it, such as `dns-resolve` or `dns-brute` |
| Evidence (`details`), Seen where (`observations`), Shodan details (`shodan`) | What the extra checks found out about it |

The last row is the run summary: totals (`counts`), how each source did (`sourceStatus`) and plain notes (`inputNotes`).

theHarvester's own files are saved unchanged and free in the run's key-value store: its console output (`theharvester-output.txt`), its reports (`report.jsonl`, `report.json`, `report.xml`) and screenshots when turned on.

## How fast is it?

Seven runs with the default sources took 16 to 73 seconds on Apify on 2026-12-25, tesla.com included. The slowest source decides: each of the five gives up after 60 to 90 seconds. DNS brute force adds seconds, page screenshots about 8 seconds each. A run with every extra check on 36 subdomains took a bit over 6 minutes.

If the time limit runs out, everything found so far is still returned, with a note on what did not finish.

## Common questions

### Does it scan the website?

Not by default. The sources are public databases, and the live check only asks public DNS servers whether a name exists. No request goes to the website itself. The extra checks go further: DNS brute force sends about 5,000 DNS lookups, and takeover, endpoints, hidden sites and screenshots connect to the servers. Use those only where you are allowed to test.

### Does it find email addresses?

Some. The five default sources only know subdomains. Pick the group word `emails` to search the email sources. The free ones rarely list company addresses: they gave 2 emails on the six websites we tried on 2026-12-25. Add your own key for a source such as Hunter.io to find more.

### Which sources need an API key?

41 of the 69 need your own key, and are marked "needs key" in the list. 25 need none, and HackerTarget, Mojeek and Windvane work without one and give more with it.

### Why do I get subdomains that are not live?

Certificate logs and DNS archives keep old names. They are useful for a company's history and naming, so they are results, marked `resolves: false`. Turn on Only live subdomains if you do not want them: they then stay in the free `report.jsonl` and are not charged.

### My run found nothing. Why?

Check the spelling, and that it is a real, public website. If the summary says the sources did not answer, run it again in a few minutes: crt.sh in particular is often down. Some websites simply have few public traces; more sources, or your own keys, widen the search.

### Should I pick all sources?

Rarely. `all` adds web archives and search engines that list thousands of old names, and each is a charged result: 3,023 rows on hackerone.com, of which 18 were live subdomains. Turn on Only live subdomains with it.

### How is it different from running theHarvester on my computer?

It is the same tool. Here there is nothing to install or update, a pasted link or email is cleaned to the domain, each finding is one clean row, a run can be scheduled, and it can be called from an API or an AI agent. If you already have it running, you do not need this.

### How do I run it from Python or an AI agent?

Through the Apify API, with your Apify token:

```python
from apify_client import ApifyClient

client = ApifyClient("<YOUR_APIFY_TOKEN>")
run = client.actor("anshumanatrey/theharvester-osint").call(run_input={"domain": "hackerone.com", "onlyLive": True})
for row in client.dataset(run["defaultDatasetId"]).iterate_items():
    if row["recordType"] == "host":
        print(row["host"], row["ip"], row["sources"])
```

AI agents can call it through the Apify MCP server at https://mcp.apify.com, and n8n and Make have Apify nodes.

### Is it legal to use?

By default it reads public information only. Use it for legitimate security, research and business work, follow the privacy laws that apply to you, and run the extra checks only against websites you own or are allowed to test.

## Limitations

- One website per run.
- Free sources limit how much they answer, and some are down for hours. The summary says which ones.
- "Live" means the name answers in DNS. It does not mean a website is there.
- A sign of takeover risk is a lead to check, not proof.
- Page screenshots take about 8 seconds each at 1 GB of memory; more memory makes them faster.
- Deeper levels is very slow: it tries about 5,000 names below every subdomain, one at a time. It stops at a third of the time limit unless you set its own cap.

## Who maintains it?

Built and maintained by **Anshuman Atrey** ([@AnshumanAtrey](https://github.com/AnshumanAtrey)), who publishes a portfolio of OSINT actors on Apify Store. theHarvester itself is made by [laramies and its contributors](https://github.com/laramies/theHarvester). For a feature request or a bug, message [LinkedIn](https://linkedin.com/in/anshumanatrey) (fastest), open an issue on the GitHub repo, or write through [atrey.dev](https://atrey.dev).

## Sibling actors

| Actor | Use case |
|---|---|
| [holehe-email-osint](https://apify.com/anshumanatrey/holehe-email-osint?fpr=free-access) | Email -> registered accounts across 120+ platforms |
| [netintel](https://apify.com/anshumanatrey/netintel?fpr=free-access) | IP or domain -> WHOIS, DNS, location, network and ports in one row |
| [nmap-scanner](https://apify.com/anshumanatrey/nmap-scanner?fpr=free-access) | Host -> open ports, services and versions |
| [domain-history-contact-osint](https://apify.com/anshumanatrey/domain-history-contact-osint?fpr=free-access) | Domain -> previous owner, WHOIS history, archived contacts with source URLs |
| [bug-bounty-finder](https://apify.com/anshumanatrey/bug-bounty-finder?fpr=free-access) | Domain -> its bug bounty program and security.txt |
| [linkedin-harvester](https://apify.com/anshumanatrey/linkedin-harvester?fpr=free-access) | Email -> best-match public LinkedIn profile with a confidence score |

## Documentation

- Apify Store: https://apify.com/anshumanatrey/theharvester-osint?fpr=free-access
- GitHub: https://github.com/AnshumanAtrey/theharvester-osint (docs, API and MCP examples, issues)
- theHarvester: https://github.com/laramies/theHarvester

## Last updated

2026-12-25 (theHarvester 5.0.0)
