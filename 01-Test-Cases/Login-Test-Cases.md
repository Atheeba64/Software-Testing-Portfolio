# Login Application – Test Cases

**Module:** User Login  
**Testing Type:** Manual Functional Testing

## Objective
To verify that the login functionality works correctly under valid, invalid, and boundary input conditions.

## Test Cases

| Test ID | Test Scenario | Test Data | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| TC01 | Valid login | Valid username and password | User should successfully log in and access the application. | Login successful. User redirected to Products page. | Passed |
| TC02 | Invalid password | Valid username, incorrect password | Appropriate error message should be displayed. | Application rejected login and displayed: "Username and password do not match any user in this service." | Passed |
| TC03 | Invalid username | Incorrect username | Login should be rejected with an appropriate error message. | Application rejected login and displayed an invalid username/password error message. | Passed |
| TC04 | Empty username | Empty username, valid password | Username validation message should be displayed. |Application displayed a username required validation message and prevented login. | Passed |
| TC05 | Empty password | Valid username, empty password | Password validation message should be displayed. | Application displayed a password required validation message and prevented login. | Passed |
| TC06 | Both fields empty | No input | Required field validation should be displayed. | Application displayed a required field validation message and prevented login. | Passed |
| TC07 | Password masking | Enter password | Password characters should remain masked. | Password characters were displayed in masked format. | Passed |
| TC08 | Special characters | Special characters in input | Application should handle input safely. | Application rejected invalid credentials containing special characters and displayed an appropriate error message. | Passed |
| TC09 | Multiple login attempts | Repeated invalid login attempts | Application should follow its expected authentication and security behaviour. | Application rejected all three invalid login attempts and displayed an appropriate error message each time. No unexpected application behaviour was observed. | Passed |
| TC10 | Logout | Click logout after successful login | User session should end and protected pages should no longer be accessible. | User successfully logged out and access to the protected inventory page was prevented. | Passed |

## Test Execution Summary

| Metric | Count |
|---|---:|
| Total Test Cases | 10 |
| Executed | 10 |
| Passed | 10 |
| Failed | 0 |
| Blocked | 0 |
| Pending | 0 |

## Notes
- These test cases are designed for manual functional testing.
- Actual results and statuses must be updated after executing each test.
- Security-related behaviour should be verified against the application's requirements.
