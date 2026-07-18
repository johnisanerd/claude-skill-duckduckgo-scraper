# Actor index: DuckDuckGo scraper

The primary Actor for this skill, plus the Actors worth chaining for adjacent search intents. The agent reads this after `SKILL.md` to pick the right Actor for a specific user intent.

| Platform | User intent | Actor ID | Tier | Notes |
|----------|-------------|----------|------|-------|
| DuckDuckGo | Scrape a DuckDuckGo SERP into JSON | `johnvc/DuckDuckGo-Scraper-for-serp-rankings` | community | Pay per run setup plus per page. Inputs: `query` (required), `localization`, `safe`, `date_filter`, `max_pages`, `output_file`. One dataset item per page with nested result arrays. |

## Chain with adjacent Actors

| User intent | Actor ID | Notes |
|-------------|----------|-------|
| Check where a domain ranks on DuckDuckGo | `johnvc/DuckDuckGo-Scraper-for-serp-rankings` | Same Actor, different workflow. See the companion DuckDuckGo MCP SERP research skill. |
| Russian-market SERP data | `johnvc/Scrape-Yandex` | Yandex organic, ads, knowledge graph, inline media. |
| Chinese SERP data | `johnvc/Baidu-Search-Scraper` | Baidu equivalent. |
| Korean SERP data | `johnvc/naver-search-api` | Web, news, image, video, shopping verticals. |
| News coverage rather than web results | `johnvc/GoogleNewsAPI` | Article-level feed with publication metadata. |

## How to extend

1. Search candidates: `apify actors search "duckduckgo" --json --limit 20 --user-agent apify-awesome-skills/apify-duckduckgo-scraper 2>/dev/null`
2. Fetch the input schema: `apify actors info "johnvc/DuckDuckGo-Scraper-for-serp-rankings" --input --json --user-agent apify-awesome-skills/apify-duckduckgo-scraper 2>/dev/null`
3. Add a row above with the user intent that should trigger it.

Note: `Tier` here is `community` because these are third-party Actors published by John Cole on the Apify Store, not Apify-maintained Actors.
