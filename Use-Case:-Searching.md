| ID| Use Case 1|
| :--- | --- |
| **Title**| Search for records using keywords|
| **Actors**| Patient and care provider|
| **Description/Goal** | The user/care provider wants to search for a record that contains all keywords entered|
| **Trigger** | The user will click on the search for record by keyword button|
| **Pre-condition**| The the patient/care provider must be logged in and the app must be running|
| **Post-condition**| The app displays the record the patient/care provider were looking for|
|**Basic Flow**||
||1. The user will navigate to the search icon on the bottom bar and press it |
||2. The app will display the search page and give the user the 3 options for method of search (search for record by keyword/search for record by geo-location/search for record by body-location) |
||3. The user will click on the search for record by keyword option |
||4. The app will display/enable the input search line |
||5. The user will type in a set of keywords and press the 'Enter' button |
||6. The app will search and display a list of records that precisely match with the inputted set of keywords |
||7. The user will click on the record that they were searching for |
||8. The app will display the corresponding record | 
|**Exceptions**||
||6.1 The user has clicked enter but has left the search input line blank |
||6.1.1 The app prompts the user to enter a set of keywords and indicates that the search line cannot be left blank |
||6.2 The user enters a set of keywords that do not match any records |
||6.2.1 Instead of showing a list the app will inform the user that there are no existing records that match the inputted
||7.1 The user wants to enter a new search and uses the search input line to type in a new set of keywords|
||7.1.1 The app allows the user to backspace previous search entry and make a new search| set of keywords |
|**Constraints**||
||1. The user must input a set of keywords|
||2. The record must exist|

| ID| Use Case 2|
| :-- | --- |
| **Title**| Search for records using a Geo-location|
| **Actors** | Patient and care provider |
| **Description/Goal** | The patient/care provider wants to search for a record within the vicinity of a Geo-location|
| **Trigger** | The user will click on the search for record by geo-location button|
| **Pre-condition** | The patient/care provider must be logged in and the app must be running|
| **Post-condition** | The app displays the record the patient/care provider were looking for|
|**Basic Flow**||
||1. The user will navigate to the search icon and press it |
||2. The app will display the search page and give the user the 3 options for method of search (search for record by keyword/search for record by geo-location/search for record by body-location) |
||3. The user will click on the search for record by Geo-location option |
||4. The app will display/enable the input search line |
||5. The user will type in a set of Geo-location keywords and press the 'Enter' button |
||6. The app will search and display a list of records that are present within the vicinity the inputted Geo-location |
||7. The user will click on the record that they were searching for |
||8. The app will display the corresponding record | 
|**Exceptions**||
||6.1 The user has clicked enter but has left the search input line blank |
||6.1.1 The app prompts the user to enter a set of Geo-location and indicates that the search line cannot be left blank |
||6.2 The user enters a non-existent Geo-location |
||6.2.1 Instead of showing a list the app will inform the user that there are no existing Geo-locations that match the inputted set of keywords |
||6.3 The user enters a Geo-location that does not hold any records, nor does it hold any records within its vicinity |
||6.3.1 The app will inform the user that there yet does not exist a record from the corresponding Geo-location or its vicinity |
||7.1 The user wants to enter a new search and uses the search input line to type in a new Geo-location keyword|
||7.1.1 The app allows the user to backspace previous search entry and make a new search set of keywords |
|**Constraints**||
||1. The user must input a set of keywords|
||2. The Geo-location must exist|
||3. The inputted Geo-location must contain a record |

| ID| Use Case 3|
| :-- | --- |
| **Title**| Search for records using a body-location|
| **Actors** | Patient and care provider |
| **Description/Goal** | The patient/care provider wants to search for a record within the vicinity of a body-location|
| **Trigger** | The user will click on the search for record by body-location button|
| **Pre-condition** | The patient/ care provider must be logged in and the app must be running|
| **Post-condition** | The app displays the record the patient/care provider were looking for|
|**Basic Flow**||
||1. The user will navigate to the search icon and press it |
||2. The app will display the search page and give the user the 3 options for method of search (search for record by keyword/search for record by geo-location/search for record by body-location) |
||3. The user will click on the search for record by body-location option |
||4. The app will display/enable the input search line |
||5. The user will type in a set of body-location keywords and press the 'Enter' button |
||6. The app will search and display a list of records that are present within the vicinity of the inputted body-location |
||7. The user will click on the record that they were searching for |
||8. The app will display the corresponding record | 
|**Exceptions**||
||6.1 The user has clicked enter but has left the search input line blank |
||6.1.1 The app prompts the user to enter a body-location and indicates that the search line cannot be left blank |
||6.2 The user enters a non-existent body-location |
||6.2.1 Instead of displaying a list the app will inform the user that there are no existing body-locations that match the inputted set of keywords |
||6.3 The user enters a body-location that does not hold any records, nor does it hold any records within its vicinity |
||6.3.1 The app will inform the user that there yet does not exist a record from the corresponding body-location or its vicinity |
||7.1 The user wants to enter a new search and uses the search input line to type in a new body-location keyword|
||7.1.1 The app allows the user to backspace previous search entry and make a new search|
|**Constraints**||
||1. The user must input a set of keywords| 
||2. The body-location must exist|
||3. The inputted body-location must contain a record