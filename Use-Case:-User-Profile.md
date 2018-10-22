| ID| Use Case 1|
| :--- | --- |
| **Title**| Create an account|
| **Actor** | Patient |
| **Description/Goal** | The user wants to create a profile for the app|
| **Trigger** | In the log-in page the user will click on the 'Signup' button|
| **Pre-condition**| The application must be downloaded and the patient must open the app |
| **Post-condition** | The user will have access to the app and be able to log problems user their unique user ID|
|**Basic Flow**||
||1. The user will navigate to the 'MediTrackr' icon and press it |
||2. The user will press 'Signup'|
||3. The user will create a user ID |
||4. The app will verify that the ID is not taken |
||5. The user will input their email|
||6. The user will input their phone number|
||7. The user will click on the 'Patient' icon to specify that they're a patient|
||8. The user will click the 'CREATE' button |
||9. The user will be taken to the home page of the app|
|**Exceptions**||
||3.1 The user inputs a user ID less than 8 characters |
||3.1.1 The application will inform the user that the ID must be contain at least 8 characters |
||4.1 The ID they have chosen is not unique|
||4.2.1 The user will be notified that their proposed ID is not available |
||5.1 The user left the email input blank|
||5.1.1 The user will be notified to enter an email|
||6.1 The user left the phone number input blank|
||6.1.1 The user will be notified to enter their phone number|
|**Constraints**||
||1. The user ID must contain at least 8 characters |
||2. The user ID must be unique|
||3. The user must input a telephone number and email|
|**Related Requirements**||

| ID| Use Case 2|
| :--- | --- |
| **Title**| Edit personal contact information|
| **Actor** | Patient |
| **Description/Goal** | The user wants to edit their personal contact information|
| **Trigger** | The user will click on the 'Edit' button in their profile page|
| **Pre-condition**| The user must be on their profile page |
| **Post-condition** | The user's profile will be updated to their edited information|
|**Basic Flow**||
||1. The user will navigate to the 'Profile' view |
||2. The user will press 'Edit' button|
||3. The user will be able to an 'Edit Contact' screen and will be able edit either their email or phone number  |
||4. The user will press the 'Save' button once they're finished editing |
||5. The contact information will be updated and saved in the database|
|**Exceptions**||
||4.1 The user inputs an email or phone number that is blank |
||4.1.1 The user will be notified that they left an email, phone number or both blank|
|**Constraints**||
||1. The user must input a telephone number and email|
|**Related Requirements**||

| ID| Use Case 3|
| :--- | --- |
| **Title**| View Profile|
| **Actor** | Patient or Care Provider|
| **Description/Goal** | The user wants to view a profile|
| **Trigger** | The user will click on a user profile from a list of user profiles|
| **Pre-condition**| The user must be on a profile |
| **Post-condition** | Once the user is finished viewing the profile, they will be returned to the previous page |
|**Basic Flow**||
||1. The user will be shown a list of user's, they will be able to search for a specified ID |
||2. The user will press on the user they want to view|
||3. The user will be taken to a page displaying the contact information (email, phone number, user ID)|
||4. Once finished, the user will press the back button |
|**Exceptions**||
|**Constraints**||
|**Related Requirements**||




