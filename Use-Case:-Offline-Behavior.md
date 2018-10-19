| ID| Use Case 1|
| :--- | --- |
| **Title**| Add a problem while Offline|
| **Actor** | Patient |
| **Description/Goal** | The patient/user wants to log a problem while offline|
| **Pre-condition**| The patient/user must be logged into the app in an offline mode|
| **Post-condition** | The patient will be able to view, edit and delete the problem, as well as add further records to the problem (progression) and when the user comes back online all off the added problems will be added to the data base |
| **Basic Flow** ||
||1. The user will press the camera input which will prompt a new page |
||2. The user will input the title of the problem|
||3. The user will input a description|
||4. The user will press on the "CREATE" button which will save problem|
||5. The application will save all of this data as a temporary problem| 
||6. The application will return to the 'Problems' view |
||7. Once back online upload it into the database and delete the temporary problem|
| **Exceptions** | N/A|
|| 2.1 The user enters an input which is > 30 characters|
|| 4.1 The user enters an input which is > 300 characters|
|**Constraints**||
| |1. The problem title input must be <= 30 characters  |
|| 2. The description must be <= 300 characters|
|**Related Requirements**||

| ID| Use Case 2|
| :--- | --- |
| **Title**| Delete a problem while offline|
| **Actor** | Patient |
| **Description/Goal** | The patient/user would like to delete a problem|
| **Pre-condition**| The patient/user must have created a problem|
| **Post-condition** | The problem will not be shown in the list of 'Problems' view and will be deleted from the database once online|
| **Basic Flow**||
||1. The user will navigate to the 'Problems' view|
||2. The user will click on the problem they would like to delete |
||3. The user will be prompted with "Are you sure you would like to delete this problem?" |
||4. If the user presses 'Yes', the problem will be deleted |
||5. The application will save that problems ID and delete it from the database once online|
||6. The user will be returned to the 'Problems' view|
| **Exceptions** | N/A|
| **Constraints** |N/A|
|**Related Requirements**||

| ID| Use Case 3|
| :--- | --- |
| **Title**| Edit a problem while offline|
| **Actor** | Patient |
| **Description/Goal** | The patient/user would like to edit an existing problem while offline|
| **Pre-condition**| There must be > 0 problems|
| **Post-condition** | The edited problem will be saved and display the new edits and added to the database once user is back online |
|**Basic Flow**||
||1. The user will navigate to the 'Problems' view|
||2. The user will click on the problem they would like to edit|
||3. The user will click on the 'Edit' button|
||4. The user will make their edits |
||5. The user will press 'Save' once they are finished editing their problem|
||6. The application will save this problem locally as a temporary problem with the same ID. Once back online it will overwrite the problem with the same ID in the database| 
| **Exceptions** | |
||4.1 The user edited the Title field with more than 30 characters, or left it null |
||4.1.1 The user will notified that their input is incorrectly formatted|
||4.2 The user edited the Description field with more than 300 character, or left it null|
||4.2.1 The user will be notified that their input is incorrectly formatted |
||4.3 The user left at least one of Title/Description/Date empty|
||4.3.1 The user will be notified that the inputs cannot be left empty|
| **Constraints** ||
||1. Title/Description/Date cannot be empty|
||2. Title must be no more than 30 characters|
||3. Description must be no more than 300 characters|
|**Related Requirements**||