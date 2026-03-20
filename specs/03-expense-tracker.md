# Expense Tracker

## Overview
Automatically detects purchase receipts in email, uses AI to extract transaction details, logs them to a spreadsheet, and generates monthly spending summaries.

## Trigger
- **Type:** Gmail Trigger (or IMAP)
- **Filter:** Emails matching common receipt patterns (from known merchants, subject contains "receipt", "order confirmation", "payment", "invoice")

## Workflow Steps
1. **Gmail Trigger** — polls for new emails matching receipt filters
2. **Check for attachments** — if PDF/image attachment exists, download it
3. **AI Extraction** — send email body (and/or attachment text via OCR) to an LLM:
   - Extract: merchant name, amount, currency, date, category, payment method
   - Handle multiple formats (Amazon, Uber, Stripe, restaurant receipts, etc.)
4. **Validate** — Code node to verify extracted data:
   - Amount is a valid number
   - Date is parseable
   - Category is from allowed list (food, transport, software, entertainment, etc.)
5. **Duplicate check** — look for same merchant + amount + date in the sheet
6. **Append to Google Sheet** — add row with all extracted fields
7. **Tag email** — add a "Processed" label to the Gmail message

### Monthly Summary (sub-workflow)
1. **Schedule Trigger** — 1st of each month
2. **Read sheet** — pull all entries from the previous month
3. **Aggregate** — Code node to calculate:
   - Total spending
   - Spending by category (pie chart data)
   - Top 5 merchants
   - Comparison vs. previous month
4. **Format & send** — HTML email with the summary

## Credentials Required
- Gmail OAuth2
- Google Sheets OAuth2
- OpenAI or Anthropic API key

## Data Schema (Google Sheet)
| Column | Description |
|--------|-------------|
| Date | Transaction date |
| Merchant | Store/service name |
| Amount | Transaction amount |
| Currency | USD, EUR, etc. |
| Category | food, transport, software, etc. |
| Payment Method | Visa ending 1234, PayPal, etc. |
| Source Email ID | Gmail message ID for reference |
| Processed At | Timestamp of extraction |
| Confidence | AI confidence in extraction (high/medium/low) |

## Error Handling
- If AI extraction confidence is low, flag the row and send a notification asking for manual review
- If email has no recognizable receipt content, skip and log
- `continueOnFail` on the Gmail label step (non-critical)

## Configuration Options
- Receipt sender whitelist/blacklist
- Category taxonomy
- Currency for monthly totals
- Spending alert thresholds (e.g., notify if single purchase > $500)
- Which sheet/tab to write to
