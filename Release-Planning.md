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
||2. Enable connection with a map viewing device such as Google Maps, and allow the user to place a pin on the map. | November 9 | Orest | November 14|
||3. Store this as the geo-location for the record persistently. | November 9 | Orest | November 14|

| USE CASE 11 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
| Geolocation and Maps 1: Specify Geolocation for Record |1. Make a button for user to add geolocation in the record page | November 14 | Orest | November 16 |
| |2. The app can request for location access permission, derive the user's current location through the system's GPS tracking system, and add the geo-location information to the record | November 14 | Orest | November 16|
| |3. User can click on the GPS icon which will open a Google map and allow for them to specify a location|November 14|Orest|November 16|
|Testing | Test: Check that the record does in fact show a Geolocation for a record  |November 14 |Orest| November 16|

| USE CASE 12 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
| Geolocation and Maps 2: View Geolocation for Record |1. Make a view Geo-location button icon for each record in Records View fragment | November 14 |Orest| November 16|
| |2. Enable the button such that when clicked fragment transitions to a google map view where the location is marked by a marker| November 14 |Orest| November 16|
| |2.1 IF: There is no geo-location for the selected record THEN: Get the app to display a "No geo-location added for this record" message | November 14 |Orest| November 16|
|Testing | Test: Check that if you add a Geolocation to a record, the view displays the correct location added. | November 14 |Orest|November 16 |
| | |  || |
| Geolocation and Maps 3: View Geolocation for Record |1. Make a button for user to view all geo-locations | November 14 |Orest| November 16|
| |2. The app displays a map with markers that indicate all the Geo-locations for all records that include a Geo-location of the selected patient  | November 14 | Orest | November 17|
| |3. IF: The user has added no records or has added no records with a geo-location THEN: The app displays an empty map | November 14 | Orest |November 17|


| USE CASE 13 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- | ------------- | ------------- |
| Offline Behaviour 1: Add Problem While Offline |1. Enable save button on add problem page such that the app saves the data locally to a file even when there is no network connection | November 18 | Orest| November 16 |
|  |1.1 IF: The local file is corrupted THEN: The app resets the local file and adds the new problem, informing the user that some changes may have been lost due to corruption| November 18 | Orest|November 16 |
|  |2. After saving have the app display the Problem View page | November 18 | Orest||
|  |3. Once online, get the app to update the database with the newly added problem | November 18 | Orest| November 16|
|Testing | Test: Check that a problem added offline can be added to the database when connectivity is regained, even if the user closes the app in between. |November 18 | Orest|TODO|

| USE CASE 14 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
| Offline Behaviour 2: Delete Problem While Offline |1. Enable delete button on problems list page such that the app deletes the app from local storage even when there is no network connection | November 18 |Orest| November 14|November 14|
| |2. After deleting have the app display the Problem View page | November 18 |Orest| November 14|November 17|
| |3. Once online, get the app to update the database and remove the problem | November 18 |Orest| November 14| TODO|
|Testing |  Test: Check that a problem deleted offline is removed from the database when connectivity is regained, even if the user closes the app in between. |November 18 |Orest| TODO|

| USE CASE 15 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
| Offline Behaviour 3: Edit Problem While Offline |1. Enable edit button on problems list page such that the app can edit a problem even when there is no network connection | November 18 |Orest| November 14|
|  |1.1 IF: The local file is corrupted THEN: The app resets the local file and adds the updated problem, informing the user that some local changes may have been lost due to corruption| November 18 |Orest| November 17|
|  |2. After saving have the app display the Problem View page | November 18 | Orest| November 17|
|  | 3. Once online, the app updates the database with the newly added problem | November 18 |Orest| November 17 |
|Testing |  Test: Check that a problem edited offline is also edited in the database when connectivity is regained, even if the user closes the app in between.  |November 18 |Orest| November 17|

| USE CASE 16 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Care Provider 3: View a Patient's Problems |1. Make a Patient Problem View button in the bottom navigation bar for patient accounts| November 24 |Orest |November 14|
|  |2. Enable the button so that when it is clicked a user is directed to Patient Problem View page where they can view a list of the patient's problems | November 24| Orest | November 14|
|Testing | Test: Check that a doctor can view only the problems of patients they are assigned to. Check that patients' problems are all visible for patients with 0, 1, and many problems. |November 24 |Orest |November 16|

| USE CASE 17 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Record Details 8: View Photo Record Slideshow |1. Make an Image icon button in the Records View page | November 22 | Orest | November 17 |
|  |2. Enable the button so that when it is clicked a user is directed to a photo slideshow pertaining to that record, make sure that the next or previous photo can be viewed by tapping right or left respectively | November 22 | Orest | November 17 |
|  |2. Make sure that the user can view a maximum of 10 photos in the slideshow | November 22 | Orest | November 17 |
|Testing | Test: Check all edge cases of swiping along a slide show (ie, last photo, first photo, etc). Check that the slideshow works for problems with 0, 1, and 10 (max) photos. |November 22 |Orest|November 17|

| USE CASE 18 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Patient Assigned 1: View Assigned Patient List |1. Make a Patient List button in the bottom navigator bar for care provider accounts | November 24 | Orest | November 14|
|  |2. Enable the button so that when clicked a user is directed to a Patient View page that the user can scroll through | November 24 | Orest | November 14 |
|Testing | Test: Check that a doctor can only see patients they are assigned to and that the listview works when the doctor has 0, 1, or many patients.| November 24 | Orest|November 16|

| USE CASE 19 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Care Provider 1: Add Patient |1. Make an Add Patient button in the Patient View page | November 24 | Orest| November 14|
|  |2. Enable the button so that when clicked a user is directed to an Add Patient page | November 24 | Orest | November 14 |
|  |3. Enable search functionalities in the page so that a care provider can search for a patient by inputting their patient ID or username and that the search will return the correct patient that matches the inputted patient's ID/username | November 24 | Orest | November 14|
|  |4. Make an add and cancel button in the Add Patient button | November 24 | Orest | November 24 |
|  |5. Enable add and cancel buttons so that the user can add the patient to local memory and Elastic Search when the add button is clicked. Also so that the user can cancel the patient search when the cancel button is clicked, in other words transition back to the patient view list fragment |
|Testing | Test: Check that adding a patient to a doctor's profile displays correctly and is persistent. Check that adding many patients does not break. |November 24 | Orest| November 14|

| USE CASE 20 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Record Details 7: Add Comment to Patient's Problem |1. Make an add comment button on the view patient page | November 26 |Orest| November 16|
|  |2. Enable the button so that the user is able to access a comment fragment where they can enter a comment in a textbox. Create an add and cancel button in this fragment | November 26 | Orest | November 16 |
|  |3. Save the comment under the patient's problem in local memory and in Elastic Search | November 26 | Orest | November 16 |
|Testing | Test: Add a comment to a Patient's problem, and check that it is persistent (is still visible when viewing the Patient's problem. Also log in as that Patient and check that the comment is also visible there. | November 26 |Orest|November 16|

## _Project Part 5_

| USE CASE 21 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
| Body Locations 1: Set Body Location Photos |1. When making a record, If no body location photos exist, patient is prompted to take front and back photos |
||2. If Body location photos already exist, user should be able to choose from them 


| USE CASE 22 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- | ------------- | ------------- |
| Record Details 4: Add Body Location Photo to Record |1. When creating a record, If Body location photos already exist, user should be able to choose from them|
|Testing | Test: Check that the body location displays in the record view after saving. |November 12 | Veronica|

| USE CASE 23 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
|  Body Locations 2: Add Body Location To Photo |1. When adding Body Location photo, create button to indicate whether photo is front or back |
|Testing | Test: Run all JUnit tests for Body Locations, which should all now work. |November 13 | Veronica | | 

| USE CASE 24 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
| Body Locations 3: View Body Location |1. Details to be determined |
|Testing | Test: Check that user can view a pin showing the body location. Check that viewing a location displays the correct body location photo. |November 13 | Veronica | |

| USE CASE 25 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
| Searching 1: Search for Records Using General Keywords |1. Make a search icon button in the bottom navigation bar| November 16 | Orest | November 14 | 
|  |2. Enable button such that after clicking, transition to the search fragment. Where there are three radio buttons for record keyword search, problem keyword search, and geo-location keyword search  | November 16 | Orest | November 14
|  |3. Enable search functionalities on search fragment such that by choosing a general search keyword type using the radio button, elastic search will search for the corresponding records. Then using a scrollable list display results that match the search | November 16 | Orest | November 14 |
|  |4. For the resulting records enable each record view holder such that when it is clicked on the page will transition to a single Record View | November 16 | Orest | November 14 |
|  |3.1 IF: user clicks enter but has left the search input line blank THEN:Get the app to prompt the user to enter a set of keywords and indicates that the search line cannot be left blank| November 16 | Orest | November 14
|  |3.2 IF: user enters a set of keywords that do not match any records/problems THEN:Get the app to inform the user that there are no existing records that match the inputted| November 16 | Orest | November 14 | 
|  |4.1 IF: user wants to enter a new search and uses the search input line to type in a new set of keywords THEN: Get the app to allow the user to backspace previous search entry and enter a new set of keywords| November 16 | Orest | November 14 |

| USE CASE 26 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
| Searching 2: Search For Records Using Geo-location Keywords |1. Make a search icon button in the bottom navigation bar| November 16 | Orest | November 14 | 
|  |2. Enable button such that after clicking, transition to the search fragment. Where there are three radio buttons for record keyword search, problem keyword search, and geo-location keyword search  | November 16 | Orest | November 14
|  |3. Enable search functionalities on search fragment such that by choosing a geo-location search keyword type using the radio button, elastic search will search for the corresponding records. Then using a scrollable list display results that match the search | November 16 | Orest | November 14 |
|  |4. For the resulting records enable each record view holder such that when it is clicked on the page will transition to a single Record View | November 16 | Orest | November 14 |
|  |3.1 IF: user clicks enter but has left the search input line blank THEN:Get the app to prompt the user to enter a set of keywords and indicates that the search line cannot be left blank| November 16 | Orest | November 14
|  |3.2 IF: user enters a set of keywords that do not match any records/problems THEN:Get the app to inform the user that there are no existing records that match the inputted| November 16 | Orest | November 14 | 
|  |4.1 IF: user wants to enter a new search and uses the search input line to type in a new set of keywords THEN: Get the app to allow the user to backspace previous search entry and enter a new set of keywords| November 16 | Orest | November 14 |

| USE CASE 27 | SUBTASKS | ESTIMATED COMPLETION | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
| Searching 3: Search For Records Using Body Location Keywords |1. Make a search icon button in the bottom navigation bar| November 16 | Orest | November 14 | 
|  |2. Enable button such that after clicking, transition to the search fragment. Where there are three radio buttons for record keyword search, problem keyword search, and geo-location keyword search  | November 16 | Orest | November 14
|  |3. Enable search functionalities on search fragment such that by choosing a body location search keyword type using the radio button, elastic search will search for the corresponding records. Then using a scrollable list display results that match the search | November 16 | Orest | November 14 |
|  |4. For the resulting records enable each record view holder such that when it is clicked on the page will transition to a single Record View | November 16 | Orest | November 14 |
|  |3.1 IF: user clicks enter but has left the search input line blank THEN:Get the app to prompt the user to enter a set of keywords and indicates that the search line cannot be left blank| November 16 | Orest | November 14
|  |3.2 IF: user enters a set of keywords that do not match any records/problems THEN:Get the app to inform the user that there are no existing records that match the inputted| November 16 | Orest | November 14 | 
|  |4.1 IF: user wants to enter a new search and uses the search input line to type in a new set of keywords THEN: Get the app to allow the user to backspace previous search entry and enter a new set of keywords| November 16 | Orest | November 14 |

| USE CASE 28 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ------------- |
| Record Details 5: Set Reminder Schedule |1. On the add record page make a set of frequency reminder buttons | November 27 | Orest | November 15 |
|  |2. Enable the button such that when the user clicks on one of the buttons, the patient will receive notifications based on the frequency that they chose | November 27 | Orest | November 15 |
 

| USE CASE 29 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Record Details 6: Remind Patient to Take Photo |1. Details to be determined |

|Testing | Test: Check that the reminder schedule sends a notification correctly at the appropriate times. Check both frequent (every minute) and infrequent schedules (once a day or once a week). |November 21 |Muhammad| 

| USE CASE 31 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Geolocation and Maps 3: Show all Geolocations Associated with Patient |1. On patient's profile page, create "View All Geo-locations" button|November 26 | Orest | November 18 |
||2. Display a map with pins that indicate all the Geo-locations for all records that include a Geo-location of the selected patient |November 26 | Orest | November 18
|Testing | Test: Try to view the geolocations of a record with 0, 1, and many known geolocations. Check that they display correctly. |November 26 |David |

| USE CASE 32 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Wow Factor: Accessibility |1. Create a Settings menu in the app. | November 26 |Orest|
||2. Implement colour blindness options for the app (different colour palettes).| November 26 |Orest|
|Testing | Test: Test that all pages display correctly according to the colour palette selected for each palette. | November 26 |Orest|

| USE CASE 33 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| XML Layout Design |1. Go through XML layout pages and improve design for easier usability and cleanliness | November 27 |Gillien| December 1|
||2. Go through XML layout pages and make changes to ensure design consistency | November 27 |Gillien|December 1|
|Testing | Test: Design remains consistent from different phones, and different APIs| November 27 |Gillien|

| USE CASE 34 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Body Location 4: Choose Body Location| 1. In add record page, create drop-down menu for choosing existing body location photo
||2. The app saves the body location associated with the record| December 1| Orest||

| USE CASE 35 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Body Location 5: Add NEW Body Location Photo to Record|1. In Edit Record page, create button for adding new body-location photo| December 1| Orest||
||2. prompt the user to take a body photo| December 1| Orest||
||3. create buttons to indicate whether it is 'front' or 'back'| December 1| Orest||
||4. create "SAVE" button to store it| December 1| Orest||
||Add Body Location Photo to record| December 1| Orest||

| USE CASE 36 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Body Location 6: Remove Body Location photo|1. in edit record page, create 'remove' button beside body location photo| December 1| Orest||
||2. If remove button selected, create pop up to ask if they are sure they want to remove photo| December 1| Orest||
|Testing| test whether body-location photo is removed from record| December 1| Orest||

| USE CASE 37 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
| Body location 7: Label body location photos|1. When adding new Body-location photo, add button to indicate whether front or back photo| December 1| Orest||
| Testing |check whether app accepts body-location photo without indicating whether it is front or back| December 1| Orest||

| USE CASE 38 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
|Body location 8: store body-location photos locally on device and remotely|1. when adding new body-location photo, save to device and server| December 1| Orest||
||2. when deleting body-location photo, delete from device and server| December 1| Orest||
| Testing | Test photo is saved online by checking record from  different profile/device| December 1| Orest||
| | ensure photo is deleted by checking record from  different profile/device| December 1| Orest||

| USE CASE 39 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
|Sys-Admin 1: all remote saving is done on elasticsearch|1. any updates/adds/deletes in the app are saved to elasticsearch server| December 1| Orest||

| USE CASE 40 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
User Profile 4: Login without Password|On login, only username is required| December 1| Orest||

| USE CASE 41 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
User Profile 5:Login on any device| when logging in to new device, pull profile from server| December 1| Orest||

| USE CASE 42 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
User Profile 6:QR code scanning| in User profile settings, create button for sharing QR code| December 1| Orest||
||2. generate QR code of user info| December 1| Orest||
||3. in care provider's patient list, create scan new patient button| December 1| Orest||
||4. clicking 'scan new patient' brings up QR scanner| December 1| Orest||
||5. verify scanned code is patient on server| December 1| Orest||
||6. scanned code is added to patient list| December 1| Orest||
||Testing| test whether scanning a qr code that is not a patient will result in a new entry in patient list| December 1| Orest||

| USE CASE 43 | SUBTASKS | ESTIMATED COMPLETION DATES  | ASSIGNED TEAM MEMBER(S) | COMPLETED ON DATE|
| ------------- |------------- | ------------- |------------- | ----------|
User Profile 7:login in with QR code| create QR scanner button on login screen| December 1| Orest||
||2.create scanner that translates QR code into login information| December 1| Orest||