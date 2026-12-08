# Apollo Lead Generation and AI Email Outreach

**Client project: US digital agency**

## Problem
The agency needed a steady flow of qualified leads and personal cold emails without a person doing research, writing and follow-ups by hand.

## How it works
```mermaid
flowchart LR
  A[Weekdays 9 AM] --> B[Apollo search]
  B --> C[Find verified emails]
  C --> D[Save new leads to Sheet]
  D --> E[AI writes personal email]
  E --> F[Send via Gmail + follow-ups]
  F --> G[Read replies]
  G --> H{AI classifies reply}
  H -->|Interested / question| I[Draft answer + alert owner]
  H -->|Not interested / unsubscribe| J[Stop emailing]
```

1. Every weekday at 9 AM, Apollo searches for founders, CEOs and marketing heads by title, location, industry and company size.
2. Each person is enriched to find a verified email; duplicates and unverified emails are skipped.
3. New leads are saved to Google Sheets.
4. Up to a daily limit, AI writes a personal first email or a follow-up for each lead and sends it from Gmail, with random waits between emails.
5. The workflow reads replies, classifies them (interested, question, not interested, unsubscribe, out of office) and updates the sheet.
6. For interested leads and questions, AI drafts an answer with a booking link and alerts the owner. Unsubscribes are never emailed again.

## Tools
n8n (41 nodes), Apollo API, Google Sheets, Gmail, Google Gemini, structured output parsers

## Result
One trigger runs the whole pipeline: 100-200 verified leads per run, personal emails and follow-ups, and replies handled, with deliverability rules (daily limits, plain text, opt-outs) built in.

> The workflow file is not published because it contains the client's business details. A demo can be shown on request.
