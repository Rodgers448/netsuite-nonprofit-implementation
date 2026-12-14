# Appeal Response Tracking Design

Sanitized design note for recording fundraising appeal responses in NetSuite for Nonprofits.

## Decision

Use **NetSuite Campaign records** as the primary container for each fundraising appeal (e.g., Spring Appeal, Year-End Appeal). Use custom fields only for attributes that Campaign records do not natively support.

## Why campaigns instead of a flat dropdown

- Appeals are recurring and need their own start/end dates, goals, and reporting.
- Donations and gifts can link directly to a campaign.
- Campaign reports can show total raised, donor count, and average gift.
- New appeals can be created by staff without changing field lists.

## Custom fields added

| Field | Type | Where | Purpose |
|---|---|---|---|
| Appeal response flag | Checkbox | Constituent / transaction | Marks that the donor responded to an appeal |
| Appeal amount | Currency | Linked gift or custom record | Tracks amount given to a specific appeal |
| Appeal name | Text or campaign link | Response record | Distinguishes Spring Appeal, Year-End Appeal, etc. |

## Workflow

1. Staff create a Campaign record for the appeal.
2. Gifts or payments are linked to that campaign.
3. The constituent record shows response status and amount given.
4. Appeal totals roll up from linked transactions.

## Reporting

- Appeal response rate = responding donors / donors contacted.
- Total raised by appeal.
- Average gift per appeal.
- Donor list by appeal for follow-up and acknowledgment.

## Notes

- All example names and values are generic.
- No real donor, appeal, or campaign data is included.
