| Title | Info |
| --- | --- |
| Use Case ID | UC #07 |
| Use Case Name | Reporting |
| Actors | Player |
| Description | As a player i like to be able explain problems that faced me so I use reporting page to make report to playground |
| Per Condition | The player must be register in system to make report |
| Post Condition | Application allow player to describe his problem when he book playground or he booked playground and faced problems with playground owner. |
| Acceptance Criteria | Given Player can make report describe problems he faced When he book playground or he booked playground and faced problems with playground owner. Then he make report and send this report to application admin to solve this problems and admin if he don't any solution he can delete this playground or he solve problem admin can re-active this playground |

### Main Flow

| Actor Actions | System Response |
| --- | --- |
| 1. The player enter his problem | 2. System send his report to admin |
| | 3. Admin solve problem so system send essage to player problem is solved and admin can re-active this playground.|

### Exception Flow 3a: Admin can´t solve the problem reported by the player

| Actor Actions | System Response |
| --- | --- |
| 1. The player asks the system to search for playground | 2. The system replay no playgrounds nearest you. |
| | 3. Admin can't solve problem so system send message to player problem is not solved and admin can delete this playground.  |

### Data Dictionary

| Element Label | Type/length | Data Validation/Business Rule |
| --- | --- | --- |
| Problem description | String/500 | Check filed have strings |