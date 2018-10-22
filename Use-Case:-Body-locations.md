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

| ID| Use Case 2|
| :--- | --- |
| **Title**||
| **Actors**| Patient|
| **Description/Goal** | |
| **Pre-condition**| The user must be logged in, the app must be running, the app has permission to access the camera, and the user is about to add a picture to a record |
| **Post-condition**| The user has uploaded two body locations either front and or back|
|**Basic Flow**||

|**Exceptions**||
 in the picture |
|**Constraints**||