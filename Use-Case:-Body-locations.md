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
