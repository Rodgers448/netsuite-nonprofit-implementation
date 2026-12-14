# Role and Permissions Matrix

Sanitized access model for a five-user NetSuite for Nonprofits implementation.

## Roles

| Role | Primary purpose | Financial access |
|---|---|---|
| Administrator | System configuration and strategic oversight | Full |
| Executive | Read-only leadership visibility and approvals | Read-only / limited |
| Finance and Billing | Invoicing, payments, receipts, reconciliation | Full operational |
| Community Engagement (shared) | Constituent interaction and outreach | None |
| Board / Grant Writer (optional) | Grant records and reporting | Restricted to grant tracking |

## Access rules

1. **Financial isolation**
   - The shared Community Engagement account must not see invoices, payments, credit memos, bank data, or financial reports.
   - Any custom donor record fields containing gift amounts, lifetime giving, or appeal totals are hidden from non-financial roles.
   - Board-level financial reports are restricted to Executive, Finance, and Administrator roles.

2. **Donor and constituent records**
   - Community Engagement can view and edit contact details, notes, and interaction logs.
   - Gift history, payment methods, and lifetime giving values are visible only to Finance and Executive roles.
   - The anonymous donor flag is visible to finance staff for receipting, but not exposed on public-facing lists.

3. **Invoicing and receipting**
   - Only Finance and Billing can generate invoices, apply payments, issue charitable receipts, or run batch receipting.
   - Administrators can configure templates and approval workflows, but day-to-day entry follows role separation.

4. **Grant tracking**
   - Grant application records are accessible to the grant writer or board designee and Finance.
   - Deadline reminders can be scheduled without granting access to unrelated financial transactions.

5. **Least privilege defaults**
   - New users receive no financial permissions by default.
   - Shared or volunteer accounts are time-bound and reviewed at board turnover.
   - Administrator access is used only for configuration and is revoked within five business days of engagement close.

## Notes

- NetSuite role names and permission level names will vary by edition; this matrix describes the intended access model, not literal checkbox labels.
- Sanitized for portfolio use. No real staff names, emails, or account IDs are included.
