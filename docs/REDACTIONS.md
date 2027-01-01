# Redactions

The solution in `solution/` was exported from a Microsoft 365 trial tenant. Before publishing, tenant-specific values were replaced with placeholders. Only the values changed; file structure, JSON keys, encoding and line endings were left as exported. `solution/AndrysekTabletopSalesSupport_redacted.zip` was rebuilt from `solution/unpacked/` with the same layout as the original export.

The original values are not stored in this repository.

| Type of value | Placeholder | Where (in `solution/unpacked/`) | Occurrences |
|---|---|---|---|
| Work email address (digest recipient) | `sales.rep@example.com` | `Workflows/Dailyfollowupdigest-*.json`, Send an email (V2) → To | 1 |
| Work email address (approver) | `approver@example.com` | `Workflows/Servicecaseapproval-*.json`, Start and wait for an approval → Assigned to | 1 |
| SharePoint site URL (contains tenant name) | `https://contoso.sharepoint.com/sites/SalesSupport` | `Workflows/Dailyfollowupdigest-*.json` (Get items), `Workflows/Quoterequesttriage-*.json` (Create item), `Workflows/Servicecaseapproval-*.json` (Create item, Update item ×2) | 5 |
| SharePoint list ID, "Quote requests" | `<QUOTE-REQUESTS-LIST-ID>` | `Workflows/Dailyfollowupdigest-*.json` (Get items), `Workflows/Quoterequesttriage-*.json` (Create item) | 2 |
| SharePoint list ID, "Service cases" | `<SERVICE-CASES-LIST-ID>` | `Workflows/Servicecaseapproval-*.json` (Create item, Update item ×2) | 3 |
| Microsoft Forms form ID (encodes tenant ID and owner user ID) | `<FORM-ID>` | `Workflows/Servicecaseapproval-*.json` (trigger, Get response details) | 2 |
| Outlook mailbox folder ID (Inbox) | `Id::<INBOX-FOLDER-ID>` | `Workflows/Quoterequesttriage-*.json` (trigger metadata key, trigger folderPath) | 2 |
| Environment organisation name in publisher name | `orgredacted` | `solution.xml`, Publisher UniqueName and LocalizedName | 2 |

## Not redacted, on purpose

- **Component GUIDs** (workflow IDs, AI model and configuration IDs) and **connection reference logical names**: they identify the solution's own components and are needed for import. They don't contain credentials.
- **Microsoft Forms question keys** (e.g. `r4f2d877…`): field identifiers within the form, not personal data.
- **Fictional test data** in the AI prompt's quick-test values (test email 1).

No API keys, passwords, tokens or connection IDs were found in the export.

## After importing

Placeholders must be replaced before the flows will run: create or select connections, then point each SharePoint action at your own site and lists, the Forms trigger at your own form, the Outlook trigger at your Inbox, and set real recipient and approver addresses. See [setup.md](setup.md).
