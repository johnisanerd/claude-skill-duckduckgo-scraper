# Gotchas: DuckDuckGo scraper (johnvc/DuckDuckGo-Scraper-for-serp-rankings)

Cost guardrails, error recovery, and input quirks. The agent reads this on demand when building inputs or when a run fails.

## Cost guardrails

Pricing model: pay per event. Live prices at the time of writing, on the BRONZE tier: a setup fee of about $0.0001 per run, about $0.01 per page of results processed, and about $0.00001 per dataset result. On the FREE tier the same events run about $0.00012 and $0.012. Confirm the live price with:

```bash
apify actors info "johnvc/DuckDuckGo-Scraper-for-serp-rankings" --json \
  --user-agent apify-awesome-skills/apify-duckduckgo-scraper \
  2>/dev/null
```

Estimate before running: cost is roughly the setup fee plus (`max_pages` times the per-page price). One page returns every result type together, so nothing you enable changes the price.

- Default 2-page run: about $0.02.
- 10-page deep read: about $0.10.
- 100 queries at 2 pages each: about $2.
- 1,000 queries at 2 pages each: about $20.

Suggested confirmation thresholds:

- Rough estimate over $5: warn the user.
- Rough estimate over $20: get explicit confirmation before running.
- Always present cost as "around $X", not a guarantee.

Hard rule: `max_pages` `0` means no page limit. Never pass `0` on an unattended or batched run without the user agreeing to an open-ended spend.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| Empty `organic_results` | Query has no results in that region | Broaden the query, or fall back to `localization` `us-en`. |
| Input rejected on `date_filter` | Value did not match the pattern | Use `d`, `w`, `m`, `y`, or exactly `YYYY-MM-DD..YYYY-MM-DD`. |
| Input rejected on `query` | Empty or whitespace-only string | `query` has `minLength` 1 and is the only required field. |
| Fewer pages than requested | DuckDuckGo ran out of results | Expected. Read `pagination_limit_reached` and `pagination_stopped_by_limit`. |
| Positions look wrong across pages | Page sizes are not uniform | First page returned 11 rows, later pages report 50. Use `page_number` plus `results_per_page`, do not multiply by a fixed page size. |

## Actor-specific notes

- Output shape: one dataset item per page, with results in nested arrays on that item. This is not one row per link. Flatten `organic_results` client-side for CSV.
- Verified organic row fields on a live run: `position`, `title`, `link`, `snippet`, `favicon` on every row; `date` and `date_raw` on rows where DuckDuckGo shows a published date. Do not promise a displayed domain field, there is not one.
- `ads`, `knowledge_graph`, `news_results`, `inline_images`, `inline_videos`, and `related_searches` are always present as arrays on the item and were all empty for a plain informational query. Their inner field shapes are not documented here because the live test did not return any rows.
- `safe_search` echoes back as an integer on the item (`-1` for the `moderate` default) while the input `safe` is a string enum. `search_metadata.safe_search_description` gives the readable label.
- `localization` is a single combined region and language code. There is no separate language input, so switching country switches language too.
- `output_file` writes a copy of the results into the run key-value store. The dataset is written either way.
- Cost is per page, not per result, so a query that returns 11 links and one that returns 50 cost the same.

## Batching many queries

The Actor takes one `query` per run. For a keyword list, start one run per keyword and keep `max_pages` at 1 or 2. Budget the setup fee once per run, which is negligible at this price, and let the page fee dominate the estimate.
