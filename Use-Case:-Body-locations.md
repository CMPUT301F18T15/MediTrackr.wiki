| ID| Use Case 1|
| :--- | --- |
| **Title**| Add Body Location Photo|
| **Actors**| Patient|
| **Trigger**| The user presses the camera button in the center bottom bar of the app|
| **Description/Goal** | The user wants to upload a new body location photo|
| **Pre-condition**| The user must be logged in, the app must be running, the app has permission to access the camera|
| **Post-condition**| The user has uploaded and saved a new body location photo|
|**Basic Flow**||
||1. The user presses the camera button in the center bottom bar of the app |
||2. The app allows the user to take a new body location photo |
||3. The user takes a photo
||4. The app displays a page that allows the user to attach an optional string name to the body location photo (to label it)|
||5. The user enters a label for the photo and presses SAVE|
||6. The app saves the photo and returns the user to the page they were previously viewing|
|**Exceptions**|N/A|
|**Constraints**|| 
|**Related Requirements**|US 11.01.01 (the user can upload as many photos as desired), US 11.02.01, US 11.03.01, 11.08.01|


| ID| Use Case 2|
| :--- | --- |
| **Title**| Add Body Location to Record|
| **Trigger** | The user follows steps 1-4 of Photographs: Use Case 1 (Add Photo to Record)|
| **Actors**| Patient|
| **Description/Goal** | The user wants to indicate the body location for a photo to be added to a record, using their body location photos |
| **Pre-condition**| The user is about to add a picture to a record and has uploaded two body location photos, front and back |
| **Post-condition**| The user adds a new body location to the record on either the front or back body location photo|
|**Basic Flow**||
||1. The user presses the Add Record button|
||2. The app allows the user to select a body location photo to use for the body location of the new record|
||3. The user selects a body location photo they have previously uploaded|
||4. The app displays the front body location photo in full screen and prompts the user to tap on the appropriate location|
||5. The user taps on the photo in the selected location and presses SAVE|
||6. The app saves the position tapped as the body location and the body location photo used to the photo being added to the record|
|**Exceptions**||
||7.1 The user does not have any body location photos or does not want to add a location|
||7.1.1 The user can press the SKIP button|
||7.1.2 The app does not add a body location for this record|
|**Constraints**||
|**Related Requirements**|US 11.01.01, US 11.02.01, US 11.03.01|

| ID| Use Case 3|
| :--- | --- |
| **Title**| View Body Location |
| **Trigger** | The user selects the "View Body Location" button for a selected record|
| **Actors**| Patient|
| **Description/Goal** | The user wants to view the body locations of a photo as a point location on their body location photo (front and back) |
| **Pre-condition**| The user is viewing a record which has at least one photo, and the user has uploaded two body location photos, front and back|
| **Post-condition**| The user can see the point location of the record photo on their front or back body location photo |
|**Basic Flow**||
||1. The user selects the "View Body Location" button for a selected record|
||2. The app finds the body location photo (front or back) and the selected body location and displays the body location photo with a pin demonstrating the body location selected|  
|**Exceptions**||
||2.1 The user does not have a body location selected for this photo|
||2.1.1 The app informs the user that there is no body location to view for this photo|
|**Constraints**||
|**Related Requirements**|US 11.04.01 |

| ID| Use Case 4|
| :--- | --- |
| **Title**| Select Body Location|
| **Actors**| Patient|
| **Trigger** | The user clicks on a body location from a drop-down menu|
| **Description/Goal** | When making a record the patient should be able to choose from available body locations to associate with a photo or record |
| **Pre-condition**| The patient is logged into the app, the app is running, the patient has at least one problem, and is in the process of making a record |
| **Post-condition**| The patient can choose the body location that is associated with their photo or record |
|**Basic Flow**||
||1. The user presses the body location option (ie, when searching)|
||2. The app allows the user to select a body location photo to use for the body location of the new record|
||3. The user selects a body location photo they have previously uploaded|
||4. The app displays the front body location photo in full screen and prompts the user to tap on the appropriate location|
||5. The user taps on the photo in the selected location and presses SAVE|
||6. The app saves the location and returns to the previous page|
|**Exceptions**||
|**Constraints**||
|**Related Requirements**|US 11.05.01|

| ID| Use Case 5|
| :--- | --- |
| **Title**|  Delete Body Location Photo |
| **Actors**| Patient|
| **Trigger** | The patient clicks on their profile|
| **Description/Goal** | The patient should be able to remove a body location photo|
| **Pre-condition**|  The patient is logged into the app, the app is running|
| **Post-condition**|  The body location photo should have been removed from the patient's list|
|**Basic Flow**||
||1. The user presses the settings button on their profile|
||2. The app displays the list of body location photos|
||3. The user taps one to delete|
||4. The app displays a yes or no popup box that verifies whether the user wants to delete the following body location photo|
||5. The user clicks on yes verifying that they do want to delete the body location photo|
||6. The app removes the body location photo from local storage and ElasticSearch|
|**Exceptions**||
||  5. The user clicks no from the popup box|
||  5.1.1 The app does not delete the body location photo|
|**Constraints**||
|**Related Requirements**|US 11.07.01|

| ID| Use Case 6|
| :--- | --- |
| **Title**| Store Body Location Photos Locally|
| **Actors**| Patient|
| **Trigger** | |
| **Description/Goal** | The app should be able to save body location photos locally |
| **Pre-condition**|  The patient is logged into the app, the app is running, the patient has at least one problem, and has one record to edit|
| **Post-condition**|  The body location photo should be saved locally and on ElasticSearch|
|**Basic Flow**||
||1. The Patient adds a new body location photo |
||2. The photo is saved locally and to ElasticSearch |
|**Exceptions**||
||2.1.1 The user is offline  |
||2.1.2 The app follows the steps in the Offline Behviour use cases to save to ElasticSearch when the user regains connectivity|
|**Constraints**||
|**Related Requirements**|US 11.09.01|