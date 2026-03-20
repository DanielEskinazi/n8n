# Workflow Health Monitor

## Overview
A meta-workflow that monitors your n8n instance itself — tracking workflow execution health, flagging failures, identifying unused workflows, and providing an operational dashboard.

## Trigger
- **Type:** Cron / Schedule
- **Frequency:** Daily at 8:00 AM

## Workflow Steps
1. **Schedule Trigger** — fires daily
2. **List all workflows** — n8n API: `GET /api/v1/workflows`
3. **Fetch recent executions** — n8n API: `GET /api/v1/executions?limit=200` (last 24h)
4. **Analyze health** — Code node to compute per workflow:
   - Total executions in last 24h / 7d / 30d
   - Success rate (% of executions that completed without error)
   - Average execution time
   - Last execution timestamp
   - Status: active but never triggered, active and healthy, active with failures, inactive
5. **Identify issues**:
   - **High failure rate:** workflows with <80% success rate in last 7 days
   - **Stale workflows:** active workflows with no executions in 30+ days
   - **Zombie workflows:** inactive workflows that haven't been touched in 90+ days
   - **Performance outliers:** workflows with execution time trending upward
   - **Error patterns:** group failures by error message to find systemic issues
6. **Generate report** — format into a health dashboard:
   ```
   📊 n8n Health Report — March 19, 2026

   ✅ Healthy: 12 workflows running normally
   ⚠️ Degraded: 2 workflows with high failure rates
   💤 Stale: 3 active workflows with no recent executions
   🪦 Zombie: 1 inactive workflow (untouched 90+ days)

   ⚠️ Issues:
   1. "Lead Nurturing System" — 45% failure rate (18/40 failed)
      Most common error: "API rate limit exceeded"
   2. "GitHub Monitor" — 72% failure rate (7/25 failed)
      Most common error: "401 Unauthorized"

   💤 Stale (active but no executions in 30+ days):
   - "Old Data Sync" (last run: Feb 1)
   - "Test Workflow" (last run: Jan 15)
   ```
7. **Notify** — send report via email or Slack
8. **Auto-remediate** (optional):
   - Deactivate zombie workflows (with notification)
   - Restart failed executions for transient errors
9. **Track trends** — append daily metrics to a sheet for week-over-week comparison

## Credentials Required
- n8n API key (configured in the instance itself)
- Slack Bot token or Gmail OAuth2
- Google Sheets OAuth2 (optional, for trend tracking)

## Error Handling
- If n8n API is unreachable, this is itself a critical alert — send via backup channel
- Don't auto-deactivate workflows without confirmation (or make it opt-in per workflow via tags)

## Configuration Options
- Health thresholds:
  - Failure rate warning: >20%
  - Failure rate critical: >50%
  - Stale threshold: 30 days
  - Zombie threshold: 90 days
- Auto-remediation enabled (yes/no)
- Report recipients
- Workflows to exclude from monitoring (by tag or ID)
- Trend tracking enabled
- Alert on individual execution failures (real-time) vs. daily summary only
