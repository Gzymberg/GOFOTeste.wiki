## Scenario Table

| Scenario | 1 | 2 |
| --- | --- | --- |
| Scenario 1 | Main flow | |
| Scenario 2 | Main flow | Exception flow |

## Decision Table

| ID Scenario | 1 | 2 |
| --- | --- | --- |
| User ID | valid | valid |
| User Book ID | valid | valid |
| System respond selected player replay | Yes | No |
| Buttom | Add to team | Add to team |
| Post Condition | Mensage informing that the system sent the email and created the team | Player leader don't receive the replay |

## Test Script

| Title | Info |
| --- | --- |
| Count: | 001 |
| Criticality: | Low |
| Test Objects | Creation of teams using email |
| Test Case | Test the creation of teams |
| Pre Condition | The player must be register in system and he book playground |
| Procedure | 1. Initialization of both players -> 2. Initialization of the playground's schedule -> 3. Initialization of a playground -> 4. Initialization of player's UI -> 5. User enters 4 on the menu -> 6. User wishes to add 1 member -> 7. User inputs other player's email -> 8. System adds player to the team |
| Expected Result | System adds player to team and notify leader |

| Title | Info |
| --- | --- |
| Count: | 002 |
| Criticality: | Low |
| Test Objects | Creation of teams using email |
| Test Case | Test the creation of teams with invalid email |
| Pre Condition | The player must be register in system and he book playground |
| Procedure | 1. Initialization of both players -> 2. Initialization of the playground's schedule -> 3. Initialization of a playground -> 4. Initialization of player's UI -> 5. User enters 4 on the menu -> 6. User wishes to add 1 member -> 7. User inputs other player's email -> 8. System doesn't find player with typed email |
| Expected Result | System don't notify entry of the new member on team |