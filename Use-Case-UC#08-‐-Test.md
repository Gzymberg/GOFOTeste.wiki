## Scenario Table

| Scenario | 1 | 2 |
| --- | --- | --- |
| Scenario 1 | Main flow | |
| Scenario 2 | Main flow | Exception flow |

## Decision Table

| ID Decision | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| User ID | valid | invalid | valid | valid |
| User Book ID | valid | valid | invalid | valid |
| System respond selected player replay | Yes | Yes| Yes | No |
| Buttom | Add to team | Add to team | Add to team | Add to team |
| Post Condition | Mensage informing that the system sent the email and created the team | Mensage informing that user ID is not identified on system | Mensage informing that user don't have a book registred on system | Player leader don't receive the replay |