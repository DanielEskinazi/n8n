# Daily Briefing Dashboard

## Overview
A scheduled workflow that compiles a personalized morning briefing from multiple data sources and delivers it as a formatted summary.

## Trigger
- **Type:** Cron / Schedule
- **Frequency:** Daily at 7:00 AM (configurable)

## Data Sources
- **Weather:** OpenWeatherMap API (current conditions + forecast for your city)
- **Calendar:** Google Calendar API (today's events and upcoming meetings)
- **GitHub:** GitHub API (unread notifications, PR review requests, issue assignments)
- **News:** RSS feed or news API (top headlines, filtered by topics of interest)
- **Optional:** Todoist/Notion tasks due today, Slack unread mentions

## Workflow Steps
1. **Schedule Trigger** — fires daily at configured time
2. **Parallel data fetch** (split into branches):
   - Branch A: GET weather from OpenWeatherMap
   - Branch B: GET today's Google Calendar events
   - Branch C: GET GitHub notifications (filtered: unread, participating)
   - Branch D: GET news headlines from RSS/API
3. **Merge** — combine all branches into a single item
4. **Format** — use a Code node or template to build a clean HTML/markdown summary
5. **Deliver** — send via email (Gmail/SMTP), Slack DM, or Telegram bot

## Output Format
```
Good morning! Here's your briefing for [date]:

☀️ Weather: 72°F, partly cloudy. High of 78°F.

📅 Calendar (3 events):
  - 9:00 AM — Team standup
  - 11:00 AM — Design review
  - 2:00 PM — 1:1 with manager

🔔 GitHub (2 items):
  - PR review requested: fix/auth-redirect (#234)
  - Issue assigned: Update API docs (#89)

📰 Headlines:
  - [Headline 1]
  - [Headline 2]
```

## Credentials Required
- OpenWeatherMap API key
- Google Calendar OAuth2
- GitHub personal access token or OAuth2
- Gmail OAuth2 (or SMTP, or Slack/Telegram bot token)

## Error Handling
- Each data source branch should use `continueOnFail` so a single API failure doesn't kill the entire briefing
- If a source fails, include a fallback line: "⚠️ [Source] unavailable today"

## Configuration Options
- City for weather
- Calendar IDs to include
- GitHub notification filters (participating, mentions, etc.)
- News topics/RSS feed URLs
- Delivery channel preference
- Timezone
