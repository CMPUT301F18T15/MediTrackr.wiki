| ID| Use Case 1|
| :--- | --- |
| **Title**| attach photo with problem|
| **Actor** | Patient |
| **Description/Goal** | The patient/user wants to attach photo with problem |
| **Pre-condition**| The patient/user must be logged into the app, there is no more than 10 photos, each photo is under 65536 bytes|
| **Post-condition** | The patient will be able to view, edit and delete the problem and photos attatched, as well as add further records to the problem (progression) |
| **Basic Flow** ||
||1. The user will press the camera input which will prompt a new page |
||2. The user will input the title of the problem|
||3. The user will input a description|
||4. There is a button that the user can click that will ask user if they would like to take a photo or choose one from their storage|
||5. The app will allow them to take/pick up to 10 photos only|
||6. The user will press on the "CREATE" button which will save problem|
||7. The application will return to the 'Problems' view |
| **Exceptions** | N/A|
|| 2.1 The user enters an input which is > 30 characters|
|| 4.1 The user enters an input which is > 300 characters|
|**Constraints**||
| |1. The problem title input must be <= 30 characters  |
|| 2. The description must be <= 300 characters|
|**Related Requirements**||