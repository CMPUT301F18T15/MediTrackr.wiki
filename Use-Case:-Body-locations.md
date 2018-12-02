| ID| Use Case 1|
| :--- | --- |
| **Title**| Set Body Location Photos|
| **Actors**| Patient|
| **Trigger**| The user adds a record for the first time|
| **Description/Goal** | The user wants to upload a front and back body location photo|
| **Pre-condition**| The user must be logged in, the app must be running, the app has permission to access the camera|
| **Post-condition**| The user has uploaded two body locations, one front and one back|
|**Basic Flow**||
||1. The user follows steps 1-8 of Record Details: Use Case 2 (Add Record to Problem) for the first time and has not yet added body location photos |
||2. The user attempts to add a photo to the record by selecting "Add Photo" |
||3. The app displays a message to the user indicating that they will need to add body location photos before adding their first photo to the record |
||4. The user selects "Add Body Location Photos Now" on the message popup|
||5. The app prompts the user to take a front body photo |
||6. The user takes the front photo and clicks "SAVE" to store it |
||7. The app saves the first photo and prompts the user to take the back body photo |
||8. The user takes the back photo and clicks "SAVE" to store it | 
||9. The app saves the second photo and returns the user to the "Add Photo" display for the record |
|**Exceptions**|N/A|
|**Constraints**|| 
|**Related Requirements**|US 11.01.01, US 11.02.01, US 11.03.01|


| ID| Use Case 2|
| :--- | --- |
| **Title**| Add Body Location to Photo|
| **Trigger** | The user follows steps 1-4 of Photographs: Use Case 1 (Add Photo to Record)|
| **Actors**| Patient|
| **Description/Goal** | The user wants to indicate the body location for a photo to be added to a record, using their body location photos |
| **Pre-condition**| The user is about to add a picture to a record and has uploaded two body location photos, front and back |
| **Post-condition**| The user adds a new body location to the record on either the front or back body location photo|
|**Basic Flow**||
||1. The user presses "Add Body Location" on the app's prompt|
||2. The app allows the user to select a body location photo to use for the new body location|
||3. The user selects the front body location photo|
||4. The app displays the front body location photo in full screen and prompts the user to tap on the appropriate location|
||5. The user taps on the photo in the selected location|
||6. The app asks the user to confirm that their selected body location is correct|
||7. The user presses "Yes" on the prompt|
||8. The app saves the position tapped as the body location and the body location photo used to the photo being added to the record|
|**Exceptions**||
||7.1 The user presses "No" on the prompt|
||7.1.1 The app does not save the position and returns to step 4|
|**Constraints**||
|**Related Requirements**|US 11.01.01, US 11.02.01, US 11.03.01|

| ID| Use Case 3|
| :--- | --- |
| **Title**| View Body Location |
| **Trigger** | The user selects the "View Body Location" button for a photo in a selected record|
| **Actors**| Patient|
| **Description/Goal** | The user wants to view the body locations of a photo as a point location on their body location photo (front and back) |
| **Pre-condition**| The user is viewing a record which has at least one photo, and the user has uploaded two body location photos, front and back|
| **Post-condition**| The user can see the point location of the record photo on their front or back body location photo |
|**Basic Flow**||
||1. The user selects the "View Body Location" button for a photo in a selected record|
||2. The app finds the body location photo (front or back) and the selected body location and displays the body location photo with a pin demonstrating the body location selected|  
|**Exceptions**||
||2.1 The user does not have a body location selected for this photo|
||2.1.1 The app informs the user that there is no body location to view for this photo|
|**Constraints**||
|**Related Requirements**|US 11.04.01 |

!! Assuming some use cases for now and will fix again later after implementation!!

| ID| Use Case 4|
| :--- | --- |
| **Title**| Choose Body Location|
| **Actors**| Patient|
| **Trigger** | The user clicks on a body location from a drop-down menu|
| **Description/Goal** | When making a record the patient should be able to choose from available body locations to associate with a photo or record |
| **Pre-condition**| The patient is logged into the app, the app is running, the patient has at least one problem, and is in the process of making a record |
| **Post-condition**| The patient can choose the body location that is associated with their photo or record |
|**Basic Flow**||
||1. The user goes to the add record page|
||2. The app displays the add record page|
||3. The user takes a picture of their problem|
||4. The app saves the picture and returns to add record page|
||5. The user clicks on the drop-down menu for body locations |
||6. The app displays a drop-down menu for body locations|
||7. The user picks a body location for the record|
||8. The app closes the drop-down menu and displays the chosen body location|
||9. The user fills the remaining text boxes and clicks save|
||10. The app saves the body location associated with the record
|**Exceptions**||
|| 4.1 Using the AI wow factor the app already automatically recognized the body location |
|| 4.1.1 The Body location has already been chosen for the record so the user doesn't have to choose but drop down menu is 
still enabled |
|**Constraints**||
|**Related Requirements**|US 11.05.01|

| ID| Use Case 5|
| :--- | --- |
| **Title**| Add NEW Body Location Photo to Record|
| **Actors**| Patient|
| **Trigger** | The patient clicks on the Add Body Location button in the Edit Record page|
| **Description/Goal** | The patient should be able to add a body location image to the record|
| **Pre-condition**|  The patient is logged into the app, the app is running, the patient has at least one problem, and has one record to edit|
| **Post-condition**|  The body location photo should have been added to the associated record|
|**Basic Flow**||
||1. The user navigates to the Edit Record page|
||2. The app displays the Edit Record page|
||3. The user clicks on add body location button|
||4. The app displays existing body location and button to create new photos |
||5. The user clicks on 'create new photo' verifying that they do want to add a new body location photo|
||6. The app prompts the user to take a body photo |
||7. The user takes indicates whether it is 'front' or 'back' |
||8. The user takes the photo and clicks "SAVE" to store it |
||6. The app saves the body location photo to device and server, and also adds the body location photo to the Record|
|**Exceptions**||
||  6. The user clicks cancel|
||  5.1.1 The app does not save the body location photo|
|**Constraints**||
|**Related Requirements**|US 11.06.01|

| ID| Use Case 6|
| :--- | --- |
| **Title**| Remove Body Location Photo from Record|
| **Actors**| Patient|
| **Trigger** | The patient clicks on the Delete Body Location button in the Edit Record page|
| **Description/Goal** | The patient should be able to remove a body location image from the record|
| **Pre-condition**|  The patient is logged into the app, the app is running, the patient has at least one problem, and has one record to edit|
| **Post-condition**|  The body location photo should have been removed from the associated record|
|**Basic Flow**||
||1. The user navigates to the Edit Record page|
||2. The app displays the Edit Record page|
||3. The user clicks on a photo displayed under body location|
||4. The app displays a yes or no popup box that verifies whether the user wants to delete the following body location photo|
||5. The user clicks on yes verifying that they do want to delete the body location photo|
||6. The app removes the body location photo from disk and memory, and also removes the body location photo from the Edit Record page|
|**Exceptions**||
||  5. The user clicks no from the popup box|
||  5.1.1 The app does not delete the body location photo|
|**Constraints**||
|**Related Requirements**|US 11.07.01|

| ID| Use Case 7|
| :--- | --- |
| **Title**| Label Body Location Photos|
| **Actors**| Patient|
| **Trigger** | |
| **Description/Goal** | The patient should be able to label body location photos|
| **Pre-condition**|  The patient is logged into the app, the app is running, the patient has at least one problem, and has one record to edit|
| **Post-condition**|  The body location photo should be labeled|
|**Basic Flow**||
|**Exceptions**||
||  |
|**Constraints**||
|**Related Requirements**|US 11.08.01|

| ID| Use Case 8|
| :--- | --- |
| **Title**| Store Body Location Photos Locally|
| **Actors**| Patient|
| **Trigger** | |
| **Description/Goal** | The app should be able to save body location photos locally |
| **Pre-condition**|  The patient is logged into the app, the app is running, the patient has at least one problem, and has one record to edit|
| **Post-condition**|  The body location photo should be saved locally and remotely|
|**Basic Flow**||
|**Exceptions**||
||  |
|**Constraints**||
|**Related Requirements**|US 11.09.01|