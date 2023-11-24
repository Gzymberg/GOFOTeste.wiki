## Scenario Table

| Scenario | 1 | 2 |
| --- | --- | --- |
| Scenario 1 | Main flow | |
| Scenario 2 | Main flow | Exception flow |

## Decision Table

| ID Scenario | 1 | 2 |
| --- | --- | --- |
| Playground Name | valid | valid |
| Cancellation Period | valid| invalid |
| Booking Day | valid | valid |
| Post Condition | "Cancel Booking" and update slot to "free" | ERROR: "The cancellation period has been expired" |

## Test Flow

### Main Flow 
### Main Flow

| Title | Info |
| --- | --- |
| Count: | 001 |
| Criticality: | High |
| Test Objects | Operations refering to registration of users |
| Test Case | Test the register of an user |
| Pre Condition | The player booking |
| Procedure | 1. Instantiate objects -> 2. Pre-enter all required inputs for the register function -> 3. Call menu -> 4. Register Playground Owner -> Login as Playground Owner -> 5. Select Add Playground Function -> 6. Enter relevant information -> 7. Login as Admin -> 8. Approve Playground -> 9. Register Player -> 10. Login as Player -> 11. Select Booking -> 12. Enter relevant information -> 13. Select Cancel Booking -> 14. Enter relevant information -> 15. Login as Playground Owner -> 16. Select view inbox -> 17. Select Cancel Booking -> 18. Enter relevant information |
| Expected Result | Booking was done sucessfully |


### Exception Flow

Not tested because the cancellation period is never checked on the code when calling cancelBooking from the playground or Cancelbooking from the player