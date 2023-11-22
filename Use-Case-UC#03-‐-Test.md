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

1. Instantiate Objects
2. Setup (at least) a player, a playground owner with an eWallet, an administrator and a playground
3. Call freeSlots from Playground and get the return string before the booking is made
4. Book a playground for the player (UC04)
5. cancel booking on the player's account
6. Call cancelBooking from Playground for every day booked to clear the schedule
7. Set playground status to available
8. Check if freeSlots function from playground returns the same message after cancelling the booking as it did when the schedule was free

### Exception Flow

Not tested because the cancellation period is never checked on the code when calling cancelBooking from the playground or Cancelbooking from the player