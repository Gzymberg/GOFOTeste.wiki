| Title | Info |
| --- | --- |
| Use Case ID | UC #05 |
| Use Case Name | EWallet |
| Actors | Player, playground owner |
| Description | As a player, playground owner i like to be able to give the playground owner the money of booking so i will pay the money by ewallet |
| Per Condition | The Player has registered in the application and has reservation the playground |
| Post Condition | Pay the money to the playground owner |
| Acceptance Criteria | Given Player gives the money to the playground owner by ewallet When player write his id or number account and write the password. Then player pay the money to the playground owner |

### Main Flow

| Actor Actions | System Response |
| --- | --- |
| 1. The player write the id and the password | 2. The system check the id and the password |
| 3. the player send the money of the booking | 4. The system check the amount of money and sent it the playground owner account |

### Exception Flow 1: 2a. Player select unavaiable playground

| Actor Actions | System Response |
| --- | --- |
| 1. The player write wrong password or id | 2. The system asks enter your id and your|
| 3. The player send the money but not enough password again | 4. The system refuse the booking and asks you that you should have enough money to the booking the playground |

### Data Dictionary

| Element Label | Type/length | Data Validation/Business Rule |
| --- | --- | --- |
| Balance | String/50 | Check filed have numbers or another type|