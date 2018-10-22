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
||2. The app displays the search page and gives the user the 2 check boxes on top (record/problem) and a drop down menu below for method of search (drop-down options: By Keyword Only/By Geo-location /By Body Location)|
||3. The user clicks on the 'Record' or 'Problem' check box and selects the 'By Keyword' option from the drop down menu |
||4. The app enables the input search line |
||5. The user types a set of comma-separated keywords and presses the enter button |
||6. The app retrieves and displays a list of records/problems that precisely match the inputted set of keywords |
||7. The user selects the record/problem that they were searching for |
||8. The app displays the corresponding record/problem | 
|**Exceptions**||
||6.1 The user has clicked enter but has left the search input line blank |
||6.1.1 The app prompts the user to enter a set of keywords and indicates that the search line cannot be left blank |
||6.2 The user enters a set of keywords that do not match any records/problems |
||6.2.1 Instead of showing a list the app informs the user that there are no existing records/problems that match the inputted
||7.1 The user wants to enter a new search and uses the search input line to type in a new set of keywords|
||7.1.1 The app allows the user to backspace previous search entry and enter a new set of keywords |
|**Constraints**||
||1. The user must input a set of keywords|
||2. The record/problem must exist|
|**Related Requirements**|US 04.01.01|

| ID| Use Case 2|
| :-- | --- |
| **Title**| Search For Records Using Geo-location Keywords|
| **Actors**| Patient or Care Provider|
| **Description/Goal** | The user wants to search for a record/problem that contains all keywords entered|
| **Trigger** | The patient/care provider clicks on the search icon|
| **Pre-condition**| The patient/care provider must be logged in and the app must be running|
| **Post-condition**| The app displays the record/problem the patient/care provider was looking for|
|**Basic Flow**||
||1. The user presses the search icon on the bottom bar |
||2. The app displays the search page and gives the user the 2 check boxes on top (record/problem) and a drop down menu below for method of search (drop down options: By Keyword Only/By Geo-location /By Body Location) |
||3. The user clicks on the 'Record' or 'Problem' check box and selects the 'Geo-location' option from the drop down menu |
||4. The app enables the input search line |
||5. The user types a set of comma-separated Geo-location keywords and presses the enter button |
||6. The app retrieves and displays a list of records/problems that are in the vicinity of the inputted Geo-location keywords|
||7. The user selects the record/problem that they were searching for |
||8. The app displays the corresponding record/problem | 
|**Exceptions**||
||6.1 The user has clicked enter but has left the search input line blank |
||6.1.1 The app prompts the user to enter a set of keywords and indicates that the search line cannot be left blank |
||6.2 The user enters a set of Geo-location keywords that do not match any records/problems |
||6.2.1 Instead of showing a list the app informs the user that there are no existing records/problems from the corresponding Geo-location or its vicinity
||7.1 The user wants to enter a new search and uses the search input line to type in a new set of keywords|
||7.1.1 The app allows the user to backspace previous search entry and enter a new set of Geo-location keywords |
|**Constraints**||
||1. The user must input a set of keywords|
||2. The Geo-location must exist|
||3. The inputted Geo-location must contain a record/problem |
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
||2. The app displays the search page and gives the user the 2 check boxes on top (record/problem) and a drop down menu below for method of search (drops down the options: By Keyword Only/By Geo-location /By Body Location|
||3. The user clicks on the 'Record' or 'Problem' check box and the selects the 'Body Location' option from the drop-down list |
||4. The app enables the input search line |
||5. The user types a set of comma-separated body location keywords and presses the enter button |
||6. The app retrieves and displays a list of records/problems that are close to the inputted set of body location keywords |
||7. The user selects the record/problem that they were searching for |
||8. The app displays the corresponding record/problem | 
|**Exceptions**||
||6.1 The user has clicked enter but has left the search input line blank |
||6.1.1 The app prompts the user to enter a set of keywords and indicates that the search line cannot be left blank |
||6.2 The user enters a set of body-location keywords that do not match any records/problems |
||6.2.1 Instead of showing a list the app informs the user that there are no existing records/problems that are in the vicinity of the body location keywords entered |
||7.1 The user wants to enter a new search and uses the search input line to type in a new set of body location keywords|
||7.1.1 The app allows the user to backspace previous search entry and enter a new search set of body location keywords |
|**Constraints**||
||1. The user must input a set of keywords| 
||2. The body-location must exist|
||3. The inputted body-location must contain a record/problem|
|**Related Requirements**|US 04.03.01|