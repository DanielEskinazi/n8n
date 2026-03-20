# Smart Bookmark & Read-Later Pipeline

## Overview
A webhook-triggered workflow that captures URLs, extracts and summarizes article content with AI, categorizes it, stores it in a knowledge base, and sends a weekly digest of unread items.

## Trigger
- **Type:** Webhook (POST)
- **Use case:** Called from a browser extension, iOS shortcut, or bookmarklet
- **Payload:** `{ "url": "https://...", "tags": ["optional"] }`

## Workflow Steps
1. **Webhook Trigger** — receives URL and optional tags
2. **HTTP Request** — fetch the full page HTML from the URL
3. **HTML Extract** — parse out the article title, author, publish date, and body text (use CSS selectors or a readability API)
4. **AI Summarize** — send body text to an LLM node:
   - Generate a 2-3 sentence summary
   - Auto-assign 1-3 category tags (tech, business, design, science, etc.)
   - Extract key takeaways as bullet points
5. **Duplicate Check** — query the storage backend for the same URL to avoid duplicates
6. **Save** — write to Notion database / Airtable / Google Sheet:
   - Title, URL, summary, tags, key takeaways, date saved, status (unread)
7. **Respond** — return success confirmation to the webhook caller

### Weekly Digest (separate workflow or sub-workflow)
1. **Schedule Trigger** — Sunday evening
2. **Query** — fetch all items with status "unread" from the past 7 days
3. **Format** — group by category, build HTML digest
4. **Send** — email the digest
5. **Mark as digested** — update status to "digested" (not "read" — user still needs to actually read them)

## Credentials Required
- Notion API key / Airtable API key / Google Sheets OAuth2
- OpenAI or Anthropic API key (for summarization)
- Gmail OAuth2 or SMTP (for digest)

## Error Handling
- If URL fetch fails (404, paywall), save the bookmark with status "fetch-failed" and just store the URL + title from the page metadata
- If AI summarization fails, save without summary, tag as "needs-summary"

## Data Schema (Notion/Airtable)
| Field | Type | Description |
|-------|------|-------------|
| Title | Text | Article title |
| URL | URL | Original link |
| Summary | Text | AI-generated summary |
| Key Takeaways | Text | Bullet-point list |
| Tags | Multi-select | Auto + manual tags |
| Source | Text | Domain name |
| Date Saved | Date | When bookmarked |
| Status | Select | unread / digested / read / archived |

## Configuration Options
- Default tags
- Summary length preference
- Digest frequency (daily/weekly)
- Storage backend choice
- AI model preference
