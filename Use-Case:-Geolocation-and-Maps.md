| ID| Use Case 1|
| :--- | --- |
| **Title**| Specify Geo-location for Record|
| **Actors**| Patient|
| **Description/Goal** | The user wants to specify a geo-location on a map for a record|
| **Pre-condition**| The the user must be logged in and the app must be running|
| **Post-condition**| The geo-location is successfully added to the record with the photo and details|
|**Basic Flow**||
||1. The user will click on the "Add Geo-location button on the records page |
||2. The app will display a page where they can enter their location, and a map that will show the location they entered |
||3. The user will input their location for the record |
||4. The app will display the inputted location on the map |
||5. The user will confirm that this is their location by clicking 'enter' |
||6. The app will add the geo-location information to the record | 
|**Exceptions**||
||1.1 The user has already saved a geo-location for that record |
||1.1.1 The app will give the user the yes/no option whether or not they want to change the geo-location for that record |
||1.1.2 If the user enters yes continue to 2 and overwrite previous geo-location |
||1.1.3 If the user enters no cancel the process and go back to record page |
||4.1 The user has left the input geo-location line empty |
||4.1.1 The app prompts the user to enter a geo-location |
||4.2 The user has inputted a non-existent location |
||4.2.1 The app will prompt the user to enter an existing geo-location|
||4.1 The user wants to enter a new geo-location and make a new search |
||4.1.1 The app will search for the new inputted location on the map and display the new geo-location |
|**Constraints**||
||1. The geo-location input line must not be blank|
||2. The geo-location must exist|