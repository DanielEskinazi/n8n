# Customer Feedback Aggregator

## Overview
Collects customer feedback from multiple sources, runs AI sentiment analysis and categorization, routes to the appropriate team, and generates weekly trend reports.

## Triggers (multiple entry points)
- **Typeform/Google Forms:** Webhook on new submission
- **Intercom:** Webhook on new conversation or message
- **App Store Reviews:** Cron-based polling (daily) via App Store Connect API / Google Play Developer API
- **Support Tickets:** Webhook from Zendesk/Freshdesk on ticket creation
- **Social Mentions:** Webhook or polling from Twitter/Reddit mentions

## Workflow Steps
1. **Trigger** — receive feedback from any source
2. **Normalize** — Code node to transform each source into a unified schema:
   ```json
   {
     "source": "typeform|intercom|appstore|zendesk|twitter",
     "text": "the actual feedback",
     "author": "user identifier",
     "timestamp": "ISO date",
     "metadata": { "rating": 3, "ticket_id": "...", "platform": "ios" }
   }
   ```
3. **AI Analysis** — send to LLM:
   - **Sentiment:** positive, neutral, negative (with score 0-1)
   - **Category:** bug-report, feature-request, praise, complaint, question, churn-risk
   - **Priority:** low, medium, high, urgent
   - **Product area:** onboarding, billing, performance, UI, API, mobile, etc.
   - **Summary:** 1-sentence distillation
4. **Route by category**:
   - Bug reports → #bugs Slack channel + create GitHub issue
   - Feature requests → Notion feature request database
   - Churn risk → #customer-success Slack channel (urgent)
   - Praise → #wins Slack channel
   - Questions → route back to support team
5. **Store** — append all feedback to a central database (Airtable/Notion/Postgres)
6. **Alert on urgent** — if sentiment is very negative AND priority is urgent, DM the product lead

### Weekly Trends Report
1. **Schedule Trigger** — Monday 9 AM
2. **Query** — pull all feedback from the past 7 days
3. **Aggregate** — Code node:
   - Sentiment distribution (% positive/neutral/negative)
   - Top categories by volume
   - Trending topics (new issues appearing frequently)
   - NPS-style score from ratings
   - Week-over-week comparison
4. **Format** — HTML report with charts (or structured text)
5. **Send** — email to product team + post to #product-insights

## Credentials Required
- Typeform API key (or webhook)
- Intercom API token
- App Store Connect API key / Google Play API
- Zendesk API token (or webhook)
- OpenAI or Anthropic API key
- Slack Bot token
- Notion API key / Airtable API key
- GitHub personal access token
- Gmail OAuth2

## Error Handling
- If AI analysis fails, store feedback with `category: "unclassified"` and flag for manual review
- Deduplication: check for same author + similar text within 24h window
- If a routing destination fails (e.g., Slack is down), queue and retry

## Configuration Options
- Enabled sources
- Category-to-channel routing rules
- Urgency thresholds for direct alerts
- Product area taxonomy
- Weekly report recipients
- Deduplication sensitivity
