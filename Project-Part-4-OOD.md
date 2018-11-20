# OOD

Potential Concerns or Assumptions:

* Implementations
    *  Stuff that is not implemented in Project Part 4 will have a note in the UML diagram saying that is it not implemented, this may make the code base look a bit 'funny' due to unused classes, they have a purpose and will be used in Project Part 5.

* Duplicated Code
    * Currently, Adapters and Fragments between CareProvider and Patients will have duplicated code, this is on purpose. In Project Part 5 we will have custom XML flies for each CareProvider and Patient (no duplication), which requires us to have 2 separate adapters and fragments for each XML. This is hindsight preparation that we see will be required in Project Part 5 and has been currently completed in Part 4 (the double fragments/adapters).
    * Some classes currently have very little implementation, we expect to add more in part 5. For example, SearchFragment simple displays the view, in Project Part 5 it will require other classes to be completed, such as Filtering.
    *  LazyLoadingManager is a 'global variable' class that was implemented a few days before the deadline, it is NOT fully complete and may look a bit funky. In Project Part 5, this class will be fully fleshed out and only hold necessary information that is required at any given time (reduce ES load times). Other groups are saving an entire UserList and having that be their global variable, however, upon speaking to Abram it is clear that you should only ever load necessary information (not everything at once). This will be fully implemented in Project Part 5.

* Intent Testing
     *  For Intent Testing please clear elastic search, uninstall the app, reinstall the app and make a new profile by any name and ensure that you press all "Allow MediTrackr" to do the following: track geolocations, allow for use of camera. 