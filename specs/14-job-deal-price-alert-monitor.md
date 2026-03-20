# Job / Deal / Price Alert Monitor

## Overview
Periodically checks target websites or APIs for matching opportunities (jobs, deals, price drops), uses AI to filter out noise, and alerts only on genuinely relevant matches.

## Trigger
- **Type:** Cron / Schedule
- **Frequency:** Hourly for time-sensitive items (deals, jobs), daily for price tracking

## Use Cases
This is a flexible monitoring template — configure for any of these:
- **Job alerts:** Monitor job boards for roles matching your criteria
- **Deal alerts:** Track deal sites for products you want
- **Price tracking:** Watch specific product pages for price drops
- **Real estate:** Monitor listings matching your criteria
- **Stock/crypto alerts:** Track price thresholds

## Workflow Steps
1. **Schedule Trigger** — fires on configured interval
2. **Fetch listings** — per configured source:
   - **Job boards:** LinkedIn API, Indeed RSS, Hacker News "Who's Hiring" scrape, company career pages
   - **Deals:** RSS feeds from deal sites, API from price comparison tools
   - **Prices:** HTTP request to product pages, extract price via CSS selector or API
   - **Real estate:** Zillow/Redfin API or RSS
3. **Deduplicate** — compare against previously seen items (stored in a sheet/database):
   - Hash each listing by unique identifier (URL, job ID, product SKU)
   - Filter to only new items since last check
4. **AI Filter** — send new items to LLM with your criteria:
   - **Jobs:** "I'm looking for senior backend roles at companies with <500 employees, remote-friendly, using Go or Rust. Not interested in crypto/web3 or agencies."
   - **Deals:** "I want deals on mechanical keyboards, audio equipment, or dev tools. Minimum 30% off. No subscription services."
   - **Prices:** Compare current price against your target price
   - AI returns: match (yes/no), relevance score (1-10), brief explanation
5. **Filter** — only keep items with relevance score ≥ 7
6. **Notify** — for matching items:
   - Push notification via Telegram/Pushover with: title, price/salary, link, AI relevance note
   - Email digest if batch mode
7. **Store** — save all seen items (matched and unmatched) to tracking sheet:
   - Prevents re-alerting on the same item
   - Enables weekly summary of what was scanned

## Alert Format
```
🎯 New Match Found!

📋 Senior Backend Engineer @ Acme Corp
💰 $180k-$220k | Remote
🏢 ~200 employees, Series B
🔗 https://...

AI Note: Strong match — Go-focused team, product company,
remote-first culture mentioned in posting.
Relevance: 9/10
```

## Credentials Required
- OpenAI or Anthropic API key
- Telegram Bot token or Pushover API key
- Google Sheets OAuth2 (tracking)
- Gmail OAuth2 (for digest mode)
- Source-specific API keys as needed

## Error Handling
- If a source is unreachable, skip and try next cycle (don't alert on temporary failures)
- If AI filtering fails, fall back to keyword-based matching
- Rate limit awareness: respect robots.txt and API rate limits
- If the tracking sheet gets too large (>10k rows), archive old entries

## Configuration Options
- Monitoring targets (URLs, APIs, RSS feeds)
- Check frequency per source
- AI filtering criteria (natural language description of what you want)
- Relevance score threshold
- Notification channel
- Batch vs. immediate alerts
- Quiet hours
- Maximum alerts per day (to avoid notification fatigue)
