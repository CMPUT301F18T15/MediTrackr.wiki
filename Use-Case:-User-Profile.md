| ID| Use Case 1|
| :--- | --- |
| **Title**| Create Profile|
| **Actor** | Patient |
| **Trigger** | In the log-in page the user will click on the 'Signup' button|
| **Description/Goal** | The user wants to create a profile for the app|
| **Pre-condition**| the app must be open and running, the user must not already have an account |
| **Post-condition** | The user will gain a profile and be able to log in using their unique user ID|
|**Basic Flow**||
||1. The app displays the starting screen|
||2. The user presses the 'MediTrackr' icon|
||3. The app prompts the user to "Sign Up"|
||4. The user presses "Sign Up"|
||5. The app displays the profile creation page|
||6. The user enters their desired user ID |
||7. The app verifies that the ID is not taken and indicates this with a green checkmark next to the user ID |
||8. The user inputs their email|
||9. The user inputs their phone number|
||10. The user selects the 'Patient' icon to specify that they are a patient|
||11. The user presses the 'CREATE' button to save their changes|
||12. The app displays the home page of the app|
|**Exceptions**||
||6.1 The user inputs a user ID less than 8 characters |
||6.1.1 The application informs the user that the ID must be contain at least 8 characters |
||7.1 The ID they have chosen is not unique|
||7.1.1 The user will be notified that their proposed ID is not available |
||8.1 The user left the email input blank|
||8.1.1 The user will be notified to enter an email|
||9.1 The user left the phone number input blank|
||9.1.1 The user will be notified to enter their phone number|
|**Constraints**||
||1. The user ID must contain at least 8 characters |
||2. The user ID must be unique|
||3. The user must input a telephone number and email|
|**Related Requirements**||

| ID| Use Case 2|
| :--- | --- |
| **Title**| Edit Personal Contact Information|
| **Actor** | Patient |
| **Trigger** | The user will click on the 'Edit' button in their profile page|
| **Description/Goal** | The user wants to edit their personal contact information|
| **Pre-condition**| The user must be logged in and the app must be running |
| **Post-condition** | The user's profile will be updated to their edited information|
|**Basic Flow**||
||1. The user presses the 'Profile' view button |
||2. The app displays the Profile view with the user's 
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
| **Title**| View User Contact Information|
| **Actor** | Patient or Care Provider|
| **Trigger** | The user will click on a user profile from a list of user profiles|
| **Description/Goal** | The user wants to view the contact information of a profile|
| **Pre-condition**| The user must be logged in, the app must be running, and the user must be currently viewing a user ID |
| **Post-condition** | The user will see the email and telephone number associated with a username  |
|**Basic Flow**||
||1. The user presses the user ID whose contact information they want to view|
||2. The app displays a simple profile view showing the user ID and contact information (email, phone number) of the given user.|
||3. Once finished, the user presses the back button |
||4. The app returns to the previous screen|
|**Exceptions**||
|**Constraints**||
|**Related Requirements**||




