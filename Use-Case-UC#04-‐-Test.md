## Scenario Table

| Scenario | 1 | 2 |
| --- | --- | --- |
| Scenario 1 | Main flow | |
| Scenario 2 | Main flow | Exception flow 1 |
| Scenario 3 | Main flow | Exception flow 2 |

## Decision Table

| ID Decision | 1 | 2 | 3 |
| --- | --- | --- | --- |
| Playground | available | unavailable | available |
| Time | free | free | free |
| Emails | valid  | valid | invalid |
| Buttom | Book | Book | Book |
| Post Condition | Successfull Message \n Payment Screen | Message informing that the playground is not available and offering another one | Message informing that the email is not correct |