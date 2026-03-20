# Invoice & Payment Reminder System

## Overview
Monitors outstanding invoices from a billing platform, sends escalating reminder emails to clients, logs activity to a CRM, and alerts you when invoices become seriously overdue.

## Trigger
- **Type:** Cron / Schedule
- **Frequency:** Daily at 10:00 AM

## Workflow Steps
1. **Schedule Trigger** — fires daily
2. **Fetch overdue invoices** — Stripe API (`GET /v1/invoices?status=open&due_date[lt]={today}`) or QuickBooks API
3. **Calculate overdue duration** — Code node to compute days overdue for each invoice
4. **Categorize by escalation tier**:
   - **Tier 1 (1-7 days):** Friendly reminder
   - **Tier 2 (8-14 days):** Firm follow-up
   - **Tier 3 (15-29 days):** Final notice with consequences
   - **Tier 4 (30+ days):** Alert to you for manual intervention / collections
5. **Check reminder history** — query a tracking sheet to see what was already sent (avoid double-sending)
6. **Send emails** — Gmail/SMTP with tier-appropriate templates
7. **Log to CRM** — update contact record in HubSpot/Pipedrive with payment status
8. **Alert on Tier 4** — Slack DM or email to you with list of 30+ day overdue invoices
9. **Update tracking sheet** — record which reminders were sent today

## Email Templates

### Tier 1 — Friendly Reminder (1-7 days)
```
Subject: Friendly reminder: Invoice #{number} is due

Hi {name},

Just a quick reminder that invoice #{number} for {amount} was due on {due_date}.
If you've already sent payment, please disregard this message.

Pay now: {payment_link}

Thanks!
```

### Tier 2 — Firm Follow-up (8-14 days)
```
Subject: Invoice #{number} is now {days} days overdue

Hi {name},

Our records show invoice #{number} for {amount} is now {days} days past due.
Please arrange payment at your earliest convenience.

Pay now: {payment_link}

If you're experiencing any issues, please let us know.
```

### Tier 3 — Final Notice (15-29 days)
```
Subject: Final notice: Invoice #{number} — {days} days overdue

Hi {name},

This is a final reminder regarding invoice #{number} for {amount}, now {days} days overdue.
If payment is not received within 7 days, we may need to pause services on your account.

Pay now: {payment_link}

Please reach out if you'd like to discuss payment arrangements.
```

## Credentials Required
- Stripe API key or QuickBooks OAuth2
- Gmail OAuth2 or SMTP
- HubSpot/Pipedrive API key (CRM)
- Slack Bot token
- Google Sheets OAuth2 (tracking)

## Error Handling
- If Stripe API fails, retry once then alert you
- If email send fails, log the failure and retry next cycle
- Never send more than one reminder per tier per invoice (dedup via tracking sheet)

## Configuration Options
- Billing platform (Stripe, QuickBooks, custom)
- Escalation tier thresholds (days)
- Email sender name and reply-to
- CRM platform
- Invoice amount threshold for Tier 4 alerts (e.g., only alert on invoices > $1000)
- Excluded clients (VIP / special arrangement list)
- Pause services automation (optional Tier 3+ action)
