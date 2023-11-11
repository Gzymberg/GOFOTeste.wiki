| Title | Info |
| --- | --- |
| Use Case ID | UC #02 |
| Use Case Name | Registration for the playground |
| Actors | Playground owner |
| Description | As a playground owner i like to be able to enter my playground information's to add my playground in application so I will add my playground information's like name, its location, its size, the available hours, the price per hour and the cancellation period. |
| Per Condition | Playground information's |
| Post Condition | Playground information page |
| Acceptance Criteria | Given playground owner on the create playground page when he fill in the "location" and "available hours" and "price per hour" and another fields and he click the Send request to admin button Then the system will send request to admin and create playground |

### Main Flow

| Actor Actions | System Response |
| --- | --- |
| 1. Enter the location | 2. system save the data until the verification | 
| 3. Enter the size| 4. system save the data until the verification |
| 5. Enter the avaiable hours | 6. system save the data until the verification |
| 7. Enter the price per hour | 8. system save the data until the verification |
| 9. Enter the cancellation period | 10. system save the data until the verification | 
| 11. Click send request to admin | 12. system save the data and create playground |

### Exception Flow 1: 1a. The user enters wrong login patterns
| Actor Actions | System Response |
| --- | --- |
| 1. User don't enter one filed from inputs fields | 2. The system send message please enter this field |

### Data Dictionary

| Element Label | Type/length | Data Validation/Business Rule |
| --- | --- | --- |
| Playground Name | String/50 | Check filed have string or not |
| Phone | Integer/50 | Check filed have numbers or another type |
| Location | String/100 | Check value or not |
| Size | Integer/10 | Check size type |
| Avaiable Hours| Integer/200 | Check avaiable hours should be (dd/mm/yy) format |
| Price per hour | Integer/12 | Check filed have numbers or not |