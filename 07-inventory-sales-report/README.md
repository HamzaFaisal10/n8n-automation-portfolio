# Multi-channel Inventory and Sales Report

## Problem
Sellers on Shopify and Amazon check stock and sales in different dashboards and notice low stock too late.

## How it works
```mermaid
flowchart LR
  A[Every day 8 AM] --> B[Shopify stock + orders]
  B --> C{Amazon connected?}
  C -->|Yes| D[Amazon FBA stock]
  C -->|No| E[Build rows per SKU]
  D --> E
  E --> F[Log to Google Sheet]
  F --> G[Email daily report]
```

1. Every morning at 8 AM, Shopify products, stock and yesterday's orders are fetched.
2. If connected, Amazon FBA stock is fetched through the Selling Partner API.
3. One row per SKU is logged to Google Sheets.
4. An email reports yesterday's orders, revenue, best sellers and low-stock items.

## Tools
n8n, Shopify Admin API, Amazon SP-API, Google Sheets, Gmail, JavaScript code nodes

## Result
One daily email across channels, with low-stock alerts before products sell out.

## Try it
1. In n8n, go to **Workflows → Import from file** and choose `workflow.json` from this folder.
2. Connect your own credentials (they are not included in the file).
3. Fill the settings node with your own values, then run it.
