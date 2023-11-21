## Scenario Table

| Scenario | 1 | 2 |
| --- | --- | --- |
| Scenario 1 | Main flow | |
| Scenario 2 | Main flow | Exception flow |


## Decision Table

| ID Scenario | 1 | 2 |
| --- | --- | --- |
| User Id | valid | invalid |
| Password | valid | valid | 
| Money | enough | not enough|
| Buttom | Transfer Money | Transfer Money | 
| Post Condition | Successfull Mensage | ERROR: "Id" entered not found. Mensage informing that the money is not enough |