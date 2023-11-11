| Title | Info |
| --- | --- |
| Use Case ID | UC #03 |
| Use Case Name | Cancel booking |
| Actors | Player |
| Description | As a player i like to be able to cancelling the playground booking so I will ask to cancel the playground booking, but must be within the cancellation period |
| Per Condition | The player booking playground in system |
| Post Condition | The application should be cancel the booking and update this slot to be free in system |
| Acceptance Criteria | Given Player can do cancel booking page and destroy it or cancel his team favorite when he press of cancel the booking button then the system will remove the booking and make this slot is available again |

### Main Flow

| Actor Actions | System Response |
| --- | --- |
| 1. The player asks cancel his booking | 2. System allow the player or owner of playground to edit his profile | 
| 3. The player or owner of playground, edit his info | 4. The system change them profile with new data |
| 5. After the player have changed in his profile and system approval | 6. The system change the status of playground to available |

### Exception Flow 1: 2a. The system fail on cancel the booking
| Actor Actions | System Response |
| --- | --- |
| 1. Player asks cancel his booking | 2. The system search if the period is finished he system cannot cancel or update |

### Data Dictionary

| Element Label | Type/length | Data Validation/Business Rule |
| --- | --- | --- |
| Playground Name | String/50 | Check filed have string or not |
| Price | Integer/50 | Check filed have numbers or another type |
| Cancellation Period | Boolean/1 | Check value or not |
| Booking Day | Integer/10 | Check size type |