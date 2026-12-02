# Test Summary Report: Buggy Cars Rating

[← Back to Test Plan](./Test-Plan.md)

## 1. Project Overview

- **Project:** Buggy Cars Rating
- **Website:** https://buggy.justtestit.org/
- **Testing approach:** Manual Testing

## 2. Testing Objectives

- Verify user registration functionality.
- Verify successful and unsuccessful login attempts.
- Verify voting functionality.
- Verify the ability to withdraw a previously submitted vote.
- Verify that users can view the list of cars and access detailed car information.

## 3. Testing Scope

### In Scope

- Registration form and password validation.
- Login functionality and system messages.
- Voting functionality, duplicate voting prevention, and vote withdrawal.
- Navigation and car details pages.
- Mobile responsiveness.
- Accessibility testing (WCAG).

### Out of Scope

- Payment functionality.
- Security and penetration testing.
- Load and performance testing.
- Personal information management in the user profile.

## 4. Test Execution Results

| Metric | Count | Percentage (%) |
|--------|-------|----------------|
| Total test cases | 27 | 100% |
| Executed test cases | 27 | 100% |
| Passed | 14 | 51,85% |
| Failed | 13 | 48,15% |
| Blocked | 0 | 0% |
| Not Run | 0 | 0% |
| Identified defects | 13 | 48,15% |
| Critical priority defects | 9 | 69,23% |
| High priority defects | 3 | 23,08% |
| Medium, Low, Lowest priority defects | 1 | 7,69% |

## 5. Key Defects/Findings

### Key Defects

- [Registration] Password shorter than 8 characters (1 character) – REQ 01.2.
- [Registration] Programming code is displayed in the registration form when the password field is empty (0 characters) – REQ 01.2.
- [Voting] Vote withdrawal functionality is missing – REQ 02.2.

### Key Findings

- Programming code fragments are displayed in the registration form during password and login validation.
- Vote withdrawal functionality is missing.
- Not all password requirements are displayed in one place. Additionally, Lithuanian characters are not accepted in the password field, despite the specified requirements.
- There is no option to recover a password via email.

## 6. Remaining Risks

- Potential security vulnerabilities remain unassessed because security testing was not performed.
- Since load testing was not performed, it is unknown how the website will behave when a large number of users access it simultaneously.
- Due to limited requirements documentation, some functional scenarios may remain untested.
- Due to limited testing time, some defects may remain undetected.
- Unclear password recovery functionality may cause difficulties for users who have forgotten their passwords.

## 7. Release Recommendation

**Recommendation:** release is not recommended at this stage.

**Reasons:**

- The identified defects may negatively affect registration, login, and voting functionality.
- Unclear system messages may confuse users.
- The lack of vote withdrawal functionality does not comply with REQ 02.2.
- Insufficient accessibility may make it difficult for users to interact with the website on mobile devices.

**Release conditions:**

- Resolve all critical and high-priority defects before releasing the website.
- Perform regression testing to ensure that the implemented changes have not negatively affected previously working functionality.
- Clarify undefined requirements with the Product Owner, particularly those related to password recovery and voting functionality.
- Plan additional security and load testing before the final release.
