| Title | Info |
| --- | --- |
| Use Case ID | UC #08 |
| Use Case Name | Create Team|
| Actors | Player |
| Description | As a player i like to be able create team so I select team members and send mails |
| Per Condition | The player must be register in system and he book playground |
| Post Condition | Application send mails to player team and make team to play. |
| Acceptance Criteria | Given Player can create team to play his booking time in playground When he send mails to his team. Then system create team and book the playground that player book it. |

### Main Flow

| Actor Actions | System Response |
| --- | --- |
| 1. player view player profile |  |
| 2. player add his player to his team | 3. System Send mail to this member. |
|  | 4. System send the player replay to the team leader. |

### Exception Flow 4a: The system don't repond replay from the member

| Actor Actions | System Response |
| --- | --- |
| 1. player view player profile |  |
| 2. player add his player to his team | 3. System Send mail to this member. |
|  | 4. System don't respond replay from this player so it don't send replay to the team leader. |

### Data Dictionary

| Element Label | Type/length | Data Validation/Business Rule |
| --- | --- | --- |
| | | |