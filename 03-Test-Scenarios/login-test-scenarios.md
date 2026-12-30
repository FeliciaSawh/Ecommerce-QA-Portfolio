
# Login Test Scenarios

## Project Information

- Application: Practice Software Testing - Toolshop
- URL: https://practicesoftwaretesting.com/
- Feature: Login and Authentication
- Tester: Felicia Sawh
- Test Level: System Testing
- Testing Approach: Manual Black-box Testing

## Objective

Verify login functionality, input validation, error handling,
password visibility and session management.

## Test Scenarios

| ID | Test Scenario | Expected Result | Test Type | Priority |
|---|---|---|---|---|
| TS-LOGIN-001 | Verify login with valid credentials | User successfully authenticates and accesses their account | Positive | High |
| TS-LOGIN-002 | Verify login with a registered email and incorrect password | Authentication is denied and an appropriate error message is displayed | Negative | High |
| TS-LOGIN-003 | Verify login with an unregistered email address | Authentication is denied and an appropriate generic error message is displayed | Negative | High |
| TS-LOGIN-004 | Verify login with both fields empty | Required-field validation messages are displayed and authentication is prevented | Negative | High |
| TS-LOGIN-005 | Verify login with an empty email field | Email is identified as mandatory and authentication is prevented | Negative | High |
| TS-LOGIN-006 | Verify login with an empty password field | Password is identified as mandatory and authentication is prevented | Negative | High |
| TS-LOGIN-007 | Verify login with an invalid email format | An appropriate email validation message is displayed and authentication is prevented | Negative | Medium |
| TS-LOGIN-008 | Verify login with an uppercase email address | Authentication follows the specified email case-sensitivity requirements | Input Validation | Medium |
| TS-LOGIN-009 | Verify login with leading and trailing whitespace in the email address | Whitespace is trimmed or rejected according to requirements | Input Validation | Medium |
| TS-LOGIN-010 | Verify password visibility toggle | Password becomes visible and masked without changing its value | Positive | Medium |
| TS-LOGIN-011 | Verify password case sensitivity | Authentication is denied when the entered password differs in letter case | Negative | High |
| TS-LOGIN-012 | Verify successful login after correcting an incorrect password | Previous error is cleared and user successfully authenticates | Error Recovery | High |
| TS-LOGIN-013 | Verify repeated unsuccessful login attempts | Authentication is denied and configured security restrictions are applied | Negative / Security | High |
| TS-LOGIN-014 | Verify password recovery link | User is redirected to the password recovery page | Positive | Medium |
| TS-LOGIN-015 | Verify browser Back button after logout | User remains unauthenticated and protected account information is inaccessible | Negative / Security | High |

## Open Requirements Questions

- Should email addresses be treated as case-insensitive?
- Should leading and trailing whitespace be automatically trimmed?
- What error messages should be displayed?
- What is the maximum number of unsuccessful login attempts?
- Should accounts be temporarily locked after failed attempts?
- Where should users be redirected after successful login?

## Assumptions and Limitations

- Expected results are preliminary where formal requirements
  are unavailable.
- Priorities are assigned based on estimated business and
  security risks.
- Unconfirmed requirements require clarification.
- Test scenarios have not yet been formally executed.
