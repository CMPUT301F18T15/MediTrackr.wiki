| ID| Use Case 1|
| :--- | --- |
| **Title**| Attach Photo To Record|
| **Actor** | Patient |
| **Trigger**| The user is viewing the records for a selected problem| 
| **Description/Goal** | The patient/user wants to attach photo to a record |
| **Pre-condition**| The patient/user must be logged into the app, there is no more than 10 photos, each photo is under 65536 bytes|
| **Post-condition** | The patient will be able to view, edit and delete the problem and photos attached, as well as add further records to the problem (progression) |
| **Basic Flow** ||
||1. The user selects a record and chooses the "Add Photo" button|
||2. The app prompts the user to choose if they would like to take a photo or choose one from their storage|
||3. The user selects an option and chooses or takes a photo accordingly. The user presses the "ADD" button to add the photo to the record|
||4. The app prompts the user to specify a body location for the photo (if desired)|
||5. The user follows Body Locations: Use Case 2 (Add Body Location To Photo).
||6. The app adds the photo to the record in local and network storage and then returns the user to the View Records display |
| **Exceptions** | |
|| 1.1 There are already 10 photos associated with this record|
|| 1.1.1 The app informs the user that the maximum number of photos have already been selected |
|| 6.1 The user enters a photo which is > 65536 bytes|
|| 6.1.1 The app informs the user that the photo is too large and asks them to select a different photo |
|**Constraints**||
| |1. There can be no more than 10 photos|
|| 2. Each photo must be less 65536 bytes|
|**Related Requirements**||
|**Related Requirements**|US 09.01.01, US 09.01.02, US 09.03.01|

| ID| Use Case 2|
| :--- | --- |
| **Title**| View Record's Photograph|
| **Actor** | Patient or Care Provider |
| **Trigger**| The user selects a specific record for a selected problem| 
| **Description/Goal** | The user wants to view a photograph associated with a record|
| **Pre-condition**| The user is currently viewing the records for a selected problem|
| **Post-condition** | The user views the desired photograph|
|**Basic Flow**||
||1. The user clicks the "Photos" button|
||2. The app presents the user with with a list of thumbnails and details  of all photos associated with that record|
||3. The user clicks on a selected thumbnail to enlarge and view the full photograph|
| **Exceptions** |N/A|
| **Constraints** |N/A|
|**Related Requirements**||
|**Related Requirements**|US 09.02.01|