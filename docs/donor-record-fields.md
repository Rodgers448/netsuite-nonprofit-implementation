# Donor and Constituent Record Fields

Sanitized specification for the donor/constituent record structure implemented in NetSuite for Nonprofits.

## Personal and contact information

| Field | Type | Notes |
|---|---|---|
| Full name / Organization name | Standard | Individual or organization constituent |
| Address | Standard | Mailing and physical |
| Phone | Standard | Include preferred phone flag |
| Email | Standard | Primary email for communication and receipts |

## Donor motivation

A maintainable dropdown/custom list capturing why a donor gives. Staff can add or edit values without developer involvement.

Example values:
- Parent or grandparent of a participant
- Alumni
- Music teacher
- Member of a partner ensemble
- Community musician (with instrument sub-field)
- Community supporter
- Other

## Relationship ownership

| Field | Type | Notes |
|---|---|---|
| Relationship owner | Custom field or linked employee/volunteer record | Identifies the staff member or volunteer who holds the primary relationship |
| Owner role | Text or dropdown | Staff, board, volunteer |

## Appeal response tracking

Design decision: use **campaign records** for appeals, with custom fields only where campaign standard fields do not fit.

| Field | Type | Notes |
|---|---|---|
| Appeal / campaign | Linked campaign record | Distinguishable appeals such as Spring Appeal, Year-End Appeal |
| Responded | Checkbox or derived | True when a gift is linked to the appeal |
| Amount given to appeal | Derived from linked transactions or custom currency field | Used for appeal totals |

## Giving history

- **Lifetime giving total:** calculated metric displayed on the record.
- **Recent transaction history:** most recent two years visible by default.
- **Older history:** accessible through a saved search or drill-down, not displayed prominently.

## Communication and acknowledgment preferences

| Field | Type | Values / notes |
|---|---|---|
| Communication preference | Multi-select or dropdown | Do not call, mail preferred, email preferred |
| Anonymous donor | Checkbox | Suppresses public recognition; finance still sees it for receipting |

## Gift method

Dropdown values:
- CanadaHelps
- Cheque
- E-transfer
- Stripe
- Other

## Notes

Free-text field for general notes, personal details, or relationship context the team should know.

## Receipting

- Charitable tax receipt template compliant with CRA requirements.
- Batch receipting workflow.
- Staff training on receipt issuance and compliance considerations.

## Sanitization

All field values and examples here are generic. No real donor names, emails, amounts, or client-specific list values are included.
