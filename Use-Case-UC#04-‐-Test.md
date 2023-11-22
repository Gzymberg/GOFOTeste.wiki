## Scenario Table

| Scenario | 1 | 2 |
| --- | --- | --- |
| Scenario 1 | Main flow | |
| Scenario 2 | Main flow | Exception flow |


## Decision Table

| ID Scenario | 1 | 2 |
| --- | --- | --- |
| Playground Status | available | not available |
| Time Slot | free | free |
| Emails | valid  | invalid | 
| Post Condition | Successfull Message | Mensage informing that the playground is not available and offering another one. Message informing that the email is not correct  | Message informing that the email is not correct |

## Test Flow

### Main Flow

| Title | Info |
| --- | --- |
| Count: | 001 |
| Criticality: | High |
| Test Objects | Operations refering to booking of a playground |
| Test Case | Test the booking of a playground |
| Pre Condition | A team of players, a playground owner, an administrator and a playground properly registered |
| Procedure | 1. Form a team with all three players -> 2. Get player balance before booking -> 3. Enter required inputs for the function -> 4. Call bookByName from administrator and assert that the initial balance minus the expected cost is equal to the current balance minus cost returned from bookByName -> 5. Send an email to every team member with the booking details -> 6. Check every team member inbox and assert that the expected message is in their inbox |
| Expected Result | Cost from booking should be properly calculated and emails should be properly sent |

### Exception Flow

| Title | Info |
| --- | --- |
| Count: | 002 |
| Criticality: | High |
| Test Objects | Operations refering to booking of a playground |
| Test Case | Test the booking of a playground |
| Pre Condition | A team of players, a playground owner, an administrator and a playground properly registered |
| Procedure | 1. Change playground status to not available -> 2. Enter required inputs for the function -> 3. Check if function doesn't return expected result, if it does the exception doesn't work |
| Expected Result | Function should stop and return an incorrect value |
