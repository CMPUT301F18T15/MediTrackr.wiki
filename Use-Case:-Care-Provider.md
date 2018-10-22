| ID| Use Case 1|
| :--- | --- |
| **Title**| View Patients|
| **Actor** | Care Provider|
| **Description/Goal** | The care provider would like to view a list of their patients|
| **Trigger** | The user will click on the list patients button|
| **Pre-condition**| The care provider must have at least one patient assigned to them |
| **Post-condition** | The care provider will return to a list of their patients|
|**Basic Flow**||
||1. The care provider will navigate to the 'Patients' view |
||2. The care provider will be shown a list of their patients|
|**Exceptions**||
|**Constraints**||
||1. The care provider must have at least one patient, or no patients will be displayed|
|**Related Requirements**||

| ID| Use Case 2|
| :--- | --- |
| **Title**| Add Patient|
| **Actor** | Care Provider |
| **Description/Goal** | The care provider wants to add a patient they are assigned too|
| **Trigger** | The user will click on the 'Add Patient' button in the list patients view|
| **Pre-condition**| The care provider will press the 'Add Patient' button |
| **Post-condition** | The patient will be added to the care provider list of patients they are assigned too|
|**Basic Flow**||
||1. The care provider will navigate to the 'Patients List' view|
||2. The care provider will press 'Add Patient' button|
||3. The care provider will input the user ID they would like to add |
||4. The app will check if the user ID is a valid user|
||5. The app will notify the patient they have been assigned a doctor|
||6. The app will save the information and return to the 'Patients List' view|
|**Exceptions**||
||2.1 The user ID input is invalid or is already assigned to a care provider|
||4.1.1 The app will display an error message|
|**Constraints**||
||1. The user ID must be valid and must not be already assigned to a doctor|
|**Related Requirements**||

| ID| Use Case 3|
| :--- | --- |
| **Title**| View a Patient's problem|
| **Actor** | Care Provider|
| **Description/Goal** | The care provider would like to view a patients problem|
| **Trigger** | The user will click on the problems button for a patient|
| **Pre-condition**| The care provider must be viewing a list of their assigned patients|
| **Post-condition** | Once they care provider is finished viewing a patients problem, they will be returned to the 'Patients List' view |
|**Basic Flow**||
||1. The care provider will navigate to the 'Patients List' view|
||2. The care provider will search for which patient they would like to view and press the problems button|
||3. The care provider will be displayed a list of patient's problems|
|**Exceptions**||
|**Constraints**||
|**Related Requirements**||