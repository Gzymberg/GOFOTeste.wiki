## Scenario Table

| Scenario | 1 | 2 |
| --- | --- | --- |
| Scenario 1 | Main flow | |
| Scenario 2 | Main flow | Exception flow 1 |
| Scenario 3 | Main flow | Exception flow 2 |
| Scenario 4 | Main flow | Exception flow 3 |

## Decision Table

| ID Decision | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| Id | valid | invalid | valid | valid |
| Password | valid | valid | valid | invalid |
| Money | enough | enough | not enough | enough |
| Buttom | Transfer Money | Transfer Money | Transfer Money | Transfer Money |
| Post Condition | Successfull Message | ERROR: "Id" entered not found | Message informing that the money is not enough | ERROR: Wrong password entered |