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
||3. The app displays the log in page|
||4. The user presses "Sign Up" below the input text box|
||5. The app displays the profile creation page|
||6. The user enters their desired username ID |
||7. The app verifies that the ID is not taken and indicates this with a green checkmark next to the user ID |
||8. The user inputs their phone number|
||9. The user inputs their email address|
||10. The user selects the 'Patient' icon to specify that they are a patient|
||11. The user presses the 'CREATE ACCOUNT' button to save their changes|
||12. The app displays the home page of the app|
|**Exceptions**||
||6.1 The user inputs a user ID less than 8 characters |
||6.1.1 The application informs the user that the ID must be contain at least 8 characters |
||7.1 The ID they have chosen is not unique|
||7.1.1 The user will be notified that their proposed ID is not available |
||8.1 The user left the phone number input blank|
||8.1.1 The user will be notified to enter a phone number|
||9.1 The user left the email address input blank|
||9.1.1 The user will be notified to enter their email address|
|**Constraints**||
||1. The user ID must contain at least 8 characters |
||2. The user ID must be unique|
||3. The user must input a telephone number and email|
|**Related Requirements**|US 03.01.01, US 03.01.02, US 03.01.03 |

| ID| Use Case 2|
| :--- | --- |
| **Title**| Edit Personal Contact Information|
| **Actor** | Patient |
| **Trigger** | The user will click on the 'Edit' button in their profile page|
| **Description/Goal** | The user wants to edit their personal contact information|
| **Pre-condition**| The user must be logged in and the app must be running |
| **Post-condition** | The user's profile will be updated to their edited information|
|**Basic Flow**||
||1. The user presses the 'Profile' view button in the bottom bar |
||2. The app displays the User Profile page with the user's information |
||3. The user will press 'Edit' button|
||4. The app will display an 'Edit Profile' screen |
||5. The user will be able to change their email and/or phone number then press the 'Save' button once they're finished editing |
||6. The app will update and save the contact information in the database|
|**Exceptions**||
||6.1 The user inputs an email or phone number that is blank |
||6.1.1 The user will be notified that they left an email, phone number or both blank|
|**Constraints**||
||1. The user must input a telephone number and email|
|**Related Requirements**|US 03.02.01|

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
|**Related Requirements**|US 03.03.01|

| ID| Use Case 4|
| :--- | --- |
| **Title**| Login without Password|
| **Actor** | Patient or Care Provider|
| **Trigger** | The user will open the app|
| **Description/Goal** | The user will login without entering or knowing about any password or security token |
| **Pre-condition**| The user must be on a phone with the app open to the login page|
| **Post-condition** | The user will see the email and telephone number associated with a username  |
|**Basic Flow**||
||1. The user opens the app|
||2. The app displays a field for the user to enter their username or scan a QR code. No password field is displayed. |
||3. The user selects one of the above methods of logging in and does not need to see or know about any password.
|**Exceptions**||
|**Constraints**||
|**Related Requirements**|US 03.04.01|

| ID| Use Case 5|
| :--- | --- |
| **Title**| Login on Different Device |
| **Actor** | Patient or Care Provider|
| **Trigger** | The user will open the app|
| **Description/Goal** | The user will be able to login on a different device with their original profile|
| **Pre-condition**| The user must be on a new device |
| **Post-condition** | The user will be logged in and see their profile on their new device |
|**Basic Flow**||
||1. The user opens the app|
||2. The app displays a field for the user to enter their username or scan a QR code. |
||3. The user enters their login or scans a QR code|
||4. Once they press login, they will be shown their home page|
||5. The user will see that they are logged in on their original profile on a new device, with all associated information from the original profile directly visible. |
|**Exceptions**||
|**Constraints**||
|**Related Requirements**|US 03.05.01|

| ID| Use Case 6|
| :--- | --- |
| **Title**| Scan QR Code|
| **Actor** | Patient |
| **Trigger** | The user opens the settings page|
| **Description/Goal** | The app displays a unique QR code which a care provider can scan to add their profile|
| **Pre-condition**| The user must be have an account |
| **Post-condition** | The care provider will have successfully added the patient |
|**Basic Flow**||
||1. The user navigates to their profile page|
||2. The app displays the profile page with a settings icon|
||3. The user clicks the settings icons|
||4. The app displays the unique QR code|
||5. The user shares their QR code with a care provider, who scans the QR code. |
||6. The app adds the user's profile to the care provider's list of patients|
|**Exceptions**||
|**Constraints**||
|**Related Requirements**|US 03.06.01|

| ID| Use Case 7|
| :--- | --- |
| **Title**| Login by Scanning QR Code|
| **Actor** | Patient |
| **Trigger** | The user will open the QR code scanner|
| **Description/Goal** |The user will activate their profile on a new device via the use of a QR code scanner|
| **Pre-condition**| The user must be have an account |
| **Post-condition** | The care provider will have successfully logged into their account on a new device via a QR code|
|**Basic Flow**||
||1. The user opens the app|
||2. The app displays the login page with a QR code button|
||3. The user presses the QR code button|
||4. The app launches the QR code scanner|
||5. The user scans their QR code visible on another device|
||6. The app logs the user in using the QR code|
|**Exceptions**||
|**Constraints**||
|**Related Requirements**|US 03.07.01|