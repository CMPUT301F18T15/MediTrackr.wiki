# Feedback

### Issues
1. Timeout, port, and hostname should be made into named constants in NetworkCheckController
      1. This is now done, we have added timeout, port and hostname as constants in NetworkCheckController.

2. Explicit output from the JavaDoc utility tool should be included in the repo, as per assignment description.
      1. Explicit output has been added to the repo in a folder called JavaDocs.

3. It looks like in SaveLoadController that the saveProfile function doc describes saving to the database, but I think you just mean to disk here.
      1. Corrected the description to change Database to Disk.

4. As of right now most of the query logic/implementation seems to be handled by the ElasticSearch Controllers. Controllers are generally for mediating between Models and Views, and it would be ideal to have the model classes perform their own respective queries/database interactions (perhaps via static methods or using a separate data access layer), rather than bloating the controller logic.
     1. Changed controllers to be utility functions. They're utility classes that are called when we need to save the model to Elasticsearch or Memory. Now, our controllers act as mediators and are specific to a type of object. See Record/Problem/Patient controller for example.  

5. Coupling the database/query logic with the controller too much reduces the capacity to use the same controller with different data access/persistence implementations. The controller should be primarily concerned with figuring out 'what' to do,and delegate the 'how' to the model classes or  data access layer, rather than caring too much about the details of elastic search itself.
     1. Added various controllers such as login, register, patient, problem and record. Now each controller is focused on one specific task (for instance adding a record, deleting a record or editing a record). The views provide the controllers the necessary information needed to 'save' or 'delete' a 'record'. 

6. Demo should be more scripted, with a demonstration flow and realistic user data decided beforehand.
      1. Created a script for app demonstration, with clear demonstrated flow (demo steps are labeled and numbered). And realistic user data will be given in the demo presentation.  


