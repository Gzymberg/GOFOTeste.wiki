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
| Procedure | 1. Instatiate Objects -> 2. Setup a playground and two playground owners (optional) -> 3. Add the playground owners to a playground owner list -> 4. Enter the required inputs for the function -> 5. Call addPlayground function from playgroundOwnerUI -> 6. Assert that the playground was added to the playground owner list |
| Expected Result | Playground was added to the system and to the playground owner |

### Exception Flow

Exception Flow wasn't programmed on the code, so if it were to be tested it would break the other tests. Therefore, the Exception Flow wasn't tested and an issue was opened about this error.
