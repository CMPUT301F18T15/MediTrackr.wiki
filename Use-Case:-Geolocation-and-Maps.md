| ID| Use Case 1|
| :--- | --- |
| **Title**| Specify Geo-location for Record|
| **Actors**| Patient|
| **Trigger**| The user selects a record to edit|
| **Description/Goal** | The user wants to specify a geo-location on a map for a record|
| **Pre-condition**| The the user must be logged in, the app must be running, the system's GPS location tracker must be turned on, and the user must be currently viewing a record|
| **Post-condition**| The geo-location is successfully added to the record with the photo and details|
|**Basic Flow**||
||1. The user clicks on the "Add Geo-location" button for the given record  |
||2. The app derives the user's current location through the system's GPS tracking system and add the geo-location information to the record | 
|**Exceptions**||
||1.1 The user has already saved a geo-location for that record |
||1.1.1 The app gives the user the yes/no option whether or not they want to change the geo-location for that record |
||1.1.2 If the user enters yes continue to step 2 and overwrite previous geo-location |
||1.1.3 If the user enters no cancel the process and go back to record page |
|**Constraints**||N/A Including geo-location information is only optional for creating a record |
|**Related Requirements**|US 10.01.01|

| ID| Use Case 2|
| :--- | --- |
| **Title**| View Geo-location for Record|
| **Actors**| Patient or Care provider|
| **Trigger** | The user selects a record to view |
| **Description/Goal** | The user wants to view any Geo-location for a record|
| **Pre-condition**| The the user must be logged in and the app must be running|
| **Post-condition**| The Geo-location for a record will be displayed on a map |
|**Basic Flow**||
||1. The user selects the "View Geo-location" option on the current record |
||2. The app displays the Geo-location on a pop-up map | 
|**Exceptions**||
||2.1 There is no geo-location for the selected record |
||2.1.1 The app will display a "No geo-location added for this record" message
|**Constraints**||N/A Including geo-location information is only optional for creating a record |
|**Related Requirements**|US 10.02.01|

| ID| Use Case 3|
| :--- | --- |
| **Title**| Show All Geo-Locations Associated With Patient|
| **Actors**| Patient or Care provider|
| **Trigger** | The user selects a patient's profile (Care provider) or their own profile (patient)|
| **Description/Goal** | The user wants to see map of all records for a patient|
| **Pre-condition**| The user must be logged in and the app must be running, and the user must be viewing the profile of a patient|
| **Post-condition**| All the Geo-locations (of records that include a Geo-location) for a patient will be displayed on a map|
|**Basic Flow**||
||1. The app displays the patient's profile page |
||2. The user clicks the "View All Geo-locations" option on the page |
||3. The app displays a map with pins that indicate all the Geo-locations for all records that include a Geo-location of the selected patient |
|**Exceptions**||
||3.1 The user has added no records or has added no records with a geo-location |
||3.1.1 The app displays an empty map|
|**Constraints**||
N/A Including geo-location information is only optional for creating a record |
|**Related Requirements**|US 10.03.01|