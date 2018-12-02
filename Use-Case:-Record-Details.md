| ID| Use Case 1|
| :--- | --- |
| **Title**| View All Records|
| **Actors**| Patient, Care Provider|
| **Trigger**|On any page the user clicks on the list icon (leftmost icon) on the bottom bar|
| **Description/Goal** | Allow the user to view all the records for a given problem|
| **Pre-condition**| The user must be logged in and the app must be running|
| **Post-condition**| The list of records to a problem will be displayed as a list, where each displays the title, description, and photo|
|**Basic Flow**||
||1. On any page the user clicks on the list icon (leftmost icon) on the bottom bar |
||2. The app displays a list of problems |
||3. The user clicks on a problem that contains the record(s) they wish to view|
||4. The app displays the list of all records pertaining to the clicked problem, and shows the title, description, and photo for each record| 
|**Exceptions**||
||2.1 The user does not have any problems |
||2.1.1 The app displays an empty problem list and indicates that the user does not have any problems |
||4.1 The user does not have any records pertaining to the selected problem |
||4.1.1 The app displays that the user does not have any records pertaining to the clicked problem and will prompt the user to create a record |
|**Constraints**||
||1. The user must have a problem |
||2. The user must have a record in that problem |
|**Related Requirements**|US 02.01.01|

| ID| Use Case 2|
| :--- | --- |
| **Title**| Add Record to Problem|
| **Actors**| Patient|
| **Trigger**| On any page the user selects on the camera icon on the bottom bar|
| **Description/Goal** | Add a record to a problem|
| **Pre-condition**| The user must be logged in and the app must be running|
| **Post-condition**| The record will be added to a problem|
|**Basic Flow**||
||1. On any page the user selects on the camera icon on the bottom bar |
||2. The app displays a page to let the user pick whether they want to add a record or a problem |
||3. The user selects the record option |
||4. The app displays a list of problems |
||5. The user selects the problem they want to add their record to |
||6. The app computes the current timestamp for the record.|
||7. The app displays the add record page to allow the user to edit the record (with the computed timestamp inserted for the record's timestamp)|
||8. The user inserts mandatory information (date) and optional information (title, description, photo, geo-location, body location, and photo) into the add record page and clicks "ADD" |
||9. The app saves this record to the selected problem and returns to step 2 |  
|**Exceptions**||
|| 4.1 The user does not have any problems |
|| 4.1.1 The app displays a message indicating that the user has yet to add a problem |
|| 8.1 The user has entered a title which is > 30 characters|
|| 8.1.1 The app informs the user that their title is too long and returns to step 7|
|**Constraints**||
||1. The user must have at least one problem |
|**Related Requirements**|US 01.05.01, US 02.02.01, US 02.05.01, US 02.06.01, US 02.08.01 |

| ID| Use Case 3|
| :--- | --- |
| **Title**| Add Geo-location to Record|
| **Actors**| Patient|
| **Trigger** |  The user follows the steps in Use Case 2: Add Records up to step 5 |
| **Description/Goal** | Allow the user to add a Geo-location to the record|
| **Pre-condition**| The user must be logged in, the app must be running, the app should have permission to use the GPS location tracker, and the location tracker must be turned on|
| **Post-condition**| The record will contain the Geo-location|
|**Basic Flow**||
||1. The user follows the steps in Use Case 2: Add Records up to step 5 |
||2. The app displays the add record page, which contains a 'Geo-location' button |
||3. The user clicks the geo-location button  |
||4. The app enables an external GPS location tracker and retrieves the current geo-location of the user. This information is then stored in the geo-location field and displayed to the user | 
|**Exceptions**||
||0.1 The app cannot access the GPS location tracker |
||0.1.1 The app will prompt the user to turn on their system's GPS location tracker |
|**Constraints**||
|**Related Requirements**|US 02.03.01|

| ID| Use Case 4|
| :--- | --- |
| **Title**| Add Body Location Photo to Record|
| **Actors**| Patient|
| **Trigger** | The user follows the steps in Use Case 2: Add Records up to step 5|
| **Description/Goal** | Allow the user to add a body location to the record|
| **Pre-condition**| The user must be logged in, the app must be running, and the user must have edited |
| **Post-condition**| The record will contain the body location|
|**Basic Flow**||
||1. The user follows the steps in Use Case 2: Add Records up to step 5 |
||2. The app displays the add record page, which contains a 'camera' icon button |
||3. The user clicks the body location button |
||4. The app allows the user to select a body location photo (front or back) which they have previously uploaded |
||5. The user selects a body location photo|
||6. The app displays the selected body location photo |
||7. The user touches a desired spot on the location photo |
||8. The app converts the touch into a body location based on the part of the body selected, and returns to the add record screen. The selected body location is displayed in the record.| 
|**Exceptions**||
||4.1 The user has not previously uploaded a body location photo|
||4.1.1 The app informs the user that they have no body location photos and prompts them to create one now|
|**Constraints**||
|**Related Requirements|US 02.04.01 and US 11.06.01 |

| ID| Use Case 5|
| :--- | --- |
| **Title**| Set Reminder Schedule|
| **Actors**| Patient|
| **Trigger** | On any page the user clicks on the list icon (leftmost icon) on the bottom bar|
| **Description/Goal** | Allow the user to schedule reminders for a given problem|
| **Pre-condition**| The user must be logged in, the app must be running|
| **Post-condition**| The reminder schedule will be set and saved|
|**Basic Flow**||
||1. On any page the user clicks on the list icon (leftmost icon) on the bottom bar |
||2. The app displays a list of problems |
||3. The user selects a problem |
||4. The app displays the edit problem page|
||5. The user selects the settings for the given problem|
||6. The app displays the settings page|
||7. The user indicates that they would like to set reminders for the problem|
||8. The app allows the user to select a reminder schedule (ie, Every Monday at 5pm)|
||9. The user selects a reminder schedule and hits "SAVE"|
||10. The app saves the reminder schedule and returns to step 2|
|**Exceptions**||
|**Constraints**||
|**Related Requirements|US 02.09.01 |

| ID| Use Case 6|
| :--- | --- |
| **Title**| Remind Patient To Take Photo|
| **Actors**| Patient|
| **Description/Goal** | The patient wants help taking consistent photos for their records of a problem |
| **Trigger** |  The app registers that it is currently time to remind the user based on the reminder schedule|
| **Pre-condition**| The user is a patient, the app is running (possibly in the background) and the user has previously set a reminder schedule|
| **Post-condition**| The user sees a notification reminding them to add a new record for the given problem|
|**Basic Flow**||
||1. The app registers that it is currently time to remind the user based on the reminder schedule|
||2. The app displays a popup notification to inform the user that they should add a new photo to their records for the problem. The problem name is specified|
||3. The user taps on the notification|
||4. The app follows all steps in Use Case 2 starting from step 6 to allow the user to add a record|
|**Exceptions**||
|**Constraints**||

| ID| Use Case 7|
| :--- | --- |
| **Title**| Add Comment to Patient's Problem|
| **Actors**| Care Provider|
| **Description/Goal** |The care provider wants to add new comment records to a problem for a given patient|
| **Trigger** |  The care provider selects a button to view their patients|
| **Pre-condition**| The care provider is logged into the app, the app is running, the care provider has at least one patient|
| **Post-condition**| The care provider adds a comment record to a problem |
|**Basic Flow**||
||1. The care provider selects the list button on their bottom bar to view their patients|
||2. The app displays a list of the patients of the care provider|
||3. The care provider selects a patient|
||4. The app displays a list of the problems of that patient|
||5. The care provider selects a problem belonging to the patient selected|
||6. The app displays a list of the problem's records|
||7. The care provider selects the record they would like to edit|
||8. The app computes the current timestamp and stores it in the record. Then the app displays an view record screen with a 'Doctor Comment'button |
||9. The user clicks on the 'Doctor Comment' button |
||10. The app displays the add comment page with an input text box |
||9. The care provider adds a new comment and presses "ADD"|
||10. The app saves the comment record to the selected problem and returns to step 6 where the new comment record is now displayed|
|**Exceptions**||
|| 2.1 The care provider does not have any patients |
|| 2.1.1 The app displays an empty patient list and displays a message indicating that there are no patients yet |
|| 4.1 The selected patient does not have any problems |
|| 4.1.1 The app displays a message indicating that this patient has yet to add a problem |
|**Constraints**||
|**Related Requirements**|US 02.07.01|

| ID| Use Case 8|
| :--- | --- |
| **Title**| View Photo Record Slideshow|
| **Actors**| Patient|
| **Trigger** | The user clicks on the geo-location button on the record page|
| **Description/Goal** |The patient would like to animate their photo records to show to their doctor|
| **Pre-condition**| The patient is logged into the app, the app is running, the patient has at least one problem and at least one photo record to animate |
| **Post-condition**| The patient can view and animate a slideshow of their photo records for a selected problem |
|**Basic Flow**||
||1. The user follows Record Details: Use Case 1 to view the records for a problem|
||2. The app displays the problem's records to the user|
||3. The user selects the Slideshow button|
||4. The app switches to "Slideshow mode", displaying the first picture (ordered chronologically by timestamp)|
||5. The user swipes to the right |
||6. The app displays the next photo in the chronological order|
||7. The user swipes to the left|
||8. The app displays the previous photo in the chronological order|
||9. The user presses the back button to exit the slideshow|
||10. The app exits slideshow mode and returns to step 2|
|**Exceptions**||
|| 6.1 The current photo is the last photo in the order |
|| 6.1.1 There is no next photo, so the app does nothing |
|| 8.1 The current photo is the previous photo in the order |
|| 8.1.1 There is no previous photo, so the app does nothing  |
|**Constraints**||
|**Related Requirements**|US 02.10.01|

| ID| Use Case 9|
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

| ID| Use Case 10|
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

| ID| Use Case 11|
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

| ID| Use Case 12|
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

| ID| Use Case 13|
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


