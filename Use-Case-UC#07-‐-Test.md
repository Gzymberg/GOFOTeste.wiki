## Scenario Table

| Scenario | 1 | 2 |
| --- | --- | --- |
| Scenario 1 | Main flow | |
| Scenario 2 | Main flow | Exception flow |

## Decision Table

| ID Decision | 1 | 2 | 3 |
| --- | --- | --- | --- |
| User ID | valid | invalid | valid |
| Report | valid | valid | valid |
| Admin solve | Yes | Yes | No |
| Buttom | Send | Send | Send |
| Post Condition | Admin send a success mensage to the player re-active the playground | Mensage informing that user ID is not identified on system | Admin send a failure mensage to the player and Admin delete the playground |