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
| Procedure | 1. Instantiate objects -> 2. Pre-enter all required inputs for the register function -> 3. Call menu -> 4. Register Playground Owner -> Login as Playground Owner -> 5. Select Add Playground Function -> 6. Enter relevant information -> 7. Login as Admin -> 8. Approve Playground -> 9. Register Player -> 10. Login as Player -> 11. Select Booking -> 12. Enter relevant information |
| Expected Result | Cost from booking should be properly calculated, emails not sent and team not created |

### Exception Flow 01

| Title | Info |
| --- | --- |
| Count: | 002 |
| Criticality: | High |
| Test Objects | Operations refering to booking of a playground |
| Test Case | Test the booking of a playground |
| Pre Condition | A player, a playground owner, an administrator and a playground properly registered |
| Procedure | A team of players, a playground owner, an administrator and a playground properly registered |
| Procedure | 1. Instantiate objects -> 2. Pre-enter all required inputs for the register function -> 3. Call menu -> 4. Register Playground Owner -> Login as Playground Owner -> 5. Select Add Playground Function -> 6. Enter relevant information with playground not available -> 7. Login as Admin -> 8. Approve Playground -> 9. Register Player -> 10. Login as Player -> 11. Select Booking -> 12. Enter relevant information |
| Expected Result | Function should stop and return an incorrect value |

### Exception Flow 02

Exception not programmed because there's no function to send emails in the UI, so there's no point in creating a team if I can't send them emails about the booking. Also, email won't be send automatically after booking.