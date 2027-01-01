# Setup

How to rebuild the three flows in your own Microsoft 365 tenant. Everything except the AI step uses standard connectors.

## Requirements

| What | Why |
|---|---|
| Microsoft 365 business plan (built on a Business Basic trial) | Outlook, SharePoint, Microsoft Forms, Approvals |
| Power Automate (included with Microsoft 365) | Flows 2 and 3, and the non-AI part of flow 1 |
| Power Platform environment **with Dataverse** | Needed for AI Builder prompts and for approvals |
| Power Automate Premium **and** Copilot Credits | Only for the AI step in flow 1 ("Run a prompt"). Without them, the prompt can be built and tested in the prompt builder, but live runs fail with "Missing Copilot Credit or AI Builder credit capacity". |

## SharePoint site

One site called **Sales Support**, with two lists.

### List: Quote requests (used by flows 1 and 2)

| Column | Type | Notes |
|---|---|---|
| Subject | Single line of text | The renamed default Title column. Power Automate still shows it as **Title**. |
| Sender email | Single line of text | |
| Customer type | Choice | Retailer, Café, Corporate, Library/School, Event, Other |
| Country | Single line of text | |
| Products | Multiple lines of text | |
| Quantity | Number | |
| Budget | Number | |
| Currency | Single line of text | EUR, GBP, USD, CZK |
| Deadline | Date | |
| Missing info | Multiple lines of text | Comma-separated list from the AI |
| Status | Choice | New, Waiting for customer, Ready for quote, Needs manual review. Default: New |

### List: Service cases (used by flow 3)

| Column | Type | Notes |
|---|---|---|
| Order number | Single line of text | The renamed default Title column |
| Customer name | Single line of text | |
| Customer email | Single line of text | |
| Product | Single line of text | |
| Problem type | Choice | Damaged box, Missing parts, Defective component, Other |
| Description | Multiple lines of text | |
| Requested action | Choice | Replacement, Refund, Spare part |
| Status | Choice | New, Approved, Rejected. Default: New |
| Decision comment | Multiple lines of text | Filled from the approver's comment |

## Microsoft Form: "Andrysek Tabletop – Report a damaged or faulty product"

All questions required. The answer options must match the SharePoint choices exactly.

| Question | Type |
|---|---|
| Your name | Text |
| Email | Text |
| Order number | Text |
| Product | Text |
| Problem type | Choice: Damaged box, Missing parts, Defective component, Other |
| Describe the problem | Text, long answer |
| What would you like? | Choice: Replacement, Refund, Spare part |

Setting used for testing: **Only people in my organization can respond.** For real customers this would be "Anyone can respond", after checking spam protection and which personal data is collected.

## Flow 1: Quote request triage

Trigger: **When a new email arrives (V3)** (Office 365 Outlook), folder Inbox.

1. **Html to text** (Content Conversion): Body → plain text.
2. **Run a prompt** (AI Builder): prompt `prompts/quote-extraction.txt`, output JSON.
   - Subject: trigger Subject
   - Body: plain text from step 1
   - Today: `formatDateTime(utcNow(),'yyyy-MM-dd')`
3. **Condition:** `is_quote_request` is equal to `true`.
4. **True → Create item** (SharePoint, Quote requests):
   - Title: trigger Subject; Sender email: trigger From
   - Customer type, Country, Products, Quantity, Budget, Currency: from the prompt output
   - Deadline: `if(empty(<deadline>), null, <deadline>)`
   - Missing info: `join(<missing_info>, ', ')`
   - Status: `if(empty(<missing_info>), 'Ready for quote', 'Waiting for customer')`

   `<deadline>` and `<missing_info>` stand for the prompt's output fields, inserted from dynamic content.

Planned next steps (see `prompts/missing-info-reply.txt`):
- Draft a reply for missing information → approval → **Reply to email (V3)**.
- Fallback branch: if the AI step fails, create the item anyway with Status "Needs manual review" (Run after: "has failed").
- Route "Not a quote" emails to customer service.

## Flow 2: Daily follow-up digest

Trigger: **Recurrence**, every day at 08:00, time zone (UTC+01:00) Prague.

1. **Get items** (SharePoint, Quote requests), Filter Query:
   `Status eq 'Waiting for customer' and Created le '@{addDays(utcNow(), -3)}'`
   (Use `addDays(utcNow(), 1)` while testing, so newly created rows are included.)
2. **Condition:** `length(<value>)` is greater than `0`, so no empty digests are sent.
3. **Select**, From: `value`. Map:
   - Subject → Title
   - Customer → Sender email
   - Country → Country
   - Missing → Missing info
   - Received → `formatDateTime(item()?['Created'], 'dd MMM yyyy')`
4. **Create HTML table**, From: Select output.
5. **Send an email (V2)** to the sales rep, with the table in the body.

## Flow 3: Service case approval

Trigger: **When a new response is submitted** (Microsoft Forms).

1. **Get response details**: Form Id and Response Id from the trigger.
2. **Create item** (SharePoint, Service cases): map each answer; Status `New`.
3. **Start and wait for an approval** (Approve/Reject – First to respond):
   - Title: `Service request (<What would you like?>) – order <Order number>`
   - Details (Markdown, with an empty line between rows): Customer wants, Product, Problem type, Description, Customer
   - Item link: Link to item from step 2; Item link description: "Open the case in SharePoint"
4. **Condition:** Outcome is equal to `Approve`.
   - **True:** Update item (Status Approved, Decision comment = approver's comment) → **Switch** on "What would you like?":
     - Replacement → email "We'll replace your item"
     - Refund → email "Your refund has been approved"
     - Spare part → email "Your spare part is on its way"
   - **False:** Update item (Status Rejected) → email "A colleague will contact you within 2 working days".

## Importing the solution

`solution/` contains the exported unmanaged solution. To import: Power Automate → Solutions → Import solution. Afterwards, create or select connections for Outlook, SharePoint, Forms and Approvals, point the flows at your own SharePoint site, lists and form, and replace all example email addresses.
