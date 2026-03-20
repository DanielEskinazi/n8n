# Knowledge Base Auto-Updater

## Overview
Captures knowledge shared in team chat (Slack/Discord) tagged with a specific marker, uses AI to extract and structure the insight, checks for duplicates, and adds it to a searchable knowledge base.

## Trigger
- **Type:** Slack event trigger or Discord webhook
- **Filter:** Messages containing a specific tag/emoji reaction:
  - Slack: messages with `:brain:` reaction or tagged `#til` / `#knowledge`
  - Discord: messages in a `#til` channel or with a specific role ping

## Workflow Steps
1. **Trigger** — detect tagged message in Slack/Discord
2. **Fetch full context** — if the message is in a thread, fetch the entire thread for context
3. **AI Extract** — send message (+ thread context) to LLM:
   - **Title:** concise title for the knowledge entry
   - **Insight:** clean, structured version of the knowledge (not just the raw chat message)
   - **Category:** engineering, product, process, tooling, debugging, architecture, etc.
   - **Tags:** 2-5 relevant keywords
   - **Source context:** who shared it, when, link to original message
4. **Duplicate check** — search the knowledge base for similar titles or matching tags:
   - If likely duplicate found, append as a "related note" to the existing entry instead of creating new
5. **Save to knowledge base** — create entry in Notion database / Confluence / GitBook:
   - Title, insight body, category, tags, source link, date added, contributor
6. **Confirm** — reply in the Slack/Discord thread:
   - "Added to knowledge base: [Title](link) — tagged under {category}"
   - If duplicate: "Merged with existing entry: [Title](link)"

## Knowledge Base Schema (Notion)
| Property | Type | Description |
|----------|------|-------------|
| Title | Title | Entry name |
| Insight | Rich text | Structured knowledge content |
| Category | Select | engineering, product, process, etc. |
| Tags | Multi-select | Searchable keywords |
| Contributor | Person/Text | Who shared the original insight |
| Source Link | URL | Link to Slack/Discord message |
| Date Added | Date | When it was captured |
| Related Entries | Relation | Links to related knowledge |
| Status | Select | active, outdated, archived |

## Credentials Required
- Slack Bot token (or Discord Bot token)
- OpenAI or Anthropic API key
- Notion API key (or Confluence/GitBook API)

## Error Handling
- If the message is too short or unclear for AI extraction, reply asking for more context
- If knowledge base write fails, DM the contributor with the extracted content so it's not lost
- If duplicate detection is uncertain (similarity score 50-80%), save as new but flag for manual review

## Configuration Options
- Trigger mechanism (emoji reaction, hashtag, channel)
- Knowledge base platform
- Category taxonomy
- Duplicate sensitivity threshold
- Auto-archive entries older than N months with no views
- Confirmation message format
- Allowed channels/servers
