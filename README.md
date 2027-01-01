# Andrysek Tabletop: Sales Support automations in Power Automate

Three Power Automate cloud flows for a sales support team: AI-assisted triage of quote request emails, a daily follow-up digest, and an approval flow for damaged-product reports.

![Architecture](docs/architecture.svg)

## About

Andrysek Tabletop is a fictional board game distributor. Its Sales Support team receives quote requests by email from shops, cafés, companies, schools and event organisers. Three parts of the work are manual and error-prone:

- **Unstructured quote emails.** Every request is written differently. Someone has to read each one, pick out products, quantities, budget and deadline, and notice what's missing before a quote can be prepared.
- **Forgotten follow-ups.** When a customer doesn't reply to a question, nobody is reminded, and the request goes quiet.
- **Inconsistent service case handling.** Reports of damaged or faulty products arrive in different forms, decisions aren't recorded in one place, and customers get different answers for the same situation.

## What's built

| # | Flow | Trigger | What it does | Status |
|---|---|---|---|---|
| 1 | Quote request triage | New email in Outlook | Converts the email to plain text, uses an AI Builder prompt to extract the key fields as JSON, then creates an item in the SharePoint list "Quote requests" with Status "Ready for quote" or "Waiting for customer" | Built. The prompt works in the prompt builder. **Live runs fail at the AI step because of licensing** (see [Licensing and cost](#licensing-and-cost)) |
| 2 | Daily follow-up digest | Schedule, every day at 08:00 | Finds quote requests that have been "Waiting for customer" for more than 3 days and emails the sales rep one summary table. Sends nothing if there are none | Working |
| 3 | Service case approval | New Microsoft Forms response | Saves the report as a SharePoint "Service cases" item and sends an approval. If approved, it emails the customer according to the requested action (replacement, refund or spare part). If rejected, it tells the customer that a colleague will contact them | Working |

Built on a Microsoft 365 Business Basic trial with Power Automate, in a Power Platform environment with Dataverse.

### Flow 1: Quote request triage

New Outlook email → **Html to text** → AI Builder **Run a prompt** ([prompt](prompts/quote-extraction.txt)) → condition `is_quote_request = true` → **Create item** in "Quote requests".

The prompt returns JSON with: whether the email is a quote request at all, customer type, country, products, quantity, budget, currency, deadline, and a list of missing information. The flow sets the Status by a fixed rule, not by the model:

```
if(empty(missing_info), 'Ready for quote', 'Waiting for customer')
```

### Flow 2: Daily follow-up digest

Recurrence (08:00) → **Get items** with the filter `Status eq 'Waiting for customer' and Created le '@{addDays(utcNow(), -3)}'` → condition: any items found? → **Select** (subject, customer, country, missing info, date received) → **Create HTML table** → **Send an email** to the sales rep.

### Flow 3: Service case approval

Microsoft Form (damage or fault report) → **Create item** in "Service cases" → **Start and wait for an approval**, with the details formatted in Markdown and a reference to the case → condition on the outcome:

- **Approve:** update Status → **Switch** on the requested action → a separate customer email for replacement, refund and spare part.
- **Reject:** update Status → email the customer that a colleague will contact them.

The Switch was added after testing. The first version sent the "we'll replace your item" email for every approved case, including refund requests.

## Demo

Names and email addresses from the test runs are blacked out.

### Flow 1: Quote request triage

<img src="docs/screenshots/flow-1-designer.png" alt="Quote request triage flow in the Power Automate designer: new email trigger, Html to text, Run a prompt, condition, Create item" width="480">

The extraction prompt tested in the AI Builder prompt builder with test email 1. The model returns the expected JSON, and `missing_info` is empty because every detail is in the email:

![Prompt builder test with email 1 returning JSON with customer type, country, products, quantity, budget, currency and deadline](docs/screenshots/prompt-test-email.png)

### Flow 2: Daily follow-up digest

<img src="docs/screenshots/flow-2-designer.png" alt="Daily follow-up digest flow in the designer: Recurrence, Get items, condition, Select, Create HTML table, Send an email" width="420">

The digest the sales rep receives at 08:00 when customers haven't replied to a request for more information for more than 3 days:

![Follow-up digest email with a table of two quote requests waiting for the customer, with subject, customer, country, missing information and date received](docs/screenshots/follow-up-email.png)

### Flow 3: Service case approval

![Service case approval flow in the designer: Forms trigger, Create item, approval, condition, and a Switch with separate emails for replacement, refund and spare part](docs/screenshots/flow-3-designer.png)

The approval request for a refund, with the case details formatted in Markdown:

<img src="docs/screenshots/approval-email.png" alt="Approval request for a refund of Everdell with a defective component, with Approve and Reject buttons" width="560">

What the customer receives after the refund is approved. The Switch picks the refund email instead of the replacement one:

![Customer email confirming that a refund for Everdell has been approved and will go to the original payment method](docs/screenshots/customer-email-refund.png)

The resulting items in the SharePoint "Service cases" list:

![SharePoint Service cases list with three test cases: order number, product, problem type, description and requested action](docs/screenshots/service-cases.png)

**Cost estimate** (my own estimate, assuming about 1,000–1,500 tokens per email and pay-as-you-go at $0.01 per Copilot Credit):

| Model tier | Approx. cost per email |
|---|---|
| Basic | ~$0.0015 |
| Standard | ~$0.02 |
| Premium | ~$0.15 |

In a pay-as-you-go environment, each run of a premium flow also costs $0.60. The alternative is Power Automate Premium at $15 per user per month (annual commitment). Which option is cheaper depends on email volume.

## Design decisions

- **The model classifies, the rules route.** The AI only extracts facts from the email; the flow's own conditions decide what happens next.
- **A person approves anything that goes to a customer.** Service case emails are sent only after an approval.
- **The AI step has no tools or actions.** It receives text and returns JSON, which is validated before use.
- **Standard connectors everywhere except the AI step,** so flows 2 and 3 work without extra licences.

## Licensing and cost

*As of December 2026.* Since 1 November 2026, AI Builder actions in Power Automate need **Power Automate Premium** and consume **Copilot Credits**; new licences no longer include AI Builder credits. The prompt can be built and tested in the prompt builder for free (the test shown above used 0.2 Copilot credits), but live runs of flow 1 fail with "Missing Copilot Credit or AI Builder credit capacity".

## Security and data protection

- **Prompt injection.** The customer email is passed to the model as data. Planned hardening: wrap the email in `<email> … </email>` delimiters and instruct the model never to follow instructions inside it (documented at the end of [`prompts/quote-extraction.txt`](prompts/quote-extraction.txt)). Because the AI step has no tools and the rules do the routing, a successful injection could at most produce wrong field values, which a person sees before anything reaches a customer.
- **Data minimisation.** Only the extracted fields are stored in SharePoint, not the full email. Sensitive patterns such as Czech birth numbers should be redacted before the AI step.
- **This repository.** Tenant-specific values in the exported solution were replaced with placeholders. See [`docs/REDACTIONS.md`](docs/REDACTIONS.md).

## Repository contents

| Path | Contents |
|---|---|
| [`solution/AndrysekTabletopSalesSupport_redacted.zip`](solution/AndrysekTabletopSalesSupport_redacted.zip) | Exported unmanaged Power Platform solution (3 flows, AI Builder prompt, connection references), redacted |
| [`solution/unpacked/`](solution/unpacked/) | The same solution, extracted, for reading the flow definitions |
| [`prompts/`](prompts/) | The extraction prompt and the planned missing-information reply prompt |
| [`test-data/test-emails.md`](test-data/test-emails.md) | 15 test emails with answer key and scoring notes |
| [`docs/setup.md`](docs/setup.md) | SharePoint lists, form questions, step-by-step flow setup and expressions |
| [`docs/REDACTIONS.md`](docs/REDACTIONS.md) | What was replaced in the exported solution |
| [`docs/architecture.svg`](docs/architecture.svg) | Overview diagram |
| [`docs/screenshots/`](docs/screenshots/) | Screenshots |

## How to rebuild

See [`docs/setup.md`](docs/setup.md) for the SharePoint lists, the Microsoft Form and each flow step by step. To use the exported solution instead, import the zip in Power Automate (Solutions → Import solution), create the connections, and replace the placeholders listed in [`docs/REDACTIONS.md`](docs/REDACTIONS.md) with your own site, lists, form, mailbox folder and email addresses.

## Note

Andrysek Tabletop is a fictional company, and all test data is made up. Sender addresses in the test emails use the reserved `.example` domain.

## License

[MIT](LICENSE)
