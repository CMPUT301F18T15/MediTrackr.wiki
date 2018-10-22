| ID| Use Case 1|
| :--- | --- |
| **Title**| Add Problem |
| **Actor** | Patient |
| **Description/Goal** | The patient/user wants to log a problem |
| **Trigger** | The user will click the "Problem" button after clicking on the camera icon on the bottom bar |
| **Pre-condition**| The patient/user must be logged into the app|
| **Post-condition** | The patient will be able to view, edit and delete the problem, as well as add further records to the problem (progression) |
| **Basic Flow** ||
||1. The user presses the camera input button|
||2. The app displays a new page where input text boxes for "Title" and "Problem Description" are displayed|
||3. The user inputs the title of the problem|
||4. The user inputs a description of the problem|
||5. The user presses the "CREATE" button|
||6. The app saves the problem and returns to the 'Problems' view |
| **Exceptions** ||
|| 5.1 The user has entered a title which is > 30 characters|
|| 5.1.1 The app informs the user that their title is too long and returns to step 2|
|| 5.2 The user has entered a description which is > 300 characters|
|| 5.2.1 The app informs the user that their description is too long and returns to step 2|
|**Constraints**||
| |1. The problem title input must be <= 30 characters  |
|| 2. The description must be <= 300 characters|
|**Related Requirements**|US 01.01.01, US 01.01.02, US 01.01.03 |

| ID| Use Case 2|
| :--- | --- |
| **Title**| Browse Problems|
| **Actor** | Patient |
| **Description/Goal** | The patient/user wants to view a list of their problems, each problem will include a title, date started, and number of records associated with the problem|
| **Trigger** | The user will click on the problem view button|
| **Pre-condition**| The patient/user must be logged into the app|
| **Post-condition** | N/A |
|**Basic Flow**||
||1. The user clicks the problem view button|
||2. The app displays the "Problems" view screen and presents the user with a list of their problems, including title, date started, and number of records associated with the problem |
| **Exceptions** ||
||2.1 The user has not created any problems beforehand|
||2.1.1 The app displays an empty page with no problems|
| **Constraints** |N/A|
|**Related Requirements**|US 01.02.01 |

| ID| Use Case 3|
| :--- | --- |
| **Title**| Delete Problem|
| **Actor** | Patient |
| **Description/Goal** | The patient/user would like to delete a problem|
| **Trigger** | The user will click on the 'x' icon of a problem (when the problem is listed)|
| **Pre-condition**| The patient/user must have created a problem|
| **Post-condition** | The problem will not be shown in the list of "Problems" view and will be deleted from storage|
| **Basic Flow**||
||1. The user clicks the problem view button|
||2. The app displays the "Problems" view screen|
||3. The user selects the problem they would like to delete |
||4. The app displays a prompt to the user asking "Are you sure you would like to delete this problem?" with choices to select "Yes" or "No" |
||5. The user presses "Yes" |
||6. The app deletes the selected problem from storage and displays the "Problems" view. The deleted problem is not displayed.|
| **Exceptions** | |
||4.1 The user presses "No" when prompted|
||4.1.1 The app does not delete the selected problem and returns to step 2|
| **Constraints** |N/A|
|**Related Requirements**|US 01.04.01|

| ID| Use Case 4|
| :--- | --- |
| **Title**| Edit Problem|
| **Actor** | Patient |
| **Description/Goal** | The patient/user would like to edit an existing problem|
| **Trigger** | The user will click on the pencil icon of a problem (when the problem is listed)|
| **Pre-condition**| The user must have created at least one problem beforehand |
| **Post-condition** | The edited problem will be saved and display the new edits |
|**Basic Flow**||
||1. The user clicks the problem view button|
||2. The app displays the "Problems" view screen|
||3. The user selects the problem they would like to edit by clicking the "Edit" button|
||4. The app displays the Edit view allowing the user to edit the title, description, or date started of a problem.| 
||5. The user modifies the title, date, and description |
||6. The user presses 'Save' once they are finished editing their problem|
||7. The app returns the user to the "Problems" view 
| **Exceptions** | |
||6.1 The user edits the Title field with a title that has more than 30 characters|
||6.1.1 The app notifies the user that the title is too long|
||6.2 The user edits the Description field with a description that has more than 300 characters|
||6.2.1 The app notifies the user that their description is too long|
||6.3 The user left at least one of Title/Description/Date Started empty|
||6.3.1 The user will be notified that the inputs cannot be left empty|
| **Constraints** ||
||1. Title/Description/Date cannot be empty|
||2. Title must be no more than 30 characters|
||3. Description must be no more than 300 characters|
|**Related Requirements**|US 01.03.01|

