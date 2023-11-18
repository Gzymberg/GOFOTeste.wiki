## Scenario Table

| Scenario | 1 | 2 |
| --- | --- | --- |
| Scenario 1 | Main flow | |
| Scenario 2 | Main flow | Exception flow |

## Decision Table

| ID Decision | 1 | 2 |
| --- | --- | --- |
| Playground Name | valid | valid |
| Price | valid | valid |
| Cancellation Period | Not passed | Passed |
| Booking Day | valid | valid |
| Buttom | Cancel booking | Cancel booking |
| Post Condition | "Cancel Booking" and update slot to "free" | ERROR: "The cancellation period has been expired" |