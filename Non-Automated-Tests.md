A list of tests that have been run manually on the app and any bugs/changes found during this process.

Other Issues (not mentioned below):
* Camera button does nothing. Should perhaps remove for the demo or make it take you to the problem view.
* There is no sign out button.
* When a problem has a long description, it is cut off with "..." and the only way to view the full description is to click the edit button? We should consider either not cutting it off or having a different way to view the full problem.
* After adding multiple problems in a row, pressing the back button a bunch of times to log out caused UI glitches. 
* After adding a problem, pressing back does nothing the first time (ie, add a problem, then hit back to log out -> nothing happens unless back is pressed twice).

| _Test_ | _Expected Result_ | _Issues Found_ |
|-------------------|----------|------------------------------|
|Create a new patient called "patient612" and attempt to log in. | Sign up successful, view empty problem page.| None (passed)|
|Sign out of patient612 and log in. | Display empty problem page. | None (passed)|
|Create new problem called "problem1" and description "description". Click ADD. | Problem adds successfully and can be viewed: shows date started, title, and number of records (0). When clicking the problem, an empty records page is displayed with no records.|None (passed)|
|Sign out and close app. Sign in to patient612 on another device.|Should dislplay problem1.| None (passed)|
|On the original device, uninstall the app and rebuild. Try to log in to patient612.| Profile should still exist on elasticsearch database, so login should be successful and should see problem1| None (passed)|
|Modify problem1 so the title is now problem. Log out and log in again.| Problem title should remain problem| None (passed)|
|Log in to patient612 on another device.| Should now see problem instead of problem1|None (passed)|
|Log in to patient612 on two devices simultaneously. Then add a new problem called "problem2" with description "description2". Log out of both devices. Log in on both devices. | Both should show the new problem problem2 |**Issue: The device that did not add the problem does not display the problem. Closing and reopening the app does not fix the problem. When both apps are uninstalled and reinstalled, the added problem is gone.** |
| Create a new patient called "patient".| Sign up is not successful because username is too short.| **Issue: Toast simply says "You messed up kiddo, change username". This should be something more descriptive.**|
| Create a new patient called "patient1" but leave phone and/or email blank. | Sign up is not successful because not all required fields are filled.| **Issue: Toast simply says "You messed up kiddo, change email". This should be something more descriptive.**|
| Create a new patient called "patient612" | Sign up not successful because username is already taken | **Minor Issue: Toast says "Duplicated UserName", should maybe be "Duplicated Username" without capital N** |
|Log in to patient612. Add a new record to "problem" called "record" with description "comment" and no photo.| Number of records in problem view goes up by 1. Record is visible in recycler view and can be clicked to view all information. Signing in and out and on another device shows the same thing. | **Had some issues getting this to work. No problem on one device, but the other would not show the changes until I uninstalled and reinstalled the app. I think I might have been simultaneously logged in to both devices at once by accident so it's probably the same issue as above.**| 
| Add a problem with title "qwertyqwertyqwertyqwertyqwerty" (exactly 30 characters) | Should add successfully. | None (Passed)|
| Try to edit the above problem title to add one extra character. | Should not be allowed, error message should print. | **Issue: Problem with 31 character title is edited anyway!**|
| Add a problem with title "qwertyqwertyqwertyqwertyqwerty1" (exactly 31 characters) | Should not be allowed or added successfully, error message Toast should print. | **Issue: Problem with 31 character title is added anyway!**|
| Add a problem with description of exactly 300 characters (I copied the qwerty title above 10 times) | Should add successfully. | None (passed). |
| Try to edit the above problem description to add one extra character. | Should not be allowed, error message should print. |**Issue: Problem with 301 character title is added anyway!** |
| Add a problem with a description of 301 characters | Should not be allowed or added successfully, error message Toast should print. | **Issue: Problem with 301 character title is edited anyway!**| 
| Delete two problems from patient612 consecutively. Log out and in again. | Problems should be removed | **Issue: After deleting a problem that has just been edited, pressing the back button crashes the app.** Problems still delete persistently though. |
| Add more than 10 problems to a patient with at least 20 records in total and at least 30 photos total (stresstest) | Check that slideshows, clicking on different pages, etc all work properly.||
| Care provider: add a new care provider called careprovider11. Add patient612 as a patient and try to view all information | patient612 should be viewable including problems and records. This should be persistent on multiple devices | **Issue: patient contact info and name did not display upon clicking the patient profile in the patient view**|
| careprovider11 leaves a message on patient612's problem called "problem". | patient612 can view the message left by the provider. | **Issue: Could not view the problem on a separate device** |