# Functional Requirements: Buggy Cars Rating

[← Back to Test Plan](../Test-Plan.md)

## Registration

| ID | Requirement |
|----|-------------|
| REQ 01.1 |	The "First Name", "Last Name", and "Login" fields in the registration form have no specific format requirements.
| REQ 01.2 |	The password must contain at least 8 characters, including at least one uppercase letter, one lowercase letter, one digit, and one special character.
| REQ 01.3 |	Lithuanian characters must be allowed in the password field.
| REQ 01.4 |	Password requirements must be visible to the user.
| REQ 01.5 |	The user's login must be unique. When attempting to register with an existing login, an error message must be displayed indicating that the user already exists.

## Voting	

| ID | Requirement |
|----|-------------|
| REQ 02.1 |	Only registered and authenticated users can vote.
| REQ 02.2 |	Users must be able to withdraw their votes.
| REQ 02.3 |	Users cannot vote for the same car more than once but can vote for different cars.

## Navigation and Buttons	

| ID | Requirement |
|----|-------------|
| REQ 03.1 |	Users must be able to navigate to the desired pages and view the information relevant to each page.
