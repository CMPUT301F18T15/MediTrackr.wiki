| ID| Use Case 1|
| :--- | --- |
| **Title**| View Patients|
| **Actor** | Care provider|
| **Description/Goal** | The care provider would like to view a list of their patients|
| **Trigger** | The user clicks on the List Patients button|
| **Pre-condition**| The user is logged in as a care provider and the app is running |
| **Post-condition** | The care provider will return to a list of their patients|
|**Basic Flow**||
||1. The care provider clicks the button to navigate to their 'Patients' view |
||2. The app displays a scrollable list of the care provider's patients|
|**Exceptions**||
||2.1 The care provider has no patients|
||2.1.1 The app displays an empty patient list with a message indicating that no patients have been added yet|
|**Constraints**||
||1. The care provider must have at least one patient, or no patients will be displayed|
|**Related Requirements**|US 07.01.01 |

| ID| Use Case 2|
| :--- | --- |
| **Title**| Add Patient|
| **Actor** | Care Provider |
| **Description/Goal** | The care provider wants to add a patient they are assigned to|
| **Trigger** | The user selects the '+' button in the list patients view|
| **Pre-condition**| The user is logged in as a care provider and the app is running |
| **Post-condition** | The patient will be added to the care provider list of patients they are assigned too|
|**Basic Flow**||
||1. The care provider follows the steps in Care Provider: Use Case 1 (View Patients) to view the patients they are assigned to|
||2. The care provider presses the '+' button|
||3. The app displays the Add Patient view with the option to search a patient by user ID|
||4. The care provider inputs the user ID they would like to add |
||5. The app displays the user's mini profile information to confirm with the user if the right id was entered|
||6. The user clicks the "ADD" button |
||7. The app saves the patient to the care provider's patient list and notifies the patient they have been assigned a doctor|
||8. The app returns to the 'Patients List' view|
|**Exceptions**||
||4.1 The user ID input does not exist or is the ID of a care provider|
||4.1.1 The app will display a message to the user indicating that their selected ID is invalid|
|**Constraints**||
||1. The user ID must be valid and belong to a patient|
|**Related Requirements**|US 07.01.02|

| ID| Use Case 3|
| :--- | --- |
| **Title**| View a Patient's Problems|
| **Actor** | Care Provider|
| **Description/Goal** | The care provider would like to view a patient's problems. Each problem should include a title, date started, and number of records associated with the problem|
| **Trigger** | The user will click on the problems button for a patient|
| **Pre-condition**| The care provider is viewing a list of their assigned patients|
| **Post-condition** | Once the care provider is finished viewing a patient's problems, they will be returned to the 'Patients List' view |
|**Basic Flow**||
||1. After following the steps in Care Provider: Use Case 1 (View Patients), the care provider finds the patient whose problems they would like to view and clicks on the patient's name |
||2. The app displays the profile view screen which presents the care provider with a list of the patient's problems, including title, date started, and number of records associated with the problem |
|**Exceptions**||
||2.1 The selected patient has not created any problems beforehand|
||2.1.1 The app displays an empty page with no problems|
|**Constraints**||
|**Related Requirements**|US 07.01.03|