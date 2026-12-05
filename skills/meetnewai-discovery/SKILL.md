---
name: meetnewai-discovery
description: Query MeetNewAI for AI tool pricing, verified features, side-by-side comparisons, LLM benchmarks, subscription token costs, and trending GitHub AI repositories via Markdown twins, REST JSON, or MCP.
---

# MeetNewAI Agent Discovery & Usage Guide

MeetNewAI (`https://meetnewai.com`) is a bilingual (English at `/`, Simplified Chinese at `/zh`) directory of AI tools, browser-playable AI games, MCP servers, agent skills, LLM API pricing benchmarks, and trending GitHub AI repositories.

## 1. Clean Markdown Twins

Append `.md` to any public HTML URL or send `Accept: text/markdown` to retrieve clean, citation-ready Markdown with canonical URLs and source dates:

- Product profile: `https://meetnewai.com/products/{slug}.md` (example: `https://meetnewai.com/products/cursor.md`)
- Tool comparison: `https://meetnewai.com/compare/{slug-a}-vs-{slug-b}.md`
- Category directory: `https://meetnewai.com/categories/{slug}.md`
- Tool catalog overview: `https://meetnewai.com/tools.md`
- LLM benchmarks & official API pricing: `https://meetnewai.com/models.md`, `https://meetnewai.com/models/pricing.md`, `https://meetnewai.com/models/real-prices.md`, `https://meetnewai.com/models/coding-agents.md`
- Free API credits: `https://meetnewai.com/free-tokens.md`
- GitHub AI leaderboard: `https://meetnewai.com/github-ai.md`
- Site index files: `https://meetnewai.com/llms.txt` and `https://meetnewai.com/llms-full.txt`

## 2. Public REST JSON Endpoints

- OpenAPI 3.1 specification: `GET https://meetnewai.com/api/openapi.json`
- Sampled products: `GET https://meetnewai.com/api/v1/products?limit=5` (`limit` 1..20)
- LLM benchmark & pricing summary: `GET https://meetnewai.com/api/v1/models`
- GitHub AI daily & weekly boards: `GET https://meetnewai.com/api/v1/github-ai.json`
- Editorial tools feed: `GET https://meetnewai.com/api/tools.json`
- Upstream dataset freshness: `GET https://meetnewai.com/api/v1/freshness`

## 3. Stateless Streamable HTTP MCP (`/api/mcp`)

Connect directly with anonymous Streamable HTTP JSON-RPC 2.0 requests to `POST https://meetnewai.com/api/mcp`:

- `search_ai_tools`: Search and filter the live AI product directory by keyword, category, pricing model, locale, and page.
- `get_ai_tool`: Fetch full product details, pricing plans, usage limits, features, community feedback, recent pricing changes, store ratings, linked MCP server, sources, and alternatives by slug.
- `compare_ai_tools`: Compare two AI products side by side across pricing, free tier, platforms, and core features.
- `list_ai_models`: List LLM benchmark scores (AA Intelligence, Coding, Codex Radar IQ) and API token prices, with optional vendor filter.
- `get_github_ai_trending`: Read daily or weekly top GitHub AI repositories ranked by net star gain.
- `get_free_ai_tokens`: List verified free AI API credits and standing free tiers, with optional provider, region, kind, and locale filters.
- `get_mcp_install_config`: Search official MCP server install configs (Cursor, Claude Desktop, VS Code, Claude Code) by slug or keyword.

## 4. Access Policy & Citation Rules

- Public reads are anonymous and free; omit `Authorization` and `Cookie` headers on public requests to keep edge caching active.
- Respect `HTTP 429` `Retry-After` headers on rate-limited API and MCP routes.
- Preserve the `Canonical URL` and upstream attribution (Niche catalog, Vaneform traffic board, EarlyLore historical snapshot CC BY 4.0, `real-api-pricing` MIT, and Codex Radar) when citing facts.
