| ID| Use Case 1|
| :--- | --- |
| **Title**| Attach photo with problem|
| **Actor** | Patient |
| **Description/Goal** | The patient/user wants to attach photo with problem |
| **Pre-condition**| The patient/user must be logged into the app, there is no more than 10 photos, each photo is under 65536 bytes|
| **Post-condition** | The patient will be able to view, edit and delete the problem and photos attached, as well as add further records to the problem (progression) |
| **Basic Flow** ||
||1. The user will press the camera input which will prompt a new page |
||2. The user will input the title of the problem|
||3. The user will input a description|
||4. There is a button that the user can click that will ask user if they would like to take a photo or choose one from their storage|
||5. The app will allow them to take/pick up to 10 photos only|
||6. The user will hit 'add' button to add the photos to the problem|
||7. The user will press on the "CREATE" button which will save problem|
||8. The application will return to the 'Problems' view |
| **Exceptions** | |
|| 5.1 The user enters a photo which is > 65536 bytes|
|**Constraints**||
| |1. There can be no more than 10 photos|
|| 2. Each photo must be less 65536 bytes|
|**Related Requirements**||

| ID| Use Case 2|
| :--- | --- |
| **Title**| patient Browse problems|
| **Actor** | Patient |
| **Description/Goal** | The patient/user wants to view the photos associated with the problem they are currently viewing|
| **Pre-condition**| The patient/user must be currently on view of the problem|
| **Post-condition** | Once done the user will be taken back to the main page of that problem|
|**Basic Flow**||
||1. The user will click on a button that says 'photos'|
||2. The user will be presented with a view of the photos|
||3. The user can click on a photo to enlarge that photo|
| **Exceptions** |N/A|
| **Constraints** |N/A|
|**Related Requirements**||

| ID| Use Case 3|
| :--- | --- |
| **Title**| View a Patient's photos|
| **Actor** | Care Provider|
| **Description/Goal** | The care provider would like to view a the photos associated with patients problem|
| **Pre-condition**| The care provider must be viewing a problem that one of their assigned patients has|
| **Post-condition** | Once done the care provider will be brought back to the main page of the patients problem|
|**Basic Flow**||
||1. The care provider will click on a button that says 'photos'|
||2. The care provider will be presented with a view of the photos|
||3. The care provider can click on a photo to enlarge that photo|
|**Exceptions**||
|**Constraints**||
|**Related Requirements**||