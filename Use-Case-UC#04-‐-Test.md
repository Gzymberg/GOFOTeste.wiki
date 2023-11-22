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

1. Instantiate Objects
2. Setup 3 players, a playground owner with an eWallet, an administrator and a playground
3. Form a team with all three players
4. Get player balance before booking
5. Enter required inputs for the function
6. Call bookByName from administrator and assert that the initial balance minus the expected cost is equal to the current balance minus cost returned from bookByName
7. Send an email to every team member with the booking details
8. Check every team member inbox and assert that the expected message is in their inbox

### Exception Flow

1. Instantiate Objects
2. Setup 3 players, a playground owner with an eWallet, an administrator and a playground
3. Form a team with all three players
4. Change playground status to not available
5. Enter required inputs for the function
6. Check if function doesn't return expected result, if it does the exception doesn't work

