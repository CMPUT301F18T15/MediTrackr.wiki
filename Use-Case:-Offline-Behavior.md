| ID| Use Case 1|
| :--- | --- |
| **Title**| Add Problem While Offline|
| **Actor** | Patient |
| **Trigger**| The user follows the steps 1-5 from Task Basics: Use Case 1 (Add Problem) while offline |
| **Description/Goal** | The patient/user wants to add a problem while offline and have the changes synchronized upon regaining connectivity|
| **Pre-condition**| The patient/user must be logged into the app in an offline mode|
| **Post-condition** | The patient will be able to view, edit and delete the problem, as well as add further records to the problem (progression) and when the user comes back online all off the added problems will be added to the data base |
| **Basic Flow** ||
||1. The user follows the steps 1-5 from Task Basics: Use Case 1 (Add Problem) but the app is offline|
||2. The app saves the data locally to a file because no network is available|
||3. The app displays the Problem View and the user may continue to use the app normally (except for network related tasks)|
||4. Once online, the app updates the database with the newly added problem|
| **Exceptions** | |
||2.1 The local file is corrupted|
||2.1.1 The app resets the local file and adds the new problem, informing the user that some changes may have been lost due to corruption|
|**Related Requirements**|US 08.01.01|

| ID| Use Case 2|
| :--- | --- |
| **Title**| Delete Problem While Offline|
| **Actor** | Patient |
| **Trigger**| The user follows the steps 1-5 from Task Basics: Use Case 3 (Delete Problem) while offline |
| **Description/Goal** | The patient/user would like to delete a problem while offline and have the changes synchronized upon regaining connectivity|
| **Pre-condition**| The patient/user must have created a problem|
| **Post-condition** | The problem will not be shown in the list of 'Problems' view and will be deleted from the database once online|
| **Basic Flow**||
||1. The user follows the steps 1-5 from Task Basics: Use Case 3 (Delete Problem) but the app is offline|
||2. The app deletes the app from local storage.|
||3. The app displays the Problem View and the user may continue to use the app normally (except for network related tasks)|
||4. Once online, the app updates the database to remove the problem|
| **Exceptions** | N/A|
| **Constraints** |N/A|
|**Related Requirements**|US 08.01.01|

| ID| Use Case 3|
| :--- | --- |
| **Title**| Edit Problem While Offline|
| **Actor** | Patient |
| **Trigger**| The user follows steps 1-6 from Task Basics: Use Case 5 (Edit Problem) while offline  |
| **Description/Goal** | The patient/user would like to edit an existing problem while offline|
| **Pre-condition**| There must be > 0 problems|
| **Post-condition** | The edited problem will be saved and display the new edits and added to the database once user is back online |
| **Basic Flow** ||
||1. The user follows the steps 1-6 from Task Basics: Use Case 5 (Edit Problem) but the app is offline|
||2. The app updates the problem locally to a file because no network is available|
||3. The app displays the Problem View and the user may continue to use the app normally (except for network related tasks)|
||4. Once online, the app updates the database with the newly added problem|
| **Exceptions** | |
||2.1 The local file is corrupted|
||2.1.1 The app resets the local file and adds the updated problem, informing the user that some local changes may have been lost due to corruption|
| **Constraints** ||
|**Related Requirements**|US 08.01.01|