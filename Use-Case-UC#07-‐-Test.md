## Scenario Table

| Scenario | 1 | 2 |
| --- | --- | --- |
| Scenario 1 | Main flow | |
| Scenario 2 | Main flow | Exception flow |

## Decision Table

| ID Scenario | 1 | 2 |
| --- | --- | --- |
| User ID | valid | valid |
| Report | valid | valid |
| Admin solve | Yes | No |
| Buttom | Send | Send | Send |
| Post Condition | Admin send a success mensage to the player re-active the playground | Admin send a failure mensage to the player and delete the playground |

## Test Script

| Title | Info |
| --- | --- |
| Count: | 001 |
| Criticality: | Medium |
| Test Objects | Create a report about the playground |
| Test Case | Test process of creating a report |
| Pre Condition | The player must be register in system |
| Procedure | 1. User selects 7 to create a new complain -> 2. Player writes if he's a player or playground owner -> 3. User enters email -> 4. Player write the complain |
| Expected Result | System adds complain to admin's complain list and admin solves the issue |

| Title | Info |
| --- | --- |
| Count: | 002 |
| Criticality: | Medium |
| Test Objects | Create a report about the playground |
| Test Case | Test process of creating a report |
| Pre Condition | The player must be register in system |
| Procedure | 1. User selects 7 to create a new complain -> 2. Player writes if he's a player or playground owner -> 3. User enters email -> 4. Player write the complain |
| Expected Result | System adds complain to admin's complain list and admin deletes playground |