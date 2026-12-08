# AI Lead Intake, Scoring and CRM Sync

## Problem
Businesses get leads from forms and ads but don't know who to call first, so hot leads wait while time goes to weak ones.

## How it works
```mermaid
flowchart LR
  A[Intake form] --> B{Already in Sheet?}
  B -->|New| C[AI scores 0-100]
  C --> D[Save to Sheet]
  C --> E[Sync to HubSpot]
  D --> F{Hot lead?}
  F -->|Yes| G[Email + WhatsApp alert]
```

1. A lead fills an intake form (name, company, budget, need).
2. Google Sheets is checked so the same person is never added twice.
3. AI scores the lead from 0 to 100 and tags it Hot, Warm or Cold, with a one-line reason and a next step.
4. The lead is saved to Google Sheets and synced to HubSpot CRM.
5. Hot leads trigger an instant email and WhatsApp alert.

## Tools
n8n, Google Gemini, structured output parser, Google Sheets, HubSpot CRM, Gmail, Twilio WhatsApp

## Result
Every new lead is scored and in the CRM within seconds, and the owner knows exactly who to call first.

## Try it
1. In n8n, go to **Workflows → Import from file** and choose `workflow.json` from this folder.
2. Connect your own credentials (they are not included in the file).
3. Fill the settings node with your own values, then run it.
