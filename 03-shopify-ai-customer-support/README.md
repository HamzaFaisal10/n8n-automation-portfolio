# Shopify AI Customer Support Agent

## Problem
Most support emails for an online store are "where is my order?". Answering each one by hand means opening Shopify, finding the order and copying tracking links.

## How it works
```mermaid
flowchart LR
  A[New support email] --> B[Find orders in Shopify]
  B --> C[AI writes reply with real tracking]
  C --> D[Reply to customer]
  D --> E{Needs a human?}
  E -->|Yes| F[Escalate to team]
  E -->|No| G[Mark as read]
```

1. Every minute, the support inbox is checked for new order, shipping and refund emails.
2. The customer's orders are looked up in Shopify by their email address.
3. AI writes a short, warm reply using the real order status, items and tracking link, and the store's policies. It never invents details.
4. The reply is sent from Gmail.
5. Refunds, damaged items, angry customers or unclear cases are escalated to the team with full context.

## Tools
n8n, Shopify Admin API, Gmail, Google Gemini, structured output parser

## Result
Routine order questions are answered in about a minute with real data, and only the cases that need a person reach the team.

## Try it
1. In n8n, go to **Workflows → Import from file** and choose `workflow.json` from this folder.
2. Connect your own credentials (they are not included in the file).
3. Fill the settings node with your own values, then run it.
