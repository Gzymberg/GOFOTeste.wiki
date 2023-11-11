| Title | Info |
| --- | --- |
| Use Case ID | UC #01 |
| Use Case Name | Registration for the users |
| Actors | Player, playground owner |
| Description | As a Player, playground owner I like to be able to enter my information's to create my profile so i will add my name, id, password, e-mail, phone number and default location as my information's to have profile. |
| Per Condition | Users information's to register in system |
| Post Condition | User profile page |
| Acceptance Criteria | Given l'm on the Sign-up page, when I fill in the "Username" and "Password" and "e-mail" and another fields with my authentication credentials and i click the Sign - up button Then the s stem will create profile for me |

### Main Flow

| Actor Actions | System Response |
| --- | --- |
| 1. user Enter the name | 2. system save the data until the verification | 
| 3. user Enter the email | 4. system save the data until the verification |
| 5. user Enter password | 6. system save the data until the verification |
| 7. user Enter the number | 8. system save the data until the verification |
| 9. user Enter the default location | 10. system save the data until the verification | 
| 11. user will click submmit | 12. system save the data |

### Exception Flow 1: 1a. The user enters wrong login patterns
| Actor Actions | System Response |
| --- | --- |
| 1. user enter numbers in the name or wrong mail domain | 2. The system refuse to take the wrong data |

### Data Dictionary

| Element Label | Type/length | Data Validation/Business Rule |
| --- | --- | --- |
| Username | String/15 | Check Username Type |
| Password | String/20 | Check Password Rules (Should Have @, # ...)|
| Email | String/20 | Check Email Should have (@example.com) |
| Phone | Integer/12 | Check filed have numbers or not |