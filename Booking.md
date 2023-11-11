| Title | Info |
| --- | --- |
| Use Case ID | UC #04 |
| Use Case Name | Booking |
| Actors | Player |
| Description | As a player i like to be able to the playground booking so I will choose the available playground and the free time slot that is free on the system and status is available, and will invite my team by email |
| Per Condition | After the Player has registered |
| Post Condition | The system confirms the booking and the player will give to playground owner the money by ewallet |
| Acceptance Criteria | Given Player do the playground booking when player choose the available playground that found it on the system and the free time slots and choose how many hours he wants, also sent invitation to his team who will play with him. Then the application will book the playground |

### Main Flow

| Actor Actions | System Response |
| --- | --- |
| 1. The player choose the available playground | 2. The system check the playground if it is available | 
| 3. The player choose the free time slot | 4. The system check the playground if it is available at this time slot. |
| 5. The player invite his team by emails | 6. The system will send email to them and details about the playground and the time slot |

### Exception Flow 1: 2a. Player select unavaiable playground
| Actor Actions | System Response |
| --- | --- |
| 1. The player choose unavailable playground | 2. The system refuse to book the playground and offer another one |
| 3. The player invite his team by wrong email | 4. The system refuse to invite because the wrong email |

### Data Dictionary

| Element Label | Type/length | Data Validation/Business Rule |
| --- | --- | --- |
| Name | String/50 | Check filed have string or not |
| Owner Phone | Integer/50 | Check filed have numbers or another type |
| Price per Hour | Integer/100 | Check value or not |
| Avaiable Slots | Integer/100 | Check type |