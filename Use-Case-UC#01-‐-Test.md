## Scenario Table

| Scenario | 1 | 2 |
| --- | --- | --- |
| Scenario 1 | Main flow | |
| Scenario 2 | Main flow | Exception flow |

## Decision Table

| ID Scenario | 1 | 2 |
| --- | --- | --- |
| Name | valid | invalid |
| Email | valid | valid |
| Password | valid | valid |
| Phone Number | valid | valid |
| Location | valid | valid |
| Post Condition | User profile page | ERROR: invalid type "name" |

## Test Flow

### Main Flow

| Title | Info |
| --- | --- |
| Count: | 001 |
| Criticality: | High |
| Test Objects | Operations refering to registration of users |
| Test Case | Test the register of an user |
| Pre Condition | User information to enter on system |
| Procedure | 1. Instantiate objects -> 2. Pre-enter all required inputs for the register function -> 3. Call menu -> 4. Register User with valid information |
| Expected Result | System should have registered user with correct informations |

### Exception Flow

| Title | Info |
| --- | --- |
| Count: | 002 |
| Criticality: | High |
| Test Objects | Operations refering to registration of users |
| Test Case | Test register of user with incorrect name |
| Pre Condition | User information to enter on system |
| Procedure | 1. Instantiate objects -> 2. Pre-enter all required inputs for the register function, with name being incorrect -> 4. Register User with invalid information |
| Expected Result | System should ask for a valid input and break function |
