# n8n AI Automation Portfolio

AI agents and business workflows built in **n8n** by **Mohammad Hamza Faisal**, AI Automation Specialist (BSc Computer Science, University of Hertfordshire).

Each folder has a README with the problem, a flow diagram, the tools used and the result. Most folders also have the `workflow.json` file, which you can import into your own n8n.

## Workflows

| # | Workflow | What it does | Main tools |
|---|---|---|---|
| 1 | [Upwork AI Proposal Agent](01-upwork-ai-proposal-agent) | Finds matching Upwork jobs and writes proposals with 2-click human approval. **Client revenue: $2,500 → $5,000/month** | Claude, Gmail, Upwork |
| 2 | [Apollo Lead Gen + AI Outreach](02-apollo-lead-gen-ai-outreach) | Finds verified leads, sends personal AI emails and follow-ups, reads and answers replies | Apollo, Gemini, Gmail, Sheets |
| 3 | [Shopify AI Customer Support](03-shopify-ai-customer-support) | Answers order emails with real Shopify order status and tracking, escalates hard cases | Shopify, Gemini, Gmail |
| 4 | [AI Voice Agent Booking](04-ai-voice-agent-booking) | Website form → AI phone call → meeting booked in Google Calendar during the call | Vapi, Webhooks, Google Calendar |
| 5 | [AI Lead Scoring + CRM](05-ai-lead-scoring-crm) | Scores leads 0-100, syncs to HubSpot, sends WhatsApp alerts for hot leads | Gemini, HubSpot, Sheets, Twilio |
| 6 | [Photo → Shopify Listing](06-photo-to-shopify-listing) | Turns one product photo into a full SEO-ready draft listing | Gemini Vision, Shopify |
| 7 | [Inventory + Sales Report](07-inventory-sales-report) | Daily stock and sales report across Shopify and Amazon FBA with low-stock alerts | Shopify, Amazon SP-API, Sheets |
| 8 | [Amazon Review Monitor](08-amazon-review-monitor) | Weekly AI summary of complaints, praise and action items from Amazon reviews | Apify, Gemini, Gmail |

## Skills shown

- **Automation:** n8n, schedule/form/webhook/Gmail triggers, branching, loops, waits, error handling
- **AI:** LLM chains, AI agents, structured JSON outputs, vision models, voice agents, human-in-the-loop approvals
- **Integrations:** REST APIs, OAuth, webhooks, Shopify, Amazon SP-API, Gmail, Google Sheets, Google Calendar, HubSpot, Apollo, Apify, Twilio, Vapi
- **Code:** JavaScript code nodes for data shaping and reports

## Notes

- No API keys, passwords or credentials are included. Connect your own after importing.
- Emails, sheet IDs and store names are replaced with placeholders.

## Contact

- Email: hamzafaisal0306@gmail.com
- LinkedIn: [linkedin.com/in/hamza-faisal-661354245](https://www.linkedin.com/in/hamza-faisal-661354245/)
- GitHub: [github.com/HamzaFaisal10](https://github.com/HamzaFaisal10)
