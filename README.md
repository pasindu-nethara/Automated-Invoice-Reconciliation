# Automated Invoice Reconciliation (n8n)
 
n8n workflow that watches Gmail for invoices, extracts data with Gemini, and reconciles it against a bank ledger in Google Sheets.
 
## Flow
 
Gmail Trigger → Analyze document (Gemini) → parse JSON → get bank ledger rows → match invoice to a transaction (exact amount, ±3 days) → If matched → update ledger row as `Reconciled`, else → append to an unmatched/review sheet.
 
## Requirements
 
- n8n instance
- Gmail OAuth2 credential
- Google Gemini API credential
- Google Sheets OAuth2 credential (bank ledger sheet + unmatched-log sheet)
## Setup
 
1. Import the workflow JSON into n8n.
2. Reconnect credentials (Gmail, Gemini, Sheets).
3. Point the sheet nodes at your own spreadsheets.
4. Activate.
