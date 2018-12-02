| ID| Use Case 1|
| :--- | --- |
| **Title**| Search For Records Using General Keywords|
| **Actors**| Patient or Care Provider|
| **Description/Goal** | The user wants to search for a record/problem that contains all keywords entered|
| **Trigger** | The patient/care provider clicks on the search icon|
| **Pre-condition**| The patient/care provider must be logged in and the app must be running|
| **Post-condition**| The app displays the record/problem the patient/care provider was looking for|
|**Basic Flow**||
||1. The user presses the search icon on the bottom bar |
||2. The app displays the search page with search bar and displays checkbox options to filter by body location or geolocation|
||3. The user types space separated keywords |
||6. The app retrieves and displays a list of records and problems that precisely match the inputted set of keywords, labelled as either problem or record |
||7. The user selects the record/problem that they were searching for |
||8. The app displays the corresponding record/problem | 
|**Exceptions**||
||6.2 The user enters a set of keywords that do not match any records/problems |
||6.2.1 The app displays an empty list
||7.1 The user wants to enter a new search and uses the search input line to type in a new set of keywords|
||7.1.1 The app allows the user to backspace previous search entry and enter a new set of keywords |
|**Constraints**||
||1. The user must input a set of keywords|
||2. The record/problem must exist|
|**Related Requirements**|US 04.01.01|

| ID| Use Case 2|
| :-- | --- |
| **Title**| Search For Records By Geo-location|
| **Actors**| Patient or Care Provider|
| **Description/Goal** | The user wants to search for a record/problem that contains all keywords entered and is near a particular geolocation|
| **Trigger** | The patient/care provider clicks on the search icon|
| **Pre-condition**| The patient/care provider must be logged in and the app must be running|
| **Post-condition**| The app displays the record/problem the patient/care provider was looking for if it exists|
|**Basic Flow**||
||1. The user presses the search icon on the bottom bar |
||2. The app displays the search page with search bar and displays checkbox options to filter by body location or geolocation |
||5. The user selects geolocation |
||6. The app prompts the user to select a geolocation by placing a pin on a map|
||7. The user selects the location they are searching for |
||8. The app displays a list of records or problems sorted in ascending order by distance from that point. | 
|**Exceptions**||
||7.1 The user wants to enter a new search and uses the search input line to type in a new set of keywords|
||7.1.1 The app allows the user to backspace previous search entry and enter a new set of Geo-location keywords |
|**Constraints**||
||1. The Geo-location selected must exist|
|**Related Requirements**|US 04.02.01|

| ID| Use Case 3|
| :-- | --- |
| **Title**| Search For Records Using Body Location|
| **Actors**| Patient or Care Provider|
| **Description/Goal** | The user wants to search for a record/problem that contains all keywords entered|
| **Trigger** | The patient/care provider clicks on the search icon|
| **Pre-condition**| The patient/care provider must be logged in and the app must be running|
| **Post-condition**| The app displays the record/problem the patient/care provider was looking for|
|**Basic Flow**||
||1. The user presses the search icon on the bottom bar |
||2. The app displays the search page with search bar and displays checkbox options to filter by body location or geolocation|
||3. The user selects body location |
||4. The app allows the user to select a body location photo and select a body location on that photo.|
||5. The user selects a body location photo and a point on that photo|
||6. The app displays a list of all records / problems that are associated with that body location photo, ordered by distance from the point. |
||7. The user types space separated keywords |
||8. The app sorts and filters the records / problems to display only those associated with the body location photo |
||9. The user selects the record/problem that they were searching for |
||10. The app displays the corresponding record/problem | 
|**Exceptions**||
||9.1 The user wants to enter a new search and uses the search input line to type in a new set of body location keywords|
||9.1.1 The app allows the user to backspace previous search entry and enter a new search set of body location keywords |
|**Constraints**||
|**Related Requirements**|US 04.03.01|