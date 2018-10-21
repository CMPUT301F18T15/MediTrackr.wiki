| ID| Use Case 1|
| :--- | --- |
| **Title**| Making a Photo notification|
| **Actors**| Care provider |
| **Description/Goal** | The care provider wants to make a notification for a patient with how frequent they want to notify the patient to submit a photo of the area of concern|
| **Pre-condition**| The the app must have permissions to show notifications, the user must be logged in and the app must be running|
| **Post-condition**| The care provider will be able to pick a certain frequency of how often they want their patient to take a photo|
|**Basic Flow**||
||1. The user will navigate to their care provider's profile page  |
||2. The app will display the care provider's profile page |
||3. The user will click on the make notification button |
||4. The app will display a small menu of all the patients the care-provider has |
||5. The user will click on the patient they want to make a notification for |
||6. The app will display a comment box and a set of radio buttons one of a specific kind of frequency for the notification |
||7. The user will enter a comment on what they want to remind a patient of, a frequency of how often the patient should be reminded and then click enter|
||8. The app will re-affirm the user with the details of patient, comment, and frequency of notification (click okay/edit notification) |
||9. The user will click the okay button |
||10. The app will the notification for the user and notify the user according to the specified frequency |
|**Exceptions**||
||4.1 The user has yet to add a patient |
||4.1.1 The app will notify the user that they have yet to add a patient and navigate back to the care-provider's profile|
||8.1 The user has left the comment box empty
||8.1.1 The app will stay at the same page and prompt the user to enter a comment |
||8.2 The user did not pick a frequency |
||8.2.1 The app will stay on the same page and prompt the user to pick a frequency for notifications |
||9.1 The user clicked the edit notification button |
||9.1.1 The app will navigate to the previous page in step 6 |
|**Constraints**||
||1. The user must have patients |
||2. The user must enter a comment |
||3. The user must choose a frequency |
||4. The user must be able to re-affirm the notification they want to send |
