## Scenario Table

| Scenario | 1 | 2 |
| --- | --- | --- |
| Scenario 1 | Main flow | |
| Scenario 2 | Main flow | Exception flow |

## Decision Table

| ID Scenario | 1 | 2 |
| --- | --- | --- |
| Search | valid | valid |
| Near info. | Near | Not Near |
| Buttom | Search | Search |
| Post Condition | Show available playgrounds | Message informing that there's no playground near to the player location and show all playgrounds on database |

## Test Script

| Title | Info |
| --- | --- |
| Count: | 001 |
| Criticality: | Medium |
| Test Objects | Operations refering to search of playgrounds |
| Test Case | Test the search of nearby playgrounds |
| Pre Condition | The player must be register in system to search for playground |
| Procedure | 1. Initialization of the playground's schedule -> 2. Initialization of a playground in sbc -> 3. Instantiated an Admin user -> 4. Requested the approval of the playground -> 5. Admin approves the playgrounds -> 6. User searchs for playgrounds in "sbc" -> 7. Application returns a list with playgrounds located at "sbc" and their information |
| Expected Result | A list of playgrounds at the searched location |

| Title | Info |
| --- | --- |
| Count: | 002 |
| Criticality: | Medium |
| Test Objects | Operations refering to search of playgrounds |
| Test Case | Test the search of nearby playgrounds |
| Pre Condition | The player must be register in system to search for playground |
| Procedure | 1. Initialization of the playground's schedule -> 2. Initialization of a playground in sbc -> 3. Instantiated an Admin user -> 4. Requested the approval of the playground -> 5. Admin approves the playgrounds -> 6. User searchs for playgrounds in "sp" -> 7. Application returns a error message saying that there is no playground at that location |
| Expected Result | A list of all registered playgrounds |