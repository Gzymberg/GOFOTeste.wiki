## Scenario Table

| Scenario | 1 | 2 |
| --- | --- | --- |
| Scenario 1 | Main flow | |
| Scenario 2 | Main flow | Exception flow |

## Decision Table

| ID Scenario | 1 | 2 |
| --- | --- | --- |
| Location | valid | empty |
| Size | valid | valid |
| Available Hours | valid | valid |
| Price per Hour | valid | valid |
| Cancellation Period | valid | valid |
| Post Condition | Playground information page | ERROR: "Please enter the "location" |

## Test Flow

### Main Flow

| Title | Info |
| --- | --- |
| Count: | 001 |
| Criticality: | High |
| Test Objects | Operations refering to registration of playgrounds |
| Test Case | Test the register of a playground |
| Pre Condition | Playground and Playground owner information |
| Procedure |1. Instantiate objects -> 2. Pre-enter all required inputs for the register function -> 3. Call menu -> 4. Register Playground Owner -> Login as Playground Owner -> 5. Select Add Playground Function -> 6. Enter relevant information |
| Expected Result | Playground was added to the system and to the playground owner |

### Exception Flow

| Title | Info |
| --- | --- |
| Count: | 002 |
| Criticality: | High |
| Test Objects | Operations refering to registration of playgrounds |
| Test Case | Test the register of a playground |
| Pre Condition | Playground and Playground owner information |
| Procedure |1. Instantiate objects -> 2. Pre-enter all required inputs for the register function -> 3. Call menu -> 4. Register Playground Owner -> Login as Playground Owner -> 5. Select Add Playground Function -> 6. Enter relevant information without one of the required fields |
| Expected Result | Playground shouldn't be added and the code return an error |
