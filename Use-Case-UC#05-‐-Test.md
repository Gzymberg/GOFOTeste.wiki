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
| Expected Result | Cost from booking should be properly calculated and reduced, money won't be sent to playground owner |

### Exception Flow 01

| Title | Info |
| --- | --- |
| Count: | 002 |
| Criticality: | High |
| Test Objects | Operations refering to booking of a playground |
| Test Case | Test the booking of a playground |
| Pre Condition | A player, a playground owner, an administrator and a playground properly registered |
| Procedure | A team of players, a playground owner, an administrator and a playground properly registered |
| Procedure | 1. Instantiate objects -> 2. Pre-enter all required inputs for the register function -> 3. Call menu -> 4. Register Playground Owner -> Login as Playground Owner -> 5. Select Add Playground Function -> 6. Enter relevant information with playground not available -> 7. Login as Admin -> 8. Approve Playground -> 9. Register Player -> 10. Login as Player with incorrect email -> 11. Select Booking -> 12. Enter relevant information |
| Expected Result | System should ask for correct email and break |

### Exception Flow 02

| Title | Info |
| --- | --- |
| Count: | 003 |
| Criticality: | High |
| Test Objects | Operations refering to booking of a playground |
| Test Case | Test the booking of a playground |
| Pre Condition | A player, a playground owner, an administrator and a playground properly registered |
| Procedure | A team of players, a playground owner, an administrator and a playground properly registered |
| Procedure | 1. Instantiate objects -> 2. Pre-enter all required inputs for the register function -> 3. Call menu -> 4. Register Playground Owner -> Login as Playground Owner -> 5. Select Add Playground Function -> 6. Enter relevant information with playground not available -> 7. Login as Admin -> 8. Approve Playground -> 9. Register Player with less balance than required -> 10. Login as Player -> 11. Select Booking -> 12. Enter relevant information |
| Expected Result | System should say player doesn't have enough money |