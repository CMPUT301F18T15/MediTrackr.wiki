A list of tests that have been run manually on the app and any bugs/changes found during this process.

**Scroll to the bottom of the page to see a list of user stories.** If the requirement is complete and tested, a [COMPLETE] tag is placed at the start.

Easy Fix: 
* Test constructors (responding to feedback)
* [FIXED] Problem description and title must have an enforced length with Toast message printed.
* [FIXED] Stop patient from taking an 11th photo (ie, check last spot in array is null, print Toast message).
* [FIXED] Change record description hint to "Comment".
* Make it so that users cannot edit their username. Edit Muhammad's intent test.
* [TODO PART 5] After compressing photo, have a check for byte count -> if too large, print Toast.
* [FIXED] Change record and problem to allow empty title, description, etc (default parameters)
* Resolve issues with PlaceInfo class (remove? use different constructor?)
* Make camera button do nothing but have gradient background

Other Issues (not mentioned below):
* Camera button does nothing. Should perhaps remove for the demo or make it take you to the problem view.
* There is no sign out button.
* When a problem has a long description, it is cut off with "..." and the only way to view the full description is to click the edit button? We should consider either not cutting it off or having a different way to view the full problem.
* After adding multiple problems in a row, pressing the back button a bunch of times to log out caused UI glitches. 
* After adding a problem, pressing back does nothing the first time (ie, add a problem, then hit back to log out -> nothing happens unless back is pressed twice).
* _"**US 02.05.01:** As a patient, records can have a title and comment." Currently, the "comment" field is called description. We should change the hint to say Comment instead._
* _"**US 03.02.01:** As a patient, I want to edit the contact information in my profile." This only specifies editing contact information, but currently patients can edit their usernames as well. We shouldn't allow this since it's not specified as a requirement._ Should also modify Muhammad's intent test which edits care provider name.
* "**US 03.03.01:** As a patient or care provider, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information." This is interesting wording. When would a username be shown? Is this part of searching? Can a patient search for other users? I'm not sure if this is something we need to implement for now.
* It would be very nice if when adding a record, pressing the back button put up a prompt asking if you are sure you would like to discard your changes... just for quality of life. I keep pressing back and losing partial records.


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
| Create a new patient called "patient".| Sign up is not successful because username is too short.| None (passed |
| Create a new patient called "patient1" but leave phone and/or email blank. | Sign up is not successful because not all required fields are filled.| None (passed) |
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

## USER STORIES: COMPLETE VS INCOMPLETE
This list of all user stories helps to track which are complete and incomplete in the current version... useful to see exactly where we're at since user stories don't exactly match one to one with use cases.

**Task Basics**
* **[COMPLETE]** US 01.01.01: As a patient I want to record my problems, each denoted with a title, date started, and a brief description.
* **[COMPLETE]** US 01.01.02 (added 2018-02-14): As a patient, I want the maximum length of the task title to be at least 30 characters.
* **[COMPLETE]** US 01.01.03 (added 2018-02-14): As a patient, I want the maximum length of the task description to be at least 300 characters.
* **[COMPLETE]** US 01.02.01: As a patient, I want to view a list of my problems, with their titles, dates, and number of records.
* **[COMPLETE]** US 01.03.01 (revised 2018-02-16): As a patient, I want to edit the details for any one of my problems.
* **[COMPLETE]** US 01.04.01: As a patient, I want to delete a problem of mine.
* **[COMPLETE]** US 01.05.01: As a patient I want to add records (photos, locations, comments) to problems.

**Record Details**
* **[COMPLETE]** US 02.01.01: As a patient or care provider, I want to view all the records for a given problem, including its title, description, photo, etc.
* **[COMPLETE]** US 02.02.01: As a patient, I want to add records to problems.
* **[COMPLETE]** US 02.03.01: As a patient, records can have a geo-location.
* US 02.04.01: As a patient, records can have a body location.
* **[COMPLETE]** US 02.05.01: As a patient, records can have a title and comment.
* **[COMPLETE]** US 02.06.01: As a patient, records can have a photo.
* **[COMPLETE]** US 02.07.01: As care provider, I want to add new comment records to a problem for my patients.
* **[COMPLETE]** US 02.08.01: As a patient, records have a timestamp.
* US 02.09.01: As a patient, I want some method of helping me take consistent photos, so that when I show the doctor any progression such as the growth of a mole is evident.
* **[COMPLETE]** US 02.10.01: As a patient, I need to have a slideshow mode whereby photo records of a problem can be browsed by clicking. So I could "animate” changes to a doctor.

**User Profile**
* **[COMPLETE]** US 03.01.01:As a patient, I want a profile with a unique userid and my contact information.
* **[COMPLETE]** US 03.01.02:As a patient, I want the minimum userid to be at least 8 characters.
* **[COMPLETE]** US 03.01.03:As a patient, I want the contact information to include an email address and a phone number.
* **[COMPLETE]** US 03.02.01:As a patient, I want to edit the contact information in my profile.
* US 03.03.01: As a patient or care provider, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.
* **[COMPLETE]** US 03.04.01 As a patient or care provider, I do not want to have to ever use a password, remember a password, or have to care about a password. If I need security tokens or anything like that it must be hidden from me.
* **[COMPLETE]** US 03.05.01 As a patient or care provider, when I use a new device I want to be able to use the same profile.
* **[COMPLETE]** US 03.06.01 As a patient, I want to be able to share a very short code, or something visually scannable by a photo camera, with a care provider so they can add my profile.
* **[COMPLETE]** US 03.07.01 As a patient, I want to be able to share a very short code, or something visually scannable by a photo camera, with myself so I can enable a new device to browse as me.

**Searching**
* **[COMPLETE]** US 04.01.01: As a patient or care provider, I want to specify a set of keywords, and search for all problems or records that contains all the keywords.
* **[COMPLETE]** US 04.02.01: As a patient or care provider, I want to specify a set of keywords, and search for all problems or records that are near a particular Geo-location.
* US 04.03.01: As a patient or care provider, I want to specify a set of keywords, and search for all problems or records that are near a particular body-location.

**Patient Assigned**
* **[COMPLETE]** US 06.01.01: As a care provider, I want to view a list of patients I am assigned to.

**Care Provider**
* **[COMPLETE]** US 07.01.01: As a care provider, I want to add patients that I am assigned to.
* **[COMPLETE]** US 07.01.02: As a care provider, I want to want to browse my patients problems.
* **[COMPLETE]** US 07.01.03: As a care provider, I want to add comment records to my patients' problems

**Offline behavior**
* **[COMPLETE]** US 08.01.01: As a patient, I want to add or edit problems and records while off the network, and have these changes synchronized once I regain connectivity.

**Photographs**
* **[COMPLETE]** US 09.01.01: As a patient, I want to optionally attach one or more photographs as further viewable details to a record of mine.
* **[COMPLETE]** US 09.01.02 (added 2018-04-06): As a patient, I want the maximum number of photographs that can be attached to a record to be at least 10.
* **[COMPLETE]** US 09.02.01: As a patient or care provider, I want to view any attached photograph for a record.
* **[COMPLETE]** US 09.03.01: As a sys admin, I want each photograph to be under 65536 bytes in size.

**Geolocation and Maps**
* **[COMPLETE]** US 10.01.01: As a patient, I want to specify a geo location on a map of a record.
* **[COMPLETE]** US 10.02.01: As a patient or provider, I want to view any geo location for a record, on a map.
* **[COMPLETE]** US 10.03.01: As a patient or care provider, I want to see a map of all records for a patient (that have locations).

**Body-locations**
* US 11.01.01: As a patient, I want to upload at least front and back body-location photos so I may indicate where photo records were taken on my body.
* US 11.02.01: As a patient, body locations are effectively a reference to a body-location photo and a point location on the photo.
* US 11.03.01: As a patient, I should be able to have at least 2 body location pictures.
* US 11.04.01: As a patient, when I view a body location it should be a clear indicator of a point on a body-location picture.
* US 11.05.01  As a patient, when making a record I want to choose from available body locations to associate with a photo or a record.
* US 11.06.01 As a patient, I should be able to add body location photos.
* US 11.07.01 As a patient, I should be able to remove body location photos.
* US 11.08.01 As a patient, I should be able to label body location photos.
* US 11.09.01 As a patient, I want body-location photos stored locally on my device (and remotely) so that access to them is fast.

**Sys-admin**
* **[COMPLETE]** US 12.01.01 As a sysadmin, I want to use a Free/Libre Open Source Software service-side tool such as Elasticsearch to host this application. No proprietary software for data-hosting.