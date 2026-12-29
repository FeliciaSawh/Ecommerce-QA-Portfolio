
# Login Risk Analysis

## Objective

Identify potential risks associated with login functionality
and prioritize testing based on their impact.

## Risk Inventory

| Risk ID | Potential Risk | Impact | Priority |
|---|---|---|---|
| R-001 | Valid users cannot log in | Customers cannot access their accounts | High |
| R-002 | Invalid credentials are accepted | Unauthorized account access | High |
| R-003 | Mandatory field validation does not work | Invalid or incomplete input is processed | High |
| R-004 | Invalid email formats are accepted | Authentication and validation problems | Medium |
| R-005 | Password is visible by default | Exposure of sensitive credentials | High |
| R-006 | Incorrect email case handling | Valid customers may be unable to log in | Medium |
| R-007 | Whitespace is handled incorrectly | Customers may experience login difficulties | Medium |
| R-008 | User cannot recover after a failed login | Customers cannot access their accounts | High |
| R-009 | Session remains active after logout | Unauthorized access to customer information | High |
| R-010 | Repeated failed attempts are not restricted | Increased risk of unauthorized account access | High |

## Open Questions

- Is email matching case-insensitive?
- Are passwords case-sensitive?
- Should email whitespace be automatically trimmed?
- What is the failed login attempt limit?
- Should accounts be temporarily locked?
- How long should an authenticated session remain active?
- What validation and authentication messages should appear?
- Where should the user be redirected after login?

## Notes

- These are potential risks, not confirmed defects.
- Priorities are preliminary and based on potential impact.
- Unconfirmed requirements should be clarified before
  determining whether observed behavior is a defect.
