# PR Review Reminder Bot

## Overview
Monitors open pull requests and nudges reviewers who haven't responded within a configurable timeframe, with escalating reminders.

## Trigger
- **Type:** Cron / Schedule
- **Frequency:** Every 4 hours during business hours (9 AM - 6 PM, weekdays only)

## Workflow Steps
1. **Schedule Trigger** — fires every 4 hours on weekdays
2. **Fetch open PRs** — GitHub API: `GET /repos/{owner}/{repo}/pulls?state=open` for each configured repo
3. **Filter stale PRs** — Code node to identify PRs where:
   - Created or review-requested > 24 hours ago
   - No reviews submitted yet, OR all reviews are "changes requested" with no new commits since
   - PR is not in draft state
   - PR is not labeled `on-hold` or `do-not-review`
4. **Categorize by urgency**:
   - **Nudge** (24-48h): friendly first reminder
   - **Urgent** (48-72h): firmer reminder, CC the PR author
   - **Escalate** (72h+): notify team lead / engineering manager
5. **Resolve reviewer identities** — map GitHub usernames to Slack user IDs
6. **Send reminders** — Slack DM to each reviewer:
   - Nudge: "Hey! `repo#123` is waiting for your review (opened 28h ago)"
   - Urgent: "⚠️ `repo#123` has been waiting 52h for review. [Author] is blocked."
   - Escalate: Message to team lead + channel post
7. **Track** — log reminder history to avoid spamming (max 1 reminder per PR per reviewer per cycle)

## Reminder Templates

### Nudge (24-48h)
```
👋 Friendly reminder: PR #{number} "{title}" in {repo} is waiting for your review.
Opened {hours}h ago by @{author}.
🔗 {url}
```

### Urgent (48-72h)
```
⚠️ PR #{number} "{title}" has been waiting {hours}h for review.
@{author} may be blocked. Please review when you can.
🔗 {url}
```

### Escalate (72h+)
```
🚨 PR #{number} "{title}" has had no review for {hours}h.
Reviewers: {reviewer_list}
This may need re-assignment or a sync.
🔗 {url}
```

## Credentials Required
- GitHub personal access token (repo scope)
- Slack Bot token (chat:write, users:read)

## Error Handling
- If GitHub API returns rate-limited, retry after the reset window
- If Slack user ID mapping fails for a reviewer, fall back to channel mention
- Skip archived or disabled repos gracefully

## Configuration Options
- Repository list
- Reminder thresholds (default: 24h, 48h, 72h)
- Business hours and timezone
- GitHub-to-Slack username mapping
- Excluded labels (PRs with these labels are skipped)
- Escalation contact (team lead Slack ID)
- Max reminders per PR (to avoid nagging indefinitely)
