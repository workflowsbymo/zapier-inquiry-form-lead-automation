# Inquiry Form - Lead Automation (Zapier)

A Zapier workflow that captures customer inquiries from a Google Form, logs every lead to Google Sheets, sorts leads into three budget tiers, and sends each one a personalised email while alerting the sales team.

No manual sorting, no missed leads.

## How it works

| Step | Tool | What it does |
|---|---|---|
| 1 | Google Forms | A customer submits the inquiry form (name, email, phone, company, inquiry type, budget, message). This starts the Zap. |
| 2 | Formatter by Zapier | Capitalises the full name so it always looks professional. |
| 3 | Google Sheets | Logs the inquiry as a new row in the "inquiry sheets" spreadsheet. |
| 4 | Paths | Splits the lead into one of three paths based on the Budget answer. |

### The three budget paths

| Path | Rule | Customer email |
|---|---|---|
| A - Below $500 | Budget exactly matches `Below $500` | "Thank you for your interest" - a polite note that our services may not suit their current budget |
| B - Above $1,000 | Budget exactly matches `Above $1,000` | "Welcome - you are one of our premium clients" - priority follow-up within one business day |
| Fallback | Anything else (`$500–$1,000`) | "Thanks for reaching out" - standard confirmation |

Each path runs the same four steps:

1. **Formatter - Split Text**: takes the first word of the capitalised name, used as the greeting ("Hi Moses, ...").
2. **Delay by Zapier**: waits 5 minutes before emailing.
3. **Gmail - customer reply**: sends the budget-specific email to the person who filled in the form.
4. **Gmail - sales alert**: sends "New lead (tier) - Full Name" with every form field to the sales address.

## Why there are two Gmail steps per path

Every lead triggers two different emails with two different jobs:

- **Email 1** goes to the **customer**: a reply matched to their budget.
- **Email 2** goes to the **sales team**: a "New lead" alert with the full details, so someone can follow up fast.

In the test screenshots both emails land in the same inbox only because the same address was used as the test customer and as the sales address. In real use they go to two different people.

## Design notes

- Path rules use **(Text) Exactly matches**, so labels must match the form exactly, including case and the en dash in `$500–$1,000`.
- The middle tier is a **Fallback** path, so any lead the other two rules miss is still answered.
- The Budget question is **required** on the form, so every lead takes one of the three paths.
- The 5-minute delay keeps the emails from feeling instant and robotic and spaces out Gmail sends.

## Testing

All three paths were tested live by submitting the form once per budget tier. Each run:

- added exactly one row to Google Sheets,
- sent the correct customer email with the first name filled in,
- sent the sales alert with the right tier in the subject.

A final check on 7 Dec 2026 ($500–$1,000 tier) produced one sheet row and exactly two emails, five minutes after submission.

## Screenshots

1. `1-google-form.png` - the inquiry form with the three budget options
2. `2-zapier-workflow.png` - the full Zap: trigger, Formatter, Sheets, and the three paths
3. `3-google-sheet.png` - leads logged in Google Sheets (test email addresses pixelated)
4. `4-gmail-proof.png` - the customer replies and sales alerts arriving in Gmail

![Google Form](1-google-form.png)
![Zapier workflow](2-zapier-workflow.png)
![Google Sheets log](3-google-sheet.png)
![Gmail proof](4-gmail-proof.png)

## Live Zap

- Zap name: inquiry form - lead automation
- Zap ID: 388401336
- Published version: v4 (customer email + sales alert in all 3 paths)
- Built in the Zapier visual editor (Classic Zap). This repo is documentation and proof of the build. Changes are made in the Zapier editor, not here.

Built by Moses Okoroafor (@workflowsbymo).
