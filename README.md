# Explority MCP

<img width="1328" height="800" alt="Explority MCP" src="https://github.com/user-attachments/assets/be421da8-5d84-43ec-b15f-8250c898333c" />

---

Explority AI MCP sources novel, early-stage therapeutic candidates (in research and preclinical development) across **5,846 rare diseases**, using published research to predict each candidate's probability of success in clinical trials. Connect it to Claude Code, Claude Desktop, Codex, Cursor, Antigravity or any other MCP client and ask, for example:

- "Find novel gene therapies in oncology with the highest potential for success in clinical trials"
- "Search for investigational first-in-class drugs for hypophosphatasia and Pompe disease"
- "Show emerging early-stage therapies targeting VEGFR3"
- "Find repurposing opportunities for anti-CD38 antibodies across rare immunological diseases with the highest potential for success"

## Contents

- [Get an API key](#get-an-api-key)
- [Connect](#connect)
- [Tools](#tools)
- [Credits and limits](#credits-and-limits)
- [Data coverage](#data-coverage)

## Get an API key

MCP is included in the Explority AI **Pro** plan. Open the [MCP page](https://app.explority.ai/settings/mcp) (webapp → account menu → **MCP**). That page has:

- your API key (`explority_...`)
- a ready-made prompt to give your AI agent, so that it installs the server itself

Keep the key out of shared files and version control. If it may have leaked, press **Rotate** on the MCP page: the old key stops working at once.

## Connect

Server: `https://app.explority.ai/mcp` (Streamable HTTP). Authentication: `Authorization: Bearer <API key>`.

In the examples below, replace `explority_YOUR_KEY` with your API key.

### Claude Code

```bash
claude mcp add --transport http explority https://app.explority.ai/mcp \
  --header "Authorization: Bearer explority_YOUR_KEY"
```

### Claude Desktop

Add to `claude_desktop_config.json` (Settings → Developer → Edit Config). It needs Node.js 20.18.1 or newer for `npx`. Quit and reopen Claude Desktop afterwards.

```json
{
  "mcpServers": {
    "explority": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://app.explority.ai/mcp", "--header", "Authorization:${EXPLORITY_AUTH}", "--no-oauth"],
      "env": { "EXPLORITY_AUTH": "Bearer explority_YOUR_KEY" }
    }
  }
}
```

Without Node.js, and for Claude on the web and on mobile, add a custom connector instead: open [claude.ai/customize/connectors](https://claude.ai/customize/connectors) → **Add custom connector**, enter `https://app.explority.ai/mcp`, choose **API key** as the sign-in method, enter the key alone and send it as **Authorization: Bearer**. On Team and Enterprise plans an owner adds the connector, and everyone who uses it shares that key and its credits.

### Codex

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.explority]
url = "https://app.explority.ai/mcp"
bearer_token_env_var = "EXPLORITY_API_KEY"
```

Then set `EXPLORITY_API_KEY=explority_YOUR_KEY` in the environment Codex runs in.

### Cursor (now Grok Build)

Add to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "explority": {
      "url": "https://app.explority.ai/mcp",
      "headers": { "Authorization": "Bearer explority_YOUR_KEY" }
    }
  }
}
```

In a project file that you share, write `Bearer ${env:EXPLORITY_API_KEY}` instead of the key, and set that variable in your environment.

### Antigravity

Open MCP Servers → Manage MCP Servers → View raw config (`~/.gemini/config/mcp_config.json`) and add:

```json
{
  "mcpServers": {
    "explority": {
      "serverUrl": "https://app.explority.ai/mcp",
      "headers": { "Authorization": "Bearer explority_YOUR_KEY" }
    }
  }
}
```

### Other clients

Any client that supports remote MCP servers over Streamable HTTP and can send a request header works. Use the server URL above and send the API key as a bearer token; there is no OAuth sign-in. For clients that only run local (stdio) servers, use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) as in the Claude Desktop example.

After connecting, ask your agent to list the Explority tools to check the connection.

## Tools

| Tool | What it does | Cost |
| --- | --- | --- |
| `explore_diseases` | Rare disease landscape: filter by disease area, modality or name; totals and matching diseases | Free |
| `get_disease` | One disease: synonyms, areas, prevalence, description, candidates per modality, orphan designations | Free |
| `start_search` | Start a search from a plain-English request or a disease id | Credits per found candidate |
| `get_search` | Status and candidates of a search (scores, class, stage, idea, papers, companies) | Free |
| `continue_search` | Reveal held candidates (found, but over your spending limit) and check the next ones | Credits per found candidate |
| `list_searches` | Your previous searches | Free |
| `open_memo` | Research memo: cited summary, ranked papers, companies, disease overview, designations | Free |
| `get_monitoring` | New candidates and new papers from your weekly monitoring | Free |
| `get_updates` | New papers, orphan designations, clinical trial changes and approvals for any disease | Free |
| `get_account` | Plan, credit balance, MCP usage and memo quota | Free |

**Scores.** `probability_of_success` is a multiple of the average preclinical success rate across rare diseases: 1.0 is average, and 1.0 or higher means outperforming. `novelty` and `unmet_need` are scored from 0 to 10. A *first-in-class* candidate is the first therapeutic approach of its modality for the disease; a *next-in-class* candidate is the second or a later one.

**Modalities:** small molecules, antibodies, proteins, cell therapies, gene therapies, oligonucleotides, gene editing enzymes, vaccines.

**Disease counts by category** (a disease can be in several): genetic (3,956), developmental (2,249), neurological (1,943), transplant-related (917), oncological (718), ophthalmic (703), skin (696), metabolic (662), bone (600), endocrine (441), hematological (367), renal (296), otorhinolaryngological (291), rheumatologic (238), immunological (225), circulatory system (216), gynecological (215), respiratory (211), cardiac malformations (203), gastroenterological (174), infectious (173), maxillofacial (166), abdominal surgical (150), hepatic (136), urogenital (136), cardiac (129), infertility (102), pediatric rheumatologic (87), surgical thoracic (82), odontological (78), disorders due to toxic effects (49), teratologic (30), allergic (18).

## Credits and limits

MCP uses the same credits as the Explority AI webapp.

- Running a search, opening memos, and reading monitoring and updates are free.
- Each found candidate costs **10 credits** if outperforming, **1 credit** otherwise. Found candidates are charged in ranked order: closest matches first, then by success potential.
- `start_search` and `continue_search` take `max_credits` (default 50), so one call never spends more than that. What does not fit stays held until `continue_search`, or you in the webapp, reveal it. Asking for the same search again returns its results at no cost.
- New memos: up to 30 per hour. A memo built in the last 28 days reopens instantly, without limit, until a data update or new papers make it out of date.
- Requests: up to 60 per minute.

Searches started by an agent appear in the webapp with an **MCP** tag. Credits used through MCP are shown on the MCP page.

If your agent reports an error:

- `Invalid API key`: the key was mistyped or replaced. Copy the current one from the MCP page.
- `MCP access requires an active Explority Pro subscription`: renew it on the [Subscription page](https://app.explority.ai/subscription).
- `New searches through MCP are paused until next month`: this month's limit for searches by agents is reached. Searches in the webapp still run.

## Data coverage

Data release of December 11, 2026:

| Dataset | Value |
| --- | ---: |
| Rare diseases covered | 5,846 |
| First-in-class candidates | ~14,700 |
| Next-in-class candidates | ~65,300 |
| Candidates with above-average success potential | top 8.4% |
| Articles processed monthly | ~50,000 |
| Update frequency | About monthly |

Browse the drug discovery landscapes for rare diseases at [explority.ai/diseases](https://explority.ai/diseases/). To learn how the forecasts are made, [read the full article](https://explority.ai/journal/all/how-explority-ai-is-trained).
