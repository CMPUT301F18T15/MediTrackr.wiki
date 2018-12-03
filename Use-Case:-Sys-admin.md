| ID| Use Case 1|
| :-- | --- |
| **Title**| ElasticSearch|
| **Actors** | Sys admin|
| **Description/Goal** | The care provider or patient will have their information saved locally and strictly on ElasticSearch (no other database)|
| **Trigger** | When the user updates/adds/deletes anything in the app|
| **Pre-condition** | The user must be logged in and the app must be running|
| **Post-condition** | The changed information will be saved locally and onto elastic search without the user knowing|
|**Basic Flow**||
||1. The user modifies information associated with their profile (ie, by adding a record or patient, or by modifying contact information)|
||2. The information is saved locally and to ElasticSearch only, and no other database.|
|**Exceptions**||
||2.1.1 The user is offline|
||2.1.2 The app follows steps in the Offline Behaviour to connect to ElasticSearch once the app regains connectivity|
|**Related Requirements**|US 12.01.01|
