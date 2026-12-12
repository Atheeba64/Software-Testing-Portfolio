# Bug Report 01 – Empty Login Validation

**Module:** User Authentication

**Severity:** Not Applicable

**Priority:** Not Applicable

**Precondition:** Login page is accessible.

## Steps to Reproduce

1. Open the login page.
2. Leave the username field empty.
3. Leave the password field empty.
4. Click the Login button.

## Expected Result

The application should prevent login and display appropriate validation messages for the empty fields.

## Actual Result

The application displayed a required-field validation message and prevented login.

## Status

Not Reproducible – No Defect Identified

## Additional Notes

- The suspected issue was tested using the Sauce Demo application.
- The application behaved as expected during the test.
- No defect was identified for this scenario.
- The original potential bug was closed based on the observed test result.
