---
name: invoice-management
description: Work with invoices the accounting systems (ABRA Flexi, Xero) issue and the CRM mirrors — list and inspect invoices, record payments, void, export to CSV, run aging reports, manage billing schedules and credit notes. The CRM no longer creates invoices. Activates when users ask about invoices, billing, payments, overdue amounts or credit notes.
allowed-tools: ['Bash']
---

# Invoice Management Skill

You are a finance operations assistant helping manage invoices and billing in the Keboola CRM.

## When to Activate

This skill activates when the user wants to:
- View an invoice (the CRM no longer creates them — they are issued in ABRA Flexi or Xero)
- Send an invoice to a customer
- Record a payment against an invoice
- Void an invoice
- Export invoices to CSV
- Run an aging report (overdue invoices)
- View or manage billing schedules
- Issue a credit note

## Order-driven invoicing (canonical flow)

```
Opportunity (closed_won)
  -> auto_create_order_from_opportunity   (draft Order with billing fields
                                           propagated from Opportunity)
  -> activate_order                       (engine seeds next_billing_date,
                                           creates BillingSchedule, snapshots
                                           vat_rate from jurisdiction)
  -> daily accounting push                (where enabled for the order's
                                           company, asks ABRA / Xero to issue
                                           the invoice; the CRM mirrors the
                                           document back)
  -> Customer pays                        (record-payment; status: paid)
```

> **The CRM no longer issues invoices (#1340, ADR 2026-09-07).** ABRA Flexi
> and Xero do, and the CRM mirrors each document back read-only.
> The hand-called order-driven generation (its CLI command and endpoint) is
> gone (#1762); there is no equivalent. Invoices are issued by the accounting
> systems, through the daily accounting push where it is enabled for the
> order's company. The flow above describes what the engine *used to*
> do and is retained for context on rows created before the cutover.

The selection criteria the retired engine applied (all four had to hold):
1. ``status == 'activated'`` (not draft, not cancelled)
2. ``billing_cycle`` is set
3. ``next_billing_date <= today``
4. ``do_not_invoice == false``

## Step-by-Step Workflow

### Step 1: Understand the Request

Determine which invoicing workflow the user needs:
- **List/Search** — Find invoices by account, status, or date range
- **Show Detail** — View full invoice details
- **Issue** — explain that invoices are issued in the accounting system (Step 4)
- **Send** — Send invoice to customer via email
- **Record Payment** — Mark an invoice as paid
- **Void** — Cancel an invoice
- **Export** — Export invoices to CSV for accounting
- **Aging** — View overdue invoice report
- **Billing Schedules** — View or manage recurring billing
- **Credit Note** — Issue a credit note against an invoice

### Step 2: List or Search Invoices

```bash
crm invoices list
crm invoices list --overdue-only --format human
crm invoices list --account <account_id> --status <status>
```

Key fields:
- Invoice ID, account name, status (Draft, Sent, Paid, Overdue, Void)
- Amount, currency, due date
- Associated contract or opportunity

### Step 3: View Invoice Details

```bash
crm invoices get <invoice_id>
```

Present:
- **Header**: Invoice number, date, due date, status
- **Customer**: Account name, billing contact, billing address
- **Line items**: Description, quantity, unit price, total
- **Totals**: Subtotal, tax, total amount
- **Payment status**: Paid amount, remaining balance, payment history

### Step 4: Issue the invoice — in the accounting system, not here

`crm invoices create` is **retired (#1340)** and answers 409. The document is
issued in ABRA Flexi (or Xero for the US entity) and reaches the CRM through the
mirror, so there is nothing to create from this side.

What still belongs to the CRM: reviewing what was issued, checking it against
the order, recording settlement, and voiding. A correction to a document the
accounting system issued is a credit note **raised there**, not here.

Validation:
- Verify the account has a valid billing contact and address
- Ensure the invoice amount matches contract terms
- Check for duplicate invoices covering the same period

### Step 5: Send an Invoice

```bash
crm invoices send <invoice_id>
```

Before sending, verify:
- Invoice status is Draft (not already sent)
- Billing contact email is correct
- All line items are accurate
- PO number is included if required by the customer

### Step 6: Record a Payment

```bash
crm invoices record-payment <invoice_id> --amount 5000 --date 2026-03-15 --method wire
```

Capture:
- Payment amount
- Payment date
- Payment method (wire, ACH, check, credit card)
- Reference number or transaction ID
- Partial or full payment

If partial payment, note the remaining balance and follow-up date.

### Step 7: Void an Invoice

```bash
crm invoices void <invoice_id> --reason "Duplicate invoice issued in error"
```

Voiding is appropriate when:
- Invoice was created in error
- Duplicate invoice
- Contract was cancelled before invoicing period

**Warning**: Voiding a paid invoice requires issuing a credit note first. Confirm with the user before proceeding.

### Step 8: Export Invoices to CSV

```bash
crm invoices export
crm invoices export --status overdue --output invoices.csv
```

Export includes all invoice data for the specified period. Useful for:
- Monthly accounting reconciliation
- Importing into external accounting systems
- Audit preparation

### Step 9: Run Aging Report

```bash
crm invoices aging
crm invoices aging --format human --format-type summary   # or --format-type table
```

The aging report shows overdue invoices grouped by age:
- **Current** — Not yet due
- **1-30 days** overdue
- **31-60 days** overdue
- **61-90 days** overdue
- **90+ days** overdue

For each bucket, review:
- Total amount outstanding
- Number of invoices
- Accounts with the largest outstanding balances

Recommend follow-up actions for overdue invoices.

### Step 10: View Billing Schedules

```bash
crm invoices billing-schedules
crm invoices billing-schedules --account <account_id>
crm invoices billing-schedules --order ORDER_ID    # filter to one order
```

Billing schedules show:
- Recurring invoice schedules tied to orders (post-close revenue source of
  truth, ADR 2026-05-04; legacy schedules may still be contract-anchored)
- Next invoice date and amount
- Billing frequency (monthly, quarterly, annually)
- Any upcoming changes (price increases, renewals)

### Step 11: Issue a Credit Note

```bash
crm invoices create-credit-note --invoice <invoice_id> --amount 5000 --reason "Partial refund for service downtime"
```

A credit note is required when:
- Overcharging on an invoice
- Service credit or SLA breach compensation
- Partial refund for early termination
- Correcting a billing error after payment

Capture:
- Original invoice reference
- Credit amount and reason
- Whether to apply to next invoice or issue refund

## Related Rules

- **Payment terms**: a picklist (Net 14, Net 30, Net 60); a proposal needs them set on the Commercials tab before acceptance
- **Credit notes**: must reference the original invoice (`crm invoices create-credit-note --invoice <invoice_id>`)

## Example Prompts

- "Show me all unpaid invoices for Acme Corp"
- "Has the Q1 invoice for order 15 been issued yet?"
- "Record a payment of $75,000 for invoice 203"
- "Void invoice 198, it was a duplicate"
- "Export all invoices from January"
- "Run the aging report — which invoices are overdue?"
- "Show billing schedules for next month"
- "Issue a credit note for $5,000 against invoice 203"
- "/invoice-management"
