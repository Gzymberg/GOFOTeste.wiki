| Title | Info |
| --- | --- |
| Use Case ID | UC #06 |
| Use Case Name | Search for Playground |
| Actors | Player |
| Description | As a player i like to be able to search for playground to booking it or know information's about it. So i use the search Icon to make search |
| Per Condition | The player must be register in system to search for playground |
| Post Condition | Application must allow player to view available playgrounds and its time slots near him or in specific area or all. |
| Acceptance Criteria | Given Player can search for nearest playgrounds to book it When player click on search icon. Then he can find the playgrounds and filter it by the hours and date he selects. |

### Main Flow

| Actor Actions | System Response |
| --- | --- |
| 1. The player asks the system to search for playground | 2. AppIication must allow player to view available playgrounds and its time slots near him or in specific area or all.. |

### Exception Flow 2a: The system doesn't find any playground near to the player's location

| Actor Actions | System Response |
| --- | --- |
| 1. The player asks the system to search for playground |2. The system replay no playgrounds nearest you. |
|  | 3. System Show all playgrounds that in database. |

| teste | teste2 |
| --- | --- |
| alow | |

### Data Dictionary

| Element Label | Type/length | Data Validation/Business Rule |
| --- | --- | --- |
| Search Filed | String/100 | Check filed have strings |