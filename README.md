# NetSuite for Nonprofits — Implementation & Phase 2 Case Study

A sanitized portfolio walkthrough of a NetSuite for Nonprofits implementation and ongoing optimisation roadmap for a youth arts nonprofit.

> **Sanitized notice:** This repository is a generic architecture and process portfolio piece based on a real nonprofit NetSuite engagement. Client identity, staff names, emails, financial figures, donor records, and contract text have been removed or replaced with placeholders in accordance with a Non-Disclosure Agreement. No client data is stored here.

## Phase 1 — Initial configuration and training (delivered)

The nonprofit migrated from QuickBooks to NetSuite for Nonprofits. The first engagement covered:

1. **User accounts and permissions** — five role-based accounts, with financial data restricted from non-financial and shared accounts.
2. **CRM configuration** — constituent records, interaction logging, campaign and activity tracking, and safe navigation by role.
3. **Donor and constituent structure** — custom fields for donor motivation, relationship ownership, appeal response, giving history, communication preferences, anonymity, gift method, and notes.
4. **Charitable receipting** — receipt template setup, batch receipting workflow, and compliance training.
5. **Invoicing** — generating invoices, applying full and partial payments, and tracking outstanding balances.
6. **Stripe integration** — mapping payments into NetSuite, recording processing fees, documenting manual reconciliation steps, and staff training.
7. **Grant tracking** — application records, requested vs. received amounts, statuses, milestones, deadlines, notes, and attachments.
8. **Financial processes and reporting** — expense submission and approval workflows, budget entry, budget vs. actuals, P&L by month/quarter/year, and board dashboards or scheduled reports.

## Phase 2 — Follow-on roadmap (proposed)

The original contract placed several high-value areas out of scope. These become natural next-phase projects once staff are comfortable in the system:

1. **Third-party integrations**
   - CanadaHelps donations auto-imported (CSV or middleware like Make.com/Celigo) with donor and appeal tags.
   - Email marketing sync (Mailchimp / Constant Contact) using donor communication preferences and appeal segments.
   - Bank feeds and automated reconciliation for Canadian bank accounts (e-transfers, cheques).

2. **Custom SuiteScript and workflow automation**
   - Automated CRA charitable receipting and emailing on payment clearing, respecting the anonymous donor flag.
   - Automated grant and reporting deadline reminders for board members (30/14/7 days).
   - Program tuition and installment billing, including sibling discounts and scholarship splits.

3. **Historical data migration**
   - Full QuickBooks historical import for multi-year comparative reporting and donor retention analysis.

4. **Ongoing managed administration retainer**
   - Monthly support hours covering user onboarding/offboarding, saved searches, board report tweaks, release updates, and Stripe reconciliation troubleshooting.

## Documentation

| Document | Purpose |
|---|---|
| [Role and permissions matrix](docs/role-permissions-matrix.md) | Access model and financial data restrictions |
| [Donor record fields](docs/donor-record-fields.md) | Custom fields, calculated metrics, and preferences |
| [Appeal tracking design](docs/appeal-tracking-design.md) | Custom fields vs. campaign records decision |
| [Stripe reconciliation](docs/stripe-reconciliation.md) | Transaction mapping and fee handling |
| [Grant tracking](docs/grant-tracking.md) | Grant records, milestones, and deadlines |
| [Reports and dashboards](docs/reports-dashboards.md) | P&L, budget vs. actuals, and board delivery |
| [Training plan](docs/training-plan.md) | Audience-based training outline |
| [Phase 2 roadmap](docs/phase2-roadmap.md) | Follow-on integrations, automation, migration and retainer |

## Out of scope (Phase 1)

- Ongoing NetSuite administration beyond the engagement
- Custom development or scripting beyond standard configuration
- Integrations other than Stripe
- Payroll processing setup

## Author

John Rodgers Ouma, NetSuite consultant and integration specialist, Nairobi.
