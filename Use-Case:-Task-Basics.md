| ID| Use Case 1|
| :--- | --- |
| **Title**| Add a problem |
| **Actor** | Patient |
| **Description/Goal** | The patient/user wants to log a problem |
| **Pre-condition**| The patient/user must be logged into the app|
| **Post-condition** | The patient will be able to view, edit and delete the problem, as well as add further records to the problem (progression) |
| **Basic Flow** ||
||1. The user will press the camera input which will prompt a new page |
||2. The user will input the title of the problem|
||3. The user will input a description|
||4. The user will press on the "CREATE" button which will save problem|
||5. The application will return to the 'Problems' view |
| **Exceptions** | N/A|
|| 2.1 The user enters an input which is > 30 characters|
|| 4.1 The user enters an input which is > 300 characters|
|**Constraints**||
| |1. The problem title input must be <= 30 characters  |
|| 2. The description must be <= 300 characters|
|**Related Requirements**||

| ID| Use Case 2|
| :--- | --- |
| **Title**| Add a record to a problem |
| **Actor** | Patient |
| **Description/Goal** | The patient/user wants to add a record to a problem, which could contain a geo-location, body location, photos, title and comments|
| **Pre-condition**| The patient/user must be logged into the app and have created problem already|
| **Post-condition** | The record will be saved to its respective problem|
|**Basic Flow**||
||1. The user will navigate to the problems view|
||2. The user will press on the problem they want to add record too|
||3. The user can input a title|
||4. The user can input a comment|
||5. The user can input a geo-location |
||6. The user can input a body location|
||7. The user can input a photo|
||8. The application will return to the 'Problems' view|
| **Exceptions** | N/A|
| **Constraints** |N/A|
|**Related Requirements**||

| ID| Use Case 3|
| :--- | --- |
| **Title**| Browse problems|
| **Actor** | Patient |
| **Description/Goal** | The patient/user wants to view a list of their problems, each problem will include a title, date and number of records associated with the problem|
| **Pre-condition**| The patient/user must have created a problem beforehand|
| **Post-condition** | N/A |
|**Basic Flow**||
||1. The user will navigate to the problems view|
||2. The user will be presented with a recycler view of their problems |
| **Exceptions** |N/A|
| **Constraints** |N/A|

| ID| Use Case 4|
| :--- | --- |
| **Title**| Delete a problem|
| **Actor** | Patient |
| **Description/Goal** | The patient/user would like to delete a problem|
| **Pre-condition**| The patient/user must have created a problem|
| **Post-condition** | The problem will not be shown in the list of 'Problems' view|
|**Basic Flow**||
||1. The user will navigate to the problems view|
||2. The user will click on the record they would like to delete |
||3. The user will be prompted with "Are you sure you would like to delete this problem?" |
||4. If the user presses 'Yes', the problem will be deleted |
||5. The user will be returned to the 'Problems' view|
| **Exceptions** | N/A|
| **Constraints** |N/A|
|**Related Requirements**||

| ID| Use Case 4|
| :--- | --- |
| **Title**| Delete a problem|
| **Actor** | Patient |
| **Description/Goal** | The patient/user would like to delete a problem|
| **Pre-condition**| The patient/user must have created a problem|
| **Post-condition** | The problem will not be shown in the list of 'Problems' view|
| **Basic Flow**||
||1. The user will navigate to the 'Problems' view|
||2. The user will click on the problem they would like to delete |
||3. The user will be prompted with "Are you sure you would like to delete this problem?" |
||4. If the user presses 'Yes', the problem will be deleted |
||5. The user will be returned to the 'Problems' view|
| **Exceptions** | N/A|
| **Constraints** |N/A|
|**Related Requirements**||

| ID| Use Case 5|
| :--- | --- |
| **Title**| Edit a problem|
| **Actor** | Patient |
| **Description/Goal** | The patient/user would like to edit an existing problem|
| **Pre-condition**| There must be > 0 problems|
| **Post-condition** | The edited problem will be saved and display the new edits |
|**Basic Flow**||
||1. The user will navigate to the 'Problems' view|
||2. The user will click on the problem they would like to edit|
||3. The user will click on the 'Edit' button|
||4. The user will make their edits |
||5. The user will press 'Save' once they are finished editing their problem|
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


