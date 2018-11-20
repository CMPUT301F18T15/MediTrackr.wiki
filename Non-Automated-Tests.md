A list of tests that have been run manually on the app and any bugs/changes found during this process.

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
| Create a new patient called "patient".| Sign up is not successful because username is too short.| |
|Log in to patient612. Check that the
