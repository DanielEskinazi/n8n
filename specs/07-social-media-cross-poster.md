# Social Media Cross-Poster

## Overview
Takes a single piece of content and automatically adapts it for multiple social media platforms using AI, posts to each, and tracks engagement.

## Trigger
- **Type:** Webhook (POST) or RSS feed trigger
- **Payload:** `{ "content": "...", "image_url": "optional", "platforms": ["twitter", "linkedin", "instagram"] }`
- **Alternative trigger:** New blog post via RSS, new Notion page with "ready to publish" status

## Workflow Steps
1. **Trigger** — receive content via webhook or detect new blog post
2. **AI Adapt** — send content to LLM with platform-specific instructions:
   - **Twitter/X:** ≤280 chars, punchy, hashtags, thread if needed
   - **LinkedIn:** Professional tone, 1-3 paragraphs, relevant hashtags, CTA
   - **Instagram:** Casual/engaging caption, emoji-friendly, 20-30 hashtags in a comment
   - **Mastodon:** Similar to Twitter, adjust for audience
   - **Bluesky:** Similar to Twitter, no hashtag emphasis
3. **Split by platform** — route to platform-specific branches
4. **Post to each platform**:
   - Twitter: Twitter API v2
   - LinkedIn: LinkedIn API (with image upload if provided)
   - Instagram: Instagram Graph API (requires Facebook Business account)
5. **Collect post IDs** — store the returned post ID/URL from each platform
6. **Log** — save to Google Sheet: original content, platform versions, post URLs, timestamp
7. **Respond** — return all post URLs to the webhook caller

### Engagement Tracking (separate scheduled workflow)
1. **Schedule Trigger** — daily at 8 PM
2. **Read log sheet** — get posts from the last 7 days
3. **Fetch metrics** per platform: likes, reposts, comments, impressions
4. **Update sheet** — write engagement numbers back
5. **Weekly summary** — every Sunday, email a digest of top-performing posts

## Credentials Required
- OpenAI or Anthropic API key
- Twitter/X OAuth 1.0a or OAuth 2.0
- LinkedIn OAuth2
- Instagram Graph API (via Facebook)
- Google Sheets OAuth2

## Content Adaptation Rules

| Platform | Max Length | Tone | Hashtags | Media |
|----------|-----------|------|----------|-------|
| Twitter/X | 280 chars | Punchy, direct | 2-3 relevant | Image or link card |
| LinkedIn | ~3000 chars | Professional | 3-5 industry | Image or article link |
| Instagram | 2200 chars | Casual, engaging | 20-30 in first comment | Required (image) |
| Mastodon | 500 chars | Conversational | 3-5 | Optional |

## Error Handling
- If one platform fails, continue posting to others (`continueOnFail`)
- If image upload fails, post text-only and flag for manual image addition
- Rate limit handling: queue and retry after cooldown
- If AI adaptation produces content that exceeds platform limits, truncate intelligently

## Configuration Options
- Default platforms (which to post to when not specified)
- Brand voice guidelines (passed to AI as system prompt)
- Posting schedule (immediate vs. queue for optimal times)
- Hashtag preferences per platform
- Image resizing rules per platform
- Approval workflow (optional: send to Slack for approval before posting)
