## Scenario Table

| Scenario | 1 | 2 |
| --- | --- | --- |
| Scenario 1 | Main flow | |
| Scenario 2 | Main flow | Exception flow |

## Decision Table

| ID Scenario | 1 | 2 |
| --- | --- | --- |
| Name | valid | invalid |
| Email | valid | valid |
| Password | valid | valid |
| Phone Number | valid | valid |
| Location | valid | valid |
| Post Condition | User profile page | ERROR: invalid type "name" |

## Test Flow

### Main Flow

1. Instantiate objects
2. Pre-enter all required inputs for the register function
3. Call register function from SystemUI
4. Setup expected player object
5. Compare each registered value with expected values, should be equal

### Exception Flow

1. Instantiate objects
2. Pre-enter all required inputs, with name being incorrect
3. Call register function from SystemUI
4. Setup expected player object
5. Compare each registered value with expected values, should be different