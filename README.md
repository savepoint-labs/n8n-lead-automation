# n8n Lead Automation — New Lead Alert + Follow-up

n8n lead automation: form to Google Sheets, instant Slack/email alert, auto-reply and follow-up reminder — no code, live in under 2 hours.

## Status
Scaffold repository. Build in progress at Savepoint Labs. The exported workflow JSON (without credentials) and screenshots land here as the project is built.

## Flow
1. Form submission (name, email, company, message) triggers the workflow
2. Validation of email and required fields. Invalid submissions stop with a clear log entry and never reach the sheet
3. Lead appended to Google Sheets with timestamp, name, email, company, message, status = "new" and source
4. Instant notification to Slack (webhook) AND an email to the business owner with the lead summary
5. Automatic reply email to the lead confirming receipt
6. Wait node + follow-up check: if the lead status is still "new" after the configured delay, a reminder notification is sent
7. Error workflow notifies the owner when any step fails

## Repository layout
- workflow/lead-capture.json — exported workflow, credentials are never exported
- workflow/error-handler.json — error workflow
- screenshots/ — flow, sheet and notification screenshots

## Test plan
- [ ] Valid lead appears in the sheet in under 30 seconds, notification arrives with name and company, lead receives the confirmation email
- [ ] Invalid email is blocked and does not pollute the sheet
- [ ] Duplicate lead handled without duplicate noise
- [ ] Exported JSON imports into another n8n instance with no leaked credentials

Free tiers only. No paid nodes.
