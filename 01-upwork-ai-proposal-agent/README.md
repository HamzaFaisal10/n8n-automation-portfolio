# Upwork AI Proposal Agent (2-click approval)

**Client project: Airbnb co-host on Upwork**

## Problem
Winning work on Upwork meant hours every day of searching, refreshing and writing proposals. The first proposals on a job get the most replies, so speed mattered, but one bad AI proposal could cost the client a deal or break Upwork's rules.

## How it works
```mermaid
flowchart LR
  A[Every 5 min] --> B[Fetch new jobs]
  B --> C{Claude: good fit?}
  C -->|Yes| D[Email client: bid?]
  D -->|Approved| E[Claude writes proposal]
  E --> F[Email client: send?]
  F -->|Approved| G[Submit bid on Upwork]
```

1. Every 5 minutes, new Upwork jobs are fetched.
2. Claude checks if each job fits the client's services (YES/NO).
3. Matching job: the client gets an email and approves it with one click.
4. Claude writes a short, personal proposal for that exact job.
5. The client reads it and approves again with one click.
6. The bid is submitted through Upwork's official connector.

## Tools
n8n, Claude (Anthropic), Gmail send-and-wait approvals, HTTP Request / Upwork connector

## Result
The client's monthly Upwork revenue went from **$2,500 to $5,000**, with better proposals, fewer Connects spent and zero account issues. AI does the work, the human makes the decisions.

## Try it
1. In n8n, go to **Workflows → Import from file** and choose `workflow.json` from this folder.
2. Connect your own credentials (they are not included in the file).
3. Fill the settings node with your own values, then run it.
