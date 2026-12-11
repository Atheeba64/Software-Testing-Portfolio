# Login Application – Test Cases

**Module:** User Login

**Testing Type:** Manual Functional Testing

**Objective:** To verify that the login functionality works correctly under different conditions.

| Test ID | Test Scenario | Test Data | Expected Result |
|---|---|---|---|
| TC01 | Valid login | Valid username and password | Login successful |
| TC02 | Invalid password | Valid username, wrong password | Error message displayed |
| TC03 | Invalid username | Wrong username | Login rejected |
| TC04 | Empty username | Password entered | Username validation displayed |
| TC05 | Empty password | Username entered | Password validation displayed |
| TC06 | Both fields empty | No input | Required field validation |
| TC07 | Password masking | Enter password | Password characters masked |
| TC08 | Special characters | Special characters in input | Application handles input safely |
| TC09 | Multiple login attempts | Repeated invalid login | Expected security behaviour |
| TC10 | Logout | Click logout | User successfully logged out |

**Test Execution Status:** To Be Tested

**Note:** These are designed test scenarios. Actual results will be recorded after execution.
