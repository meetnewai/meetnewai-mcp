# MeetNewAI MCP Server & Discovery Skill

> Official zero-auth Streamable HTTP MCP server (`io.github.meetnewai/meetnewai-mcp`) and installable `meetnewai-discovery` Agent Skill for **Claude Code, Cursor, Codex, Antigravity, Windsurf, and Cline**.

Connect your coding agent to live AI ecosystem benchmarks from **[MeetNewAI](https://meetnewai.com)**: verified AI tool profiles and pricing, real coding-agent token costs across 123 plans, live free AI API token credits, MCP install configs, and daily/weekly GitHub AI trending leaderboards.

- **Website**: <https://meetnewai.com> ([中文](https://meetnewai.com/zh))
- **Hosted MCP endpoint**: `https://meetnewai.com/api/mcp`
- **MCP directory & guides**: <https://meetnewai.com/mcp>
- **Server card**: <https://meetnewai.com/.well-known/mcp/server-card.json>
- **Hosted SKILL.md**: <https://meetnewai.com/skill.md>
- **llms.txt**: <https://meetnewai.com/llms.txt>
- **OpenAPI 3.1**: <https://meetnewai.com/api/openapi.json>
- **Operator & legal**: [About](https://meetnewai.com/about) · [Terms](https://meetnewai.com/terms) · [Privacy](https://meetnewai.com/privacy)

---

## Quick Start (Zero Auth Required)

### Claude Code

```bash
claude mcp add --transport http meetnewai https://meetnewai.com/api/mcp
```

(Script copy: [`configs/claude-code.sh`](configs/claude-code.sh))

### Cursor

Add to `.cursor/mcp.json` in your repository or `~/.cursor/mcp.json` globally (template: [`configs/cursor-mcp.json`](configs/cursor-mcp.json)):

```json
{
  "mcpServers": {
    "meetnewai": {
      "url": "https://meetnewai.com/api/mcp"
    }
  }
}
```

### Codex, Antigravity, Windsurf, Cline, and other HTTP MCP clients

Use [`configs/generic-mcp.json`](configs/generic-mcp.json):

```json
{
  "mcpServers": {
    "meetnewai": {
      "url": "https://meetnewai.com/api/mcp"
    }
  }
}
```

### Install the `meetnewai-discovery` Skill

```bash
npx skills add meetnewai/meetnewai-mcp --skill meetnewai-discovery
```

Or copy [`skills/meetnewai-discovery/SKILL.md`](skills/meetnewai-discovery/SKILL.md) (synced with <https://meetnewai.com/skill.md>).

---

## Included MCP Tools (7 Live Tools)

- `search_ai_tools`: Search and filter the live AI product directory by keyword, category, pricing model, locale, and page.
- `get_ai_tool`: Fetch full product details, pricing plans, usage limits, features, alternatives, and verified sources by slug.
- `compare_ai_tools`: Compare two AI products side by side across pricing, free tier, platforms, and core features.
- `list_ai_models`: List LLM benchmark scores (AA Intelligence, Coding, Codex Radar IQ) and API token prices.
- `get_github_ai_trending`: Read daily or weekly top GitHub AI repositories ranked by net star gain.
- `get_free_ai_tokens`: List verified free AI API credits and standing free tiers.
- `get_mcp_install_config`: Search official MCP server install configs (Cursor, Claude Desktop, VS Code, Claude Code).
