# CI/CD Failure Alerter & Auto-Triager

## Overview
Catches CI/CD pipeline failures via webhook, uses AI to categorize the failure type, creates a GitHub issue with context, and notifies the team with appropriate severity.

## Trigger
- **Type:** Webhook (POST)
- **Source:** GitHub Actions workflow `on: failure` callback, GitLab CI webhook, or any CI system webhook

## Webhook Payload (expected)
```json
{
  "repo": "org/repo-name",
  "branch": "feature/xyz",
  "commit_sha": "abc123",
  "author": "username",
  "workflow": "CI Pipeline",
  "job": "test-unit",
  "status": "failure",
  "logs_url": "https://github.com/...",
  "run_id": 12345
}
```

## Workflow Steps
1. **Webhook Trigger** — receive failure notification
2. **Fetch logs** — GitHub API: download the failed job's log output (last 200 lines)
3. **AI Triage** — send logs + context to LLM with prompt:
   - Classify failure type: `flaky-test`, `dependency-issue`, `build-error`, `real-bug`, `infra/timeout`, `config-error`
   - Extract the relevant error message/stack trace
   - Suggest likely fix (1-2 sentences)
   - Assign severity: `critical` (main branch, real bug), `high` (PR, real bug), `medium` (dependency/config), `low` (flaky test)
4. **Check for duplicates** — search open GitHub issues for similar error signatures
5. **Create GitHub Issue** (if no duplicate):
   - Title: `[CI Failure] {category}: {short error description}`
   - Body: repo, branch, commit, author, error excerpt, AI analysis, link to logs
   - Labels: `ci-failure`, category label, severity label
   - Assign to commit author
6. **Notify** — Slack/Discord message:
   - Critical/High: post to #engineering with @channel
   - Medium: post to #ci-alerts
   - Low (flaky): post to #flaky-tests, no ping
7. **Log** — append to a tracking sheet for failure-rate metrics

## Credentials Required
- GitHub personal access token (repo scope + actions read)
- OpenAI or Anthropic API key
- Slack Bot token (or Discord webhook)
- Google Sheets OAuth2 (optional, for tracking)

## Error Handling
- If log fetch fails, create issue with "logs unavailable" note and link to the CI run
- If AI triage fails, default to severity "high" and category "unknown"
- Rate limit: if more than 5 failures in 10 minutes from the same repo, batch them into a single alert

## Configuration Options
- Repos to monitor
- Slack channels per severity
- Whether to auto-assign issues to commit author
- Flaky test threshold (N failures of same test in M days → auto-label as flaky)
- Issue template customization
