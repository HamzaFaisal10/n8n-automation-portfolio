# Amazon Review and Competitor Monitor

## Problem
Reading hundreds of Amazon reviews for your own and competitor products every week is slow, so problems are spotted late.

## How it works
```mermaid
flowchart LR
  A[Every Monday] --> B[Apify scrapes reviews]
  B --> C[Group by product]
  C --> D[AI finds complaints + trends]
  D --> E[Email HTML report]
```

1. Every Monday, Apify scrapes the newest reviews for a list of Amazon products.
2. Reviews are grouped by product with average rating and low-star counts.
3. AI finds the top complaints and praises with mention counts, urgent issues and 3-5 action items.
4. An HTML report is emailed.

## Tools
n8n, Apify, Google Gemini, structured output parser, Gmail

## Result
A one-page weekly report shows what customers are complaining about and what to fix first.

## Try it
1. In n8n, go to **Workflows → Import from file** and choose `workflow.json` from this folder.
2. Connect your own credentials (they are not included in the file).
3. Fill the settings node with your own values, then run it.
