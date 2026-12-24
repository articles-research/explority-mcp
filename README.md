# Explority MCP

Connect your AI agent to [Explority AI](https://explority.ai): novel, early-stage therapeutic candidates (in research and
preclinical development) for rare diseases, each with a predicted probability of success in clinical trials and the
papers behind it.

Your agent works in your own Explority account: its searches and memos appear in the webapp, and it spends the same
credits.

- "Find gene therapies for rare neurological diseases with the highest success potential"
- "What is new for Duchenne muscular dystrophy since October?"
- "Open the memo of the best candidate and list the companies working on it"

## Connect

You need an Explority Pro account. Copy your API key in the webapp: account menu → **MCP**
([app.explority.ai/settings/mcp](https://app.explority.ai/settings/mcp)). That page also has a ready prompt that lets
your agent do the rest.

| | |
|---|---|
| Address | `https://app.explority.ai/mcp` |
| Transport | Streamable HTTP |
| Header | `Authorization: Bearer <your API key>` |

Keep the key out of shared files and version control. Where a client can read it from an environment variable, the steps
below use `EXPLORITY_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http explority https://app.explority.ai/mcp \
  --header "Authorization: Bearer <your API key>"
```

`claude mcp list` then shows `explority` as connected. For a project that others share, keep the key in the environment
and put this in `.mcp.json`:

```json
{
  "mcpServers": {
    "explority": {
      "type": "http",
      "url": "https://app.explority.ai/mcp",
      "headers": { "Authorization": "Bearer ${EXPLORITY_API_KEY}" }
    }
  }
}
```

### Codex

```bash
export EXPLORITY_API_KEY="<your API key>"
codex mcp add explority --url https://app.explority.ai/mcp --bearer-token-env-var EXPLORITY_API_KEY
```

or in `~/.codex/config.toml`:

```toml
[mcp_servers.explority]
url = "https://app.explority.ai/mcp"
bearer_token_env_var = "EXPLORITY_API_KEY"
```

### Cursor

`~/.cursor/mcp.json`, or `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "explority": {
      "url": "https://app.explority.ai/mcp",
      "headers": { "Authorization": "Bearer ${env:EXPLORITY_API_KEY}" }
    }
  }
}
```

### Antigravity

`~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "explority": {
      "serverUrl": "https://app.explority.ai/mcp",
      "headers": { "Authorization": "Bearer <your API key>" }
    }
  }
}
```

### VS Code (GitHub Copilot)

`~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "explority": {
      "type": "http",
      "url": "https://app.explority.ai/mcp",
      "headers": { "Authorization": "Bearer ${EXPLORITY_API_KEY}" }
    }
  }
}
```

### Gemini CLI

```bash
gemini mcp add --transport http --scope user \
  --header "Authorization: Bearer <your API key>" explority https://app.explority.ai/mcp
```

### Claude on the web, desktop and mobile

Add a custom connector with the address `https://app.explority.ai/mcp`, choose "API key" as the sign-in, and send it as
"Authorization: Bearer".

### Any other client

Any MCP client that speaks Streamable HTTP and can send a header works. There is no OAuth. The server supports the
protocol revisions 2026-07-28, 2025-11-25, 2025-06-18, 2025-03-26 and 2024-11-05.

## Tools

| Tool | What it does | Cost |
|---|---|---|
| `explore_diseases` | The landscape of candidates by disease area and modality; finds a disease by name | free |
| `get_disease` | Profile of a disease: candidates by modality, prevalence, orphan designations and approvals | free |
| `start_search` | Searches candidates for a request in plain English, or for one disease | per candidate found |
| `get_search` | Status and results of a search, best candidates first; can wait for them | free |
| `continue_search` | Reveals held candidates, then checks the next ones of the ranked list | per candidate found |
| `list_searches` | Your recent searches | free |
| `open_memo` | The research memo of a candidate: summary with citations, papers, companies, disease landscape | free |
| `get_monitoring` | New candidates and new papers from your weekly monitoring | free |
| `get_updates` | New papers, orphan designations, trial changes and approvals for any disease | free |
| `get_account` | Plan, credits left, use through MCP this month | free |

## Credits

A candidate that a search finds costs 10 credits when it is outperforming (probability of success of 1.0 or more) and 1
credit otherwise, as in the webapp. `max_credits` is the most one `start_search` or `continue_search` may spend, 50
unless your agent sets it. What the limit held back stays held until you or your agent reveal it. Asking for the same
search again costs nothing.

## Reading the scores

- `probability_of_success` is a multiple of the average preclinical success rate across rare diseases, forecast by the
  Explority AI model: 1.0 is average, 1.0 or more is outperforming.
- `novelty` and `unmet_need` go from 0 to 10.
- `class`: *first-in-class* is the first approach of its modality for the disease, *next-in-class* a later one.

[How Explority AI is trained](https://explority.ai/journal/all/how-explority-ai-is-trained)

## Limits and messages

- 60 calls a minute, and 30 new memos an hour. Stored memos always open.
- `Invalid API key`: the key was mistyped, or replaced on the MCP page. Copy the current one.
- `MCP access requires an active Explority Pro subscription`: renew at
  [app.explority.ai/subscription](https://app.explority.ai/subscription).
- "New searches through MCP are paused until next month": searches in the webapp still run.

If a key may have leaked, press **Rotate** on the MCP page: the old key stops at once.
