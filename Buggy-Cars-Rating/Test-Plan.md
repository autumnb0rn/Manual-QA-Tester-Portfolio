# Test Plan: Buggy Cars Rating

## 📑 Project Documents

- 📋 [Functional Requirements](./Functional-Requirements/functional-requirements.md)
- ✅ [Test Cases](./Test-Cases)
- 🐞 [Bug Reports](./Bug-Reports)
- ♿ [Non-Functional Defects](./Non-Functional-Defects/non-functional-defects.md)
- 🔌 [API Tests](./API-Tests)
- 📊 [Test Summary Report](./Test-Summary-Report.md)

---

## 1. Project Overview

Project: Buggy Cars Rating

Website: https://buggy.justtestit.org/

Testing approach: Manual testing

Buggy Cars Rating is a web application that allows users to register, log in, view car information, and vote for their favourite cars.

## 2. Testing Objectives

1. Verify that the application meets functional requirements.
2. Identify and document software defects.
3. Evaluate usability and accessibility.
4. Verify application behaviour on mobile devices.
5. Assess product quality and provide release recommendations.

## 3. In Scope

1. Registration form – validation of First Name, Last Name, and Password requirements.
2. Login functionality – verification of messages displayed after successful and unsuccessful login attempts.
3. Voting functionality – verification of whether users can vote multiple times for the same car and withdraw their votes.
4. Mobile responsiveness – verification of the website's adaptability to mobile screen sizes, WCAG accessibility checks, and mobile testing checklist execution.
5. Car details pages – verification of car information, images, alternative text, and colour contrast.

## 4. Out of Scope

1. Payment functionality – the website does not provide any payment features.
2. Security testing – penetration testing and attempts to gain unauthorised access to user accounts.
3. Load and performance testing – evaluation of website loading speed, stability, and behaviour under load.
4. Personal information management – entering and updating personal information in the user profile is excluded, as testing the core functionality of the website has higher priority.

## 5. Testing Types

- Functional Testing
- Non-functional Testing
- Positive Testing
- Negative Testing
- Exploratory Testing
- Mobile Testing
- Accessibility Testing
- API Testing

## 6. Test Design Techniques

- Equivalence Partitioning (EP)
- Boundary Value Analysis (BVA)
- Error Guessing

## 7. Test Environment

- Desktop browser: Google Chrome
- Operating system: Windows 10 Chrome Version 156.0.8078.49 (Official Build) (64-bit)
- Mobile device: iPhone 15 Pro Max
- Tablet device emulation: iPad Pro 13

## 8. Testing Tools

- Jira – defect reporting and tracking.
- Testomat.io – test case management and execution.
- Postman – API testing.
- Chrome DevTools – network analysis and mobile emulation.
- Microsoft Excel – test documentation and metrics.

## 9. Entry Criteria

- The initial testing assignment was received with limited information about the application and its requirements.
- The tester was given the opportunity to ask the Product Owner five clarification questions to better understand the expected system behaviour and business requirements.
- Based on the Product Owner's responses, functional requirements were identified and documented.
- The testing scope was defined based on the clarified requirements.
- The application and testing environment were available for testing.

## 10. Exit Criteria

- All planned test cases have been executed.
- Identified defects have been documented.
- Critical and high-priority defects have been reviewed.
- Test results and metrics have been collected.
- Test summary report and release recommendation have been prepared.

## 11. Risks

- Lack of detailed requirements documentation. Users may encounter unexpected system behaviour because not all functionalities and business rules are clearly defined.
- Registration functionality risk. Incorrect validation of registration fields may prevent users from successfully creating an account.
- Voting functionality risk. If voting rules are not implemented correctly, users' votes may not be recorded or may be recorded incorrectly.
- Untested system behaviour under high load. It is unknown how the website will perform when a large number of users access it simultaneously.
- Password recovery limitations. Users may be unable to recover their passwords because the registration form does not include an email address field.
- Limited testing time. Some defects may remain undetected and only become apparent when users start using the website.
