# AI Voice Agent: Form to Call to Booking

## Problem
Leads who fill a website form often go cold before someone calls them back.

## How it works
```mermaid
flowchart LR
  A[Website form] --> B[Vapi calls the lead]
  B --> C[Caller picks a time]
  C --> D[Webhook tool: book_meeting]
  D --> E[Create Google Calendar event]
  E --> F[Agent confirms on the call]
```

1. A visitor fills a "Try it live" form with name, phone and email.
2. An outbound AI phone call starts within seconds through Vapi.
3. During the call, when the caller picks a time, Vapi calls an n8n webhook tool.
4. The meeting is created in Google Calendar and an invite is sent.
5. The agent tells the caller the booking is confirmed, and the owner gets an email.

## Tools
n8n, Vapi (voice AI), Webhooks, Google Calendar, Gmail

## Result
A lead goes from form to booked meeting on one phone call, with no person involved.

## Try it
1. In n8n, go to **Workflows → Import from file** and choose `workflow.json` from this folder.
2. Connect your own credentials (they are not included in the file).
3. Fill the settings node with your own values, then run it.
