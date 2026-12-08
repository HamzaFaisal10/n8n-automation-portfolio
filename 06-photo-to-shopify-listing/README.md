# Photo to AI Shopify Product Listing

## Problem
Writing titles, descriptions, tags and SEO text for every new product takes a lot of time for small store owners.

## How it works
```mermaid
flowchart LR
  A[Upload photo form] --> B[Vision AI writes listing]
  B --> C[Build product JSON]
  C --> D[Create draft in Shopify]
  D --> E[Email link to owner]
```

1. The owner uploads one product photo, a price and optional notes in a form.
2. A vision AI model looks at the photo and writes the title, description, tags and SEO fields as JSON.
3. A draft product with the photo is created in Shopify.
4. The owner gets an email with a link to review and publish.

## Tools
n8n, Google Gemini (vision), Shopify Admin API, Gmail

## Result
A complete, SEO-ready draft listing from one photo in about a minute, while the owner stays in control of publishing.

## Try it
1. In n8n, go to **Workflows → Import from file** and choose `workflow.json` from this folder.
2. Connect your own credentials (they are not included in the file).
3. Fill the settings node with your own values, then run it.
