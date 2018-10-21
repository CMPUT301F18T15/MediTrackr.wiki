| ID| Use Case 1|
| :--- | --- |
| **Title**| Specify Geo-location for Record|
| **Actors**| Patient|
| **Description/Goal** | The user wants to specify a geo-location on a map for a record|
| **Pre-condition**| The the user must be logged in and the app must be running, and the system's GPS location tracker must be turned on|
| **Post-condition**| The geo-location is successfully added to the record with the photo and details|
|**Basic Flow**||
||1. The user will click on the "Add Geo-location button on the records page |
||2. The app derive the user's current location through the system's GPS tracking system and add the geo-location information to the record | 
|**Exceptions**||
||1.1 The user has already saved a geo-location for that record |
||1.1.1 The app will give the user the yes/no option whether or not they want to change the geo-location for that record |
||1.1.2 If the user enters yes continue to 2 and overwrite previous geo-location |
||1.1.3 If the user enters no cancel the process and go back to record page |
|**Constraints**||
N/A Including geo-location information is only optional for creating a record |

| ID| Use Case 2|
| :--- | --- |
| **Title**| View Geo-location for a Record|
| **Actors**| Patient/ Care provider|
| **Description/Goal** | The user wants to view any Geo-location for a record|
| **Pre-condition**| The the user must be logged in and the app must be running|
| **Post-condition**| The Geo-location for a record will be displayed on a map |
|**Basic Flow**||
||1. The user will navigate to a record page by searching |
||2. The app will display a record page | 
||3. The user will click on the "view Geo-location" option on a record page |
||4. The app will display the Geo-location on a pop-up map | 
|**Exceptions**||
||4.1 The map will not be shown because the patient did not choose to add a geo-location for that record |
||4.1.1 The app will display a "no geo-location added yet" message
|**Constraints**||
N/A Including geo-location information is only optional for creating a record |

| ID| Use Case 3|
| :--- | --- |
| **Title**| Show a Map of All Records for a Patient|
| **Actors**| Patient/ Care provider|
| **Description/Goal** | The user wants to see map of all records for a patient|
| **Pre-condition**| The the user must be logged in and the app must be running|
| **Post-condition**| All the Geo-locations of records (that include a Geo-location) for a patient will be displayed on a map|
|**Basic Flow**||
||1. The user will navigate to a patient's profile |
||2. The app will display the patient's profile page |
||3. The user will click on the "View all records' geo-locations" option |
||4. The app will display a map that pinpoints all the Geo-locations for all records that include a Geo-location |
|**Exceptions**||
||4.1 The user has not added any records yet |
||4.1.1 The app will prompt the user to add a record first |
|**Constraints**||
N/A Including geo-location information is only optional for creating a record |