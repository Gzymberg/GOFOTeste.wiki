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

## Test script

| Title | Info |
| --- | --- |
| Count: | 001 |
| Criticality: | Medium |
| Test Objects | Operations refering to search of playgrounds |
| Test Case | Test the search of nearby playgrounds |
| Pre Condition | The player must be register in system to search for playground |
| Procedure | :D |
| Expected Result | :) |