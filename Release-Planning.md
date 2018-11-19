Use cases in order of planned completion. The ordering below shows the explicit prioritisation of the use cases. Although some independent use cases may be worked on concurrently, the ordering below shows the cases that will be completed first if we are unable to meet our schedule. Internal deadlines with specific tasks have due dates and are assigned to specific developers. **Any Use Case whose Subtasks section says "Follow steps in Use Case description"** will have subtasks filled in later as we determine in more detail what needs to be done for those cases.

Use cases that are experimental will be tried early on to minimize debugging efforts under time constraints. New use cases that arise will be inserted accordingly in either Part 4 or Part 5 for effective group coordination.

Server connectivity will be implemented as part of the Offline Behaviour use cases, although it may be attempted earlier as part of Task Basics. 

## _Project Part 4_
| USE CASE 1 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- |----------|
|Task Basics 2: Browse Problems | 1. Create a problem view button in the main page of the app| October 31 | Orest| November 10|
|| 2. Create the problem list view and link it to the problem view button so that the empty problem page is displayed when the view button is pressed. | October 31 |Orest|November 10|
|Testing | Test: When the problem view button is pressed, an empty list view is displayed. | October 31 |Orest|November 10|
|| Test: Pressing the back button returns the user to the home page. | October 31 |Orest|November 10|

| USE CASE 2 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
|Task Basics 1: Add Problem | 1. Create new page of app where input text boxes for "Title" and "Problem Description" are displayed | November 1 |Orest |November 10|
|| 2. Connect the above page to the camera input button| November 1 |Orest|November 14|
|| 3. Ensure that the problem is added to the problem list view. | November 1 |Orest|November 10|
|| 4. Allow inputting title and description and ensure that the problem saves locally (persistently, to a local storage file) when a CREATE button is pressed.| November 1 |Orest|November 14|
|Testing | Test: Adding a title >30 characters is not allowed. | November 1|Orest|November 10|
|| Test: Adding a description >300 characters is not allowed. | November 1|Orest|November 10|
| | Test: Adding a new problem is displayed in the list view and remains there even when the app is fully stopped and restarted. | November 1|Orest|November 10|


| USE CASE 3 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- |------------ |
|Task Basics 3: Delete Problem| 1. Add an X button to each problem that can be pressed by the user. | November 1|Orest|November 14|
|| 2. When the X button is pressed, create a prompt that will be displayed to the user asking "Are you sure you would like to delete this problem?" with choices to select "Yes" or "No". | November 1|Orest|November 15|
|| 3. Make sure the problem is removed from the list and local file storage persistently if the user presses yes. |November 1|Orest|November 15|
|Testing | Test: Pressing "No" does not result in any changes to the app and the user is returned to the problem view screen. |November 1|Orest| November 15|
|| Test: Pressing back cancels the deletion in the same way as pressing "No". |November 1|Orest|November 15|

| USE CASE 4 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- | ------------- | ------------- |
|Task Basics 4: Edit Problem | 1. Ensure that each problem in the list view has an edit button.| November 1 |Orest|November 14|
|| 2. Create the edit view allowing the user to edit the title, description, or date started of a problem, and link this to the edit button.| November 1 |Orest|November 14|
|| 3. Ensure that pressing the save button updates the problem in the list view and stores it persistently in local storage.| November 1 |Orest|November 14|
|Testing | Test: Run all JUnit tests for Problem.java. All should now pass. | November 1|Orest|TO DO|

| USE CASE 5 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- |----------- |
| Record Details 1: View All Records |1. Ensure that each problem has a button for viewing records related to that problem. | November 3 |Orest| November 13|
|| 2. Create an empty list view page for viewing records, and link the button from subtask 1 to this page. Ideally, add a message to the page that says something like "There are no records for problem X yet" so we know the page is loading correctly for each problem. | November 3 |Orest|November 13|
|Testing | Test: When the record view button is pressed, an empty list view is displayed, and it is different for different problems selected. | November 3 |Orest|November 13|
|| Test: Pressing the back button returns the user to the problem view page. | November 3|Orest|November 13|

| USE CASE 6 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- |------------|
| Record Details 2: Add Record to Problem | 1. In the problem view, create a button for each problem for adding a new record. | November 3 |Orest|November 13|
| |2. Create a page for adding new records with space for a title and description | November 3 |Orest|November 13|
| |3. Allow the user to add a text (comment) record. Ensure that this is persistently saved to the device when the user presses save. | November 3 |Orest|November 13||
| |4. Allow the user to add a simple photo record. Ensure that this is persistently saved to the device when the user presses save. Note that body location and geo-location options will be added here later. | November 4 |Orest|TODO|
|Testing | Test: Adding a photo record to a problem is persistent. | November 4|Orest|November 13|
|| Test: Adding a text record to a problem is persistent. | November 3|Orest|November 13|
|| Test: If there are already 10 photo records on this problem, attempting to add an 11th photo record does not work and displays an error message.  | November 4|Orest|TODO|
|| Test: If a photo is too large, it is not added and an error message is displayed. | November 4|Orest|TODO|

| USE CASE 7 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE |
| ------------- |------------- | ------------- |------------- | ----------|
| User Profile 1: Create Profile |1. Create the log in page for the app with a Sign Up button. | November 1 | Orest |November 10|
||2. Create the profile creation page for inputting user personal information, with fields for username, phone number, email address, and buttons to specify if the user is a patient or doctor. | November 5 | Orest |November 10|
||3. Link the profile creation page to the Sign Up button | November 5 | Orest |November 10|
||4. Allow the user to enter information and create their profile. Ensure that the profile is saved persistently in local storage. Make sure this works for both Patients and Care Providers. | November 6 | Orest |November 14|
||5. Create the code to check that a username is not already taken (ie, do not allow two identical usernames) | November 6 | Orest |November 10|
|Testing | Test: Check that attempting to add the same username twice does not work. Confirm that a username 7 characters long is not allowed. | November 6| Orest|November 10|

| USE CASE 8 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) |COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- |------------- |
| User Profile 2: Edit Personal Contact Information |1. Create a profile page for a given user to view once they are signed in to the app, with an edit button. | November 7 |Orest| November 13|
| |2. Create an edit profile screen that will display when the user presses the edit button with the ability to edit contact information (phone, email). | November 7 |Orest| November 13|
| |3. When the user hits save on the edit screen, ensure that the changes are saved to the profile completely. | November 7 |Orest| November 13|
|Testing | Test: Check that an existing user's profile can be edited and saved correctly. |November 7|Orest| November 13|

| USE CASE 9 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) |COMPLETED ON DATE |
| ------------- |------------- | ------------- |------------- |------------- |
| User Profile 3: View User Contact Information | Implement the ability to click on a username to view the contact information of a user's profile. Create a new view to display only this information. | November 7 | Orest | November 13|
|Testing | Test: Clicking on a username shows the contact information and user ID only, but none of the regular editing information. |November 7| Orest |November 13|
|Testing | Test: Run all JUnit tests for Patient and Care Provider, which should now pass. |November 7| Orest |November 13|

| USE CASE 10 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- |------------- |
| Record Details 3: Add Geo-location to Record |1. Add the field to add a geo-location to the Add Record view. | November 9 | Orest | November 14|
||2. Enable connection with a map viewing device such as Google Maps, and allow the user to place a pin on the map. | November 9 | Orest | To Do|
||3. Store this as the geo-location for the record persistently. | November 9 | Orest | November 14|

| USE CASE 11 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
| Body Locations 1: Set Body Location Photos |1. Connect the app to the camera and allow the user to take and save a photo to the app. | November 11 | Orest | November 14|
||2. Create the editing screen needed for adding a body location photo, with options to indicate that the photo is a front or back photo. | November 11 | Veronica |
||3. Make sure that adding the body location photo is saved persistently to a user's profile. | November 11 | Veronica |||

| USE CASE 12 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- | ------------- | ------------- |
| Record Details 4: Add Body Location Photo to Record |1. In the record adding screen, add a field for adding a body location to a record photo. | November 12 | Veronica|
||2. When the add body location button is pressed, allow the user to select a body location photo, which is then displayed. | November 12 | Veronica|
||3. Allow the user to tap the body location to select a specific spot where the photo was taken. | November 12 | Veronica|
||4. Save the pixel coordinates of this press and the ID of the body location photo as the body location. | November 12 | Veronica|
|Testing | Test: Check that the body location displays in the record view after saving. |November 12 | Veronica|

| USE CASE 13 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
|  Body Locations 2: Add Body Location To Photo |1. display front and back Body Location photos | November 13 | Veronica | |
| |2. Enlarge Body Location photo selected to display full screen | November 13 | Veronica | |
| |3. Allow user to place pin | November 13 | Veronica | |
| |4. pop up prompt to confirm user is content with pin placement | November 13 | Veronica | |
| |5. save which body location photo was used and pin placement | November 13 | Veronica | |
|Testing | Test: Run all JUnit tests for Body Locations, which should all now work. |November 13 | Veronica | | 

| USE CASE 14 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
| Body Locations 3: View Body Location |1. create "View Body Location" button while viewing a record| November 13 | Veronica | |
||2. Display proper body location photo and pin|November 13 | Veronica||
|Testing | Test: Check that user can view a pin showing the body location. Check that viewing a location displays the correct body location photo. |November 13 | Veronica | |

| USE CASE 15 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
| Geolocation and Maps 1: Specify Geolocation for Record |1. make a button for user to add geolocation | November 14 | Orest | November 16 |
| |2. The app derives the user's current location through the system's GPS tracking system and add the geo-location information to the record | November 14 | Orest | November 16|
| |3. User can click on the GPS icon which will open a Google map and allow for them to specify a location|November 14|Orest|November 16|
|Testing | Test: Check that the record does in fact show a Geolocation for a record  |November 14 |Orest| November 16|

| USE CASE 16 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
| Geolocation and Maps 2: View Geolocation for Record |1. The user selects the "View Geo-location" option on the current record | November 14 |Orest| November 16|
| |2. The app displays the Geo-location on a pop-up map| November 14 |Orest| November 16|
| |2.1 IF: There is no geo-location for the selected record THEN: The app will display a "No geo-location added for this record" message | November 14 |Orest| November 16|
|Testing | Test: Check that if you add a Geolocation to a record, the view displays the correct location added. | November 14 |Orest|November 16 |
| | |  || |
| Geolocation and Maps 3: View Geolocation for Record |1. add a button "View All Geo-locations" | November 14 |Orest| November 16|
| |2. The app displays a map with pins that indicate all the Geo-locations for all records that include a Geo-location of the selected patient  | November 14 | Orest | November 17|
| |3. IF: The user has added no records or has added no records with a geo-location THEN: The app displays an empty map | November 14 | Orest |November 17|

| USE CASE 17 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
| Searching 1: Search for Records Using General Keywords |1. The user presses the search icon on the bottom bar | November 16 |Kyle| 
|  |1. The user presses the search icon on the bottom bar | November 16 |Kyle| 
|  |2. give the user the 2 check boxes on top (record/problem) and a drop down menu below for method of search (drop-down options: By Keyword Only/By Geo-location /By Body Location) | November 16 |Kyle|
|  |3. The user clicks on the 'Record' or 'Problem' check box and selects the 'By Keyword' option from the drop down menu | November 16 |Kyle|
|  |4. The app enables the input search line | November 16 |Kyle| 
|  |5. The user types a set of comma-separated keywords and presses the enter button | November 16 |Kyle| 
|  |6. The app retrieves and displays a list of records/problems that precisely match the inputted set of keywords | November 16 |Kyle| 
|  |6.1 IF: user clicks enter but has left the search input line blank THEN:The app prompts the user to enter a set of keywords and indicates that the search line cannot be left blank| November 16 |Kyle| 
|  |6.2 IF: user enters a set of keywords that do not match any records/problems THEN: the app informs the user that there are no existing records/problems that match the inputted| November 16 |Kyle| 
|  |7. The user selects the record/problem that they were searching for | November 16 |Kyle| 
|  |7.1 IF: user wants to enter a new search and uses the search input line to type in a new set of keywords THEN: The app allows the user to backspace previous search entry and enter a new set of keywords| November 16 |Kyle|
|  |8. The app displays the corresponding record/problem | November 16 |Kyle| 
| Searching 2: Search For Records Using Geo-location Keywords |1. The user presses the search icon on the bottom bar | November 16 |Kyle| 
|  |2. The app displays the search page and gives the user the 2 check boxes on top (record/problem) and a drop down menu below for method of search (drop down options: By Keyword Only/By Geo-location /By Body Location) | November 16 |Kyle|
|  |3. The user clicks on the 'Record' or 'Problem' check box and selects the 'Geo-location' option from the drop down menu | November 16 |Kyle|
|  |4. The app enables the input search line | November 16 |Kyle|
|  |5. The user types a set of comma-separated Geo-location keywords and presses the enter button | November 16 |Kyle|
|  |6. The app retrieves and displays a list of records/problems that are in the vicinity of the inputted Geo-location keywords | November 16 |Kyle|
|  |6.1 IF: user has clicked enter but has left the search input line blank THEN: The app prompts the user to enter a set of keywords and indicates that the search line cannot be left blank| November 16 |Kyle|
|  |6.2 IF: user enters a set of Geo-location keywords that do not match any records/problems THEN: the app informs the user that there are no existing records/problems from the corresponding Geo-location or its vicinity | November 16 |Kyle|
|  |7. The user selects the record/problem that they were searching for | November 16 |Kyle|
|  |7.1 IF: The user wants to enter a new search and uses the search input line to type in a new set of keywords THEN: The app allows the user to backspace previous search entry and enter a new set of Geo-location keywords | November 16 |Kyle| 
|  |8. The app displays the corresponding record/problem | November 16 |Kyle|   
|Testing | Test: Search for keywords that do and do not exist in records, and ensure that view is correct. |November 16 |Kyle| 

| USE CASE 18 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- | ------------- | ------------- |
| Offline Behaviour 1: Add Problem While Offline |1. User hits 'Save' while offline | November 18 | Orest| November 16 |
|  |2. The app saves the data locally to a file because no network is available | November 18 | Orest|November 16 |
|  |2.1 IF: The local file is corrupted THEN: The app resets the local file and adds the new problem, informing the user that some changes may have been lost due to corruption| November 18 | Orest|November 16 |
|  |3. The app displays the Problem View and the user may continue to use the app normally (except for network related tasks) | November 18 | Orest||
|  |4. Once online, the app updates the database with the newly added problem | November 18 | Orest| November 16|
|Testing | Test: Check that a problem added offline can be added to the database when connectivity is regained, even if the user closes the app in between. |November 18 | Orest|TODO|

| USE CASE 19 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
| Offline Behaviour 2: Delete Problem While Offline |1. User hits 'Delete' button while offline | November 18 |Orest| November 14|November 14|
| |2. The app deletes the app from local storage. | November 18 |Orest| November 14|November 17|
| |3. The app displays the Problem View and the user may continue to use the app normally (except for network related tasks) | November 18 |Orest| November 14|November 17|
| |4. Once online, the app updates the database to remove the problem | November 18 |Orest| November 14| TODO|
|Testing |  Test: Check that a problem deleted offline is removed from the database when connectivity is regained, even if the user closes the app in between. |November 18 |Orest| TODO|

| USE CASE 20 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
| Offline Behaviour 3: Edit Problem While Offline |1. after a user finishes updating problem while offline | November 18 |Orest| November 14|
|  |2. The app updates the problem locally to a file because no network is available | November 18 |Orest| November 17|
|  |2.1 IF: The local file is corrupted THEN: The app resets the local file and adds the updated problem, informing the user that some local changes may have been lost due to corruption| November 18 |Orest| November 17|
|  | 3. The app displays the Problem View and the user may continue to use the app normally (except for network related tasks) | November 18 |Orest|November 17|
|  | 4. Once online, the app updates the database with the newly added problem | November 18 |Orest| |
|Testing |  Test: Check that a problem edited offline is also edited in the database when connectivity is regained, even if the user closes the app in between.  |November 18 |Orest|TODO|

## _Project Part 5_
| USE CASE 21 | SUBTASKS | ESTIMATED COMPLETION | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
| Searching 3: Search for Records Using Body Location |1. The user presses the search icon on the bottom bar| November 20 |Veronica||
||2. The app displays the search page and gives the user the 2 check boxes on top (record/problem) and a drop down menu below for method of search (drop-down options: By Keyword Only/By Geo-location /By Body Location)|November 20 |Veronica||
||3. The user clicks on the 'Record' or 'Problem' check box and selects the 'By Keyword' option from the drop down menu|November 20 |Veronica||
||4. The app enables the input search line|November 20 |Veronica||
||5. The user types a set of comma-separated body location keywords and presses the enter button|November 20 |Veronica||
||6. The app retrieves and displays a list of records/problems that are close to the inputted set of body location keywords|November 20 |Veronica||
||6.1 The user has clicked enter but has left the search input line blank|November 20 |Veronica||
||6.1.1 The app prompts the user to enter a set of keywords and indicates that the search line cannot be left blank|November 20 |Veronica||
||6.2 The user enters a set of body-location keywords that do not match any records/problems|November 20 |Veronica||
||6.2.1 Instead of showing a list the app informs the user that there are no existing records/problems that are in the vicinity of the body location keywords entered|November 20 |Veronica||
||7. The user selects the record/problem that they were searching for|November 20 |Veronica||
||7.1 The user wants to enter a new search and uses the search input line to type in a new set of body location keywords|November 20 |Veronica||
||7.1.1 The app allows the user to backspace previous search entry and enter a new search set of body location keywords|November 20 |Veronica||
||8. The app displays the corresponding record/problem|November 20 |Veronica||
|| Test: Check that a search for a body location returns appropriate photos (ie, correct body location photo specified, correct location pressed) | November 20 |Veronica|

| USE CASE 22 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
| Record Details 5: Set Reminder Schedule |1. On any page the user clicks on the list icon (leftmost icon) on the bottom bar | November 21 |Orest| November 15|
|  |2. The app displays a list of problems | November 21 |Orest| November 15| 
|  |3. The user selects a problem | November 21 |Orest| November 15| 
|  |4. The app displays the edit problem page | November 21 |Orest| November 15| 
|  |5. The user selects the settings for the given problem | November 21 |Orest| November 15| 
|  |6. The app displays the settings page | November 21 |Orest| November 15|
|  |7. The user indicates that they would like to set reminders for the problem | November 21 |Orest| November 15|
|  |8. The app allows the user to select a reminder schedule (ie, Every Monday at 5pm) | November 21 |Orest| November 15|
|  |9. The user selects a reminder schedule and hits "SAVE" | November 21 |Orest| November 15|
|  |10. The app saves the reminder schedule and returns to step 2 | November 21 |Orest| November 15|
|| Test: Check that the reminder schedule is persistent. Check that changing or deleting a reminder schedule is persistent. |November 21 |Muhammad| 

| USE CASE 23 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Record Details 6: Remind Patient to Take Photo |1. The app registers that it is currently time to remind the user based on the reminder schedule| November 21 |Muhammad|
||2. The app displays a popup notification to inform the user that they should add a new photo to their records for the problem. The problem name is specified| November 21 |Muhammad|
||3. The user taps on the notification| November 21 |Muhammad|
||4. The app follows all steps in Use Case 2 starting from step 6 to allow the user to add a record| November 21 |Muhammad|
|Testing | Test: Check that the reminder schedule sends a notification correctly at the appropriate times. Check both frequent (every minute) and infrequent schedules (once a day or once a week). |November 21 |Muhammad| 

| USE CASE 24 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- |  ----------|
| Searching 2: Search for Records Using Geo-Location Keywords |1. The user presses the search icon on the bottom bar| November 22 |David|
||2. The app displays the search page and gives the user the 2 check boxes on top (record/problem) and a drop down menu below for method of search (drop down options: By Keyword Only/By Geo-location /By Body Location)| November 22 |David|
||3. The user clicks on the 'Record' or 'Problem' check box and selects the 'Geo-location' option from the drop down menu| November 22 |David|
||4. The app enables the input search line| November 22 |David|
||5. The user types a set of comma-separated Geo-location keywords and presses the enter button| November 22 |David|
||6. The app retrieves and displays a list of records/problems that are in the vicinity of the inputted Geo-location keywords| November 22 |David|
||6.1 The user has clicked enter but has left the search input line blank| November 22 |David|
||6.1.1 The app prompts the user to enter a set of keywords and indicates that the search line cannot be left blank| November 22 |David|
||6.2 The user enters a set of Geo-location keywords that do not match any records/problems| November 22 |David|
||6.2.1 Instead of showing a list the app informs the user that there are no existing records/problems from the corresponding Geo-location or its vicinity| November 22 |David|
||7. The user selects the record/problem that they were searching for| November 22 |David|
||7.1 The user wants to enter a new search and uses the search input line to type in a new set of keywords| November 22 |David|
||7.1.1 The app allows the user to backspace previous search entry and enter a new set of Geo-location keywords| November 22 |David|
||8. The app displays the corresponding record/problem| November 22 |David|
|Testing | Test: Check that the geolocation keywords return valid records, and that a keyword not close to any geolocation does not return any records. Check that returned records are unique to this patient. | November 22 |David|

| USE CASE 25 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Record Details 8: View Photo Record Slideshow |Follow steps in Use Case description. | November 22 |Orest|November 17|
|Testing | Test: Check all edge cases of swiping along a slide show (ie, last photo, first photo, etc). Check that the slideshow works for problems with 0, 1, and 10 (max) photos. |November 22 |Orest|November 17|

| USE CASE 26 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Patient Assigned 1: View Assigned Patient List |Follow steps in Use Case description. | November 24 | Orest| November 14|
|Testing | Test: Check that a doctor can only see patients they are assigned to and that the listview works when the doctor has 0, 1, or many patients.| November 24 | Orest|November 16|

| USE CASE 27 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Care Provider 1: Add Patient |Follow steps in Use Case description. | November 24 | Orest| November 14|
|Testing | Test: Check that adding a patient to a doctor's profile displays correctly and is persistent. Check that adding many patients does not break. |November 24 | Orest| November 14|

| USE CASE 28 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Care Provider 3: View a Patient's Problems |Follow steps in Use Case description. | November 24 |Orest |November 14|
|Testing | Test: Check that a doctor can view only the problems of patients they are assigned to. Check that patients' problems are all visible for patients with 0, 1, and many problems. |November 24 |Orest |November 16|

| USE CASE 29 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Record Details 7: Add Comment to Patient's Problem |Follow steps in Use Case description. | November 26 |Orest| November 16|
|Testing | Test: Add a comment to a Patient's problem, and check that it is persistent (is still visible when viewing the Patient's problem. Also log in as that Patient and check that the comment is also visible there. | November 26 |Orest|November 16|

| USE CASE 30 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Geolocation and Maps 3: Show all Geolocations Associated with Patient |Follow steps in Use Case description. | November 26 |David |
| Geolocation and Maps 3: Show all Geolocations Associated with Patient |1. On any page the user selects on the camera icon on the bottom bar | November 26 |David |
||2. The app displays a page to let the user pick whether they want to add a record or a problem| November 26 |David |
||3. The user selects the record option| November 26 |David |
||4. The app displays a list of problems| November 26 |David |
||5. The user selects the problem they want to add their record to| November 26 |David |
||6. The app displays the add record page, which contains a 'Geo-location' button| November 26 |David |
||7. The user clicks the geo-location button| November 26 |David |
||8. The app enables an external GPS location tracker and retrieves the current geo-location of the user. This information is then stored in the geo-location field and displayed to the user| November 26 |David |
|Testing | Test: Try to view the geolocations of a record with 0, 1, and many known geolocations. Check that they display correctly. |November 26 |David |

| USE CASE 31 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Wow Factor: Accessibility |1. Create a Settings menu in the app. | November 26 |Orest|
||2. Implement colour blindness options for the app (different colour palettes).| November 26 |Orest|
|Testing | Test: Test that all pages display correctly according to the colour palette selected for each palette. | November 26 |Orest|