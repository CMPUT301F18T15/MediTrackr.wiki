# UML Class Diagram

The current UML diagram includes portions of the project that are currently working and up to date.

Note 1) Both the ElasticSearchController and SaveLoadController are static, and therefore are called numerous times throughout the code. For readability, we state that this method will call "Database" which will either remove, update, or add the information into the database depending on the current scenario.

Note 2) LazyLoadingManager is accessible by every fragment in the system, therefore, it is called by almost every single fragment/activity. The goal and purpose of LazyLoadingManager is to only hold the necessary information for a given instance. For example: instead of a CareProvider needing to know every single photo for every patient in their list, it will only hold the relevant photos needed in the scenario (if the CareProvider is looking looking at problem #1, it will only hold those photos). The goal is to reduce the run-time needed for searching information on ES.


For UML readability, we did not include every single arrow. For instance. LazyLoadingManager is used in almost every single Fragment/Activity, therefore, those fragments/activities do not have attributes and instead will call LazyLoadingManager. This is to combat what many other groups are doing by loading a huge user list at the beginning of their app (which takes forever if it also holds many images). Our system will be improved upon in Project Part 5 as Dr. Hindle provided the idea to us 1 day before the Project 4 due date (not fault to him). It is clear that this method is the superior compared to loading a large user list at once, however, this will require fine tuning that we did not have time for in Project Part 4.

Getters and Setters are not included, as they are singletons. 

![](https://imgur.com/zcDRGYO.png)
A link is provided for better quality. Highly recommended to zoom in as well, the photo is a in a PNG format.
https://imgur.com/zcDRGYO.png
