# claude-skill-duckduckgo-scraper

A [Claude and agent skill](https://agentskills.io/specification) that scrapes DuckDuckGo search results into structured JSON, powered by the [DuckDuckGo Scraper](https://apify.com/johnvc/DuckDuckGo-Scraper-for-serp-rankings?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Give it a search query and it returns one item per result page: ranked `organic_results` rows with position, title, link, snippet, and favicon (plus a published date where DuckDuckGo shows one), alongside page metadata and pagination info. No DuckDuckGo API key needed. Localize across 42 region and language codes, filter by date, set safe search, and cap pages so the bill stays predictable.

## Install

```bash
npx skills add johnisanerd/claude-skill-duckduckgo-scraper
```

The skill lives in the `apify-duckduckgo-scraper/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [DuckDuckGo Scraper](https://apify.com/johnvc/DuckDuckGo-Scraper-for-serp-rankings?fpr=9n7kx3&fp_sid=skillrepo) (pay per page, MCP-ready)
- Companion skill: [claude-skill-duckduckgo-mcp-serp-research](https://github.com/johnisanerd/claude-skill-duckduckgo-mcp-serp-research)
